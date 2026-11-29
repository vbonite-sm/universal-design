# universal-design

One design skill for AI coding agents. It covers building, redesigning, polishing, critiquing and auditing web UI so the result reads as designed, not generated.

It merges the six most used design skills on GitHub into one file. Overlaps are removed and conflicts between them are settled once (for example: sentence case over Title Case, one orchestrated entrance over per-section fades, no hover scale on cards).

## What it covers

- Reading the brief: product, mode (Persuade, Operate, Read, Experience), kind of business, main action, stack
- A five-line direction (character, world, moment, signature, plan) set before any code
- Nine build passes in order: spacing, color, icons, copy, type, layout, details, visuals, motion
- Tokens and design systems, with drift checks
- A quality floor: accessibility, touch, states and flows, forms, performance, responsive
- A catalogue of slop and template signs
- Review and audit output with severity, evidence and a verdict
- Design bible mode: one HTML file documenting the whole system, with rendered states, computed contrast, error states and token exports (`references/design-bible.md`)
- SaaS and QA dashboard screen patterns (`references/saas-patterns.md`, `references/qa-dashboard-patterns.md`)

## Install

Claude Code, Cursor, Codex and other agents that read `SKILL.md`:

```bash
npx skills add vbonite-sm/universal-design --skill universal-design
```

Or copy `skills/universal-design/` into `~/.claude/skills/` (user-wide) or `.claude/skills/` (one project).

## Sources

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
