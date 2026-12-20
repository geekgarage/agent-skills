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

## Use with Claude Code or locally

Copy or symlink `skills/<name>/` into `~/.claude/skills/` (Claude Code) or `~/.config/opencode/skills/` (OpenCode).

## Adding a skill

1. Create `skills/<id>/SKILL.md` with `name` and `description` frontmatter (`<id>` is lowercase kebab-case).
2. Add it to `skills/index.json` with `"version": "1"` and its file list.
3. Add a row to the table above.

## License

MIT