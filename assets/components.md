# USWDS Components Reference
Source: https://designsystem.digital.gov/components/overview/

---

## Core Layout Components

### Grid / Layout
```html
<div class="grid-container">
  <div class="grid-row grid-gap">
    <div class="grid-col-12 tablet:grid-col-8">Main content</div>
    <div class="grid-col-12 tablet:grid-col-4">Sidebar</div>
  </div>
</div>
```
- `.grid-container` — max-width centered container (1024px desktop)
- `.grid-row` — flex row
- `.grid-col-[1–12]` — column span
- `.tablet:grid-col-*` — responsive column (640px+)
- `.desktop:grid-col-*` — responsive column (1024px+)
- `.grid-gap` — default gutter spacing

---

## Navigation Components

### Header
Variants: `usa-header--basic`, `usa-header--extended`
```html
<header class="usa-header usa-header--basic">
  <div class="usa-nav-container">
    <div class="usa-navbar">
      <div class="usa-logo"><em class="usa-logo__text">Agency Name</em></div>
      <button class="usa-menu-btn">Menu</button>
    </div>
    <nav class="usa-nav">
      <ul class="usa-nav__primary">
        <li class="usa-nav__primary-item">
          <a class="usa-nav__link" href="#">Nav Item</a>
        </li>
      </ul>
    </nav>
  </div>
</header>
```

### Banner (USA Gov banner — required on federal sites)

This is the full, production-ready banner. Always use this complete markup.

```html
<section class="usa-banner" aria-label="Official website of the United States government">
  <div class="usa-accordion">
    <header class="usa-banner__header">
      <div class="usa-banner__inner">
        <div class="grid-col-auto">
          <img aria-hidden="true" class="usa-banner__header-flag"
               src="https://unpkg.com/@uswds/uswds@3.13.0/dist/img/us_flag_small.png" alt="U.S. flag">
        </div>
        <div class="grid-col-fill tablet:grid-col-auto" aria-hidden="true">
          <p class="usa-banner__header-text">An official website of the United States government</p>
          <p class="usa-banner__header-action">Here's how you know</p>
        </div>
        <button type="button" class="usa-accordion__button usa-banner__button"
                aria-expanded="false" aria-controls="gov-banner-default">
          <span class="usa-banner__button-text">Here's how you know</span>
        </button>
      </div>
    </header>
    <div class="usa-banner__content usa-accordion__content" id="gov-banner-default" hidden>
      <div class="grid-row grid-gap-lg">
        <div class="usa-banner__guidance tablet:grid-col-6">
          <img class="usa-banner__icon usa-media-block__img"
               src="https://unpkg.com/@uswds/uswds@3.13.0/dist/img/icon-dot-gov.svg"
               role="img" alt="Dot gov" aria-hidden="true">
          <div class="usa-media-block__body">
            <p><strong>Official websites use .gov</strong><br>
            A <strong>.gov</strong> website belongs to an official government organization in the United States.</p>
          </div>
        </div>
        <div class="usa-banner__guidance tablet:grid-col-6">
          <img class="usa-banner__icon usa-media-block__img"
               src="https://unpkg.com/@uswds/uswds@3.13.0/dist/img/icon-https.svg"
               role="img" alt="Https" aria-hidden="true">
          <div class="usa-media-block__body">
            <p><strong>Secure .gov websites use HTTPS</strong><br>
            A <strong>lock</strong> or <strong>https://</strong> means you've safely connected to the .gov website.</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>
```

### Footer
```html
<footer class="usa-footer usa-footer--slim">
  <div class="grid-container usa-footer__return-to-top">
    <a href="#">Return to top</a>
  </div>
  <div class="usa-footer__primary-section">
    <div class="grid-container">
      <div class="grid-row grid-gap">
        <div class="grid-col-12 tablet:grid-col-4">
          <nav class="usa-footer__nav" aria-label="Footer navigation">
            <ul class="grid-row usa-list usa-list--unstyled">
              <li class="grid-col-12 tablet:grid-col-6 usa-footer__primary-content">
                <a class="usa-footer__primary-link" href="#">About</a>
              </li>
              <li class="grid-col-12 tablet:grid-col-6 usa-footer__primary-content">
                <a class="usa-footer__primary-link" href="#">Contact</a>
              </li>
              <li class="grid-col-12 tablet:grid-col-6 usa-footer__primary-content">
                <a class="usa-footer__primary-link" href="#">Accessibility</a>
              </li>
              <li class="grid-col-12 tablet:grid-col-6 usa-footer__primary-content">
                <a class="usa-footer__primary-link" href="#">Privacy policy</a>
              </li>
            </ul>
          </nav>
        </div>
      </div>
    </div>
  </div>
  <div class="usa-footer__secondary-section">
    <div class="grid-container">
      <p class="font-body-3xs text-base">An official website of the United States government</p>
    </div>
  </div>
</footer>
```
Variants: `usa-footer--big`, `usa-footer--slim`

---

## Form Components

### Form + Input + Label
```html
<form class="usa-form">
  <label class="usa-label" for="input-id">Field label</label>
  <input class="usa-input" id="input-id" name="input" type="text">
</form>
```

