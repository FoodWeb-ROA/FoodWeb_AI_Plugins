---
name: writing-reference-docs
description: Use when creating or editing a reference or subsystem doc (a package README, a doc for a module, service, data model, or integration), or when recording a design decision
---

# Writing Reference Docs

Reference docs describe what a component is and how it is structured, alongside why it exists and why it is built that way. The repo's docs index rule (for example a `docs-maintenance` rule with a Doc Tree) says where docs live; add any new doc to that index in the same change. Plans and runbooks are working records, exempt from this template.

## Decision records

A recorded design decision lives in exactly one place: the `Key design decisions` section of the single doc that owns that part of the system. Don't restate it elsewhere.

Prose, code comments, test comments, and every other doc section carry the *current* design, never the history of how it got there. No dated decision or change annotations (`decided 2026-…`, `added`/`removed 2026-…`, `signed off`), no changelog lines, no bare `(decided)` markers. Git history records when and why a change landed; the `Key design decisions` table carries the rationale, alternatives considered, and revisit trigger.

## Scope

Write this kind of doc for each top-level package or service, each non-trivial module, subsystem, or architectural boundary, each data model or schema that spans more than one file, and each external integration. Not for individual functions, one-off scripts, runbooks, incident playbooks, or onboarding walkthroughs.

## Template

Every doc has these sections, in this order:

```markdown
# <Component name>

> One-sentence summary: what this is, in plain British English, under 25 words.

## Purpose

## Context

## Architecture

## Interfaces

## Data model

## Key design decisions

## Dependencies

## Operational notes

## Known limitations

## References
```

No section is empty. If one genuinely doesn't apply, write one sentence saying why.

| Section | What goes in it |
|---------|-----------------|
| Summary | What this is, without using the component name as the noun |
| Purpose | 2–5 sentences on the problem solved and the need served |
| Context | What calls in, what it calls out to, where it sits in the data flow; a Mermaid `flowchart LR` unless it is a leaf |
| Architecture | Real files, classes, modules, boundaries, and invariants, with paths |
| Interfaces | Public APIs, CLIs, events, config — linked to source or generated artifacts, not copied |
| Data model | Persistent and in-flight shapes, storage locations, owning schema sources |
| Key design decisions | 3–8 entries, each with decision, rationale, alternatives considered, and revisit trigger |
| Dependencies | Internal and external, with reasons and notable cost, licence, or vendor risk |
| Operational notes | Logs, dashboards, common failure modes, restart safety |
| Known limitations | Honest limits, scale ceilings, known bugs, deliberate scope cuts — no roadmap |
| References | Related docs, ADRs, external specs, vendor docs, papers |

## Style

Write in caveman-lite: no filler, hedging, or pleasantries; full sentences; professional but tight. British English, present tense, active voice, no marketing adjectives. Prose in paragraphs, bullets only for list-shaped content, tables for rows with two or more attributes. Code identifiers and repo-relative paths in backticks; link to source rather than copying code; diagrams in Mermaid. No emoji, no callout boxes beyond the summary blockquote.

## Placement

Package docs go in `<package>/README.md`. Reference docs use `SCREAMING_SNAKE_CASE.md` unless the repo's convention differs. The repo's docs rule gives the subsystem directories.

## Before you finish

Check: every section present and non-empty; the summary answers "what is this" without self-reference; Context has a diagram unless the component is a leaf; Architecture names real files at real paths; Key design decisions has at least three complete entries; Known limitations is honest and not aspirational; no tutorial content; the doc is placed and named per the repo's rules and listed in its index.
