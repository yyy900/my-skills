---
name: repo-tour
description: |
  Decompose any GitHub project or local repo into a "tools map a non-technical
  reader can understand". Not a code-level architecture diagram (do NOT draw
  cli.ts / Bun.serve / CDP), but enter from "what do I as a user want to do →
  which tools collaborate in what order".

  Produces a standalone bilingual (zh / en) single-page HTML, for PMs, ops,
  customers, co-founders. Code is the source of truth, but the final page
  contains no file paths, function names, or protocol names.

  Use when:
  - User asks "decompose / break down / explain this project / this repo"
  - User gives a GitHub URL or local path and wants an "external-facing" overview
  - You need to explain a tool collection / SDK / CLI product to non-engineers
  - User says "don't analyze at the code level" or "make it understandable to outsiders"

  Do NOT use when:
  - User wants a technical architecture / code dependency / data flow diagram → different job
  - User wants a paragraph of summary text → just write the text
  - Project has no README / entry / commands yet → no material to decompose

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

## Core belief

> A non-technical reader does not care that "server.ts uses Bun.serve".
> They care: "I want to ship a feature — which button do I press, who does
> what for me, in what order?"
>
> Code is the source of truth, but the page's perspective must flip:
> enter from **"what do I want to do"**, not from **"what does the system have"**.

Reflexes to resist:

- ❌ "Let me `ls` first and draw a force-directed dependency graph" — that's for you, not the user
- ❌ "List all modules first, then draw arrows" — a module = zero information to a non-engineer
- ❌ "I'll just copy the SKILL.md description verbatim" — descriptions are written for AI routing, not humans
- ✅ "What classes of things does this project assume the user does? For each class, which tools chain together in what order?"

---

## Input

When invoked, the user gives one of:

1. **GitHub URL**: `https://github.com/<owner>/<repo>` — clone to `/tmp` first, then run the local flow
2. **Local path**: run the local flow directly
3. **Nothing**: assume the current working directory

If none of the above are available, ask once: "GitHub URL / local path / current dir?"

---

## Flow

### Step 0 — Confirm the target reader

If context doesn't say, ask once:

> Who is this page for? (a) PM / ops / co-founder  (b) end users / customers  (c) recruiters / investors  (d) other

Different readers, different **scenario** breakdowns. Defaulting to (a) the first time is fine, but tell the user you made that choice.

### Step 1 — Figure out what this repo actually does

Read in this order, **stop the moment you can answer the 5 questions below**:

1. First 100 lines of `README.md` + the table of contents
2. Root `package.json` / `pyproject.toml` / `go.mod` / `Cargo.toml` → name, deps, scripts
3. If it's a CLI project: `bin/` directory + the first comment line of each file
4. If it's a skill / agent project: the `description` field (YAML frontmatter) of each subdirectory's `SKILL.md`
5. If `ARCHITECTURE.md` / `DESIGN.md` / `docs/` exist: scan the headings

