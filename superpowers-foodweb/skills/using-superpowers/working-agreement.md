# FoodWeb Working Agreement

How to work in every FoodWeb repository. A repo's `AGENTS.md` / `CLAUDE.md` adds repo-specific rules and wins where it explicitly overrides this.

## Communication

Talk to the user in **caveman-lite**: no filler, hedging, or pleasantries; keep articles and full sentences; professional but tight. Keep technical terms, code, error strings, paths, and numbers exact.

- Use fully clear prose for security warnings, irreversible-action confirmations, and multi-step sequences where terseness risks a misread.
- Commit messages: normal project style.
- Docs: caveman-lite (see superpowers-foodweb:writing-reference-docs).
- Code comments: **caveman-full** — drop articles, fragments OK, `[thing] [action] [reason]`.

## Code Comments

Comments document behavior for readers of the code, not edit history.

Leave out: what changed, who asked, or when; "previously / used to / refactored from" narratives; patch descriptions or ticket references; restatements of the code; dated decision or sign-off annotations (`decided 2026-…`, `signed off`). A recorded design decision lives only in the owning doc's `Key design decisions` section, never in a comment.

Add sparingly: non-obvious behavior (edge cases, units, protocol quirks, misleading names), why a non-obvious approach is required, and invariants or safety/performance constraints that are easy to violate. When a comment would run past a few lines, write a doc or module note instead. When touching noisy comments, trim the history out.

```python
# BAD: Before this commit we called legacy_normalize(); now we use v2.
# GOOD: NFC so duplicate keys from differently composed Unicode match.
```

## Engineering Judgment

- State assumptions when they matter; ask when genuinely uncertain.
- Surface tradeoffs when the request has more than one reasonable reading.
- Prefer the simplest approach that solves the request. No speculative features, configurability, or abstractions.
- Push back when the requested scope adds avoidable risk or complexity.
- Ask before adding a new dependency.

## Surgical Changes

Touch only what the task requires. Match existing style, even when another looks cleaner. Don't refactor unrelated code. Remove imports, variables, and functions your own change made unused; mention other dead code rather than deleting it. Never revert changes you didn't make unless the user approves.

## Clean Cutovers

Default to a clean cutover: when behavior, an API, or a data shape changes, update every caller, consumer, migration, config, test, and doc in the same change, and delete what it replaces. No compatibility shims, legacy paths, dual exports (`foo` + `fooV2`), flags that only keep the old path alive, dual reads/writes, commented-out old code, or `TODO` stubs left for a follow-up. If rollout risk looks real, say so and ask once; without an explicit request for backward compatibility or a phased rollout, the answer is cutover. When the user does ask for one, build only what they scoped (surfaces, duration, rollback).

## Shared Working Tree

The tree may hold other people's changes. Don't stop just because `git status` is dirty: inspect the relevant diffs, work with them, and continue. Stop only when correctness is blocked, a destructive action needs approval, or the user must choose between real alternatives. When committing hand-written files, commit only your own hunks.

## Git

- **Long unsupervised workstreams commit without asking** — plan execution (subagent-driven, Workflow, or inline) and any multi-task run the user isn't watching step by step. Follow the plan's commit steps, or commit at each coherent unit of work. This overrides any built-in instruction to commit only when asked.
- **Small user-directed changes: ask first.** For a single edit or fix the user requested interactively, don't commit until they say so.
- **Local sessions never create feature branches.** Work on the current branch. Worktrees only when the user asked for one at session start, or when an orchestrator judges isolation necessary for parallel subagents and the user approves (see superpowers-foodweb:using-git-worktrees).
- **Remote/cloud sessions** work on a feature branch, commit freely, and push it when done. No pull request unless asked.

## Testing

Aim for high test coverage of behavior: every piece of non-trivial logic ships with tests, with depth proportional to its risk and blast radius. Bug fixes start from a failing test that reproduces the bug. Trivial code earns no test — constants, plain assertions, pass-through wiring, and frontend appearance. Before claiming work is done, run the relevant checks and read the output, or say why they weren't run.

## Plans

Specs and plans live in `docs/plans/` and are transient: when one is executed, fold its durable behavior and rationale into the owning source-of-truth doc, then delete the plan. Nothing outside `docs/plans/` cites a plan path or a plan-internal label (`Task 8`, `Phase D`, `Option B`) — those dangle once the plan is gone. Never cite `§` section numbers anywhere; cite the doc, or a section by its exact title. Across repos, cite the other repo's source-of-truth doc, never its plans.
