# <img src="./images/mypremise-headline.svg" alt="MyPremise" width="100%" />

<p align="center">
  <img src="./images/mypremise-runner.png" alt="Character running with an RTX 5070 Ti" width="220" />
</p>

<p align="center">
  The groundwork for my work.
</p>

I bought an RTX 5070 Ti for gaming, then barely played. MyPremise is my attempt to put it to work: a home server that sleeps when idle and wakes on request, plus the personal tools I build along the way.

The tools share one idea: what an AI agent remembers and what it may do should live in plain files and the environment around it, not inside the agent. PKG keeps its memory in files, and HiveMind puts its machines and permissions in the environment.

> **Status:** the GPU server is still being planned. PKG is the first project in daily use. HiveMind is in design.

<img src="./images/projects-headline.svg" alt="Projects" width="100%" />

| Project | What it is | Contents |
|---|---|---|
| [**PKG**](#pkg) | Project memory that lets Claude carry context across sessions and projects | [How It Works](#how-it-works) · [pkg-sync](#pkg-sync) · [history](#history) · [Benchmark](#pkg-benchmark) · [Roadmap](#roadmap) |
| [**HiveMind**](#hivemind) | Group your machines into Linux "hives" so you and AI agents can work across all of them | [What It Is](#what-it-is) · [Permissions](#permissions) · [Status](#status) · [Repo](https://github.com/MyPremise/HiveMind) |

<br />

---

<a name="pkg"></a>

## <img src="./images/pkg-headline.svg" alt="Private - PKG (Personal Knowledge Graph)" width="100%" />

### How It Works

PKG is a project memory that lets Claude carry context across sessions and projects.
It stores, in plain Markdown, only what code and git can't tell: why, intent, next steps, and gotchas.

    Session starts → INDEX.md auto-loaded → read the current folder's project file
                  → work → record + local commit → (push when the user says so)

1. **Load**: The global `CLAUDE.md` imports `INDEX.md`. Since it enters every session, it holds only about 1 KB of rules.
2. **Find**: Claude looks up `projects/<folder-name>.md` by the working folder's name. If there is none, it checks the full list (`_index.md`).
3. **Read**: Only the files needed are read. A project over 2 KB is split into an index and topic files; the index says which file to read for which task. Topic files point to related topics, so an answer doesn't stop at one file.
4. **Write**: Notes are written right away, as soon as the user decides something or a date or number comes up. Waiting for "session end" didn't work, because sessions rarely end cleanly. Each decision keeps its reason and the rejected alternative. A choice that was adopted and later replaced is marked *superseded*, not *rejected*. Commits stay local and are batched.
5. **Verify**: Facts are dated, and anything not from an official source is tagged with its source and `unconfirmed`. Schedules and numbers are re-read before answering; on a mismatch, Claude checks the original source and corrects the record.
6. **Sync**: Pull and push happen only when the user says so.

### pkg-sync

A Claude Code plugin that compares the local repo with GitHub every minute and shows the status above the prompt.

<p align="center">
  <img src="./images/pkg-sync.svg" alt="pkg-sync showing PKG: latest, and PKG: unpushed with 5 changed" width="60%" />
</p>

| Label | Meaning |
|---|---|
| `latest` | In sync with GitHub |
| `legacy` | GitHub has new commits (pull needed) |
| `unpushed` | There are unpushed commits or uncommitted changes |
| `unknown` | Status can't be determined (e.g. offline) |

### history

A record of direction changes and how decisions were made. Because these files keep growing, both reading and writing are restricted.

- **Write (append-only)**: Entries are only added to the end of the file. If an existing line is changed or removed, a pre-commit hook rejects the commit.
- **Excluded from search (`.ignore`)**: `history/` is listed in `.ignore`, so it doesn't show up in Claude's file search (ripgrep). The files are still committed to git.
- **Read**: Files are opened directly only when the user asks. Otherwise they stay out of the context, saving tokens.

<a name="pkg-benchmark"></a>

### Benchmark (2026-12-03)

Five questions about one of my projects, asked in fresh sessions (Opus 5.5, 3 runs per question and condition). A separate agent wrote the questions without seeing PKG, and another graded the answers without knowing the condition.

- **Agent-managed docs** (my setup before PKG): a local `docs/` folder inside each project, kept separate from the code and managed by Claude on its own. Claude decides what to record and when, under a few rules I set: an index, design notes I approve, and an append-only work journal. Nothing is trimmed, so it only grows (about 630 KB for this project).
- **PKG**: the same project's knowledge moved to the central PKG repo: an index plus 12 topic files, about 20 KB, with pointers back to the design notes.

| Set of 5 questions | Agent-managed docs | PKG |
|---|---|---|
| Input tokens | 2.76M | 1.81M |
| Time | 247 s | 203 s |
| Cost | $2.71 | $1.58 |
| Score (of 20) | 18.5 | 16.5 |
| Wrong claims (15 answers) | 1 | 0 |

PKG lost points on two questions because of record errors: it wrote a choice that was adopted then replaced as "rejected", and it missed two deferred items. After fixing those records and adding the superseded rule, re-runs of those two questions went from 3.25 to 3.92 and from 2.6 to 3.3 (of 4).

This is still small: one project, Claude wrote the memory and graded the answers. [Details, per-question numbers and the earlier pilot](https://github.com/MyPremise/.github/blob/main/profile/pkg-benchmark.md)

### Roadmap

PKG is still being refined through daily use. Once it is more systematic and proves reliable, I'm open to releasing it as a template that anyone can set up.

<br />

---

<a name="hivemind"></a>

## <img src="./images/hivemind-headline.svg" alt="Public - HiveMind (multi-machine hives)" width="100%" />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./images/hivemind-logo-dark.svg" />
    <img src="./images/hivemind-logo-light.svg" alt="HiveMind logo: six hexagons stacked 1-2-3, linked from the top, next to the name" width="360" />
  </picture>
</p>

### What It Is

HiveMind groups your machines (desktops, laptops, VMs) into **hives**. A hive is a Linux environment where each machine's file tree is mounted under `/nod/<node>`. From one place you can browse, move files and run commands on any of them, and an AI coding agent running in the hive can work across all of them with its ordinary file tools.

    hive "dev"
    └── /nod/
        ├── desktop/   ← desktop's file tree
        ├── laptop/    ← laptop's file tree
        └── vm1/       ← VM's file tree

- **hive**: a Linux environment grouping a set of nodes under `/nod/`
- **node**: a machine attached to a hive. Each node decides, per hive and per path, what the hive may read, write or run.
- **controller**: a device allowed to operate a hive

### Permissions

Agents run inside a hive, so a hive can never change its own permissions. A prompt-injected agent can't widen its access.

- **Ceiling**: a local file on each node sets the most it will ever expose. Only someone at the node can change it.
- **Grants**: a controller gives each hive access per path, signed with its key. The node checks the signature.
- What a hive actually gets is the grant **∩** the ceiling, so even a compromised controller can't go past the ceiling.

Later, one large project can be split into sub-hives, each with only the access its part needs. A parent hive can hand down only a subset of what it holds:

    hive "project"        /proj       rwx
    ├── hive "frontend"   /proj/web   rw
    ├── hive "backend"    /proj/api   rwx
    └── hive "infra"      /etc        r     ✗ refused: "project" doesn't hold it

Nested hives come after v1, but grants carry a delegation chain from the start, so adding them later won't break compatibility.

### Status

Design, no code yet. It will be written in Go. The first public release (0.1.0) is planned as the `/nod` mount plus running commands on a node, so an agent can work across machines. [Design overview](https://github.com/MyPremise/HiveMind/blob/main/docs/overview.md)
