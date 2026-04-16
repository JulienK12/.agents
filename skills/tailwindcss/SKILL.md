---
name: tailwindcss
description: Tailwind CSS v4 utility-first CSS framework. Use when styling web applications with utility classes, building responsive designs, or customizing design systems with CSS-first @theme configuration.
metadata:
  author: Hairyf
  version: "2026.2.2"
  source: Generated from https://github.com/tailwindlabs/tailwindcss.com, scripts located at https://github.com/hairyf/skills
tags:
  - tailwindcss
  - css
  - utility-first
  - responsive
  - dark-mode
  - v4
---

# Tailwind CSS v4

Utility-first CSS framework with CSS-first configuration. Compose designs using utility classes directly in markup. v4 uses `@theme` for design tokens, `@utility` for custom utilities, `@custom-variant` for custom variants — no `tailwind.config.js` required.

## v4 Directives (CSS-first config)

Essential directives — the most important v4-specific knowledge:

```css
@import "tailwindcss";

/* Design tokens → generates utilities like bg-brand-500, font-display */
@theme {
  --color-brand-500: oklch(0.65 0.2 250);
  --font-display: "Satoshi", "sans-serif";
  --breakpoint-3xl: 120rem;
}

/* Custom utilities — work with all variants */
@utility content-auto {
  content-visibility: auto;
}

/* Custom variants */
@custom-variant theme-midnight (&:where([data-theme="midnight"] *));

/* Explicit source paths for class detection */
@source "../node_modules/@acmecorp/ui-lib";

/* Load plugins */
@plugin "@tailwindcss/typography";

/* Reference stylesheet without including styles (Vue/Svelte SFC) */
@reference "tailwindcss";
```

For full directive reference: [features-functions-directives](references/features-functions-directives.md)

## Core References

| Topic | Description | Reference |
|-------|-------------|-----------|
| Installation | Vite, PostCSS, CLI, CDN setup | [core-installation](references/core-installation.md) |
| Utility Classes | Utility-first approach, class structure | [core-utility-classes](references/core-utility-classes.md) |
| Theme Variables | `@theme`, design tokens, namespaces | [core-theme](references/core-theme.md) |
| Responsive Design | Mobile-first breakpoints, container queries | [core-responsive](references/core-responsive.md) |
| Variants | State, pseudo-class, media query variants | [core-variants](references/core-variants.md) |
| Preflight | Base styles, extending or disabling | [core-preflight](references/core-preflight.md) |

## Layout

| Topic | Reference |
|-------|-----------|
| Display (flex, grid, block, hidden, sr-only, contents) | [layout-display](references/layout-display.md) |
| Flexbox (direction, justify, items, gap, grow, order) | [layout-flexbox](references/layout-flexbox.md) |
| Grid (cols, rows, gap, place-items, span, subgrid) | [layout-grid](references/layout-grid.md) |
| Columns (multi-column, masonry) | [layout-columns](references/layout-columns.md) |
| Position (static, relative, absolute, fixed, sticky) | [layout-position](references/layout-position.md) |
| Inset (top, right, bottom, left, inset) | [layout-inset](references/layout-inset.md) |
| Width / Height | [layout-width](references/layout-width.md), [layout-height](references/layout-height.md) |
| Min & Max Sizing | [layout-min-max-sizing](references/layout-min-max-sizing.md) |
| Margin (spacing, negative, logical, space-between) | [layout-margin](references/layout-margin.md) |
| Padding (spacing, logical properties) | [layout-padding](references/layout-padding.md) |
| Object Fit & Position | [layout-object-fit-position](references/layout-object-fit-position.md) |
| Tables (border-collapse, auto, fixed) | [layout-tables](references/layout-tables.md) |

## Typography, Visual, Effects

| Topic | Reference |
|-------|-----------|
| Font & Text (size, weight, color, decoration, truncate) | [typography-font-text](references/typography-font-text.md) |
| List Style (type, position) | [typography-list-style](references/typography-list-style.md) |
| Background (color, gradient, image) | [visual-background](references/visual-background.md) |
| Border (width, color, radius, divide, ring) | [visual-border](references/visual-border.md) |
| Effects (shadow, opacity, blend, filter) | [visual-effects](references/visual-effects.md) |
| SVG (fill, stroke) | [visual-svg](references/visual-svg.md) |
| Transforms (translate, rotate, scale, skew, GPU) | [transforms](references/transforms.md) |
| Transition & Animation | [effects-transition-animation](references/effects-transition-animation.md) |
| Visibility & Interactivity (cursor, pointer-events, z-index) | [effects-visibility-interactivity](references/effects-visibility-interactivity.md) |
| Form Controls (accent-color, appearance, caret) | [effects-form-controls](references/effects-form-controls.md) |
| Scroll Snap | [effects-scroll-snap](references/effects-scroll-snap.md) |

## Features

| Topic | Reference |
|-------|-----------|
| Dark Mode (dark variant, strategies) | [features-dark-mode](references/features-dark-mode.md) |
| Custom Styles (arbitrary values, `@utility`, `@custom-variant`) | [features-custom-styles](references/features-custom-styles.md) |
| Functions & Directives (`@theme`, `@source`, `@reference`, `@plugin`) | [features-functions-directives](references/features-functions-directives.md) |
| Content Detection (scanning, `@source`, safelisting) | [features-content-detection](references/features-content-detection.md) |
| Upgrade v3 → v4 (breaking changes, renamed utilities) | [features-upgrade](references/features-upgrade.md) |
| Utility Patterns (duplication, conflicts, important, prefix) | [best-practices-utility-patterns](references/best-practices-utility-patterns.md) |

## Key Recommendations

- **CSS-first configuration** — use `@theme`, `@utility`, `@custom-variant` instead of `tailwind.config.js`
- **Complete class names only** — never construct classes dynamically (`bg-${color}-500`)
- **Mobile-first** — unprefixed = all screens, `sm:` = 640px+, not "small screens"
- **Stack variants** — `dark:md:hover:bg-blue-600` for complex conditional styling
- **`@reference` in SFC** — use in Vue/Svelte `<style>` blocks to access utilities without duplicating CSS
- **`@source`** — register external library paths or safelist classes with `@source inline()`
