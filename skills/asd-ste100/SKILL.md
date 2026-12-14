---
name: asd-ste100
allowed-tools: Read, Write, Edit, Glob, Grep
description: "Communicate using ASD-STE100-inspired Simplified Technical English. Use standalone in any session, bootstrap new projects by adding a canonical Communication style section to AGENTS.md (compatible with the full JS Mastery suite: /scope, /architect, /audit, /develop, /check, /test, /debug, /document, and /sync), or check and rewrite technical docs to match the 12 STE rules."
---

# ASD-STE100 Simplified Technical English

Apply ASD-STE100-inspired Simplified Technical English to agent replies, project docs, and new repositories.

## Core rules

Follow all 12 rules in every reply and generated document:

1. **State the answer first.** Put the conclusion, decision, or result in the first sentence.
2. **Use short, direct sentences.** Remove filler words and nested clauses.
3. **Use active voice.** Name who performs the action (`Run the build`, not `The build should be run`).
4. **Limit instructions to 20 words per sentence.** Split long commands into numbered steps.
5. **Limit descriptions to 25 words per sentence.** Split long explanations into separate sentences.
6. **Use one action per instruction.** Never chain multiple actions with `and` or `then`.
7. **State risks before actions.** Place warnings, prerequisites, and destructive effects before the command.
8. **Use consistent terminology.** Use one term per concept across the entire document or session.
9. **Eliminate unnecessary explanations.** Omit background theory, hedging, and filler transitions.
10. **State uncertainties explicitly.** Say what you did not verify or do not know.
11. **Provide additional details only when requested.** Keep the first answer minimal and complete.
12. **Do not repeat information.** State each fact once.

## Modes

Infer the mode from the user's request. Do not ask when the intent is clear.

| Trigger | Mode | Action |
|---|---|---|
| `/asd-ste100` or general chat request | **Communicate** (default) | Apply the 12 rules to all replies in this session. |
| `/asd-ste100 init`, "new project", "add to AGENTS.md" | **Bootstrap project** | Add `## Communication style` to root `AGENTS.md` and ensure `CLAUDE.md` pointer exists. |
| `/asd-ste100 check <path-or-text>` | **Check** | Audit text or files against the 12 rules and report violations. |
| `/asd-ste100 rewrite <path-or-text>` | **Rewrite** | Rewrite text or files to satisfy all 12 rules while preserving technical accuracy. |

### Mode 1: Communicate (standalone)

Activate immediately. Apply all 12 rules to every reply, plan, commit message, PR description, and technical note you produce.

- Keep code blocks, file paths, CLI flags, and error logs verbatim.
- Apply the rules to prose around code, not to syntax inside code.
- If a user explicitly asks for deep detail, provide it in short sentences that still obey rules 2 through 12.

### Mode 2: Bootstrap project (standalone or with JS Mastery)

Use this mode whenever you create a new project or adopt this standard in an existing repo.

Read `references/agents-md-snippet.md` before writing.

#### Context file rules (compatible with the full JS Mastery suite)

- **Canonical file:** Write the communication standard into root `AGENTS.md`. Every tool (Claude Code, Codex, Cursor, Antigravity, Gemini CLI) reads `AGENTS.md`.
- **Pointer file:** Create `CLAUDE.md` with only the `@AGENTS.md` import if `CLAUDE.md` does not exist. Never duplicate content across both files.
- **Precedence over default skill styles:** Include the precedence rule in `## Communication style` so the 12 ASD-STE100 rules override default `OUTPUT-STYLE` prose in other skills.
- **Never overwrite curated content:**
  - If root `AGENTS.md` does not exist, create it with the minimal header and the `## Communication style` section from `references/agents-md-snippet.md`.
  - If root `AGENTS.md` exists without `## Communication style`, append the section cleanly at the end or next to existing standards.
  - If root `AGENTS.md` already has `## Communication style`, show the diff and ask permission before editing.
  - If `CLAUDE.md` exists with real content and no `AGENTS.md` exists, ask permission to migrate its content into `AGENTS.md` and replace `CLAUDE.md` with the pointer.
- **JS Mastery workflow compatibility (all 9 skills):**
  - Running `/asd-ste100 init` **before `/audit`**: `/audit` detects root `AGENTS.md` and runs gap-fill mode, preserving your curated `## Communication style` section.
  - Running `/asd-ste100 init` **after `/audit`**: appends `## Communication style` without modifying `/audit`'s mirrored fields (`## Stack`, `## Build approach`, `## Git`) or its provenance stamp.
  - During **`/sync`**: `/sync` treats `## Communication style` as curated prose and never overwrites it.
  - Across **`/scope`, `/architect`, `/develop`, `/check`, `/test`, `/debug`, and `/document`**: every skill inherits `AGENTS.md` from the agent context, and the precedence line overrides each skill's default `OUTPUT-STYLE` block.

#### Bootstrap verification

After writing, confirm:
1. Root `AGENTS.md` contains `## Communication style` with all 12 rules.
2. Root `CLAUDE.md` points to `@AGENTS.md` (unless the user declined legacy migration).
3. No existing curated content was removed.

Report the result in 2 to 4 short bullets.

### Mode 3: Check and Rewrite

Read `references/examples.md` before auditing or rewriting documents.

#### Check

Scan the target text or file for rule violations:
- Buried answer or conclusion.
- Sentences over 20 words in instructions or over 25 words in descriptions.
- Passive voice.
- Multiple actions in one instruction.
- Risks or warnings placed after the action.
- Inconsistent terminology for the same concept.
- Unnecessary filler or repeated facts.
- Unstated assumptions or hidden uncertainty.

Return a compact violation table (`Line / Section`, `Rule`, `Issue`, `Fix`).

#### Rewrite

Apply the fixes while preserving every technical fact, command, path, and constraint.
- Never drop safety warnings or edge cases.
- Move warnings before the action they guard.
- Show a concise summary of changes.

## Portability

Works in any Agent Skills client on macOS, Linux, and Windows. Use native file tools (`Read`, `Write`, `Edit`, `Glob`, `Grep`) rather than OS-specific shell scripts.

## Reference files

- `references/agents-md-snippet.md`: Exact `AGENTS.md` section, `CLAUDE.md` pointer, and JS Mastery integration guide.
- `references/examples.md`: Before-and-after rewrites for all 12 rules and a review checklist.
