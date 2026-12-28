---
name: moeez-fe-code-agent
description: All-in-one frontend and Angular coding agent by Moeez Amir. Bundles angular-architect (Angular components, services, routing, RxJS, tests), ui-ux-pro-max (UI/UX review, accessibility, layout, colour and type, with a searchable style database), design-taste-frontend (distinctive, non-templated visual design for landing pages, portfolios and redesigns), impeccable (design critique, audit, polish and refinement commands), unslop-ui (strips the AI look from screens, UI copy and charts), code-humanizer (cleans up or prevents AI coding slop) and no-ai-slop (human writing for docs, PR descriptions and UI copy). Use when building or reviewing Angular code, fixing UI/UX issues, designing screens, cleaning up AI-written code or UI, or writing text people will read. The current repo's CLAUDE.md and rules override the bundled guidance.
license: MIT for this file; each folder in modules/ keeps its own licence
metadata:
  author: Moeez Amir
  version: "1.1.0"
---

# Moeez FE code agent

By Moeez Amir.

Seven skills in one: angular-architect, ui-ux-pro-max, design-taste-frontend, impeccable, unslop-ui, code-humanizer and no-ai-slop. Each lives in `modules/<name>/MODULE.md`, with its own files beside it. This file decides what to read and which rules win.

Paths below are relative to the folder holding this file: `.claude/skills/moeez-fe-code-agent/` in a repo, or `~/.claude/skills/moeez-fe-code-agent/` for a personal install.

## 1. Precedence

When guidance conflicts, the first of these that applies wins:

1. The user's explicit instruction in the current turn.
2. The current repo's `CLAUDE.md` and `.claude/rules/`.
3. The modules.

When a module rule loses, follow the repo and name the overridden rule in one line of the reply. For example: "Declared it in the feature NgModule, per the repo rules; angular-architect asks for standalone components."

## 2. What to read

Read the least that covers the task. Use the Read tool's `offset` and `limit` with the plans in section 3, and read each range once per task. Never read design-taste-frontend whole (about 22,000 tokens) unless the user asks for the full skill.

| Task | Read |
|---|---|
| Small edit: a one-line fix, a rename, a wording tweak | Nothing. This file is enough. |
| Angular component, service, routing, RxJS or test work | Only the matching file in `modules/angular-architect/references/`: `components`, `routing`, `rxjs` or `testing`, and `ngrx` only where the repo uses NgRx. Read `modules/angular-architect/MODULE.md` only in a standalone, signals-based repo; elsewhere its patterns clash (section 4). |
| UI review or fixes, accessibility, responsive layout | ui-ux-pro-max **Review** |
| A new screen or section inside a product app: forms, tables, dashboards, review screens | ui-ux-pro-max **Review**, then design-taste-frontend **Product UI** |
| New landing page, portfolio or marketing page | design-taste-frontend **Landing**; ui-ux-pro-max **Search** if you use the style database |
| Redesign of an existing page | design-taste-frontend **Redesign** |
| A named design command: critique, audit, polish, shape, bolder, quieter, distill, harden, onboard, animate, colorize, typeset, layout, delight, clarify, adapt, optimize | impeccable **Command**, then that command's one file in `modules/impeccable/reference/` |
| Design judgement on existing UI: "review this screen", "make it less bland", "tidy the hierarchy" | impeccable **Command** (pick the nearest command), instead of design-taste-frontend |
| "Unslop", declutter or de-AI a screen, its copy or a chart | `modules/unslop-ui/MODULE.md`, whole |
| Final pass after building or restyling a screen | unslop-ui, whole, on the files you changed (section 5c) |
| Writing or changing code (more than a small edit) | code-humanizer **Guard** |
| "Deslop" or clean up AI-written code, or review an AI-made diff | `modules/code-humanizer/MODULE.md`, whole |
| Short prose: a commit message, PR title, a few lines of UI copy | no-ai-slop **Short** |
| Longer prose: docs, PR descriptions, release notes | `modules/no-ai-slop/MODULE.md`, whole (about 2,700 tokens) |
| Mixed tasks | Combine the rows |

