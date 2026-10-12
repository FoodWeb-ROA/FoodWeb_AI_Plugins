---
name: finishing-a-development-branch
description: Use when implementation is complete, all tests pass, and the work is ready to integrate
---

# Finishing a Development Branch

## Overview

Complete development: in a local session, merge the worktree's branch into the base branch **locally** and clean up the worktree; in a remote/cloud session, push the feature branch.

**Core principle:** Verify tests → Detect environment → Present options → Execute choice → Clean up.

**Announce at start:** "I'm using the finishing-a-development-branch skill to complete this work."

**Scope:** Local sessions never push — local merge and worktree cleanup only. Remote sessions push the branch. No pull requests unless your human partner asks.

## Step 1: Verify Tests

Run the project's full test suite (`npm test` / `cargo test` / `pytest` / `go test ./...`).

**If tests fail**, report the failures and stop — the menu comes after a green suite:

```
Tests failing (<N> failures). Must fix before completing:

[Show failures]
```

**If tests pass:** continue to Step 2.

## Step 2: Detect Environment

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
# Capture now, while still inside the workspace — Step 5 changes directory
# before cleanup (Step 6) needs this value
WORKTREE_PATH=$(git rev-parse --show-toplevel)
```

| State | What to do |
|-------|------------|
| Remote/cloud session (feature branch) | Push: `git push -u origin <feature-branch>`, report the branch name, and stop. A rejected push means the remote moved — investigate; force-push only on explicit request. |
| `GIT_DIR == GIT_COMMON` (normal checkout) | The work is already on the current branch — local sessions don't create feature branches. Report the commits made and stop; there is nothing to merge. |
| `GIT_DIR != GIT_COMMON`, named branch | Steps 3–6 |
| `GIT_DIR != GIT_COMMON`, detached HEAD | Externally managed workspace. Report the commits and leave it in place. |

## Step 3: Determine Base Branch

The base branch is whatever this work forked from — usually named in the
plan, the conversation, or the branch's upstream. If it is not already
known, ask: "This branch split from <your best guess> — is that correct?"
Confirm before merging: merging into the wrong base is expensive to undo.

## Step 4: Present Options

Present exactly these 2 options:

```
Implementation complete. What would you like to do?

1. Merge back to <base-branch> locally
2. Keep the branch as-is (I'll handle it later)

Which option?
```

Keep the menu concise. Discarding the work happens only when your human
partner explicitly asks for it (see below). Wait for their answer; the
integration decision is theirs.

## Step 5: Execute Choice

### Option 1: Merge Locally

```bash
# Get main repo root for CWD safety
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"

# Merge first — verify success before removing anything
git checkout <base-branch>
git pull   # only if the base tracks a remote
git merge <feature-branch>

# Verify tests on merged result
<test command>
```

If tests fail on the merged result: stop, leave the worktree and branch in
place, and investigate — nothing has been pushed, so the merge is local
and recoverable.

Once the merged result is green: clean up the worktree (Step 6), then
delete the branch:

```bash
git branch -d <feature-branch>
```

### Option 2: Keep As-Is

Report: "Keeping branch <name>. Worktree preserved at <path>."

### If your human partner asks to discard the work

This path exists only as a response to an explicit request to throw the
work away. Confirm first:

```
This will permanently delete:
- Branch <name>
- All commits: <commit-list>
- Worktree at <path>

Type 'discard' to confirm.
```

Wait for that exact confirmation. When it arrives:

```bash
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"
```

Then clean up the worktree (Step 6) and force-delete the branch:

```bash
git branch -D <feature-branch>
```

## Step 6: Cleanup Worktree

**Runs for Option 1 and confirmed discards.** Option 2 preserves the
worktree. Both callers have already changed directory to the main repo
root — worktree removal must run from outside the worktree — and use the
`WORKTREE_PATH` captured in Step 2.

**If `WORKTREE_PATH` is under `.worktrees/`:** superpowers-foodweb created
this worktree, so it owns cleanup:

```bash
git worktree remove "$WORKTREE_PATH"
git worktree prune  # clean up any stale registrations
```

**If removal is refused** (`contains modified or untracked files`): the
worktree holds files that exist nowhere else. Never `--force` on your own
initiative. Show your human partner what is at stake and ask:

```bash
git -C "$WORKTREE_PATH" status --porcelain -uall
```

```
Worktree removal refused — these files were never committed:

<file list>

1. Commit them to <branch> before cleanup
2. Move them into <main repo root>
3. Delete them (unrecoverable)

Which?
```

Carry out the choice, then remove the worktree.

**Otherwise:** the host environment owns this workspace — leave it in
place. If your platform provides a workspace-exit tool, use it.

## Quick Reference

| Option | Local merge | Keep worktree | Delete branch |
| ------------------------------- | ----------- | ------------- | --------------- |
| 1. Merge locally | yes | — | yes (after merge) |
| 2. Keep as-is | — | yes | — |
| Discard (explicit request only) | — | — | yes (force) |

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Tests passed earlier this session" | Run the suite on the tree you are about to integrate. A green run only proves the tree it ran on. |
| "They obviously want it merged" | Integration is your human partner's decision. Present the menu and wait. |
| "They seem done with this feature — I'll offer to discard it" | The menu is complete as written. Discard happens only when your human partner asks for it in so many words. |
| "'Yeah, get rid of it' counts as confirmation" | Only the typed word `discard` authorizes deletion. |
| "This other worktree looks stale — I'll clean it too" | Clean up only worktrees under `.worktrees/`. Everything else belongs to the host. |
| "Removal refused — `--force` is just finishing the cleanup" | The refusal means files exist only in that worktree. `--force` destroys them permanently. Show your human partner and ask. |
| "The merged-result failure is probably flaky" | A failing merged result stops everything. Branch and worktree stay put while you investigate. |
| "The base branch is obviously main" | Confirm the fork point or ask. Merging into the wrong base is expensive to undo. |
