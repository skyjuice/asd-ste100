# Changelog

All notable changes to `asd-ste100` are documented here.

## [1.1.0] - 2026-12-14

### Changed

- Expanded JS Mastery integration across all 9 skills (`/scope`, `/architect`, `/audit`, `/develop`, `/check`, `/test`, `/debug`, `/document`, `/sync`).
- Added an explicit precedence sentence to `## Communication style` in `AGENTS.md` so the 12 ASD-STE100 rules override default `OUTPUT-STYLE` blocks in other skills.
- Improved `SKILL.md` description and `README.md` metadata for search engine and AI agent skill discovery.

## [1.0.0] - 2026-12-14

### Added

- `skills/asd-ste100/SKILL.md`: Core Agent Skill enforcing the 12 ASD-STE100-inspired Simplified Technical English rules across 4 modes (Communicate, Bootstrap project, Check, Rewrite).
- `skills/asd-ste100/references/agents-md-snippet.md`: Canonical `AGENTS.md` section, `CLAUDE.md` `@AGENTS.md` pointer template, and JS Mastery compatibility guide.
- `skills/asd-ste100/references/examples.md`: Before-and-after rewrites for all 12 rules plus a quick review checklist.
- `README.md` and `LICENSE` (MIT) for public distribution via `npx skills add skyjuice/asd-ste100`.
