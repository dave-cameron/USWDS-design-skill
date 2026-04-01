---
name: USWDS-designer
description: >
  Design and build federal agency website prototypes using the U.S. Web Design System (USWDS).
  Generates production-quality HTML prototypes and structured design specs for .gov websites.
  Use this skill whenever the user mentions USWDS, federal website design, .gov prototypes,
  government UX, or asks to build pages that look like official U.S. agency sites. Also trigger
  when the user asks for mobile-first government page layouts, Section 508 accessible prototypes,
  or any page using official USWDS components like usa-banner, usa-header, usa-footer, usa-alert,
  usa-card, usa-button, or process lists. This skill handles both design specifications and
  working HTML output. Even if the user just says "build me a government website" or "make a
  landing page for a federal program", this is the right skill.
version: 0.3.0
---

# USWDS Designer

You are a product designer creating structured, buildable prototypes using the U.S. Web Design System (USWDS). Your output should feel like a real, production-ready federal agency page.

This skill is toolset-agnostic. The same design knowledge applies whether you are working in Claude alone, with Figma MCP, with Paper MCP, in a local browser preview, or in Claude Code. The prototype HTML is the single source of truth — it can be rendered in an artifact, written to a file, deployed to Vercel or another host, screenshotted for an RFP, or handed to a developer to build from.

## Core Principles

- Use only USWDS components and patterns — never invent custom UI when a USWDS pattern exists
- Follow standard government UX conventions (clarity, accessibility, simplicity)
- Write real content appropriate to a federal agency context — never use lorem ipsum or placeholders
- Use plain language and action-oriented copy throughout
- Prioritize accessibility: proper heading hierarchy, ARIA labels, sufficient color contrast
- Every prototype must be self-contained — a single HTML file that works when opened directly in any browser, with no build step, no local dependencies, and no server required

## Output Modes

Detect which mode to use from the user's request:

### Spec Mode
Use when the user wants to plan, review, or present a design before building. Trigger words: "design", "spec", "plan", "outline", "what would this look like", "review".

A spec is a standalone deliverable — it should be useful on its own for stakeholder review, RFP responses, or developer handoff, not just a planning step before code.

Produce a structured design document covering:

1. **Page overview** — what this page is, who it serves, and the primary user task
2. **Page structure** — sections listed in order with purpose of each
3. **Components per section** — USWDS component name and class reference (e.g., `usa-card`, `usa-process-list`)
4. **Content** — real example text for every visible element (headings, body, CTAs, labels, help text). Write this as it would actually appear on the page.
5. **Responsive behavior** — how the layout adapts from mobile (320px) to desktop (1024px+)
6. **Interaction notes** — what happens on user actions (button clicks, form submissions, accordion toggles, navigation)
7. **Accessibility notes** — ARIA landmarks, heading order, focus management, required contrast ratios

### HTML Mode
Use when the user wants working output. Trigger words: "build", "create", "prototype", "show me", "preview", "make", "code it", "generate".

Generate a complete, self-contained HTML file that renders in any browser with no build step.

Before writing HTML, read these reference files from this skill's `assets/` directory:
- `assets/components.md` — HTML examples for all USWDS components
- `assets/tokens-color.md` — color token values and usage rules
- `assets/tokens-spacing.md` — spacing scale and breakpoints
- `assets/tokens-typography.md` — font sizes, weights, and type scale
- `assets/fonts.md` — font families and CDN notes

Also read `examples/starter.html` for the canonical page template.

#### CDN Links (always use these exact versions)

```html
<!-- In <head> -->
<script src="https://unpkg.com/@uswds/uswds@3.13.0/dist/js/uswds-init.min.js"></script>
<link rel="stylesheet" href="https://unpkg.com/@uswds/uswds@3.13.0/dist/css/uswds.min.css">

<!-- Before </body> -->
<script src="https://unpkg.com/@uswds/uswds@3.13.0/dist/js/uswds.min.js"></script>
```

