# project-knowledgebase

A file-based **project knowledge base (KB)** pattern for working with AI agents -- and a ready-to-use
directory template that implements it. The idea: give every project a small, predictable set of
plain files on disk that an agent can load *selectively*, so each new conversation starts oriented
instead of cold.

## Start here

1. **Create a directory** to hold all your project knowledge bases, for example `KnowledgeBase` in
   your home or Documents folder. A path without spaces is easiest. If you use claude.ai in a
   browser, create it as a folder in Google Drive instead.
2. **Download** [`project-template.zip`](./project-template.zip?raw=true), unzip it, and put the
   `project-template` folder inside that directory.
3. **Follow the setup guide** for the agent you use:
   - Claude Code, Cowork, or any agent that can read files on your computer:
     [Setup](./project-template/README.md#2-configure-your-agent)
   - claude.ai in a browser:
     [Google Drive setup](./project-template/README.md#2-connect-google-drive)

   The guide gives you two things to paste: instructions your agent keeps, and a one-time prompt
   that creates your projects map.
4. **Ask your agent** to create a knowledge base for your first project. It copies the right files
   from the template and fills them in from your conversation.

## The concept

AI agents lose context between conversations. Every new session starts from nothing, and project
knowledge scattered across chat logs, memory features, and ad-hoc docs is expensive to re-discover
and easy to get wrong. A project KB fixes that by making **files on disk the source of truth** --
not chat history, not a memory system, not a database. Anything a tool can read, any agent can use.

Three principles make it work:

- **Predictable structure.** A fixed, guessable layout -- plans live in `plans/`, decisions in
  `03-decisions.md`, reference material in `reference/`. You (or an agent) can predict where a piece
  of information lives without consulting an index.
- **Tiered loading.** Context windows are finite, so the KB is organized so an agent loads only
  what's relevant. A quick question reads just the brief (~500 tokens); a deep implementation
  session pulls in a few more documents. Nothing ever loads everything.
- **Self-describing.** Each KB carries a `DOCUMENT-MAP.md` that indexes every live file and says when
  to load it -- the agent's entry point for deciding what's relevant to the current task. Completed
  and superseded material moves to `archive/` subdirectories, indexed separately in `ARCHIVE-MAP.md`
  so the main map stays small. One level up, `PROJECTS-MAP.md` lists every project and where it
  lives, so an agent knows which KB it needs before opening one.

The loading tiers, concretely:

| Tier | Files | When |
|------|-------|------|
| **Before any project** | `PROJECTS-MAP.md` (top level of the KB directory) | Work out which project is meant |
| **1 -- always** | `00-project-brief.md` | Orient any conversation (vision, goals, current phase) |
| **2 -- working sessions** | `02-status.md`, `03-decisions.md`, `04-backlog.md` | Active work, implementation decisions, planning |
| **On demand** | `plans/`, `reference/`, `output/`, ... | Only when the conversation is about that specific topic |

## What's in this component

| Path | What it is |
|------|------------|
| [`project-template/`](./project-template/) | The blank template your agent starts each new project from. Its own [`README.md`](./project-template/README.md) is the full guide: setup, agent configuration, per-file roles, and the agent protocol for creating and loading KBs. [`README.html`](./project-template/README.html) is a styled, shareable render of the same. |
| [`project-template.zip`](./project-template.zip) | The same template as a single downloadable file, for handing to someone else. Unpacks to `project-template/`. Rebuild it from the directory whenever the template changes (see below) so the two never drift. |

## Maintenance notes

- **Keep the zip in sync with the directory.** The zip is a packaged copy, not a separate source.
  After editing anything under `project-template/`, rebuild it from this component directory:

  ```
  cd project-knowledgebase
  rm -f project-template.zip
  zip -r project-template.zip project-template -x '*.zip' -x '*.DS_Store' -x '*/.git*'
  ```

  Building from here makes the archive unpack to `project-template/`, matching the on-disk name.
- **Empty directories are kept with `.gitkeep`.** The template's value is its predictable skeleton,
  but git won't preserve empty directories, so each one carries an empty `.gitkeep`. They are
  harmless placeholders; delete them once a directory has real content if you like. The zip leaves
  them out, because it stores empty directories itself.

## License

Apache-2.0 (see the repo root [`LICENSE`](../LICENSE)).
