# agent-skills

Reusable skills for coding agents (OpenCode, Claude Code, Codex) in the standard `SKILL.md` format.

| Skill | What it does |
|---|---|
| [code-flow](skills/code-flow/SKILL.md) | Seven-phase workflow for any code change: plan, gather, verify, build, test, commit, push, with a gate between phases. |

## Use with OpenCode

Add this repo as an HTTP skill catalog in `opencode.json`:

```json
{
  "skills": ["https://raw.githubusercontent.com/geekgarage/agent-skills/main/skills/"]
}
```

OpenCode reads `skills/index.json` and downloads each skill. Bump a skill's `version` in `index.json` when its files change, so OpenCode refreshes its cache.

## Use with Claude Code

This repo is also a Claude Code plugin and marketplace. Install it with:

```
/plugin install agent-skills --marketplace geekgarage/agent-skills
```

On Claude Code older than 2.1.275, add the marketplace first:

```
/plugin marketplace add geekgarage/agent-skills
/plugin install agent-skills@geekgarage
```

Skills load namespaced, e.g. `agent-skills:code-flow`. If you copied a skill into `~/.claude/skills/` before, remove that copy so it doesn't load twice.

## Use locally

Copy or symlink `skills/<name>/` into `~/.claude/skills/` (Claude Code) or `~/.config/opencode/skills/` (OpenCode).

## Adding a skill

1. Create `skills/<id>/SKILL.md` with `name` and `description` frontmatter (`<id>` is lowercase kebab-case).
2. Add it to `skills/index.json` with `"version": "1"` and its file list.
3. Add a row to the table above.
4. Bump `version` in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`, so Claude Code picks up the change.

## License

MIT