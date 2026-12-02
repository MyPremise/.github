# <img src="./images/mypremise-headline.svg" alt="MyPremise" width="100%" />

<p align="center">
  <img src="./images/mypremise-runner.png" alt="Character running with an RTX 5070 Ti" width="220" />
</p>

<p align="center">
  The groundwork for my work.
</p>

## <img src="./images/pkg-headline.svg" alt="Private - PKG (Personal Knowledge Graph)" width="100%" />

### How It Works

PKG is a project memory that lets Claude carry context across sessions and projects.
It stores, in plain Markdown, only what code and git can't tell: why, intent, next steps, and gotchas.

    Session starts → INDEX.md auto-loaded → read the current folder's project file
                  → work → record + local commit → (push when the user says so)

1. **Load**: The global `CLAUDE.md` imports `INDEX.md`. Since it enters every session, it holds only about 1 KB of rules.
2. **Find**: Claude looks up `projects/<folder-name>.md` by the working folder's name. If there is none, it checks the full list (`_index.md`).
3. **Read**: Only the files needed are read. When a file exceeds 2 KB, unnecessary content is dropped first; if it is still too large, it is split into a folder.
4. **Write**: Notes are written in batches at milestones, on important decisions, and at session end, then committed locally.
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

### Roadmap

PKG is still being refined through daily use. Once it is more systematic and proves reliable, I'm open to releasing it as a template that anyone can set up.
