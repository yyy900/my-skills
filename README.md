# my-skills

我自定义的 Claude Code skill 集合。

> [English version →](./README.en.md)

[![my-skills demo](./promo.gif)](https://yyy900.github.io/my-skills/promo.html)

<sub>▶ <a href="https://yyy900.github.io/my-skills/promo.html">Live demo</a> · <a href="https://x.com/TheZero_yf">@TheZero_yf</a></sub>

## 当前 skill / Current skills

| Skill | 用途 | What it does |
|---|---|---|
| [`repo-tour`](./repo-tour) | 把任意 GitHub 项目 / 本地 repo 拆解成「非技术人也能看懂」的工具图。输出双语单页 HTML。 | Turns any GitHub repo into a "what tools fire in what order" map a non-engineer can read. Outputs a bilingual single-page HTML. |

## 安装 / Install

```bash
# 1. clone 到任意位置
git clone git@github.com:yyy900/my-skills.git ~/my-skills

# 2. 把想用的 skill symlink 到 Claude Code 的 skill 目录
ln -s ~/my-skills/repo-tour ~/.claude/skills/repo-tour

# 3. 重启 Claude Code 会话即可识别
```

`~/.claude/skills/<name>/SKILL.md` 是 Claude Code 自动加载 skill 的约定路径。symlink 让你既能在 `~/my-skills` 用 git 管理，又能让 Claude Code 找得到。

## 怎么用 / Usage

在 Claude Code 会话里：

```text
/repo-tour https://github.com/<owner>/<repo>
/repo-tour ~/some/local/path
```

或者直接说「帮我拆解这个项目，给非技术人看」。

每个 skill 的具体行为定义在它目录下的 `SKILL.md`。

## 加新 skill / Add a new skill

```bash
# 1. 新建目录
mkdir my-skills/<skill-name>

# 2. 按 Claude Code 约定写 SKILL.md（YAML frontmatter + 正文）
#    参考 repo-tour/SKILL.md

# 3. 如有模板 / 资源文件，放在同目录下
# 4. git commit + push
# 5. ln -s ~/my-skills/<skill-name> ~/.claude/skills/<skill-name>
```

## License

MIT