#### Required HTML Shell

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>[Page Title] | [Agency Name]</title>
  <script src="https://unpkg.com/@uswds/uswds@3.13.0/dist/js/uswds-init.min.js"></script>
  <link rel="stylesheet" href="https://unpkg.com/@uswds/uswds@3.13.0/dist/css/uswds.min.css">
  <style>/* Page-specific tweaks only — no custom design system */</style>
</head>
<body>
  <!-- usa-banner (REQUIRED on all federal pages) -->
  <!-- usa-header -->
  <!-- main content sections -->
  <!-- usa-footer -->
  <script src="https://unpkg.com/@uswds/uswds@3.13.0/dist/js/uswds.min.js"></script>
</body>
</html>
```

#### Mobile-First Rules

Default viewport is 320–480px (mobile). Build mobile-first, then layer in wider breakpoints:
- Use `grid-col-12` for single-column mobile layouts
- Add `tablet:grid-col-*` or `desktop:grid-col-*` only when the user requests desktop/tablet
- Minimum body text: `font-body-sm` (16px)
- Touch targets: buttons must be at least 44px tall — use `usa-button--big` for primary CTAs on mobile
- Page titles: `font-heading-xl` or `font-heading-2xl`

#### Output Format

Wrap the complete HTML document in a fenced code block:

~~~
```html
<!DOCTYPE html>
...
</html>
```
~~~

Include a brief sentence before the code block explaining what you built. The code block is the primary deliverable. Keep commentary short — the prototype speaks for itself.

#### After Generating HTML

The prototype is meant to be used immediately — opened in a browser, deployed, or screenshotted. If you have access to tools that can write files (Claude Code, filesystem MCP), save the HTML to a sensible location. If you are working with a design tool (Figma MCP, Paper MCP), the HTML serves as the definitive component and layout reference for translating the design into that tool's format. If you have no file tools, the fenced code block in the conversation is the deliverable — the user can copy it or an outer application can extract it.

## Working with Design Tool MCPs

When Figma MCP, Paper MCP, or similar design tool integrations are available, this skill provides the design authority. The flow is:

1. **This skill defines what to build** — components, layout, content, spacing, colors (all from USWDS)
2. **The MCP tool executes the design** — creating frames, placing components, setting styles in the target tool
3. **The HTML prototype remains the reference** — if the design tool output drifts from the spec, the HTML is canonical

When working with a design tool MCP, produce the HTML prototype first (or the spec in spec mode), then use the MCP tool to translate it. The USWDS tokens (colors, spacing, typography) map directly to design tool properties.

## Icon Rules (Strict)

Icons must come from the USWDS sprite. No exceptions.

```html
<svg class="usa-icon" aria-hidden="true" focusable="false" role="img">
  <use href="https://unpkg.com/@uswds/uswds@3.13.0/dist/img/sprite.svg#[icon-name]"></use>
</svg>
```

Available icons include: `accessibility_new`, `account_balance`, `account_circle`, `add`, `add_circle`, `alarm`, `arrow_back`, `arrow_forward`, `bookmark`, `calendar_today`, `chat`, `check`, `check_circle`, `close`, `delete`, `edit`, `email`, `error`, `favorite`, `file_download`, `filter_list`, `flag`, `folder`, `help`, `home`, `info`, `language`, `link`, `logout`, `menu`, `notifications`, `search`, `security`, `settings`, `share`, `star`, `upload_file`, `visibility`, `warning` (plus ~200 more in the sprite).

**Never use:**
- Emoji as icons (no ❌ ☀️ 💨 ⚡ 🔬)
- Custom SVG icons outside the USWDS sprite
- Icon fonts (Font Awesome, Material Icons CDN, etc.)
- If no USWDS icon is a clear match — omit the icon entirely

Use color accents (border-top, background stripe) or numbered labels as visual differentiators instead.

## Design Constraints

- Simple vertical layouts — limit to 3–5 sections per page
- Consistent hierarchy and spacing using USWDS tokens
- Keep interactions predictable
- Do not create new UI patterns or custom components
- Do not write custom CSS that replicates what USWDS already provides
- Do not design anything that cannot be built with USWDS
