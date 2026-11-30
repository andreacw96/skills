# skills

Agent skills by Andrea Tombolato. Each one is a Claude Code plugin and also installs with the [skills CLI](https://github.com/vercel-labs/skills) into Cursor, Codex and other agents.

| Skill | What it does | Install in Claude Code |
|-------|--------------|------------------------|
| [manager](plugins/manager) | Claude plans, briefs, verifies and reports while sessions or subagents do the work, each on the cheapest capable model | `/plugin install manager@andreacw96-skills` |
| [nestjs-prisma](plugins/nestjs-prisma) | Conventions for NestJS + Prisma APIs: closed routes by default, ownership checks, one response and error contract | `/plugin install nestjs-prisma@andreacw96-skills` |

## Install

In Claude Code, add the marketplace once, then install the plugins you want:

```
/plugin marketplace add andreacw96/skills
/plugin install manager@andreacw96-skills
```

With the skills CLI:

```bash
npx skills add andreacw96/skills --skill manager
```

Leave out `--skill` to pick from a list.

By hand, copy the skill folder:

```bash
git clone https://github.com/andreacw96/skills /tmp/andreacw96-skills && mkdir -p ~/.claude/skills && cp -r /tmp/andreacw96-skills/plugins/manager/skills/manager ~/.claude/skills/
```

Each skill's README covers usage.

## Layout

```
.claude-plugin/marketplace.json      one entry per plugin
plugins/<name>/
  .claude-plugin/plugin.json         name, version, description
  .claude-plugin/icon.png            optional
  skills/<name>/SKILL.md             the skill, plus references/ if needed
  docs/brand/                        optional banner and icon sources, render.sh
  README.md
```

Claude Code finds each plugin through the `source` path in `marketplace.json`. The skills CLI reads the same file and scans `plugins/<name>/skills/`.

## Adding a skill

1. Create `plugins/<name>/skills/<name>/SKILL.md`. The folder name, the `name` in the frontmatter and the plugin name are the same.
2. Add `plugins/<name>/.claude-plugin/plugin.json` with `name`, `version`, `description`, `author`, `"repository": "https://github.com/andreacw96/skills"` and `license`.
3. Add an entry to `.claude-plugin/marketplace.json`: `name`, `"source": "./plugins/<name>"`, `description`.
4. Write `plugins/<name>/README.md` and add a row to the table above.
5. Optional: copy `docs/brand/` from another plugin, edit `banner.html` and `icon.svg`, run `render.sh`.
6. Run `claude plugin validate .` from the repo root.

Don't put skills in a root `skills/` folder: the skills CLI would find those first and stop looking under `plugins/`.

## License

MIT
