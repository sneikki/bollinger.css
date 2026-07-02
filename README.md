# `bollinger.css` — a universal editorial theme

A drop-in CSS theme for building any web page in a warm, editorial, champagne-inspired style: ivory backgrounds, deep burgundy accents, classical serif typography (Cormorant Garamond), and restrained luxury. Designed to stand apart from the generic dark-terminal aesthetic of most developer-made pages.

## Files

- `bollinger.css` — the entire theme. One file, no dependencies, no build step.
- `index.html` — live showcase / documentation of every component (itself built with the theme).
- `starter-template.html` — minimal skeleton to copy when starting a new page.

## Setup

Add two links to your `<head>`:

```html
<link rel="stylesheet" href="bollinger.css">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,300;1,400;1,500&family=Lato:wght@300;400;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

Optionally add `class="bollinger-texture"` to `<body>` for the embossed chevron background that echoes the Bollinger packaging.

The forced-dark-mode fix (for mobile webviews that auto-darken backgrounds) and an `overflow-x` guard are already baked into the base styles.

## Design tokens

Everything is driven by CSS custom properties on `:root`, so you can retheme by overriding a handful of variables. Key ones:

Surfaces are `--bg` (page), `--surface` (cards), `--bg-deep` (insets/tags). Ink runs from `--ink` (headings) through `--ink-soft`, `--ink-dim`, to `--ink-muted` (captions). Accents are `--burgundy` (primary) and `--gold` (secondary/ornaments). Type families are `--serif`, `--sans`, `--mono`.

## Component classes

Layout uses `.b-page` (readable measure, ~720px), `.b-wide` (~1060px for dashboards/galleries), and grid helpers `.b-grid` with `.b-grid-2/3/4/auto`.

Typography provides `.b-display` for hero titles, `.b-h1/h2/h3`, `.b-lead` and `.b-prose` for serif body (both support `em` for burgundy accent and `strong` for weight), `.b-eyebrow` for caps labels (add `.b-eyebrow--bar` for the gold tick), plus `.b-caption`, `.b-mono`, and `.b-muted`.

Structure components include `.b-section-title` (centered text bridging a hairline), `.b-section-head` (left-aligned with gold index numeral), and rules `.b-rule`, `.b-rule--gold`, `.b-rule--accent`.

Containers are `.b-card` (with `.b-card--accent` and `.b-card--hover` modifiers), `.b-panel` (gold corner ornaments, for hero/profile framing), and `.b-stat-card` (top-accent metric card with `--ok/--warn/--bad` variants).

Data display covers `.b-metrics` (impact-language stat tiles), `.b-table`, `.b-bars` (CSS bar chart that animates when `.is-visible` is toggled), `.b-timeline` with `.b-phase`, `.b-list` (em-dash bullets), and `.b-numbered` (gold serif numerals).

Code components are `.b-pre` (dark warm code block with `.c/.k/.s/.f` token spans), `.b-note` (italic annotation), and `.b-diff` (line-numbered diff viewer with `.add/.del/.ctx` rows).

Controls/UI: `.b-btn` (with `--ghost/--gold/--ok`), `.b-badge` (with `--gold/--outline`), `.b-tag`/`.b-tags`, `.b-pill` (severity, `--hi/--med/--lo`), and form elements `.b-range`, `.b-input`, `.b-select`, `.b-textarea`, `.b-label`.

The signature element is `.b-bleed` — a full-bleed burgundy block that extends to the viewport edges while its inner content respects the page width. It auto-inverts nested section titles, numbered lists, and rules. Pair with `.b-closing` for a serif-italic closing statement and gold signature line.

Animation helpers: `.b-fade` with `.b-fade-1`…`.b-fade-5` for staggered load-in, and `.b-reveal` (toggle `.is-visible` via IntersectionObserver) for scroll reveals. Both respect `prefers-reduced-motion`.

## Scroll-reveal snippet

```html
<script>
  const io = new IntersectionObserver((es) => {
    es.forEach(e => { if (e.isIntersecting) { e.target.classList.add('is-visible'); io.unobserve(e.target); } });
  }, { threshold: 0.15 });
  document.querySelectorAll('.b-reveal').forEach(el => io.observe(el));
</script>
```

## Philosophy

The theme assumes prose over chrome. Serif body text, generous whitespace, a single strong accent, and ornaments used sparingly. It reads like something printed, not something rendered — which is precisely why it stands out among pages that all reach for the same dark defaults.
