# PKG benchmarks

## Benchmark (2026-12-03)

The pilot below compared docs with a summary made for the test. This one uses the real PKG for that project, more questions, and repeated runs.

### Setup

- Project: the same personal blog project, as a local copy without secrets or git history
- Model: Claude Opus 5.5 (`claude-opus-5-5`), effort `medium`, Claude Code headless, read-only tools
- 5 questions × 2 conditions × 3 runs = 30 runs; condition order shuffled
- User settings, the global `CLAUDE.md`, auto-memory and MCP servers were excluded. The PKG condition got the `INDEX.md` rules inlined in its project `CLAUDE.md` and the PKG folder as an extra readable directory.
- Questions and rubrics (4 points each) were written by a separate agent that could see the docs and code but not PKG. Answers were graded by another agent that didn't know the condition.

| Condition | What Claude could read |
|---|---|
| Agent-managed docs | Code + the project's local `docs/` folder: my setup before PKG. Claude manages it on its own inside the project folder (index, design notes I approve, append-only work journal), never trimmed; about 630 KB. |
| PKG | Code + the same knowledge moved to the central PKG repo: an index and 12 topic files, about 20 KB, with pointers to the design notes |

### Results

Averages of 3 runs. Input includes cached tokens.

| Question | Docs: score / input / time | PKG: score / input / time |
|---|---|---|
| 1. Current state and deferred work | 3.17 / 1,053k / 80 s | 3.25 / 362k / 44 s |
| 2. Why notes share the posts table but projects don't | 4.0 / 196k / 31 s | 3.92 / 408k / 43 s |
| 3. View data retention and collection | 3.83 / 205k / 22 s | 3.5 / 284k / 29 s |
| 4. Plan for paging /notes (code change) | 3.83 / 1,046k / 86 s | 3.25 / 532k / 60 s |
| 5. How likes work, and what happened to the earlier design | 3.67 / 260k / 28 s | 2.58 / 229k / 27 s |
| **Total** | **18.5 / 2.76M / 247 s, $2.71** | **16.5 / 1.81M / 203 s, $1.58** |

Wrong claims across all 15 answers: docs 1, PKG 0.

### What it showed

- PKG used about 34% less input and 42% less cost. The savings came from the broad questions (1 and 4), where docs read large parts of the journal.
- On narrow "why" questions (2 and 3), docs found the answer quickly through its index, and PKG read slightly more.
- PKG's lost points were record errors, not missing structure. It called a likes design that was adopted and then replaced "rejected", and it left out two deferred items.

### After fixing the records

The two records were corrected, the template got a rule separating *rejected* (never adopted) from *superseded* (adopted, then replaced), and topic files got pointers to related topics. Only the PKG condition was re-run, 3 times each, graded the same way.

| Question | Before | After fix | After pointers |
|---|---|---|---|
| 1. Current state and deferred work | 3.25 | 3.92 | |
| 5. Likes and the earlier design | 2.6 | 2.83 | 3.3 |

### Limits

- One project. Claude wrote both memories and graded the answers.
- The fixes were made after seeing the questions, so the re-runs show that the fixes work, not how PKG does on new questions.
- 3 runs per cell; different grader runs may score a bit differently.
- A re-test with new questions is planned after a month of real use.

## Pilot (2026-12-02)

A small pilot comparing three ways of giving Claude project context. One run per condition and question (9 runs), so small differences mean little.

### Setup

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

### Results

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

### What it showed

- For questions about state and past decisions (1 and 2), PKG-style used about 88% less input than the docs folder.
- For the code change (3), both had to read the code, so input was about the same.
- The docs folder gave the most complete answers: rejected alternatives, a retention period that changed later, and more deferred items.
- The docs index had gone stale (its "next" list stopped on the first day). Claude still answered correctly by reading the journal, at a higher cost.
- The short summary repeats its own mistakes. It listed one item as deferred that the journal only raised as a question, and the answer stated it as fact.
- Without memory, Claude inferred a lot from code and comments, but not the rejected alternatives or the approval workflow.

### Limits

- One run per condition.
- Claude wrote the summary and the questions and graded the answers. The summary was written before the questions, but it contained the answer to question 2, which favors PKG-style.
- The PKG-style runs used a summary made for this test, not the real PKG. They left out the cost of loading the global index, and had no detailed docs to fall back on.
- No git history was available, which especially hurts the no-memory condition.
- The natural combination, a short summary plus pointers to detailed docs, was not measured.
