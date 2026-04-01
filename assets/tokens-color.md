# USWDS Color Tokens Reference
Source: https://designsystem.digital.gov/design-tokens/color/

---

## How the color system works

USWDS colors are organized in two layers:
- **System tokens** — the full palette (e.g., `blue-60v`, `gray-5`)
- **Theme tokens** — role-based aliases you use in designs (e.g., `primary`, `base-dark`)

Always use **theme tokens** in your designs, not system tokens directly.

---

## Theme Color Tokens

### Base (neutral/text/backgrounds)

| Token | Hex | Use for |
|-------|-----|---------|
| `base-lightest` | `#f0f0f0` | Page backgrounds |
| `base-lighter` | `#dfe1e2` | Section backgrounds |
| `base-light` | `#a9aeb1` | Borders, disabled states |
| `base` | `#71767a` | Secondary text |
| `base-dark` | `#565c65` | Subdued text |
| `base-darker` | `#3d4551` | Dark UI elements |
| `base-darkest` | `#1b1b1b` | Headings |
| `ink` | `#1b1b1b` | Body text |

### Primary (main brand color — blue)

| Token | Hex | Use for |
|-------|-----|---------|
| `primary-lighter` | `#d9e8f6` | Light tints, highlights |
| `primary-light` | `#73b3e7` | Hover states, accents |
| `primary` | `#005ea2` | Primary buttons, links |
| `primary-vivid` | `#0050d8` | High-emphasis CTAs |
| `primary-dark` | `#1a4480` | Active states |
| `primary-darker` | `#162e51` | Dark headers, footer |

### Secondary (red)

| Token | Hex | Use for |
|-------|-----|---------|
| `secondary-lighter` | `#f3e1e4` | Error backgrounds |
| `secondary-light` | `#f2938c` | Error tints |
| `secondary` | `#d83933` | Secondary actions |
| `secondary-vivid` | `#e41d3d` | High-emphasis secondary |
| `secondary-dark` | `#b50909` | Error states |
| `secondary-darker` | `#8b0a03` | Dark error states |

### Accent Cool (cyan/blue)

| Token | Hex |
|-------|-----|
| `accent-cool-lighter` | `#e1f3f8` |
| `accent-cool-light` | `#97d4ea` |
| `accent-cool` | `#00bde3` |
| `accent-cool-dark` | `#28a0cb` |
| `accent-cool-darker` | `#07648d` |

### Accent Warm (orange)

| Token | Hex |
|-------|-----|
| `accent-warm-lighter` | `#f2e4d4` |
| `accent-warm-light` | `#ffbc78` |
| `accent-warm` | `#fa9441` |
| `accent-warm-dark` | `#c05600` |
| `accent-warm-darker` | `#775540` |

---

## Usage in Code

```html
<!-- Utility classes -->
<div class="bg-primary text-white">...</div>
<p class="text-base-dark">...</p>
<div class="border-base-light">...</div>
```

---

## Rules for Designers

- Use `primary` for main CTAs and interactive elements
- Use `ink` for body text
- Use `base-lightest` or `base-lighter` for alternating section backgrounds
- Never use raw hex values — always reference a token
- Verify color contrast meets WCAG 2.1 AA (4.5:1 for text, 3:1 for UI elements)