**Five questions you must be able to answer** (answer in your head, don't write them out):

1. At its core, what **thing does this project let users do**?
2. What **command does the user type** / button do they press to trigger it?
3. How many **independent "tools" or "actions"** does the project have? (one skill / one subcommand / one entry point = one)
4. Do these tools have obvious **collaboration chains**? (A usually precedes B / A is required for B)
5. Which **scenarios** will users mostly be in when they use this project?

If you can't answer one, read 1–2 more files. Don't `ls` aimlessly.

### Step 2 — Compile the "tool" list

For each tool, capture these fields — **all in human language**:

```yaml
- id: <slash-command or command name>
  cat: <category id>        # see category table below
  what:                      # what this tool does (one sentence, non-technical)
    zh: ...
    en: ...
  when:                      # when to use it (user scenario, not technical trigger)
    zh: ...
    en: ...
```

**Translation rules** (enforced):

| From original description | Translate to |
|---|---|
| "OWASP Top 10 + STRIDE" | "Security audit" |
| "Bun.serve HTTP daemon" | Skip it; say "persistent browser service" |
| "SSE / Bearer token / CDP" | Strip entirely |
| "Playwright" | "Real browser" |
| "PR / CI / deploy" | Keep, but add "merge code, run auto tests, ship live" |
| "preamble / frontmatter / token ceiling" | Strip |
| Any SDK / API / protocol name | Strip, replace with action description |

**Categories** (default 11; adjust per project. Each tool must belong to one):

| id | en | zh |
|---|---|---|
| think    | Think it through         | 想清楚 |
| review   | Plan review              | 方案评审 |
| orch     | Workflow orchestration   | 工作流编排 |
| design   | Design                   | 设计 |
| qa       | QA / debug               | QA / 调试 |
| perf     | Performance / health     | 性能 / 健康 |
| safety   | Safety / guard           | 安全 / 守护 |
| browser  | Browser automation       | 浏览器自动化 |
| mem      | Memory / learning        | 记忆 / 学习 |
| collab   | AI collaboration         | AI 协作 |
| ops      | Ops / setup              | 维护 / 装配 |

If the project doesn't fit any of these (pure database tool, pure algorithm library, etc.), define your own categories — but keep **each category name ≤ 8 chars** and **total categories ≤ 10**.

### Step 3 — Carve out "scenarios"

A scenario = the user's one-sentence goal. **5–9 scenarios total**.

Each scenario:

```yaml
- id: <english slug>
  icon: <one emoji>
  title:   { zh: ..., en: ... }   # "what I want to do", one sentence
  sub:     { zh: ..., en: ... }   # 1–2 sentence elaboration
  summary: { zh: ..., en: ... }   # one-line summary (bottom bar)
  rows:                            # 2–5 rows, time-/phase-ordered
    - label: { zh: "① Think", en: "① Think" }
      items: [tool1, tool2, ...]
```

**Scenario design principles**:

1. Scenarios must not overlap. If two scenarios' tool sets overlap ≥ 70%, merge them.
2. ≤ 6 tools per row. More overflows horizontally.
3. A tool can appear in multiple scenarios — that's the "collaboration" showing.
4. Don't pad. **5 real scenarios > 9 fake ones**.

### Step 4 — Generate HTML

Template path: `~/.claude/skills/repo-tour/template.html`

Replace the `<script id="DATA">...</script>` block with your newly-built JSON.

Keep:
- Language toggle (zh / en)
- Left: scenario list + tool-category counts
- Middle: horizontal time-axis cards
- Right: selected tool's "what it does / when to use / often used with"
- Bottom: one-line summary

Output path:
- Default `./<repo-name>-tour.html`
- If the user specified a path, use theirs

After writing:
1. `open <path>` to view in browser
2. Report: **N scenarios, M tools, K categories**

### Step 5 — Mark "assumptions" and "unknowns"

**Do not skip this step.** Everything outside the code is easy to hallucinate.

After reading, list:

- **Assumptions**: collaboration relationships inferred from code / README but not stated explicitly.
- **Unknowns**: questions you genuinely couldn't answer.

Stuff these two lists into the JSON's corresponding fields (if the template supports them), or report them directly to the user.

Rather admit unknown than fabricate for narrative completeness.

---

## Anti-patterns

| You want to | Don't. Instead |
|---|---|
| Draw a file-level dependency graph | That's a codebase explorer's job, not repo-tour |
| List all npm scripts | Pick the real "user actions"; scripts are means, not ends |
| Use monospace font to look "professional" | Non-technical readers hate monospace; use system-ui |
| Paste description fields raw into cards | Descriptions are for AI routing; rewrite into human language |
| Cram 12+ tools into one scenario | Split scenarios, or admit several tools are actually one thing |
| Keep original English phrases as-is | Translate to both zh + en; write both |

---

## Checklist (self-audit after writing HTML)

After writing, **open the page in your browser yourself** and ask:

- [ ] Can someone with zero technical background say "roughly what this project does" in 10 seconds?
- [ ] Any technical term on a tool card's "what" sentence? If yes → fix.
- [ ] Are scenarios actually different, or just different titles?
- [ ] After toggling language, does the English read fluently? Or word-for-word translated?
- [ ] Did I treat any assumption as fact?

Any failure → fix before delivering.

---

## Output format (final reply)

After writing, keep the reply short. Three things:

1. File path: `/<path>/<repo>-tour.html`
2. A set of numbers: N scenarios, M tools, K categories
3. Short list of assumptions and unknowns (if any)

Don't re-narrate the page contents. Let the user open it.
