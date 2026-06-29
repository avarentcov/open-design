# Product — IO Design System

Token-driven, multi-theme fintech UI system. A reusable Open Design package: tokens, typography, components, light + dark kits, previews and provenance — enough to drive a new polished HTML deliverable without re-asking.

## Product Overview

IO Design System is the in-house system behind a family of fintech surfaces — **money** (consumer banking), **kassa** (checkout), **internal** tools, and **banking-as-a-service**. Primary surfaces: account/balance dashboards, payment & transfer flows, card management, transaction history, and embedded BaaS widgets.

Core capabilities: the system **provides** token-driven theming — every value traces to a Figma variable, compiled to CSS `@theme` and consumed by React Aria Components, so a brand or theme change is a single-source edit. It **supports** 10 runtime themes (money / kassa / internal / baas-heavy / baas-light × default + inverse) switched via `<html data-theme="…">`, and **includes** 26 accessible styled components plus 1083 icons. Type is **Factor IO** (4 weights, 23 text styles, preserved under `fonts/`); the brand accent is a single decisive **violet `#6f2ef4`**, designed to be used sparingly.

## Source

- Local code: `/Users/avarentcov/io-design-system` (`@io/tokens`, `@io/ui`, `@io/styles`, `@io/icons`, `@io/brand`).
- Evidence note: [`context/local-code/io-design-system.md`](context/local-code/io-design-system.md).
- The earlier provisional palette (Inter / `#1677ff`) was an Ant-Design default from a pass that could not read the folder; this package is corrected against the compiled `@io/tokens` output (money-default + money-inverse).

## Package contents

| Path | What it is |
| --- | --- |
| `DESIGN.md` | Canonical design rules — color, type, layout, voice, components, motion, anti-patterns. |
| `SKILL.md` | Agent-facing usage instructions. |
| `brand.json` | Structured brand record (drives `brand.html`). |
| `guide.md` | Short human brand guide. |
| `colors_and_type.css` | Reusable tokens (color light+dark, type scale, spacing, radius, states) + component classes. |
| `fonts/` | Preserved Factor IO OTFs — `fonts/FactorIO-Light.otf`, `fonts/FactorIO-Regular.otf`, `fonts/FactorIO-Medium.otf`, `fonts/FactorIO-Bold.otf` — bound via `@font-face` in `colors_and_type.css`. |
| `context/local-code/` | Source evidence note + preserved snapshot files (`files/tokens.index.css`, `themes.json`, `fonts.css`, `README.md`). |
| `brand.html` | Rendered brand kit page. |
| `preview/` | Focused review cards (see manifest below). |
| `ui_kits/app/` | Applied interface example (`index.html` + `README.md`). |
| `system/` | Generated engine bundle — `variables.css`, `theme.json`, `tokens.*.json`, `kit.html`, `kit.dark.html`, `artifacts/*`. |
| `context/` | Source notes + local-code evidence. |

## Preview Manifest

- `preview/colors-primary.html` — brand violet, accent states, accent-secondary.
- `preview/colors-themes.html` — light (money-default) vs dark (money-inverse) + status colors.
- `preview/typography-specimens.html` — Factor IO title + body + mono specimens.
- `preview/spacing-tokens.html` — the 4px-based spacing scale.
- `preview/radius-tokens.html` — radius scale + per-component radii.
- `preview/components-buttons.html` — buttons, inputs, chips, badges in real states.
- `preview/brand-assets.html` — typeface + palette swatches and asset provenance.

## Reuse workflow

1. **Load** `colors_and_type.css` — `<link>` it or copy it into the first `<style>` to get every token + base component class (`fonts/` is bound via `@font-face` here).
2. **Open** `DESIGN.md` and review the posture rules (one accent per surface, lavender page / white surface, radius-by-role) before building.
3. **Copy** component shapes from `ui_kits/app/index.html` and inspect the `preview/components-*` and other `preview/` cards.
4. For dark mode add `data-theme="inverse"` on `:root`.
5. Factor IO ships via the preserved `fonts/` OTFs; the stack falls back gracefully otherwise.

## Provenance

Formalized by Open Design from candidate e2218fbf-0907-4c24-b733-97731b811bf6.
