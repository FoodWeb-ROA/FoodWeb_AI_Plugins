---
name: using-git-worktrees
description: Use only when your human partner asked, at the start of a local session, to work in a git worktree — or when parallel subagents need isolated worktrees and they approve
---

# Using Git Worktrees

## Overview

Git worktrees create isolated workspaces sharing the same repository, allowing work on multiple branches simultaneously without switching.

**Core principle:** Opt-in only. Detect existing isolation first, then create under the fixed `.worktrees/` location with safety verification.

**Announce once the precondition below holds:** "I'm using the using-git-worktrees skill to set up an isolated workspace."

## Precondition: Local Session + Opt-In Only

Worktrees are for **local sessions only**, and they are **opt-in**. Use this skill only when both hold:

1. You are working in a local session (not a remote/cloud session), and
2. Your human partner explicitly asked to work in a worktree at the start of the session.

One exception: an orchestrator running parallel subagents (subagent-driven-development, dispatching-parallel-agents, Workflow `isolation:'worktree'`) may decide isolation is necessary — then ask your human partner first and proceed only on a yes.

Otherwise skip worktree setup entirely and work in the current checkout — don't create one by default and don't stop to ask whether one is wanted. A skill that lists this one as required is satisfied by the current workspace when no worktree was requested.

## Branch Creation Policy

**Local session:** work in the current checkout on the current branch. Never create a feature branch locally; the only sanctioned local branch is the one an explicitly requested worktree creates (`git worktree add ... -b <branch>`).

**Remote/cloud session:** create the feature branch as normal, commit, and push it when done (no pull request unless asked); don't create a worktree.

## Step 0: Detect Existing Isolation

Before creating anything, check whether you are already in an isolated workspace:

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

`GIT_DIR != GIT_COMMON` is also true inside git submodules. If this prints a path, you're in a submodule — treat it as a normal repo:

```bash
git rev-parse --show-superproject-working-tree 2>/dev/null
```

**Already in a linked worktree (and not a submodule):** skip to Step 2. Don't create another worktree. Report "Already in isolated workspace at `<path>` on branch `<name>`" (or "detached HEAD, externally managed" when there is no branch).

## Step 1: Create the Worktree

Always create worktrees under `.worktrees/` at the repository root — project-local and hidden. No prompting, no alternative locations.

**Verify `.worktrees/` is ignored first:**

```bash
# Respects local, global, and system gitignore
git check-ignore -q .worktrees 2>/dev/null
```

If it is not ignored, add `.worktrees/` to `.gitignore` and commit that change before creating the worktree — otherwise the worktree's contents get committed into the repository.

```bash
path=".worktrees/$BRANCH_NAME"
git worktree add "$path" -b "$BRANCH_NAME"
cd "$path"
```

**Sandbox fallback:** if `git worktree add` fails with a permission error, tell your human partner the sandbox blocked worktree creation and that you're working in the current directory instead, then run setup and baseline tests in place.

## Step 2: Project Setup

Auto-detect and run appropriate setup:

```bash
# Node.js
if [ -f package.json ]; then npm install; fi

# Rust
if [ -f Cargo.toml ]; then cargo build; fi

# Python
if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
if [ -f pyproject.toml ]; then poetry install; fi

# Go
if [ -f go.mod ]; then go mod download; fi
```

## Step 3: Verify Clean Baseline

Run the project's tests to confirm the workspace starts clean. If they fail, report the failures and ask whether to proceed or investigate — a dirty baseline makes every later failure ambiguous. If they pass, report:

```
Worktree ready at <repo-root>/.worktrees/<branch>
Tests passing (<N> tests, 0 failures)
Ready to implement <feature-name>
```

## Quick Reference

| Situation | Action |
| -------------------------------- | ---------------------------------- |
| No worktree requested | Skip this skill; work in place |
| Remote/cloud session | Feature branch, no worktree |
| Already in linked worktree | Skip creation (Step 0) |
| In a submodule | Treat as normal repo |
| Creating a worktree | Use `.worktrees/` (verify ignored) |
| `.worktrees/` not ignored | Add to .gitignore + commit |
| Permission error on create | Sandbox fallback, work in place |
| Tests fail during baseline | Report failures + ask |

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Isolation is safer, I'll create a worktree anyway" | Worktrees are opt-in. No request at session start means work in the current checkout. |
| "I'll just ask whether they want a worktree" | Don't ask. If they wanted one, they said so at the start. |
| "A quick feature branch keeps main clean" | No local feature branches. Local work stays on the current branch. |
| "I'm obviously not in a worktree — no need to check" | Run Step 0. Harness-created isolation and submodules both fool eyeballing. |
| "The worktree directory is surely ignored already" | Run `git check-ignore`. An unignored worktree directory commits the whole tree into the repo. |
| "The workspace is fresh — baseline tests can wait" | A dirty baseline makes every later failure ambiguous. Run the tests now. |

**Pairs with:** superpowers-foodweb:finishing-a-development-branch — merges the worktree's branch locally and removes the worktree.
