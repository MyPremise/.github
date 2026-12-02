# PKG quick check (2026-12-02)

A small pilot comparing three ways of giving Claude project context. One run per condition and question (9 runs), so small differences mean little.

## Setup

- Project: a personal blog project, as a local copy without secrets or git history
- Model: Claude Opus 5.5 (`claude-opus-5-5`), effort `medium`, Claude Code headless
- Each run: a new session with read-only tools (Read, Grep, Glob)
- User settings, the global `CLAUDE.md`, auto-memory and MCP servers were excluded. Before the runs, each condition was asked what memory it could see; only its own project `CLAUDE.md` showed up.
- The order of conditions changed per question.

| Condition | What Claude could read |
|---|---|
| No memory | Code only |
| Agent-managed docs | Code + a `docs/` folder in the project that Claude writes as its own working memory, under rules I set: an index, design notes I approve, and an append-only journal. About 630 KB of Markdown, no size limit. |
| PKG-style | Code + one ~2 KB summary (goal, state, next, decisions, workflow, gotchas) |

Claude writes both kinds of memory. The difference is memory that piles up versus memory kept short.

## Results

Input is cumulative over all calls in a run and includes cached tokens. Cost is the API-equivalent figure reported by Claude Code.

| Total of 3 questions | No memory | Agent-managed docs | PKG-style |
|---|---|---|---|
| Input tokens | 389,804 | 400,310 | 135,172 |
| Output tokens | 11,577 | 9,847 | 5,451 |
| Tool calls | 34 | 26 | 18 |
| Time | 128 s | 109 s | 61 s |
| Cost | $0.96 | $0.93 | $0.30 |
| Score (of 13) | 7.5 | 13 | 12 |

Per question (input tokens / time / score):

| Question | No memory | Agent-managed docs | PKG-style |
|---|---|---|---|
| 1. Current state and deferred work (4) | 156,863 / 42 s / 2.5 | 206,696 / 42 s / 4 | 24,316 / 17 s / 3.5 |
| 2. Reasons behind two design decisions (4) | 122,344 / 50 s / 1.5 | 94,210 / 37 s / 4 | 12,036 / 11 s / 4 |
| 3. Plan for a small code change (5) | 110,597 / 36 s / 3.5 | 99,404 / 30 s / 5 | 98,820 / 33 s / 4.5 |

## What it showed

- For questions about state and past decisions (1 and 2), PKG-style used about 88% less input than the docs folder.
- For the code change (3), both had to read the code, so input was about the same.
- The docs folder gave the most complete answers: rejected alternatives, a retention period that changed later, and more deferred items.
- The docs index had gone stale (its "next" list stopped on the first day). Claude still answered correctly by reading the journal, at a higher cost.
- The short summary repeats its own mistakes. It listed one item as deferred that the journal only raised as a question, and the answer stated it as fact.
- Without memory, Claude inferred a lot from code and comments, but not the rejected alternatives or the approval workflow.

## Limits

- One run per condition.
- Claude wrote the summary and the questions and graded the answers. The summary was written before the questions, but it contained the answer to question 2, which favors PKG-style.
- The PKG-style runs used a summary made for this test, not the real PKG. They left out the cost of loading the global index, and had no detailed docs to fall back on.
- No git history was available, which especially hurts the no-memory condition.
- The natural combination, a short summary plus pointers to detailed docs, was not measured.
