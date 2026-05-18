# openClaw-BaseSkill

A curated bundle of **50 foundational Skills** for OpenClaw agents, packaged so the agent can clone the repo and load every skill in one shot.

---

## Why install these

A bare LLM is a "brain in a jar" — it can read and reason, but it cannot click buttons, touch your filesystem, or follow a multi-step workflow without you re-pasting instructions every time. **Skills are the hands and toolbox.**

Without skills, you keep paying the **prompt-engineering tax**: long context-stuffed prompts that bloat your token budget, are hard to reuse, and rot the moment the task shifts. With skills, OpenClaw loads only the relevant "playbook" on demand. The conversation stays light, the behavior stays auditable, and the same workflow runs the same way every time.

This bundle gives an OpenClaw agent six layers of capability:

| Layer | What it adds | Skill count |
|---|---|---|
| **Foundation** | Hands, navigation, bridges, subagent delegation | 6 |
| **Strategy & Creation** | Brainstorm, plan, write, edit, distribute | 10 |
| **Engineering** | Production-grade React/Next/Supabase/test/code-review workflows | 11 |
| **Design** | Grids, color systems, UX, image generation | 8 |
| **Growth** | SEO, CRO, marketing psychology, pricing | 8 |
| **Document** | PDF / PPT / Word / Excel / format conversion | 7 |
| **Total** | | **50** |

---

## Repository layout

Each skill lives in its own folder under `skills/`, with a `SKILL.md` describing what it does and when to trigger it:

```
openClaw-BaseSkill/
├── README.md
└── skills/
    ├── find-skills/SKILL.md
    ├── skill-creator/SKILL.md
    ├── mcp-builder/SKILL.md
    ├── ...
    └── format-pro/SKILL.md
```

`SKILL.md` files use **YAML frontmatter** (`name`, `description`) followed by a Markdown body describing triggers, when-to-use rules, workflow, and examples. This is the same shape used by Anthropic / Claude Code skills, so any OpenClaw-compatible loader can pick them up directly.

---

## Installation

### Option 1 — Symlink into your OpenClaw skills directory

```bash
git clone https://github.com/<your-fork>/openClaw-BaseSkill.git
cd openClaw-BaseSkill

# Adjust the target path to wherever OpenClaw discovers skills
for d in skills/*/; do
  ln -sfn "$(pwd)/$d" "$HOME/.openclaw/skills/$(basename "$d")"
done
```

### Option 2 — Copy into your skills directory

```bash
cp -R skills/* "$HOME/.openclaw/skills/"
```

### Option 3 — Point your agent at this repo

Tell your OpenClaw agent (or any Claude Skills-compatible loader) to scan `./skills/` and register every subfolder that contains a `SKILL.md`. Names and descriptions in the frontmatter are what the loader uses to decide which skill to trigger.

> **Safety reminder:** Before running any third-party skill that executes code or makes network calls, audit the `SKILL.md` and any accompanying scripts. The article that inspired this bundle calls this *SkillGuard* discipline — verify the source before installation, treat skills like dependencies, and prefer skills that operate read-only when you only need analysis.

---

## The 50 skills

### Foundation — give the AI hands

| Skill | One-liner |
|---|---|
| [find-skills](skills/find-skills/SKILL.md) | Discover and rank skills from the marketplace by task description. |
| [skill-creator](skills/skill-creator/SKILL.md) | Package your own workflows into reusable skills. |
| [mcp-builder](skills/mcp-builder/SKILL.md) | Wire the agent to private data and tools via the Model Context Protocol. |
| [using-superpowers](skills/using-superpowers/SKILL.md) | Force the agent to enumerate and pick the right advanced capability. |
| [subagent-driven-development](skills/subagent-driven-development/SKILL.md) | Split big tasks into subagent assignments with review. |
| [agent-tools](skills/agent-tools/SKILL.md) | A digital Swiss-army knife of everyday utilities. |

### Strategy & Creation — from typist to thinking partner

| Skill | One-liner |
|---|---|
| [brainstorming](skills/brainstorming/SKILL.md) | Open up multiple angles and "what-if" scenarios. |
| [copywriting](skills/copywriting/SKILL.md) | Generate copy with structure, rhythm, and tone. |
| [systematic-debugging](skills/systematic-debugging/SKILL.md) | Reusable framework for diagnosing code, plans, or incidents. |
| [writing-plans](skills/writing-plans/SKILL.md) | Outline first, draft second — kill rambling long-form. |
| [content-strategy](skills/content-strategy/SKILL.md) | Topic selection and editorial calendar. |
| [executing-plans](skills/executing-plans/SKILL.md) | Decompose a plan into ordered, executable steps. |
| [marketing-ideas](skills/marketing-ideas/SKILL.md) | Generate campaign concepts from proven marketing frameworks. |
| [copy-editing](skills/copy-editing/SKILL.md) | Polish grammar, voice, and logic while preserving the author. |
| [social-content](skills/social-content/SKILL.md) | Re-skin one core message for X, TikTok, LinkedIn, etc. |
| [reflection](skills/reflection/SKILL.md) | Add self-review and course-correction inside any workflow. |

