---
name: product-io-design-system
description: Apply the Product (IO Design System) brand — token-driven fintech UI, Factor IO type, single violet accent (#6f2ef4), 10 light/dark themes. Use when building any HTML/UI artifact for Product so color, type, spacing, radius and components match the registered system.
user-invocable: true
---

# Product — IO Design System skill

## What is inside

- `colors_and_type.css` — reusable tokens (color light+dark, type scale, spacing, radius, states) + base component classes (`.io-btn`, `.io-card`, `.io-input`, `.io-chip`, `.io-badge`).
- `DESIGN.md` — canonical rules (color, type, layout, voice, components, motion, anti-patterns).
- `brand.json` / `guide.md` — structured + human brand records.
- `preview/*.html` — focused review cards for color, type, spacing, radius, components, assets.
- `ui_kits/app/index.html` — an applied product surface composed from the tokens.
- `system/` — generated engine bundle (variables, themes, kits, artifacts).

## Source context

Measured from local code `/Users/avarentcov/io-design-system` (React 19 + React Aria Components + Tailwind v4, packages `@io/*`). Provenance in `context/local-code/io-design-system.md`. The brand accent is violet `#6f2ef4`; the type is Factor IO. (Earlier Inter / `#1677ff` values were Ant-Design placeholders — superseded.)

## When to use this skill

- Building landing pages, dashboards, app screens, decks, emails or forms for **Product**.
- You need on-brand color/type/spacing without re-deriving them.
- You need a light + dark (`data-theme="inverse"`) treatment that matches the money theme.

## How to use

1. `<link rel="stylesheet" href="colors_and_type.css">` (or inline it). All tokens are CSS custom properties under `:root`.
2. Read `DESIGN.md` for posture; follow the Do/Don't and anti-pattern lists.
3. Compose with the base classes or the patterns in `ui_kits/app/index.html`.
4. Reference `preview/` cards and `brand.html` for exact specimens.
5. Dark mode: set `data-theme="inverse"` on the root element.
6. Verify against `DESIGN.md` color/type rules before shipping.

## Design system highlights

- **One accent, used twice max per surface.** Brand Violet `#6f2ef4` (hover `#540ce4`, press `#580df1`); never a large wash or gradient.
- **Lavender page, white surface.** Page `#f5f5fa`, raised surfaces `#ffffff`; depth from the step, not heavy shadows.
- **Factor IO** display + body; **Menlo** for figures/code only. Default UI size 15/21.
- **Radius by role:** input 8, button 12, card 16, chip pill.
- **4px base unit, 8px rhythm.** Control heights 36 / 42 / 48.
- **Status colors carry meaning:** success `#379474`, warning `#e48600`, alert `#cf3f3f`.
