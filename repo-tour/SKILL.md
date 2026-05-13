---
name: repo-tour
description: |
  把任意一个 GitHub 项目 / 本地 repo 拆解成「非技术人也能看懂」的工具图。
  不是代码层面的架构图（不要画 cli.ts / Bun.serve / CDP），而是以
  「我作为用户想做什么 → 项目里哪些工具按什么顺序协作」为入口。

  产出一个独立的双语（中 / EN）单页 HTML，给 PM、运营、客户、合伙人看。
  以代码为依据，但最终页面里不出现文件路径、函数名、协议名。

  调用时机：
  - 用户说「帮我拆解这个项目 / 这个 repo」
  - 用户给出 GitHub URL 或本地路径，要求出一个「对外」可看的概览
  - 要给非技术人讲清楚一个工具集 / SDK / CLI 产品在干什么
  - 用户说「不要从代码层面分析」「要让外行看懂」

  不调用时机：
  - 用户要的是技术架构 / 代码依赖 / 数据流图 → 这是另一件事
  - 用户要的是一段总结文字 → 直接写文字
  - 项目还没有任何 README / 入口文件 / 命令 → 没素材可拆

  Proactively invoke when the user explicitly asks for a non-technical
  walkthrough of a repo, or when they have asked for a visualization and
  followed up that "this is for non-technical readers".
allowed-tools:
  - Read
  - Bash
  - Grep
  - Glob
  - WebFetch
  - Write
  - AskUserQuestion
---

# repo-tour

## 核心信念

> 非技术人不关心「server.ts 用 Bun.serve」，关心「我想发功能，按几下按钮，谁帮我做了什么」。
>
> 代码是事实来源，但页面的视角必须翻转：从 **"我想做什么"** 进入，而不是从 **"系统有什么"** 进入。

抵抗的反射：

- ❌ 「我先 ls 一下，画 force-directed 依赖图」—— 这是给你自己看的，不是给用户看的
- ❌ 「先列所有模块再画箭头」—— 一个 module 对非技术人 = 0 信息
- ❌ 「我把 SKILL.md 的 description 直接复制过来」—— description 是写给 AI 的，不是给人看的
- ✅ 「这个项目假设用户在做哪几类事？每类事里有哪些工具按什么顺序串起来？」

---

## 输入

调用时用户会给你以下之一：

1. **GitHub URL**：`https://github.com/<owner>/<repo>` —— 先 clone 到 /tmp 再走本地流程
2. **本地路径**：直接走本地流程
3. **缺省**：当前工作目录

如果都给不出，问一次：「GitHub URL / 本地路径 / 当前目录？」

---

## 流程

### Step 0 — 确认目标读者

如果上下文里没有明说，问一次：

> 这个页面是给谁看的？(a) PM / 运营 / 合伙人  (b) 用户 / 客户  (c) 招聘 / 投资人  (d) 其他

不同读者，**场景**的切法不同。第一次默认 (a) 也可以，但要让用户知道你做了这个选择。

### Step 1 — 摸清这个 repo 在干什么

按这个顺序读，**读到能回答下面 5 个问题就停**：

1. `README.md` 的前 100 行 + 标题列表
2. 根目录的 `package.json` / `pyproject.toml` / `go.mod` / `Cargo.toml` → 拿名字、依赖、scripts
3. 如果是 CLI 项目：`bin/` 目录 + 每个文件第一行注释
4. 如果是 skill / agent 项目：每个子目录下的 `SKILL.md` 的 `description` 字段（YAML frontmatter）
5. 如果有 `ARCHITECTURE.md` / `DESIGN.md` / `docs/`：扫一遍标题

**必须能回答的 5 个问题**（在脑子里答，不写出来）：

1. 这个项目本质上让用户**做什么事**？
2. 用户**敲什么命令** / 点什么按钮触发？
3. 项目里有多少个**独立的"工具"或"动作"**？（一个 skill / 一个子命令 / 一个 entry point = 一个）
4. 这些工具有没有**明显的协作链条**？（A 通常在 B 之前 / A 是 B 的前提）
5. 用户主要会在哪几个**场景**里用这个项目？

读完如果某一题答不上，再补读 1-2 个文件。不要漫无目的 ls。

### Step 2 — 拆「工具」清单

每个工具收集这几个字段，**全部用人话**：

```yaml
- id: <slash-command 或 命令名>
  cat: <分类 id>           # 见下面分类表
  what:                     # 这工具是干嘛的（一句话，非技术人语言）
    zh: ...
    en: ...
  when:                     # 什么时候用（用户场景，不是技术触发条件）
    zh: ...
    en: ...
```

**翻译规则**（强制）：