### Engineering — ship maintainable code at vibe-coding speed

| Skill | One-liner |
|---|---|
| [vercel-react-best-practices](skills/vercel-react-best-practices/SKILL.md) | React conventions inside the Vercel ecosystem. |
| [vercel-composition-patterns](skills/vercel-composition-patterns/SKILL.md) | Component composition patterns that hold up at scale. |
| [remotion-best-practices](skills/remotion-best-practices/SKILL.md) | Programmatic video and motion graphics via Remotion. |
| [agent-browser](skills/agent-browser/SKILL.md) | Give the agent eyes and hands inside a real browser. |
| [browser-use](skills/browser-use/SKILL.md) | Lower-level browser automation primitives. |
| [vercel-react-native-skills](skills/vercel-react-native-skills/SKILL.md) | React Native best practices for cross-platform mobile. |
| [supabase-postgres-best-practices](skills/supabase-postgres-best-practices/SKILL.md) | Schema and Postgres patterns on Supabase. |
| [next-best-practices](skills/next-best-practices/SKILL.md) | Modern Next.js routing, caching, and server components. |
| [webapp-testing](skills/webapp-testing/SKILL.md) | Automated end-to-end testing for web apps. |
| [test-driven-development](skills/test-driven-development/SKILL.md) | Red → Green → Refactor as a default working mode. |
| [requesting-code-review](skills/requesting-code-review/SKILL.md) | Make the agent self-review before it ships. |

### Design — look professional without a designer

| Skill | One-liner |
|---|---|
| [web-design-guidelines](skills/web-design-guidelines/SKILL.md) | Grid, type, color principles for web UI. |
| [frontend-design](skills/frontend-design/SKILL.md) | Translate design principles into front-end implementation. |
| [ui-ux-pro-max](skills/ui-ux-pro-max/SKILL.md) | UX heuristics and accessibility across stacks. |
| [canvas-design](skills/canvas-design/SKILL.md) | Generate PNG / PDF visual assets from ideas. |
| [tailwind-design-system](skills/tailwind-design-system/SKILL.md) | Build a reusable Tailwind token-based UI kit. |
| [content-visualizer](skills/content-visualizer/SKILL.md) | Recommend layouts and visuals for written content. |
| [infographic-pro](skills/infographic-pro/SKILL.md) | Produce shareable infographics from data or copy. |
| [ai-image-generation](skills/ai-image-generation/SKILL.md) | Unified prompt API across DALL·E / Imagen / Gemini. |

### Growth — turn OpenClaw into a growth engine

| Skill | One-liner |
|---|---|
| [Larry](skills/Larry/SKILL.md) | Image + viral hook automation for TikTok-style content. |
| [audit-website](skills/audit-website/SKILL.md) | Holistic website health scan. |
| [seo-audit](skills/seo-audit/SKILL.md) | SEO gap analysis and prioritized fixes. |
| [marketing-psychology](skills/marketing-psychology/SKILL.md) | Apply social proof, scarcity, anchoring to hooks and copy. |
| [programmatic-seo](skills/programmatic-seo/SKILL.md) | Generate large numbers of SEO-friendly pages systematically. |
| [product-marketing-context](skills/product-marketing-context/SKILL.md) | Build positioning, ICP, and message context for a product. |
| [pricing-strategy](skills/pricing-strategy/SKILL.md) | Decide and validate pricing tiers and packaging. |
| [page-cro](skills/page-cro/SKILL.md) | Conversion-rate optimization for landing pages. |

### Document — let the AI handle the paperwork

| Skill | One-liner |
|---|---|
| [pdf-pro](skills/pdf-pro/SKILL.md) | Read, merge, split, fill, and produce PDFs. |
| [pptx](skills/pptx/SKILL.md) | Create and edit PowerPoint decks. |
| [docx](skills/docx/SKILL.md) | Create and edit Word documents. |
| [xlsx](skills/xlsx/SKILL.md) | Create and edit Excel spreadsheets with formulas and charts. |
| [url-to-markdown](skills/url-to-markdown/SKILL.md) | Convert any web page into clean Markdown. |
| [markdown-to-html](skills/markdown-to-html/SKILL.md) | Render Markdown into styled, publish-ready HTML. |
| [format-pro](skills/format-pro/SKILL.md) | Enforce consistent document formatting and brand styles. |

---

## License

MIT — use, fork, and remix freely.
