# Contributing

## Layout

```
.claude-plugin/marketplace.json      one entry per plugin
docs/brand/                          repo banner, icon and GitHub social image, render.sh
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
4. Write `plugins/<name>/README.md` and add a row to the table in the root `README.md`, with the icon, a link to the plugin folder and the skills.sh page `https://skills.sh/andreacw96/skills/<name>`.
5. Optional brand assets: copy `docs/brand/` from another plugin. Icons come from [Lucide](https://lucide.dev) (ISC, see `CREDITS.md`): pick a glyph, paste its paths into the `icon.svg` and `pattern.svg` templates and keep the template layout. Edit `banner.html`, then run `render.sh`. It writes `docs/brand/banner.png` and `.claude-plugin/icon.png`. Add `"icon": ".claude-plugin/icon.png"` to `plugin.json`.
6. Run `claude plugin validate .` from the repo root.

The root `docs/brand/` images (`banner.png`, `social.png`) don't list skills, so they never need re-rendering when you add one. To change them, edit the HTML and run `docs/brand/render.sh`, then upload `social.png` again in the GitHub repo settings under Social preview.

Don't put skills in a root `skills/` folder: the skills CLI would find those first and stop looking under `plugins/`.
