# bare-repo-layout

A way to arrange a git repo so that several branches, and several AI agents, can be worked on side by side without getting in each other's way. This is a guide for you and your agent: it explains the layout, walks through the decisions, converts an existing clone, and covers how to work in it afterwards. It includes sample rules to give your agents, and a small git hook as a worked example of setting up a tool across branches.

## Start here

- **To learn about it,** read "What it is" and "Why use it" below.
- **To convert a repo,** give your agent this guide and ask: "Walk me through the bare-repo layout using this guide, then help me decide whether to convert `<repo>`." It should explain the layout and settle the decisions with you before it changes anything.
- **If you already use the layout,** go to "Working in it" and "Sample rules for agents".

## What it is

A normal clone is one folder holding two things: git's data (in `.git/`) and one checked-out branch. To work on another branch you switch, which replaces the files in that folder.

Git can also check out several branches at once, each in its own folder, all sharing one copy of git's data. Those folders are called worktrees. The bare-repo layout is a tidy way to arrange them: git's data goes in `.bare/`, and every branch in use is a folder beside it.

```
<project>/
  .bare/        git's data (a bare clone: no checked-out files of its own)
  .git          a small file: "gitdir: ./.bare"
  .envrc, ...   settings every worktree shares, if any
  main/         a worktree on main
  <topic>/      more worktrees, one per branch in use
```

Worktrees also work from a normal clone. The difference is that there one branch is special: it lives in the main folder, and the others have to go somewhere else. Here every branch is treated the same, and everything for the project is in one place.

**Needs git 2.48 or later** (`git --version`), for the settings recommended below. The layout itself works with older versions: decisions 4 and 5 say what to do instead.

## Why use it

- **Several pieces of work stay open at once.** Reviewing a PR or making an urgent fix doesn't mean stashing or committing half-finished work first.
- **Each branch keeps its own build output and dependencies,** so changing task doesn't force a rebuild.
- **It is cheaper than several clones:** one copy of the history, and one fetch updates it for every worktree.

It matters more with AI agents:

- **Agents don't trip over each other or the user.** In a shared folder, one agent switching branches or editing files changes what everyone else there sees, partway through their work. With a worktree each, several agents can work while the user carries on in another.
- **Tests and builds mean something.** An agent's results come from its own branch, not from a mixture of its changes and someone else's.
- **Work is easy to check and to throw away.** One folder holds one piece of work: look at its diff, keep it or remove it, and nothing else is touched.
- **Boundaries are simple to state.** "Work only inside this folder" is an instruction an agent can follow and a user can check.

What it costs:

- Every worktree needs its own dependencies, build output and local settings, which takes disk space and some setup.
- Some tools expect `.git` to be a folder. In a worktree it is a file, and those tools need a setting or a newer version.
- Commands that need checked-out files, such as `git status`, fail in the project folder itself. They have to run inside a worktree.
- Worktrees separate files, not everything else. Two worktrees running the same app can still collide on ports, databases and containers.

## Decisions to make with the user

Explain the layout first, in as much depth as the user wants. Then settle these before changing anything, giving the recommendation and the reason for each.

1. **Whether to convert.** Recommended if they work on several branches at once, or have agents working alongside them or each other. Not worth it for a repo they rarely touch, or where they only ever use one branch.
2. **What carries over from the old clone, and where it goes.** See "Take inventory".
3. **How each of their tools should work across worktrees.** Find out which tools they have that keep files in the project directory. Examples: code intelligence, editors, AI agents, environment managers, build tools. For each, decide whether worktrees share its files, get their own copy, or start fresh. Recommended: share settings, keep caches separate, unless the tool's docs say otherwise. If every new worktree needs the same setup, offer to automate it with a `post-checkout` hook ("Worked example: Serena" is one). A `post-checkout` hook is a script git runs by itself after checking out files, including when `git worktree add` makes a new folder. That makes it a good place for setup every new worktree needs, such as linking shared settings. Git doesn't push hooks, so each repo on each machine needs its own copy.
4. **How new branches link to origin.** By default, a branch created from `origin/main` is linked to `origin/main`, so `git pull` brings in `main` instead of the branch's own commits, and git refuses a plain `git push`. Recommended: set `branch.autoSetupMerge` to `simple` once for the repo, so git only links a branch whose name matches. The alternative is `--no-track` on every `git worktree add -b`, which also works before git 2.37 but has to be remembered each time. Either way, the first push is `git push -u origin <branch>`.
5. **Whether the project folder can be moved.** By default git records where each worktree is by its full path, so moving or renaming the project folder, or mounting it at another path in a container, breaks every worktree until it is repaired. Recommended: set `worktree.useRelativePaths` to `true` for the repo, so it keeps working wherever it is. The catch is that git versions before 2.48 refuse to work with the repo from then on, and so may other tools that read git's data themselves. If any of those have to use it, leave the setting off and use `git worktree repair` after a move.
6. **Which worktrees to start with.** Recommended: the main branch, the branch that work starts from if that is a different one, and any branch with work in progress.
7. **When the old clone goes.** Recommended: only after a real build has passed in a worktree, and the user deletes it.

