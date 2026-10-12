---
name: writing-plans
description: Use when you have a spec or requirements for a multi-step task, before touching code
---

# Writing Plans

## Overview

Write implementation plans for an engineer who has not seen this codebase or this spec. Assume they write idiomatic code in the project's language once they know the exact interface and the exact test, and that they will make a reasonable choice wherever the plan leaves one open. What they cannot know is what you decided: which files, which names and signatures, which values from the spec, which tests prove each task. Document those. Give them the whole plan as bite-sized tasks. DRY. YAGNI. Tests per the working agreement. Commit steps per task — they run only when per-task commits are agreed (see Execution Handoff).

**Announce at start:** "I'm using the writing-plans skill to create the implementation plan."

**Context:** Run in a dedicated worktree only if your human partner opted into one at session start (see superpowers-foodweb:using-git-worktrees); otherwise work in the current checkout. Never auto-create a worktree or stop to ask.

**Expand the spec file in place — do not start a new document.** Brainstorming wrote the spec as the skeleton of this plan: the `.md` file already holds the section/task structure and the design decision behind each section. Expand that same file, filling each section with what the implementer needs (see "What a Step Contains"). Keep the skeleton's structure and decisions; add the implementation detail underneath. The spec and the plan are one evolving document, not two.

**The plan lives in `docs/plans/`** — the file brainstorming wrote, not plan mode. If there is no spec file (the requirements came straight from your human partner), create `docs/plans/YYYY-MM-DD-<feature>.md` yourself, from the Plan Document Header down. Keep the `### Task N:` headings below exactly: the execution helpers (`task-brief`, `sdd-workspace`) find tasks by them.

## Scope Check

If the spec covers multiple independent subsystems, it should have been broken into sub-project specs during brainstorming. If it wasn't, suggest breaking this into separate plans — one per subsystem. Each plan should produce working, testable software on its own.

## File Structure

Before defining tasks, map out which files will be created or modified and what each one is responsible for. This is where decomposition decisions get locked in.

- Design units with clear boundaries and well-defined interfaces. Each file should have one clear responsibility.
- You reason best about code you can hold in context at once, and your edits are more reliable when files are focused. Prefer smaller, focused files over large ones that do too much.
- Files that change together should live together. Split by responsibility, not by technical layer.
- In existing codebases, follow established patterns. If the codebase uses large files, don't unilaterally restructure - but if a file you're modifying has grown unwieldy, including a split in the plan is reasonable.

This structure informs the task decomposition. Each task should produce self-contained changes that make sense independently.

## Task Right-Sizing

A task is the smallest unit that carries its own test cycle and is worth a
fresh reviewer's gate. When drawing task boundaries: fold setup,
configuration, scaffolding, and documentation steps into the task whose
deliverable needs them; split only where a reviewer could meaningfully
reject one task while approving its neighbor. Each task ends with an
independently testable deliverable.

## Step Granularity

**Each step is one action with a checkable result:**
- "Write the failing test" - step
- "Run it to make sure it fails" - step
- "Implement the minimal code to make the test pass" - step
- "Run the tests and make sure they pass" - step
- "Commit" - step (skipped when the run is uncommitted)

## Plan Document Header

