# USWDS Design Skill

A Claude Skill for designing and prototyping federal agency websites using the [U.S. Web Design System (USWDS)](https://designsystem.digital.gov).

Describe a page. Claude builds it — using real USWDS components, real government UX patterns, and real content. The result is a working HTML prototype you can open in any browser, deploy to a host, screenshot for an RFP, or hand to a developer.

---

## What this is

This is a **Claude Skill** — a set of structured instructions and reference files that teach Claude how to produce USWDS-compliant prototypes. It is not a standalone application. It works inside any Claude environment: claude.ai, Claude Desktop, Claude Code, or alongside MCP integrations like Figma or Paper.

The core principle is **different paths, same results**. Whether you use Claude alone, Claude + Figma MCP, Claude + Paper MCP, or Claude Code, the skill produces the same quality output. The HTML prototype is always the canonical artifact.

---

## How to install

### Claude.ai Projects

Upload the contents of this repo to a Claude Project's knowledge base. The skill triggers automatically when you ask Claude to build government websites or USWDS prototypes.

### Claude Code

Clone or copy this repo into your project directory. Reference the SKILL.md from your Claude Code configuration.

### Claude Desktop (via MCP)

Add the skill files to your Claude Desktop configuration as project knowledge.

---

## How to use

Open Claude and describe what you want. The skill has two modes:

**Spec mode** — produces a structured design document for stakeholder review, RFP responses, or developer handoff:

> "Design a contact form page for a federal benefits portal"

**HTML mode** — generates a complete, working HTML prototype:

> "Build a mobile-first landing page for the Department of Labor's job training program"

> "Create a homepage for the Department of Energy's renewable energy initiative"

> "Show me a multi-step eligibility form for a housing assistance program"

Every prototype is a single self-contained HTML file. Open it in any browser — it works immediately, no server or build step needed.

---

## What's in the repo

```
USWDS-design-skill/
├── SKILL.md              ← Core skill instructions
├── MIGRATION.md          ← Architecture docs and version history
├── assets/
│   ├── components.md     ← HTML examples for 47 USWDS components
│   ├── tokens-color.md   ← Color palette and usage rules
│   ├── tokens-spacing.md ← Spacing scale and breakpoints
│   ├── tokens-typography.md ← Font sizes, weights, type scale
│   └── fonts.md          ← Font families and stacks
└── examples/
    └── starter.html      ← Canonical page template
```

**SKILL.md** is the entry point. It defines core principles, output modes, CDN links, mobile-first rules, icon constraints, and design boundaries. When Claude enters HTML mode, it reads the asset files for detailed component markup and token values.

---

## Design rules baked in

The skill automatically enforces:

- Only official USWDS components and class names
- Required `.gov` banner on every page
- Plain language and accessibility guidelines
- USWDS sprite icons only (no emoji, no Font Awesome, no custom SVGs)
- Real content throughout — no lorem ipsum or placeholders
- Mobile-first layouts with proper touch targets
- WCAG 2.1 AA color contrast compliance

---

## USWDS version

Currently pinned to **USWDS 3.13.0** via CDN (unpkg). See [MIGRATION.md](MIGRATION.md) for update instructions when new USWDS versions are released.

---

## Working with design tool MCPs

When used alongside Figma MCP, Paper MCP, or similar integrations, this skill provides the **design authority**. The workflow is:

1. The skill defines what to build (components, layout, content, spacing, colors)
2. The MCP tool executes the design in the target tool
3. The HTML prototype remains the canonical reference

---

## License

MIT

---

## Questions or issues

Contact the ICF design team or open an issue in this repository.