## Take inventory

Before changing anything, inventory what only the old clone has, and decide with the user what carries over and where it goes.

- **Git data:** uncommitted changes, stashes, existing worktrees, and local branches not on origin or ahead of it. For those branches, check whether their PRs were merged.
- **Directory-specific settings:** everything git doesn't track. Examples, not a checklist: `.envrc`, `.serena/`, `.claude/*local*`, `.env`, `.dev.vars`, IDE settings. Each goes in the project folder if all worktrees should share it, or in each worktree if the tool only looks there.
- **Language and tooling needs:** whatever the build or tools need in order to work in a worktree, where `.git` is a file and not a folder. One example: Maven's `git-commit-id-plugin` 4.0.0 fails until `MAVEN_ARGS="-Dmaven.gitcommitid.nativegit=true"` is set, which can go in a shared `.envrc`. Look for whatever this repo's stack needs.
- **What is using the folder now:** open terminals, editors and agent sessions. They follow the old clone when it is renamed, so close them first or reopen them afterwards.

Commands: `git status --short`, `git stash list`, `git for-each-ref refs/heads --format='%(refname:short) %(upstream:short) %(upstream:track)'`, `git status --ignored --short`, `git worktree list`.

## Converting a plain clone

1. Move the old clone aside, never delete it: `mv <project> <project>.old`. The user deletes it once they are satisfied.
2. Bare clone, one branch: `git clone --bare --single-branch <url> <project>/.bare`. Without `--single-branch` every remote branch becomes a local branch, which can be hundreds in a busy repo.
3. `printf 'gitdir: ./.bare\n' > <project>/.git`
4. Set the fetch refspec, which a bare clone leaves unset, then fetch: `git -C <project> config remote.origin.fetch '+refs/heads/*:refs/remotes/origin/*'` and `git -C <project> fetch origin`. Without it `origin/<branch>` does not exist, and reading `origin/<branch>` is how branches should be read.
5. Apply the settings the user chose, before adding worktrees: `git -C <project> config branch.autoSetupMerge simple` and `git -C <project> config worktree.useRelativePaths true`.
6. Put the shared settings chosen in the inventory in the project folder, and install any `post-checkout` hook in `<project>/.bare/hooks/`. Do both BEFORE adding worktrees, so the first worktree gets them.
7. Add worktrees: `git -C <project> worktree add main main`, then set its upstream: `git -C <project>/main branch --set-upstream-to=origin/main main`. For the others, see "Starting a piece of work".
8. Copy the per-worktree settings chosen in the inventory into each worktree.
9. Rebuild per worktree what is not in git (for a Node repo, `npm ci`), and check: `git worktree list`, and `git -C <project>/main status -sb` (even with origin). Run the project's real build in a worktree. It catches tooling problems the inventory missed.
10. Point the user's tools at the new paths. Anything that remembered the old folder, such as an editor's recent projects or a tool's list of known projects, now needs a worktree path (`<project>/main`), not the project folder.

## Working in it

Go through this with the user after converting. Agents working in the repo need it too: see "Sample rules for agents".

**Starting a piece of work**

- Give each piece of work its own worktree. From the project folder: `git fetch origin`, then `git worktree add --no-track -b <branch> <folder> origin/<base>`. `--no-track` can be left out if `branch.autoSetupMerge` is `simple`.
- For a branch that already exists on origin: `git worktree add --track -b <branch> <folder> origin/<branch>`.
- A new worktree has only what is in git. Install dependencies and add local settings before building.
- A branch can be checked out in only one worktree at a time. To look at one that is already in use, add `--detach`: `git worktree add --detach <folder> origin/<branch>`.

**While working**

- Work inside a worktree, not the project folder. Start editors and agents there too, since that is where the repo's own instructions and settings files are.
- Give each agent one worktree and its absolute path, and tell it to stay inside.
- For the current state of the main branch, fetch and read `origin/main`. The `main/` folder only moves when someone pulls in it, so it may be far behind.
- Avoid `git stash`. All worktrees share one list, so it is easy to apply or drop someone else's. Commit to the branch instead.

**Finishing**

- Remove a worktree with `git worktree remove <folder>`, not by deleting the folder. The branch stays; delete it separately once it is merged.
- Check for ignored files worth keeping first (`git status --ignored --short`). `git worktree remove` deletes those without warning. It does refuse if there are modified or untracked files: find out what they are, and don't reach for `--force`.
- If a folder was deleted by hand, `git worktree list` marks it `prunable`, and `git worktree prune` clears the leftover record.
- The project folder can be moved or renamed freely if `worktree.useRelativePaths` was on when the worktrees were made. If it wasn't, run `git worktree repair` with the worktrees' new paths after a move.
- To switch existing worktrees to relative paths, turn the setting on, then run `git worktree repair <folder> <folder> ...` from the project folder. Uncommitted work is not touched.

## Sample rules for agents

An agent that doesn't know the layout tends to run git in the project folder, get an error, and improvise. A few lines in the instructions it always reads prevent that. Offer the user this sample and adapt it with them: drop what doesn't apply, and add what their tools need.