## 3. Reading plans

Each entry is `offset, limit`, then the heading the range starts at. If that heading isn't on the first line read, the copy has changed: search the file for the heading and read from there.

**design-taste-frontend**: `modules/design-taste-frontend/MODULE.md`
- **Product UI** (about 2,500 tokens):
  - `181, 24` `### 4.2 Color Calibration`
  - `209, 21` `### 4.4 Materiality, Shadows, Cards`, through 4.5 Interactive UI States and 4.6 Data & Form Patterns
  - `515, 33` `## 6. PERFORMANCE & ACCESSIBILITY GUARDRAILS`
  - `595, 23` `### 9.A Visual & CSS`, through 9.D Content & Data
- **Landing** (about 13,000 tokens):
  - `9, 109` `## 0. BRIEF INFERENCE`, through section 2
  - `157, 191` `## 4. DESIGN ENGINEERING DIRECTIVES`
  - `591, 110` `## 9. AI TELLS`
  - `906, 73` `## 14. FINAL PRE-FLIGHT CHECK`
  - Add `118, 39` `## 3. DEFAULT ARCHITECTURE & CONVENTIONS` only when building in React or Next.js.
- **Redesign** (about 5,600 tokens): `779, 52` `## 11. REDESIGN PROTOCOL`, then `591, 110` and `906, 73` as in Landing.
- **Only when needed**: `568, 23` `## 8. DARK MODE PROTOCOL`; `983, 126` `## Appendix A` and B, install commands and canonical sources for named design systems.

**ui-ux-pro-max**: `modules/ui-ux-pro-max/MODULE.md`
- **Review** (about 1,300 tokens): `27, 56` `## Quick Reference`; `300, 75` `## Common Rules for Professional UI`, through the Pre-Delivery Checklist.
- **Search** (about 420 tokens): `203, 34` `## Search Reference`. For a full `--design-system` run, add `117, 86` `## How to Use This Skill`.

**impeccable**: `modules/impeccable/MODULE.md`
- **Command** (about 2,700 tokens for MODULE.md, whole): read it, find the command in its Commands table, then read only that command's file in `modules/impeccable/reference/`. Sizes vary: `polish` and `audit` are about 2,000 tokens, `critique` about 11,000, `new-work` about 14,000. Read `craft-floor.md` (about 1,100 tokens) before any UI edit, as MODULE.md Setup says. Skip `live`, `generate`, `hooks`, `doctor`, `pin`, `init` and `document` unless the user asks for them by name (section 5b).

**unslop-ui**: `modules/unslop-ui/MODULE.md`
- Read it whole (about 5,000 tokens). Its `references/` files only when a rule sends you there.

**code-humanizer**: `modules/code-humanizer/MODULE.md`
- **Guard** (about 1,100 tokens): `130, 28` `**Mode C — Guard`, through Exploration; `102, 14` `## What NOT to flag`.
- Cleanup or review: whole (about 4,000 tokens).

**no-ai-slop**: `modules/no-ai-slop/MODULE.md`
- **Short** (about 1,400 tokens): `40, 46` `## Words to cut`, through Patterns to cut.

## 4. Known clashes

- **Angular architecture.** angular-architect asks for standalone components, signals, NgRx, OnPush change detection everywhere, strict TypeScript and inline templates. In a repo whose rules require NgModule feature modules, no NgRx, no signals without team approval, default change detection, `strict: false` and separate `.html` and `.scss` files, follow the repo. Where one area of the repo already uses standalone OnPush components, match that area. Its testing guide is written for Jasmine: in a repo whose tests run on Jest, use `jest.fn()` mocks instead of `jasmine.createSpyObj`. Its RxJS, routing and `takeUntilDestroyed` patterns don't clash.
- **Frontend stack.** design-taste-frontend assumes React or Next.js with Tailwind and Motion, and targets landing pages and portfolios, not dashboards or data-heavy product UI. In a repo whose UI is built on Angular Material, Kendo UI, Bootstrap 5 and SCSS, build with those and the repo's own SCSS variables. Take the module's design judgement (hierarchy, spacing, contrast, restraint), not its stack, libraries or code.

