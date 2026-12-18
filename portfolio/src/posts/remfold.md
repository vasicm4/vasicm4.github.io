An AI agent starts every session from nothing. You tell it that scripts never go in `/tmp`, that the team reports p99 latency now instead of p95, that project Atlas split into two, and next session it has forgotten all of it. Databricks published the design of the memory behind its Genie agents, MemCurrent, and it's a good design: a diary of everything the agent did, a small set of markdown files distilled from that diary, and an offline "dreaming" job that keeps the files up to date.

I built [remfold](https://github.com/vasicm4/remfold), an open-source implementation of that published design, in four weeks: Python, Postgres with pgvector, an MCP server and a small SDK. It's on PyPI as `remfold`. This post covers how it works, what my benchmark says, a bug the demo exposed, and where my numbers disagree with the ones Databricks reported. remfold is independent work: inspired by the published MemCurrent design, not affiliated with Databricks.

Here's the whole idea in 50 seconds. In session 1 a team decision comes up in passing, and the agent answers the question without saving anything. `remfold dream` reads the session and writes the decision into a memory file. Session 2 is a new process, and it knows.

![Demo: a decision mentioned in passing, a dream, and a new session that remembers it](blog/remfold/demo.gif)

## Two kinds of memory

Each user or agent profile (a *namespace*) gets two stores:

- **Episodic memory** is an append-only log of every session: user messages, tool calls, results. It's searchable by meaning and by keyword, and it is never edited.
- **Derived memory** is a small tree of markdown files, like `preferences/coding.md` or `people/caroline.md`, with an index, `memory.md`, that goes into every session prompt.

```
  session ──► every step logged ──► episodes (append-only)
     ▲                                     │
     │ memory.md (+ short files)           │ remfold dream
     │ in the system prompt                ▼
  memory files ◄─── add · update · delete · split · merge
     ▲
     │ add_memory, update_memory, … when the user says "remember this"
```

During a session the agent gets five tools (`search_memory`, `fetch_memory`, `add_memory`, `update_memory`, `delete_memory`) and saves explicit instructions itself. Everything else, the facts and decisions mentioned in passing, is left to dreaming.

## Everything in one Postgres database

There's no separate vector store. Episodes, steps, memory files, their versions, their chunks and the dream runs are all Postgres tables, and search is hybrid: pgvector cosine similarity and Postgres full-text rank, fused with reciprocal rank fusion. Triggers make the episodic tables append-only, `TRUNCATE` included. Every query is scoped to a namespace, and the tools are bound to one when they're created, so the model can never name another user's memory.

Every write to a memory file is a transaction that bumps the version, records who made it (`agent`, `dream` or `user`) and why, and rebuilds that file's search chunks and the index. Nothing is lost: a deleted file keeps its history, and `remfold rollback --dream <id>` restores everything one dream touched.

An MCP server can only answer tool calls. It can't log a session or put the index into the prompt. So for Claude Code, remfold adds two hooks: `SessionStart` injects the memory prompt and `SessionEnd` logs the transcript. LangGraph, the OpenAI Agents SDK and the Claude Agent SDK get small adapters that do the same.

## Dreaming in three passes

1. **Extract.** An LLM call reads new sessions next to the current memory files and returns findings: a statement, the file it belongs in, and, for a correction, the exact line it replaces.
2. **Apply.** Findings become file operations in plain code, with no second LLM call. A correction whose old line occurs exactly once becomes an update; everything else is an add. This pass can't invent text and costs nothing.
3. **Consolidate.** One call sees every file and the changes just made, and proposes splits, merges, updates and deletes.

Every operation goes through a validator, each in its own savepoint. A bad operation is rolled back alone and logged with its error, a split that would lose an entry is refused, and a dream that fails halfway leaves its sessions for the next one.

## Getting a small model to write good memory

Most of the development ran on gemma4 (8B, 4-bit) on a laptop CPU, and most of the work was getting it to produce operations the validator accepts and memory worth reading. A few lessons that generalise:

- **Don't let the model quote large blocks.** The extract pass used the "replaces" field to quote several entries at once and collapsed three facts into one sentence. Limiting it to one line, and leaving restructuring to consolidation, fixed it.
- **Check meaning, not wording, when restructuring.** A real split renames things ("Atlas" becomes "Atlas Ingest"), so an exact-match check refused every live split. remfold now compares content words with stopwords dropped, and appends any entry the parts still miss. A split can't lose a fact; at worst it repeats a line.
- **Worked examples beat abstract instructions.** "Split files that cover several topics" restructured nothing. Checking in a fixed order (split, merge, contradiction, duplicate), with two worked examples on different names than the tests, worked.
- **Saved rules have to read as standing instructions.** The agent saved "never write scripts to /tmp" and still wrote to `./scripts/`. Framing memory as standing instructions from the user, and inlining short files under the index, took rule-following from 1 of 4 tasks to 3 of 4.
- **Dated, specific, one fact per line.** The first dreams on LoCoMo wrote things like "Caroline values family". Asking for one specific fact per finding and an absolute date on every event ("on 7 May 2023", never "yesterday") took a 30-question subset from 10% to 46.7%.

## The benchmark

remfold ships a harness that runs the same ablation Databricks did, on public data. Each setup reads a conversation session by session, as dated episodes, then answers questions, and an LLM judge grades each answer:

- **Floor:** no memory. **Ceiling:** the whole conversation in the prompt.
- **E:** episodic search only, the top 10 past steps.
- **D-tools:** memory files written online, by an agent with the five tools after each session.
- **D-dream:** memory files written only by dreaming. **D-both:** both.
- **remfold:** D-both's files plus episodic search, the full system.
- **Mem0:** [Mem0](https://github.com/mem0ai/mem0) on the same models, with its telemetry off.

On a CPU the whole ablation would have taken about 15 hours, so the published runs use Mistral Small 4 for every LLM call (answering, judging, the tool agent, dreaming, Mem0) and keep the embeddings local. The first full run, three repeats of everything, took 11.7M input tokens, most of them served from Mistral's prompt cache, and the whole project's benchmarking cost a few euros.

![Accuracy by setup on the LoCoMo subset](blog/remfold/accuracy.svg)

| Setup | Accuracy | 95% CI | Temporal questions | Tokens in / question |
|---|---|---|---|---|
| Floor | 16.7 ± 1.7% | 8–26 | 6% | 107 |
| D-dream | 61.7 ± 7.3% | 52–71 | 78% | 2,114 |
| E | 62.2 ± 2.5% | 49–73 | 49% | 721 |
| D-both | 63.9 ± 6.7% | 54–73 | 84% | 920 |
| Mem0 | 68.3 ± 4.4% | 59–78 | 67% | 543 |
| D-tools | 69.4 ± 1.0% | 59–79 | 90% | 874 |
| Ceiling | 69.4 ± 1.0% | 58–80 | 53% | 15,206 |
| **remfold** | **77.8 ± 5.1%** | 68–86 | 88% | 1,541 |

That's two LoCoMo conversations (38 sessions), 30 questions each, three repeats. The ± is the spread between repeats, and the interval bootstraps over the 60 questions. The interval is what limits the claims: remfold scores highest, but its interval overlaps the Ceiling's, Mem0's and D-tools'. Read it as a direction, not a win.

![Accuracy against input tokens per question](blog/remfold/tokens.svg)

What I'm more confident about:

- **Memory reaches full-context accuracy at a tenth of the tokens.** remfold's answerer reads about 1.5k tokens per question; the Ceiling reads 15k.
- **Absolute dates fix time questions.** Raw sessions say "yesterday" and "last Friday", and the answerer often resolves those against the wrong date. Memory files hold "on 7 May 2023", written while the session date is known. Every setup with files gets 78–90% of temporal questions right, against about 50% for the Ceiling and for episodic search.
- **Files and episodes complement each other.** D-both alone gets 63.9% and E 62.2%, but together they reach 77.8%. The files answer the temporal and single-hop questions, and episodic search recovers the details the files dropped.

**A caveat I owe you.** I tuned the dream prompt on one of the two conversations, conv-26, with the same 30 questions this subset uses. The other, conv-30, I never looked at. Split by conversation, remfold scores 80.0% on the tuned one and 75.6% on the held-out one, where it ties the Ceiling exactly. Its lead over full context comes from the conversation I tuned on. With 30 questions per conversation I can't tell how much of that is the tuning and how much is the conversation itself.

On [LongMemEval](https://github.com/xiaowu0162/LongMemEval)-S, where each question has its own history of about 48 sessions, I only ran the cheap setups on 30 questions: episodic search scores 64.4% and full context 43.3%. Full context had to be cut to fit the provider's 100k-tokens-per-minute limit, which drops a median of 19 of 48 sessions. In practice a long history doesn't fit, and retrieval wins by default.

## A bug the demo found

The first version of the demo above dreamed after two sessions: one where the agent saved a rule, and one where the p99 decision came up in passing. The dream kept returning nothing. I replayed that exact input four times: zero findings every time. Then I gave it the second session alone: the decision was found four times out of four.

Dreaming sent several sessions to the model in one call, and when one of them was already fully in memory, Mistral applied the prompt's "skip anything already in memory" to the whole batch. A reworded prompt ("judge each fact on its own") still got zero out of four, so the fix is structural: each session gets its own extract call, and later calls see what earlier ones found as "found earlier in this dream, not saved yet", so nothing is added twice. Nothing is written until every call succeeds, as before.

The benchmark dreams three sessions at a time, so I re-ran the three dreaming setups. Dreaming now keeps about 50% more memory (11k characters per conversation instead of 7.5k) and D-dream rose from 57.8% to 61.7%, with a wider spread between repeats. D-both and remfold moved within the noise. The fix matters for real use, where a decision said once in passing shouldn't be lost, but on this benchmark it didn't change the picture. That was humbling, and it's in the table above.

## Where my numbers disagree with Databricks'

Databricks ran its ablation on an internal benchmark of 114 cases from 29 Genie users, and reported an average over public benchmarks (88.1%, about the same as full context at 87.8%, with roughly 12× fewer tokens). My setup is a smaller model and far fewer questions, so only the orderings compare, and three of them differ:

- **Online tools beat dreaming here; Databricks found the reverse** (their dreaming 63.5%, tools 53.9%; mine 61.7% and 69.4%). Partly that's my benchmark: its tool agent is told to save what matters right after every session, so it takes notes almost exhaustively, which a working agent doesn't. And LoCoMo asks about facts mentioned once ("What books has Melanie read?"), which rewards coverage. Databricks' examples are standing instructions and facts that change over time, which is what dreaming's consolidation is for.
- **Episodic memory is much stronger here.** Their episodic-only setup scored 35.8%; mine scores 62.2%. LoCoMo questions are mostly answerable from one or two turns, exactly what step retrieval returns. An instruction corrected over several sessions is harder: raw steps return every version and don't say which is current.
- **Combining the stores helps more:** +14 points here against their +2.3, for the same reason.

One result matches: memory reaches full-context accuracy with about a tenth of the input tokens.

## What it doesn't do

- **Postgres with pgvector is required.** There's no SQLite or in-memory mode, and changing the embedding model means a new database.
- **Dreaming keeps less than a diligent agent with tools**, and it costs more than it used to: one extract call per session.
- **The evaluation is small:** 60 LoCoMo questions, 30 LongMemEval questions on the cheap setups only, one model family that also judges its own answers, and Mem0 run with settings I chose rather than tuned.
- **MCP alone isn't enough.** Without the hooks or an SDK adapter, nothing logs the session or injects the index.

## Try it

The quickest route runs the chat model on Mistral and only the small embedding model locally:

```sh
git clone https://github.com/vasicm4/remfold && cd remfold
uv sync --all-extras && docker compose up -d --wait
ollama pull nomic-embed-text
printf 'MISTRAL_API_KEY=...\nREMFOLD_LLM_MODEL=mistral/mistral-small-2603\nREMFOLD_DREAM_MODEL=mistral/mistral-small-2603\n' > .env
uv run remfold init
uv run python examples/openai_agents_agent.py "Never write scripts in /tmp; use ./scratch. Remember that."
uv run python examples/openai_agents_agent.py "Write a log cleanup script. Where will you save it?"
uv run remfold dream && uv run remfold inspect
```

Or `pip install remfold` and point it at your own Postgres. The [repository](https://github.com/vasicm4/remfold) has the quickstart on local models, the Claude Code setup, the benchmark harness, and a longer write-up with every prompt version and finding. It's Apache-2.0. If you're building agents that should remember things, I'd love to hear what breaks, and if you know a better way to evaluate memory than LoCoMo, I'd love to hear that even more.