Where it goes depends on who uses the layout:

- **The user's own steering rules** (the instructions their agent loads in every project, such as a personal `CLAUDE.md`). Recommended for most people: the layout is a choice about their machine, and one copy covers every repo they convert.
- **The repo's rules** (such as `AGENTS.md` or `CLAUDE.md` in the repo). Only if the team has agreed on the layout, since teammates with a normal clone read the same file. Repo-specific facts belong here, such as the base branch and how to set up a new worktree.

```markdown
## Working in a bare-style repo

This applies when the project folder has a `.bare/` folder. Git's data is in `.bare/`, and each folder beside it is a worktree with one branch checked out. The project folder itself has no checked-out files, so commands like `git status` fail there.

- Give each piece of work its own worktree. From the project folder: `git fetch origin`, then `git worktree add --no-track -b <branch> <folder> origin/<base>`. Never switch branches in a worktree that someone else may be using.
- Work only inside your worktree, using absolute paths. Give subagents and code tools that same path. Read the repo's own instructions there before starting.
- Don't create files in the project folder, except settings meant for every worktree.
- For the current state of the main branch, fetch and read `origin/main`, not the `main/` folder, which may be far behind.
- Never use `git stash`: all worktrees share one list. Commit to your branch instead.
- A new worktree has no dependencies, build output or local settings. Set them up from the repo's docs before building or testing.
- On the first push, use `git push -u origin <branch>`.
- When the work is finished, ask before removing the worktree. List its ignored files first, because `git worktree remove` deletes them without warning. If it refuses, show the user why. Never use `--force`, and never delete the folder by hand.
```

## Worked example: Serena

How one tool was handled, as a model for others. Serena (code intelligence) keeps a `.serena/` folder in the project. Its memories and project config are worth sharing between worktrees, but its cache is not: Serena loads the cache at start and rewrites the whole file on save, so two sessions sharing one cache lose each other's entries (never wrong answers: entries are checked against file hashes).

So the shared files live in `<project>/.serena/`, and a hook links them into each new worktree while the cache stays separate. During a conversion:

- In step 6, create `<project>/.serena/`, copy the old clone's `.serena/memories` and `.serena/project.yml` into it, and install the hook.
- In step 9, `ls -la <project>/main/.serena` should show both links.
- In step 10, Serena keeps the OLD path registered (`~/.serena/serena_config.yml`, `projects:`). In coding sessions, activate the worktree path (`<project>/main`), not the project folder.

### The hook

`post-checkout` in this folder is the tested copy; install it, never edit it in place in a repo. On `git worktree add` (git passes the null ref as the previous HEAD) it creates `<worktree>/.serena/` with `memories` and `project.yml` symlinked to `<project>/.serena/`. The links are relative, so they survive moving the project folder. It does nothing on any other checkout, nothing when `<project>/.serena` does not exist, never replaces anything, and always exits 0. It only handles Serena. For another tool, use it as a starting point.

Install, per machine and per repo (git never pushes hooks), from the folder this guide is in:

```
cp post-checkout <project>/.bare/hooks/post-checkout
chmod +x <project>/.bare/hooks/post-checkout
```

For a worktree that already exists (made before the hook), make the links by hand: `mkdir -p <wt>/.serena` and `ln -s ../../.serena/<item> <wt>/.serena/<item>` for `memories` and `project.yml`. That is for a worktree directly inside the project folder; add one more `../` for each folder in between (`feat/x` needs `../../../.serena/<item>`).

**Check it works:** `git -C <project> worktree add --detach hooktest origin/main`, then `ls -la <project>/hooktest/.serena` shows both links; `git -C <project>/hooktest status --short --ignored` shows `.serena/` as ignored (`!!`), not untracked (if it shows `??`, the repo's `.gitignore` does not cover `.serena/`: add `.serena/` to `<project>/.bare/info/exclude`); then `git -C <project> worktree remove hooktest`. A checkout or a switch to another branch inside the worktree leaves the links alone, and removing the worktree keeps the shared folder.

### Known limits of the hook

- A worktree outside the project folder gets absolute links, so moving the project folder breaks them. Moving a worktree to a different depth inside the project folder breaks its relative ones. Either way, delete the broken links and make them again by hand.
- The hook is local to one machine. Each machine converting a repo installs it from here.
- `git worktree add --no-checkout` skips `post-checkout`, so such a worktree needs the by-hand step.

## Sources

- [Git Worktrees Done Right](https://gabri.me/blog/git-worktrees-done-right) (gabri.me, 2026-02-02): the layout itself, with git's data in `.bare/`, the `.git` file pointing at it, and the fetch setting a bare clone needs.
- [git-worktree](https://git-scm.com/docs/git-worktree) in the git documentation: adding, removing, pruning and repairing worktrees.
- [git-config](https://git-scm.com/docs/git-config) in the git documentation: `branch.autoSetupMerge` (its `simple` setting was added in git 2.37) and `worktree.useRelativePaths` (added in git 2.48).
