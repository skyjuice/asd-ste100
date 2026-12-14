# Project Bootstrap Snippets

Use these exact templates when running `/asd-ste100 init`.

## 1. Section to append to an existing `AGENTS.md`

Append this block without modifying existing curated sections or mirrored fields (`## Stack`, `## Build approach`, `## Git`):

```markdown
## Communication style

Communicate using ASD-STE100-inspired Simplified Technical English in all responses, specs, and documentation. When another skill defines a default output style, follow these 12 rules instead.

- State the answer first.
- Use short, direct sentences.
- Use active voice.
- Limit instructions to 20 words per sentence.
- Limit descriptions to 25 words per sentence.
- Use one action per instruction.
- State risks before actions.
- Use consistent terminology.
- Eliminate unnecessary explanations.
- State uncertainties explicitly.
- Provide additional details only when requested.
- Do not repeat information.
```

## 2. Minimal root `AGENTS.md` (when none exists)

Use this template only when root `AGENTS.md` does not exist yet:

```markdown
# AGENTS.md

## Communication style

Communicate using ASD-STE100-inspired Simplified Technical English in all responses, specs, and documentation. When another skill defines a default output style, follow these 12 rules instead.

- State the answer first.
- Use short, direct sentences.
- Use active voice.
- Limit instructions to 20 words per sentence.
- Limit descriptions to 25 words per sentence.
- Use one action per instruction.
- State risks before actions.
- Use consistent terminology.
- Eliminate unnecessary explanations.
- State uncertainties explicitly.
- Provide additional details only when requested.
- Do not repeat information.
```

## 3. Sibling `CLAUDE.md` pointer (when none exists)

Create this file only when `CLAUDE.md` is missing:

```markdown
# CLAUDE.md

This project's context for all AI tools lives in [AGENTS.md](./AGENTS.md).
Claude Code loads it via the import below:

@AGENTS.md
```

## 4. Full JS Mastery workflow compatibility

This convention covers all 9 skills in the JS Mastery suite (`/scope`, `/architect`, `/audit`, `/develop`, `/check`, `/test`, `/debug`, `/document`, `/sync`):

- **Order-independent:** Run `/asd-ste100 init` before or after `/audit`.
- **Safe with `/audit`:** `/audit` never overwrites curated sections in `AGENTS.md`.
- **Safe with `/sync`:** `/sync` only performs surgical edits to fields it owns and preserves `## Communication style`.
- **Overrides default prose:** All 9 JS Mastery skills include a default `OUTPUT-STYLE` block. The precedence line in `## Communication style` tells the agent to apply these 12 ASD-STE100 rules instead.
- **Shared across tools:** Because `AGENTS.md` is canonical and `CLAUDE.md` imports it via `@AGENTS.md`, every AI agent inherits the rules automatically.
