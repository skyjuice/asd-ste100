# asd-ste100

An open Agent Skill that enforces ASD-STE100-inspired Simplified Technical English in AI replies, project docs, and new repositories.

Use it standalone or combine it with the JS Mastery workflow (`/scope`, `/audit`, `/sync`).

## Install

Install globally so every new project can use `/asd-ste100`:

```bash
npx skills add skyjuice/asd-ste100 -g -y
```

Install into a single project instead:

```bash
npx skills add skyjuice/asd-ste100 -y
```

Works with any Agent Skills client: Claude Code, Cursor, Codex, Antigravity, and Gemini CLI.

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
| `/asd-ste100 init` | Bootstrap project | Adds `## Communication style` to root `AGENTS.md` and creates a `CLAUDE.md` pointer (`@AGENTS.md`). |
| `/asd-ste100 check <file>` | Check | Lists rule violations in a markdown table. |
| `/asd-ste100 rewrite <file>` | Rewrite | Rewrites prose to satisfy all 12 rules while keeping technical facts intact. |

## Usage

### Standalone

1. Run `/asd-ste100` in any session to enforce concise replies.
2. Run `/asd-ste100 init` in a new repository to persist the standard in root `AGENTS.md`.
3. Run `/asd-ste100 check README.md` or `/asd-ste100 rewrite README.md` to audit or clean up docs.

### With JS Mastery (`/scope`, `/audit`, `/sync`)

`/asd-ste100 init` uses the same canonical `AGENTS.md` + `CLAUDE.md` pointer convention as `/audit` and `/sync`.

1. Run `/asd-ste100 init` before or after `/audit`.
2. `/audit` detects `## Communication style` as curated content and preserves it.
3. `/sync` preserves `## Communication style` on every merge sync.
4. `/scope`, `/architect`, `/develop`, `/check`, and `/document` read root `AGENTS.md` and inherit the communication rules.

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

## License

MIT — see [LICENSE](./LICENSE).