### Select
```html
<label class="usa-label" for="select">Select option</label>
<select class="usa-select" id="select" name="select">
  <option value="">- Select -</option>
  <option value="option1">Option 1</option>
</select>
```

### Checkbox
```html
<fieldset class="usa-fieldset">
  <legend class="usa-legend">Legend</legend>
  <div class="usa-checkbox">
    <input class="usa-checkbox__input" id="check" type="checkbox" name="check">
    <label class="usa-checkbox__label" for="check">Option label</label>
  </div>
</fieldset>
```

### Radio Buttons
```html
<fieldset class="usa-fieldset">
  <legend class="usa-legend">Legend</legend>
  <div class="usa-radio">
    <input class="usa-radio__input" id="radio-1" type="radio" name="radio" value="a">
    <label class="usa-radio__label" for="radio-1">Option A</label>
  </div>
</fieldset>
```

### Validation / Error
```html
<label class="usa-label usa-label--error" for="input-error">Field label</label>
<span class="usa-error-message">Error message here</span>
<input class="usa-input usa-input--error" id="input-error" type="text">
```

---

## Action Components

### Button
```html
<!-- Primary -->
<button class="usa-button" type="button">Primary action</button>

<!-- Secondary -->
<button class="usa-button usa-button--secondary" type="button">Secondary</button>

<!-- Outline -->
<button class="usa-button usa-button--outline" type="button">Outline</button>

<!-- Big -->
<button class="usa-button usa-button--big" type="button">Big CTA</button>

<!-- Unstyled (link-style) -->
<button class="usa-button usa-button--unstyled" type="button">Link button</button>
```
Rules: Always set `type` attribute. Use sentence case. Lead with an action verb.

---

## Feedback Components

### Alert
```html
<!-- Info -->
<div class="usa-alert usa-alert--info">
  <div class="usa-alert__body">
    <h4 class="usa-alert__heading">Information heading</h4>
    <p class="usa-alert__text">Message text here.</p>
  </div>
</div>
```
Variants: `usa-alert--info`, `usa-alert--success`, `usa-alert--warning`, `usa-alert--error`, `usa-alert--emergency`
Modifiers: `usa-alert--slim`, `usa-alert--no-icon`

> Add `role="alert"` to error and emergency alerts for accessibility.

### Site Alert (page-level)
```html
<div class="usa-site-alert usa-site-alert--emergency" role="alert">
  <div class="usa-alert">
    <div class="usa-alert__body">
      <h3 class="usa-alert__heading">Emergency notice</h3>
      <p class="usa-alert__text">Critical message here.</p>
    </div>
  </div>
</div>
```

---

## Content Components

### Card
```html
<ul class="usa-card-group">
  <li class="usa-card tablet:grid-col-4">
    <div class="usa-card__container">
      <header class="usa-card__header">
        <h2 class="usa-card__heading">Card Title</h2>
      </header>
      <div class="usa-card__body">
        <p>Card description text.</p>
      </div>
      <div class="usa-card__footer">
        <button class="usa-button" type="button">Action</button>
      </div>
    </div>
  </li>
</ul>
```

### Accordion
```html
<div class="usa-accordion">
  <h4 class="usa-accordion__heading">
    <button class="usa-accordion__button" aria-expanded="false" aria-controls="acc-1">
      Accordion item
    </button>
  </h4>
  <div id="acc-1" class="usa-accordion__content usa-prose" hidden>
    <p>Content here.</p>
  </div>
</div>
```

### Summary Box
```html
<div class="usa-summary-box">
  <div class="usa-summary-box__body">
    <h3 class="usa-summary-box__heading">What you'll need</h3>
    <div class="usa-summary-box__text">
      <ul class="usa-list">
        <li>Item one</li>
        <li>Item two</li>
      </ul>
    </div>
  </div>
</div>
```

### Process List (step-by-step instructions)
```html
<ol class="usa-process-list">
  <li class="usa-process-list__item">
    <h4 class="usa-process-list__heading">Step one heading</h4>
    <p>Step description.</p>
  </li>
</ol>
```

---

## Typography Utilities

```html
<!-- Prose (long-form text styling) -->
<div class="usa-prose">
  <h1>Heading</h1>
  <p>Body text with proper line-height and spacing.</p>
  <ul><li>List item</li></ul>
</div>

<!-- Links -->
<a class="usa-link" href="#">Standard link</a>
<a class="usa-link usa-link--external" href="#">External link</a>
```

---

## Full Component List (47 total)

Accordion, Alert, Banner, Breadcrumb, Button, Button group, Card, Character count, Checkbox, Collection, Combo box, Data visualizations, Date picker, Date range picker, File input, Footer, Form, Header, Icon, Icon list, Identifier, In-page navigation, Input mask, Input prefix/suffix, Language selector, Link, List, Memorable date, Modal, Pagination, Process list, Prose, Radio buttons, Range slider, Search, Select, Side navigation, Site alert, Step indicator, Summary box, Table, Tag, Text input, Time picker, Tooltip, Typography, Validation

Full docs: https://designsystem.digital.gov/components/overview/
