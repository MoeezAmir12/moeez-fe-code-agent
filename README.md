# moeez-fe-code-agent

One Claude Code skill for frontend work. It bundles seven open-source skills and adds a router on top: a single `SKILL.md` that reads your task, opens only the parts that apply, and settles it when two of them disagree.

![The router and its seven modules](docs/overview.png)

## Why a router

Each of the seven skills is good at one thing, and loading them all for every task fills the context with rules you don't need. The largest one alone is about 22,000 tokens. The router sends a small wording fix to nothing at all, an RxJS question to one reference file, and a new form screen to about 3,800 tokens of UI rules, plus a guard of about 1,100 tokens against sloppy code.

It also sets an order of authority:

1. What you just asked for.
2. Your repo's `CLAUDE.md` and `.claude/rules/`.
3. The modules.

So if your Angular repo uses NgModules and a module prefers standalone components, your repo wins, and the reply says which rule was overridden.

## What it reads for each task

| Task | Module it opens |
|---|---|
| A one-line fix, a rename, a wording tweak | None |
| Angular component, service, routing, RxJS, tests | `angular-architect`, the one matching reference file |
| UI review, accessibility, responsive layout | `ui-ux-pro-max`, the review rules |
| New form, table or dashboard inside a product | `ui-ux-pro-max`, then the product UI part of `design-taste-frontend` |
| Landing page, portfolio, redesign | `design-taste-frontend` |
| A named design command: critique, audit, polish, typeset, layout, harden and others | `impeccable`, that command's file |
| Any code change bigger than a small edit | `code-humanizer`, its guard rules |
| Cleaning up AI-written code, or reviewing an AI-made diff | `code-humanizer` |
| Taking the AI look off a screen, its copy or a chart, and a final pass on new screens | `unslop-ui` |
| Docs, PR descriptions, release notes, UI copy | `no-ai-slop` |

The reading plans in `SKILL.md` point at exact line ranges in the copies shipped here. If you update a module from its source, update those line numbers too.

## Install

For all your projects:

```bash
git clone https://github.com/MoeezAmir12/moeez-fe-code-agent.git ~/.claude/skills/moeez-fe-code-agent
```

For one project, from its root:

```bash
git clone https://github.com/MoeezAmir12/moeez-fe-code-agent.git .claude/skills/moeez-fe-code-agent
```

On Windows PowerShell, use `$HOME\.claude\skills\moeez-fe-code-agent` as the target of the first command.

Start a new Claude Code session afterwards so it picks the skill up.

Optional tools:

- **Python 3** for the `ui-ux-pro-max` style search. It uses the standard library only.
- **Network access on first use of `impeccable`.** Its launcher downloads a small binary the first time a command needs it.

## Use

Claude Code picks the skill up by itself for frontend work, or you can call it:

```text
/moeez-fe-code-agent review the invoice list for accessibility and small screens
/moeez-fe-code-agent add a search box with debounce and cancel to the customer picker
/moeez-fe-code-agent critique the onboarding screen, then polish what you find
/moeez-fe-code-agent unslop the billing page
/moeez-fe-code-agent review this diff for AI coding slop
/moeez-fe-code-agent rewrite this PR description so a reviewer can follow it
```

Before it hands work back, it checks the layout at 375 and 1440 px, labels, text contrast, leftover `console.log` calls, subscription clean-up, and whether the specs match the changed code. New code also gets the `code-humanizer` guard check, and new or restyled screens the `unslop-ui` pass.

## Layout

```text
SKILL.md                 the router: precedence, what to read, known clashes, final checks
modules/<name>/MODULE.md the bundled skill, with its own files and LICENSE beside it
THIRD_PARTY_NOTICES.md   where each module comes from and what was changed
```

## Credits

The router is by Moeez Amir. The modules are other people's work, and most of what the skill knows about design, Angular and writing comes from them:

| Module | Author | Licence |
|---|---|---|
| [angular-architect](https://github.com/Jeffallan/claude-skills) | Jeffallan | MIT |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Next Level Builder | MIT |
| [design-taste-frontend](https://github.com/Leonxlnx/taste-skill) | Leonxlnx | MIT |
| [impeccable](https://github.com/pbakaus/impeccable) | Paul Bakaus | Apache 2.0 |
| [unslop-ui](https://github.com/felipebasurto/unslop-ui) | Felipe Basurto | MIT |
| [code-humanizer](https://github.com/LeonardNJU/code-humanizer) | Leonard (Shangao Li) | MIT |
| [no-ai-slop](https://github.com/petergyang/no-ai-slop) | Peter Yang | MIT |

If one of them is all you need, install it from its own repo. You'll get the current version there.

## Licence

`SKILL.md`, this README and `docs/` are MIT, Copyright (c) 2026 Moeez Amir. Each folder in `modules/` keeps its own licence. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