**The expanded spec file MUST start with this header** (add it if the skeleton lacks it; the spec's existing title becomes the `[Feature Name]`):

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers-foodweb:subagent-driven-development (recommended) or superpowers-foodweb:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

**Spec:** [the design sections of this same document — the plan argues
from them; if the design also lives in a separate file, its path]

## Global Constraints

[The spec's project-wide requirements — version floors, dependency limits,
naming and copy rules, platform requirements — one line each, with exact
values copied verbatim from the spec. Every task's requirements implicitly
include this section.]

## Review Focus

[The five input classes or failure modes the spec implies but no task's
tests exercise that are most likely to bite a person using this software
— one line each, naming the input or condition and the behavior a
reasonable person would expect, most likely first. The spec is a vision
document: it says what the software must do, not everything it will
meet, and its silence on an input is not permission for that input to
break the program. Write the list here, once, with the spec in front of
you. Then, for each line, add the test that pins it to the task that
owns the code, in that task's own step style.]

---
```

## Task Structure

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`

**Interfaces:**
- Consumes: [what this task uses from earlier tasks — exact signatures]
- Produces: [what later tasks rely on — exact function names, parameter
  and return types. A task's implementer sees only their own task; this
  block is how they learn the names and types neighboring tasks use.]

- [ ] **Step 1: Write the failing test**

```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pytest tests/path/test.py::test_name -v`
Expected: FAIL with "function not defined"

- [ ] **Step 3: Implement `function(input: InputType) -> ResultType` in `exact/path/to/file.py`**

One line on the approach when the signature and the test leave a choice
(which library call, which data structure); a code block only for an
algorithm they do not determine.

- [ ] **Step 4: Run test to verify it passes**

Run: `pytest tests/path/test.py::test_name -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```
````

## What a Step Contains

A step is done when the implementer can write exactly one reasonable thing
from it. That is the whole requirement: unambiguous, not complete. Each kind
of step carries what makes it unambiguous and nothing more:

- **A test step:** the test's name and its assertions, as code, with the
  spec's exact values in them.
- **A code step:** the exact signature (name, parameters, return type), the
  file it lives in, and the specific values the spec pins. The implementer
  writes the body. A body appears only for an algorithm the signature and
  tests do not determine, or for exact copy the spec fixes.
- **A verification step:** the command to run and the output that means it
  passed.
- **A reference to another task:** that task's Interfaces block says what
  to use; the plan does not repeat that task's code.

A plan is the set of decisions the implementer cannot make alone. A plan
longer than the code it describes has written the code instead. Lines that
decide nothing ("TBD", "handle edge cases", "add appropriate validation",
"write tests for the above", a type or function no task defines) are the
opposite failure, and the self-review catches both.

## Self-Review

After writing the complete plan, look at the spec with fresh eyes and check the plan against it. This is a checklist you run yourself — not a subagent dispatch.

**1. Spec coverage:** Skim each section/requirement in the spec. Can you point to a task that implements it? List any gaps.

**2. Step scan:** Every step must let the implementer write exactly one reasonable thing, and no step may carry more than that: a line that decides nothing is a gap, a function body the signature and tests already determine is a transcript. Fix both.

**3. Type consistency:** Do the types, method signatures, and property names you used in later tasks match what you defined in earlier tasks? A function called `clearLayers()` in Task 3 but `clearFullLayers()` in Task 7 is a bug.

**4. Review Focus:** For each input class or failure mode the spec implies, is there a task whose tests exercise it? The five uncovered ones most likely to bite a person go in the Review Focus section, and each line there gets its test added to the owning task. An empty section means you checked and found none, not that you skipped the check.

**5. Proportion:** Compare the plan's length to the spec's. A plan several times longer than the spec it implements is a transcript of the program, not a plan. If code blocks are most of the document, replace bodies with signatures, test names and assertions, and check that each step is still unambiguous.

If you find issues, fix them inline. No need to re-review — just fix and move on. If you find a spec requirement with no task, add the task.

**Genuinely new fork:** Expanding the spec is mechanical — proceed by default and don't solicit review. But if it surfaces a genuinely new fork the spec never anticipated (more than one viable path forward, and a wrong guess means meaningful rework), surface it to your human partner before continuing rather than silently choosing — the same bar as brainstorming's Conditional Review Gate. Routine implementation choices don't qualify; when truly unsure, ask.

## Execution Handoff

After saving and self-reviewing the plan, **choose the execution mode yourself** from the plan's shape — don't ask. If your human partner already named a method, use theirs. The plan you just wrote tells you what you need: how many tasks, how coupled they are, what a shipped mistake would cost.

**Use Subagent-driven when the work is large or parallelizable:**

- Many tasks (roughly 4+), or the plan spans multiple files/components.
- Tasks are independent — they touch disjoint files or share only the interfaces their Interfaces blocks name.
- A shipped mistake would be expensive, so a review gate on every task earns its cost.
- Context would otherwise bloat: a long plan, or lots of code per task.

**Use Native when the work is small or tightly coupled:**

- Few tasks (roughly 1–3), or the whole plan fits comfortably in one working context.
- Tasks are sequential and interdependent — later tasks build directly on state or discoveries from earlier ones.
- Cost and speed matter more than per-task review; one whole-branch review at the end is enough.

When signals conflict (many tasks but tightly sequential), the dominant constraint wins: **coupling beats count** — heavy interdependence pushes toward Native even with many tasks; broad independence pushes toward Subagent-driven even for a medium plan.

**State the decision, then proceed** — e.g. "8 independent tasks across separate modules → executing subagent-driven." Link the plan so your human partner can read it, but don't pause for confirmation; they can redirect.

**Commits.** In a local session, commits need your human partner's agreement (working agreement, Git). Native runs uncommitted unless they asked for commits. Subagent-driven needs per-task commits: if they haven't already agreed, ask once — "OK to commit after each task?" — and on a no, run Native uncommitted instead. Remote sessions commit freely.

**If Subagent-driven:**
- **REQUIRED SUB-SKILL:** Use superpowers-foodweb:subagent-driven-development

**If Native:**
- **REQUIRED SUB-SKILL:** Use superpowers-foodweb:executing-plans
