# ai-tools

Various AI/LLM/harness-related tools and utilities. Each top-level directory is a
self-contained component with its own docs; they may reference each other but each stands
on its own.

## Components

| Directory | What it is |
|-----------|------------|
| [`vendor-clients/`](./vendor-clients/) | A generic toolset for calling LLM vendors from the CLI and getting back structured, typed output -- one uniform interface across vendors, a routing dispatcher, vendor discovery, per-vendor rate-limit budgeting, and a local call trail. Ships a Gemini client; adding more is a small, defined task. See its [README](./vendor-clients/README.md) (concepts, adding a vendor) and [USAGE](./vendor-clients/USAGE.md) (how to invoke). |
| [`cross-vendor-review/`](./cross-vendor-review/) | A skill/playbook for getting a plan, test spec, or code change reviewed by a **non-Anthropic** model (via `vendor-clients/`) -- a second opinion whose cognition is the other vendor's, to catch the blind spots a same-family reviewer would share. See its [SKILL.md](./cross-vendor-review/SKILL.md). |
| [`agent-session-analysis/`](./agent-session-analysis/) | Measures what a Claude Code agent actually spends its time doing over a date window -- working time, tokens, per-session work-type, and knowledge-base read/write usage -- from session transcripts. Built on three strictly-separated epistemic tiers (MEASURED / CLASSIFIED / INDICATIVE) so an honest usage picture never gets conflated into a vanity number. See its [README](./agent-session-analysis/README.md) (overview), [RUNBOOK](./agent-session-analysis/RUNBOOK.md) (how to run), and [METHODOLOGY](./agent-session-analysis/METHODOLOGY.md) (the why). Run data stays local; only the methodology + tools are shared. |
| [`agent-friction-analysis/`](./agent-friction-analysis/) | Attributes human-agent **friction** over a date window of Claude Code session transcripts to a six-cause taxonomy (disobedience vs rule-conflict vs usage-mismatch vs harness-defect vs ambiguity vs plain wrongness), with every event backed by a verbatim quote and adversarially verified by a stronger model (which, in production, added 62% of the final event set and killed the miners' false positives -- the verify stage is load-bearing). Sibling of `agent-session-analysis` (that one: where the time goes; this one: where the friction comes from). See its [README](./agent-friction-analysis/README.md), [RUNBOOK](./agent-friction-analysis/RUNBOOK.md), and [METHODOLOGY](./agent-friction-analysis/METHODOLOGY.md). Run data stays local, always. |
| [`project-knowledgebase/`](./project-knowledgebase/) | A file-based **project knowledge base** pattern for working with AI agents, plus a ready-to-use directory template that implements it: a small, predictable set of plain files an agent loads selectively (tiered loading) so each conversation starts oriented instead of cold. Ships the blank [`project-template/`](./project-knowledgebase/project-template/) and a downloadable `project-template.zip` of it. See its [README](./project-knowledgebase/README.md) (the concept) and the template's own [README](./project-knowledgebase/project-template/README.md) (setup + agent protocol). |
| [`bare-repo-layout/`](./bare-repo-layout/) | A guide to the **bare-repo layout** for git: one project folder with each branch checked out in its own folder inside it (worktrees), so several pieces of work, and several AI agents, can go on at once without getting in each other's way. Written for an agent to walk a user through: what it is and what it costs, the decisions to make (each with a recommendation), converting an existing clone, and working in it day to day. Includes sample rules for agents, and a `post-checkout` hook as a worked example of sharing one tool's settings across worktrees. See its [README](./bare-repo-layout/README.md). |

## License

Apache-2.0 (see [`LICENSE`](./LICENSE)), unless a specific directory states otherwise in its own README/LICENSE.
