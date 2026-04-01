# USWDS Fonts Reference
Source: https://designsystem.digital.gov/design-tokens/typesetting/font-family/

---

## Recommended Fonts

| Font | Type | Best for |
|------|------|---------|
| **Public Sans** | Sans-serif | UI, body text, headings — primary recommendation |
| **Source Sans Pro** | Sans-serif | Body text, forms |
| **Merriweather** | Serif | Long-form editorial content |
| **Roboto Mono** | Monospace | Code blocks, data tables |

---

## Font Stacks

```css
/* Public Sans (recommended) */
font-family: "Public Sans Web", -apple-system, BlinkMacSystemFont,
  "Segoe UI", Roboto, Helvetica, Arial, sans-serif;

/* Source Sans Pro */
font-family: "Source Sans Pro", "Helvetica Neue", Helvetica, Roboto,
  Arial, sans-serif;

/* Merriweather */
font-family: "Merriweather Web", "Georgia", "Cambria",
  "Times New Roman", Times, serif;

/* Roboto Mono */
font-family: "Roboto Mono Web", "Bitstream Vera Sans Mono",
  "Consolas", Courier, monospace;
```

---

## CDN / Self-Hosting

USWDS fonts ship with the `@uswds/uswds` npm package in `dist/fonts/`. When using the CDN approach (unpkg), fonts are included automatically.

For quick prototyping, Public Sans is also available via Google Fonts (weights 300, 400, 700).

---

## Rules for Designers

- Default to **Public Sans** for all new federal prototypes
- Use **Merriweather** only for long-form reading (reports, articles), not UI
- Use **Roboto Mono** for code snippets and data tables only
- Never mix more than 2 font families on a single page
- Minimum body text size is 16px regardless of font choice
