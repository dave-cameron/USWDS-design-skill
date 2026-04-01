# USWDS Typography Tokens Reference
Sources:
- https://designsystem.digital.gov/design-tokens/typesetting/font-size/
- https://designsystem.digital.gov/design-tokens/typesetting/font-weight/

---

## Font Sizes (Theme Tokens)

| Token | Pixels | Use for |
|-------|--------|---------|
| `'3xs'` | 13px | Fine print, legal text |
| `'2xs'` | 14px | Small labels, captions |
| `'xs'` | 15px | Helper text, meta |
| `'sm'` | 16px | Body text default |
| `'md'` | 17px | Slightly larger body |
| `'lg'` | 22px | Lead paragraphs, intro |
| `'xl'` | 32px | h2, section headings |
| `'2xl'` | 40px | h1, page titles |
| `'3xl'` | 48px | Hero headings |

---

## Font Weights

| Token | Value | Use for |
|-------|-------|---------|
| `'light'` | 300 | Subtle text, large display |
| `'normal'` | 400 | Body text |
| `'bold'` | 700 | Headings, CTAs, emphasis |

Use only `light`, `normal`, `bold` — other weights are disabled by default.

---

## Recommended Type Scale

| Element | Size token | Weight | Notes |
|---------|-----------|--------|-------|
| Page title / h1 | `'2xl'` (40px) | `bold` | One per page |
| Section heading / h2 | `'xl'` (32px) | `bold` | — |
| Subsection / h3 | `'lg'` (22px) | `bold` | — |
| Lead paragraph | `'lg'` (22px) | `normal` | First paragraph only |
| Body text | `'sm'` (16px) | `normal` | Default |
| Label / UI text | `'xs'` (15px) | `normal` | Form labels, nav |
| Caption / helper | `'2xs'` (14px) | `normal` | Below inputs, footnotes |
| Legal / fine print | `'3xs'` (13px) | `normal` | Footer disclaimers |

---

## Usage in Code

```html
<!-- Utility classes -->
<p class="font-body-sm">Body text</p>
<h1 class="font-heading-2xl text-bold">Page Title</h1>
<p class="font-body-lg">Lead paragraph</p>
```

---

## Rules for Designers

- Use `'sm'` (16px) as the minimum body text size — never smaller for body copy
- Limit a page to 3–4 distinct type sizes for visual hierarchy
- Pair `bold` weight with larger sizes for headings; use `normal` for body
- All sizes output in `rem` — they scale with user browser settings (accessibility)
