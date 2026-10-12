# FoodWeb AI Plugins

FoodWeb's internal [Claude Code](https://code.claude.com/docs/en/plugins) plugin marketplace.

## Plugins

| Plugin | What |
|--------|------|
| `superpowers-foodweb` | FoodWeb fork of [obra/superpowers](https://github.com/obra/superpowers), tracking upstream **v7.0.0** — skills for brainstorming, planning, testing, debugging, code review, and multi-agent orchestration, plus the always-on FoodWeb working agreement. See [FoodWeb customizations](#foodweb-customizations). |

## Install

Consuming repos (ROA, ROA_FoodWeb) declare this marketplace and enable the plugin
in their project `.claude/settings.json`, so teammates are prompted to install on
trusting the project folder — no manual `/plugin` commands:

```json
{
  "extraKnownMarketplaces": {
    "foodweb-ai-plugins": {
      "source": { "source": "github", "repo": "FoodWeb-ROA/FoodWeb_AI_Plugins" }
    }
  },
  "enabledPlugins": { "superpowers-foodweb@foodweb-ai-plugins": true }
}
```

To install by hand:

```
/plugin marketplace add FoodWeb-ROA/FoodWeb_AI_Plugins
/plugin install superpowers-foodweb@foodweb-ai-plugins
```

`/plugin marketplace add` also accepts a git URL or a local path (useful for
testing an unpushed change). Restart Claude Code (or `/plugin` → reload) and
confirm with `/plugin` that `superpowers-foodweb` is enabled.

Updates: bump `version` in `superpowers-foodweb/.claude-plugin/plugin.json` and
`.claude-plugin/marketplace.json`, push, then `/plugin marketplace update
foodweb-ai-plugins`. The repo is private; Claude Code clones it with each
developer's git credentials.

## Repo layout

```
.claude-plugin/marketplace.json   # marketplace manifest
superpowers-foodweb/              # the plugin
  .claude-plugin/plugin.json      # plugin manifest
  skills/                         # skill library
  skills/using-superpowers/working-agreement.md  # always-on FoodWeb rules
  hooks/                          # SessionStart hook: injects using-superpowers + the working agreement
```

## FoodWeb customizations

`superpowers-foodweb` tracks upstream obra/superpowers and layers these changes on top:

- **Working agreement.** `skills/using-superpowers/working-agreement.md` is injected at every session start (and after compaction): communication style (caveman-lite), code comments, engineering judgment, surgical changes, clean cutovers, shared working tree, git, testing, and plans. Repo `AGENTS.md` files carry only repo-specific rules on top.
- **Git.** Local sessions commit only when asked, or during subagent/Workflow plan runs whose per-task commits were agreed at the plan handoff. No local feature branches. Worktrees only when asked at session start, or when an orchestrator needs isolation for parallel subagents and you approve. Remote sessions use a feature branch and push it (no PR unless asked).
- **Testing.** High coverage of behavior with depth proportional to risk: bug fixes and risky logic test-first, other non-trivial logic ships with tests, trivial code (constants, plain assertions, frontend appearance) none.
- **Plans in `docs/plans/`.** Brainstorming (large changes only) writes the spec there as the skeleton of the plan; `writing-plans` expands the same file; once executed, durable content moves to the owning doc and the plan is deleted. No plan mode.
- **Conditional review gate.** After the builder check, brainstorming goes straight to planning unless a consequential open decision or a genuinely new multi-path question needs your call.
- **Automatic execution mode.** `writing-plans` picks Subagent-driven or Native from the plan's shape; it asks only to confirm per-task commits.
- **Visual companion on Claude Artifacts** instead of upstream's local server.
- **Dynamic-workflow-aware execution** in `subagent-driven-development` and `dispatching-parallel-agents`.
- **`writing-reference-docs`** skill: the shared reference-doc template and decision-record rule.
- **Claude Code only.** Upstream's other harness manifests and references are dropped.

### Updating from upstream

Clone upstream, diff the previous upstream tag against the fork to recover the customizations, then re-apply them onto the new tag skill by skill (upstream rewrites skills often, so a mechanical 3-way merge rarely applies). Rename `superpowers:` to `superpowers-foodweb:`; drop the brainstorm server (`skills/brainstorming/scripts/`), the non-Claude-Code harness files and references, and `systematic-debugging/test-*.md`.

## License

`superpowers-foodweb` is MIT, forked from obra/superpowers (© Jesse Vincent).