| 原 description 里的 | 翻成 |
|---|---|
| "OWASP Top 10 + STRIDE" | 「安全审计」 |
| "Bun.serve HTTP daemon" | 不提，直接说「常驻浏览器服务」 |
| "SSE / Bearer token / CDP" | 全部砍掉 |
| "Playwright" | 「真浏览器」 |
| "PR / CI / deploy" | 留着，但补一句「合并代码、跑自动测试、上线」 |
| "preamble / frontmatter / token ceiling" | 砍掉 |
| 任何 SDK / API / 协议名 | 砍掉，换成动作描述 |

**分类**（默认这 11 类，可按项目调整。每个工具必属一类）：

| id | 中 | EN |
|---|---|---|
| think | 想清楚 | Think it through |
| review | 方案评审 | Plan review |
| orch | 工作流编排 | Workflow orchestration |
| design | 设计 | Design |
| qa | QA / 调试 | QA / debug |
| perf | 性能 / 健康 | Performance / health |
| safety | 安全 / 守护 | Safety / guard |
| browser | 浏览器自动化 | Browser automation |
| mem | 记忆 / 学习 | Memory / learning |
| collab | AI 协作 | AI collaboration |
| ops | 维护 / 装配 | Ops / setup |

如果项目和这些都不沾边（比如纯数据库工具、纯算法库），自己定义一组分类，但保持**每个分类不超过 8 个字**，且**整个项目分类数 ≤ 10**。

### Step 3 — 划「场景」

场景 = 用户的一句话目标。**5–9 个**。

每个场景：

```yaml
- id: <英文 slug>
  icon: <一个 emoji>
  title: { zh: ..., en: ... }   # "我想做什么"，一句话
  sub:   { zh: ..., en: ... }   # 1–2 句补充
  summary: { zh: ..., en: ... } # 这个场景一句话总结（底部）
  rows:                          # 按时间 / 阶段切成 2–5 行
    - label: { zh: "① 想清楚", en: "① Think" }
      items: [tool1, tool2, ...]
```

**场景设计原则**：

1. 场景之间**不要叠**。如果两个场景的 tools 重合 ≥ 70%，合并成一个。
2. 每行 ≤ 6 个工具。多了就横向滚不下。
3. 一个工具可以出现在多个场景里（这正是「协作」的体现）。
4. 不要为了凑数加场景。**5 个真场景 > 9 个凑场景**。

### Step 4 — 生成 HTML

模板路径：`~/.claude/skills/repo-tour/template.html`

替换其中的 `<script id="DATA">...</script>` 块为你新构造的 JSON。

保留：
- 双语切换（中 / EN）
- 左侧场景列表 + 工具分类计数
- 中间横向时间轴卡片
- 右侧选中工具的「这工具是干啥的 / 什么时候用 / 常一起出现的工具」
- 底部一句话总结

输出到：

- 默认 `./<repo-name>-tour.html`
- 如果用户指定了路径，按用户给的来

写完之后：
1. 用 `open <path>` 在浏览器打开一次
2. 在对话里给用户报告：**几个场景、几个工具、几个分类**

### Step 5 — 标出「推测」和「未知」

**这一步不能省**。代码以外的东西很容易脑补。

读完之后，列出：

- **推测**（assumptions）：从代码 / README 推出来的、但作者没明说的协作关系。
- **未知**（unknowns）：你确实没找到答案的问题。

把这两类塞进 JSON 的对应字段（如果模板支持），或者直接在对话里报给用户。

宁可承认未知，不要为了流程完整脑补。

---

## 反模式

| 你想做 | 别做，改成 |
|---|---|
| 画 file-level 依赖图 | 这是 codebase explorer 的活，不是 repo-tour |
| 列所有 npm scripts | 选出真正的"用户动作"，scripts 是手段不是目的 |
| 用 monospace 字体显得"专业" | 非技术人看 monospace 头大，换 system-ui |
| 把 description 字段原样塞进卡片 | description 是写给 AI 路由用的，要重写成人话 |
| 一个场景塞 12+ 工具 | 拆成多个场景，或者承认多个工具其实是同一件事 |
| 把 README 的英文短语直接保留 | 一律翻成中文 + 英文，两套都写 |

---

## 检查清单（写完 HTML 自查）

写完之后，**用浏览器打开自己看一遍**，问自己：

- [ ] 一个完全不懂技术的人，看 10 秒能不能说出"这个项目大致在干嘛"？
- [ ] 每个工具卡片上的 "what" 句子，有没有任何技术名词？有 → 改。
- [ ] 场景之间是不是真的不一样？还是只是换了个标题？
- [ ] 双语切换之后，英文版读起来通顺吗？还是直译？
- [ ] 我有没有把推测当事实写？

任何一项不通过 → 改了再交。

---

## 输出格式（给用户的最终回复）

写完之后回复要短，包含三件事：

1. 文件路径：`/<path>/<repo>-tour.html`
2. 一组数字：N 个场景、M 个工具、K 个分类
3. 推测和未知的简短列表（如果有）

不要再复述页面里的内容。让用户自己打开看。
