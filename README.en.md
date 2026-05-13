# my-skills

My personal collection of Claude Code skills.

> [中文版 →](./README.md)

[![my-skills demo](./promo.gif)](https://yyy900.github.io/my-skills/promo.html)

<sub>▶ <a href="https://yyy900.github.io/my-skills/promo.html">Live demo</a> · <a href="https://x.com/TheZero_yf">@TheZero_yf</a></sub>

## Current skills

| Skill | What it does |
|---|---|
| [`repo-tour`](./repo-tour) | Turns any GitHub repo or local path into a "what tools fire in what order" map a non-engineer can read. Outputs a bilingual single-page HTML. |

## Install

```bash
# 1. clone wherever you like
git clone git@github.com:yyy900/my-skills.git ~/my-skills

# 2. symlink any skill you want into Claude Code's skill dir
ln -s ~/my-skills/repo-tour ~/.claude/skills/repo-tour

# 3. restart your Claude Code session — the skill is auto-registered
```

`~/.claude/skills/<name>/SKILL.md` is the path Claude Code scans on startup.
Symlinking keeps the canonical copy under git in `~/my-skills` while letting
Claude Code find it.

## Usage

In any Claude Code session:

```text
/repo-tour https://github.com/<owner>/<repo>
/repo-tour ~/some/local/path
```

Or just say "decode this project for a non-technical reader".

Each skill's behaviour is defined in its directory's `SKILL.md`.

## Adding a new skill

```bash
mkdir my-skills/<skill-name>
# write SKILL.md (YAML frontmatter + body) — see repo-tour/SKILL.md
# drop any templates / assets alongside
git add . && git commit -m "add <skill-name>" && git push
ln -s ~/my-skills/<skill-name> ~/.claude/skills/<skill-name>
```

## License

MIT