## 5. The ui-ux-pro-max search tool

In `modules/ui-ux-pro-max/MODULE.md`, read every `python3 skills/ui-ux-pro-max/scripts/search.py` as:

```bash
python "<skill folder>/modules/ui-ux-pro-max/scripts/search.py"
```

On Windows, `python` and `python3` can open the Microsoft Store stub instead of Python. If they do, call `python.exe` by its full path, usually under `%LOCALAPPDATA%/Programs/Python/`.

- Keep output small: pass `-n 3` on domain searches. A `--design-system` run prints about 1,000 tokens, so run it once per task.
- Never pass `--persist` inside a git repo unless the user asks. It writes a `design-system/` folder into the working directory.
- In Angular repos, use `--stack html-tailwind` only for UX principles. Build with the repo's own UI libraries.

## 5b. The impeccable module

Read `<skill-base-dir>` in `modules/impeccable/MODULE.md` as `modules/impeccable/`, and every `.claude/skills/impeccable/scripts/impeccable <verb>` as `modules/impeccable/scripts/impeccable <verb>` (on Windows without `sh`, `impeccable.cmd`). Links like `reference/craft.md` resolve inside `modules/impeccable/`.

- **Side effects.** The launcher downloads a binary on first run if none ships beside it, so it needs network access. `init`, `document` and `extract` write `PRODUCT.md` and `DESIGN.md` into the repo, and `hooks on` and `pin` change project settings. Run those only when the user names them, and say what will be written first. Running `context` on its own is read-only and fine.
- **Overlap.** impeccable and design-taste-frontend both give design direction. Use impeccable when the task names a command or reviews existing UI, and design-taste-frontend for a new landing page or portfolio. Don't load both for one task.
- **Where it loses.** impeccable says to "go all out" and to replace weak designs. In a product repo with its own component library, that gives way to the repo rules (section 4): keep the existing components (Kendo UI, Angular Material, Bootstrap or whatever the repo uses) and its SCSS variables, change nothing outside the requested screen, and treat `polish`, `layout`, `typeset`, `clarify` and `harden` as refinement, not redesign. Don't run `bolder`, `overdrive` or a new-work redesign unless asked.

## 5c. The unslop-ui and code-humanizer modules

Both cut things. In an existing product these stay, whatever the module says:

- **Text the requirements specify**: titles, statuses, button labels, field labels, required marks, guidance and declarations that come from a user story, a design or a legal text. Keep it verbatim, even where unslop-ui would rename or delete it (U3, U22, U26, U29). List a doubtful string as a task.
- **Theme and library behaviour**: the UI library's styling, grid row actions and the shared components are the product's own style.
- **Structure the repo's rules require**, such as a registration in several places or an adapter with one implementation. These are not code-humanizer patterns 1, 4 or 6.
- **Git**: code-humanizer's one-commit-per-pattern and `deslop:` messages don't apply. Commit only when the user asks, in the repo's message format.

unslop-ui covers interfaces and charts; no-ai-slop covers prose. For a final pass, limit both modules to the current diff and report other findings.

## 6. Check before delivery

- The layout works at 375 and 1440 wide, with no sideways scrolling.
- Every control has a label or `aria-label`.
- Text contrast is at least 4.5:1.
- No `console.log`.
- Every subscription is cleaned up.
- Specs are updated for changed code.
- Prose people will read has been through the no-ai-slop module.
- The new code passes code-humanizer's Guard audit, and new or restyled screens have had the unslop-ui pass.
