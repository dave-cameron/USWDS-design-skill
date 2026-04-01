# USWDS Design Skill — Architecture & Migration Guide

## Design Philosophy: Different Paths, Same Results

The goal is that someone using Claude alone, Claude + Figma MCP, Claude + Paper MCP, a local browser app, or Claude Code should all get the same quality USWDS prototype. The skill is the constant — the delivery channel changes.

```
                    ┌──────────────┐
                    │  USWDS Skill │  ← Design knowledge lives HERE
                    │  (SKILL.md   │
                    │   + assets)  │
                    └──────┬───────┘
                           │
            ┌──────────────┼──────────────┐──────────────┐
            ▼              ▼              ▼              ▼
     ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐
     │ Claude.ai  │ │ Claude +   │ │ Local app  │ │ Claude     │
     │ artifact   │ │ Figma MCP  │ │ (Express)  │ │ Code CLI   │
     └────────────┘ └────────────┘ └────────────┘ └────────────┘
     renders HTML   translates to  previews in    writes .html
     in artifact    Figma frames   iframe         files to disk
```

## Skill Structure

```
USWDS-design-skill/
├── SKILL.md                    ← Core instructions (162 lines)
├── MIGRATION.md                ← This file — architecture docs
├── assets/                     ← Reference files (loaded on demand)
│   ├── components.md           ← HTML examples for all 47 USWDS components
│   ├── tokens-color.md         ← Color palette and usage rules
│   ├── tokens-spacing.md       ← Spacing scale and breakpoints
│   ├── tokens-typography.md    ← Font sizes, weights, type scale
│   └── fonts.md                ← Font families and stacks
└── examples/
    └── starter.html            ← Canonical page template (234 lines)
```

## Key Design Decisions

**SKILL.md is lean (162 lines).** It contains the core behavior, output format, icon rules, and design constraints. The detailed reference material lives in `assets/` and is only read when generating HTML — not during spec mode.

**No environment-specific instructions.** The skill just says "output a complete HTML document in a fenced code block." Each runtime environment handles the output differently:

- **claude.ai** → renders as an HTML artifact
- **Standalone app** → server extracts HTML and pipes it to the preview iframe
- **Claude Code** → writes to a file and opens in browser
- **Figma MCP** → HTML is the reference; MCP translates to Figma frames
- **Paper MCP** → HTML is the reference; MCP translates to Paper format

**Progressive disclosure.** The skill follows the three-level pattern:
1. **Metadata** (name + description) — always in context, triggers the skill
2. **SKILL.md body** — loaded when triggered, gives core rules
3. **Assets + examples** — loaded only when HTML mode is activated

**Banner markup is complete.** The `components.md` includes the full, production-ready banner markup with the expandable "Here's how you know" panel, because this is the most common source of errors in generated prototypes.

**MCP-aware but not MCP-dependent.** The skill knows it might be working alongside Figma MCP, Paper MCP, or no MCP at all. It establishes the HTML prototype as the canonical reference and lets each delivery channel handle output its own way.

## Installing the Skill

### As a Claude Skill (claude.ai Projects)

1. Upload the repo contents to a Claude Project's knowledge base
2. Or install to `/mnt/skills/user/uswds-designer/` if you have filesystem access
3. The skill triggers automatically based on the description keywords

### As a Claude Code Plugin

1. Clone or copy this repo into your project
2. Reference it from your Claude Code configuration
3. The skill works identically — Claude Code just has the additional ability to write files to disk

### In a Standalone App (future)

An Express-based web app can load the skill files and assemble them into a system prompt for the Anthropic API. The app doesn't contain any design knowledge itself — it's a thin relay. See the archived `USWDS-designer` project for the original proof of concept.

## Updating USWDS Versions

When USWDS releases a new version:

1. Update the CDN version in `SKILL.md` (appears in the CDN links section and HTML shell)
2. Update `examples/starter.html` to use the new CDN URLs
3. Review `assets/components.md` for any new or changed component markup
4. Review token files for any palette/spacing/typography changes

The version is pinned to `3.13.0` in three places: SKILL.md, starter.html, and the banner/footer markup in components.md. A future improvement would be to centralize this into a single config value.
