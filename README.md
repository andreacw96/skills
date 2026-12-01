<p align="center">
  <img src="https://raw.githubusercontent.com/andreacw96/skills/main/docs/brand/banner.png" width="500" alt="skills by andreacw96" />
</p>

# skills

Agent skills for Claude Code that also install into Cursor, Codex and other agents with the [skills CLI](https://github.com/vercel-labs/skills).

## Skills

| | Skill | What it does | skills.sh |
|-|-------|--------------|-----------|
| <img src="plugins/manager/.claude-plugin/icon.png" width="32" alt="" /> | [manager](plugins/manager) | Claude plans, briefs, verifies and reports while sessions or subagents do the work, each on the cheapest capable model | [page](https://skills.sh/andreacw96/skills/manager) |
| <img src="plugins/nestjs-prisma/.claude-plugin/icon.png" width="32" alt="" /> | [nestjs-prisma](plugins/nestjs-prisma) | Conventions for NestJS + Prisma APIs: closed routes by default, ownership checks, one response and error contract | [page](https://skills.sh/andreacw96/skills/nestjs-prisma) |
| <img src="plugins/nuxt-4/.claude-plugin/icon.png" width="32" alt="" /> | [nuxt-4](plugins/nuxt-4) | Conventions for Nuxt 4 apps: Nitro in front of every API, httpOnly cookie sessions, no secrets or private data in the SSR payload | [page](https://skills.sh/andreacw96/skills/nuxt-4) |

Each skill's README covers usage.

## Install

**Claude Code.** Add the marketplace once, then install the plugins you want:

```
/plugin marketplace add andreacw96/skills
/plugin install manager@andreacw96-skills
```

**skills CLI.** Pick from a list, or name one skill:

```bash
npx skills add andreacw96/skills
npx skills add andreacw96/skills --skill manager
```

**By hand.** Copy the skill folder:

```bash
git clone https://github.com/andreacw96/skills /tmp/andreacw96-skills && mkdir -p ~/.claude/skills && cp -r /tmp/andreacw96-skills/plugins/manager/skills/manager ~/.claude/skills/
```

Skills run with your agent's permissions. Read a skill's `SKILL.md` before you install it.

## Contributing

Repo layout and how to add a skill: [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE). Plugin icons: see [CREDITS.md](CREDITS.md).
