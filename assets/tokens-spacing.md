# USWDS Spacing Tokens Reference
Source: https://designsystem.digital.gov/design-tokens/spacing-units/

---

## How spacing works

The USWDS spacing system is based on multiples of **8px**. Token values are unitless numbers or named strings. In code they output as `rem`.

Base unit: **1 = 8px**

---

## Spacing Scale

| Token | Pixels | Common use |
|-------|--------|-----------|
| `1px` | 1px | Fine borders, hairlines |
| `2px` | 2px | Thin borders |
| `0.5` / `'05'` | 4px | Tight internal padding |
| `1` | 8px | Small gaps, icon spacing |
| `1.5` / `'105'` | 12px | Compact padding |
| `2` | 16px | Default padding, small margins |
| `2.5` / `'205'` | 20px | — |
| `3` | 24px | Section padding, card padding |
| `4` | 32px | Medium spacing between elements |
| `5` | 40px | Large padding |
| `6` | 48px | Section gaps |
| `7` | 56px | — |
| `8` | 64px | Large section gaps |
| `9` | 72px | — |
| `10` | 80px | Hero padding |
| `15` | 120px | — |

## Named Breakpoint Tokens

| Token | Pixels | Use for |
|-------|--------|---------|
| `'card'` | 160px | Card min-widths |
| `'card-lg'` | 240px | Large card widths |
| `'mobile'` | 320px | Mobile viewport reference |
| `'mobile-lg'` | 480px | Large mobile breakpoint |
| `'tablet'` | 640px | Tablet breakpoint |
| `'tablet-lg'` | 880px | Large tablet breakpoint |
| `'desktop'` | 1024px | Desktop breakpoint |
| `'desktop-lg'` | 1200px | Large desktop |
| `'widescreen'` | 1400px | Widescreen max-width |

---

## Usage in Code

```html
<!-- Utility classes -->
<div class="padding-2">...</div>
<div class="margin-bottom-4">...</div>
<div class="padding-x-3 padding-y-2">...</div>
```

---

## Rules for Designers

- Use tokens from the scale — no arbitrary pixel values
- Default body padding: `2` (16px) on mobile, `4` (32px) on desktop
- Default section padding: `5`–`8` (40px–64px)
- Use named breakpoint tokens (`tablet`, `desktop`) for responsive rules
- Negative spacing tokens are available for fine-tuning overlaps
