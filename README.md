# asd-ste100 — ASD-STE100 Simplified Technical English Agent Skill

An open Agent Skill that enforces ASD-STE100-inspired Simplified Technical English across AI agent responses, technical documentation, `AGENTS.md`, and new repositories.

Works standalone or across the entire 9-skill JS Mastery workflow (`/scope`, `/architect`, `/audit`, `/develop`, `/check`, `/test`, `/debug`, `/document`, `/sync`).

## Install

Install globally so every new project can use `/asd-ste100`:

```bash
npx skills add skyjuice/asd-ste100 -g -y
```

Install into a single project instead:

```bash
npx skills add skyjuice/asd-ste100 -y
```

Supported AI coding agents: Claude Code, Cursor, Codex, Antigravity, and Gemini CLI.

## The 12 rules

1. State the answer first.
2. Use short, direct sentences.
3. Use active voice.
4. Limit instructions to 20 words per sentence.
5. Limit descriptions to 25 words per sentence.
6. Use one action per instruction.
7. State risks before actions.
8. Use consistent terminology.
9. Eliminate unnecessary explanations.
10. State uncertainties explicitly.
11. Provide additional details only when requested.
12. Do not repeat information.

## Modes

| Command | Mode | Result |
|---|---|---|
| `/asd-ste100` | Communicate | Applies the 12 rules to all replies in the current session. |
| `/asd-ste100 init` | Bootstrap project | Adds `## Communication style` (with precedence rule) to root `AGENTS.md` and creates a `CLAUDE.md` pointer (`@AGENTS.md`). |
| `/asd-ste100 check <file>` | Check | Lists rule violations in a markdown table. |
| `/asd-ste100 rewrite <file>` | Rewrite | Rewrites prose to satisfy all 12 rules while keeping technical facts intact. |

## Usage

### Standalone

1. Run `/asd-ste100` in any chat session to enforce concise, active-voice replies.
2. Run `/asd-ste100 init` in a new repository to persist the 12 rules in root `AGENTS.md`.
3. Run `/asd-ste100 check README.md` or `/asd-ste100 rewrite README.md` to audit or rewrite technical docs.

### Full JS Mastery workflow integration (all 9 skills)

`/asd-ste100 init` follows the canonical `AGENTS.md` + `CLAUDE.md` (`@AGENTS.md`) convention used across the JS Mastery suite.

| Skill | Integration behavior |
|---|---|
| `/audit` | Detects `## Communication style` as curated content and preserves it whether you run `/asd-ste100 init` before or after `/audit`. |
| `/sync` | Preserves `## Communication style` during merge syncs; never overwrites curated prose. |
| `/scope`, `/architect`, `/develop`, `/check`, `/test`, `/debug`, `/document` | Inherit root `AGENTS.md` automatically. The precedence rule in `## Communication style` overrides each skill's default `OUTPUT-STYLE` block. |

## Repository layout

```text
skills/
  asd-ste100/
    SKILL.md
    references/
      agents-md-snippet.md
      examples.md
CHANGELOG.md
LICENSE
README.md
```

## Registry and links

- GitHub: [skyjuice/asd-ste100](https://github.com/skyjuice/asd-ste100)
- Skills directory: [skills.sh/skyjuice/asd-ste100/asd-ste100](https://skills.sh/skyjuice/asd-ste100/asd-ste100)
- Changelog: [CHANGELOG.md](./CHANGELOG.md)
- License: MIT ([LICENSE](./LICENSE))
