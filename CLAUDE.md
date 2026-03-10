# Axel Flight Deals App

## Tech Stack
- Vite + React + Tailwind CSS v4 (uses `@theme` in index.css, NOT tailwind.config.js)
- Fonts: Inter (headings, prices), Lato (labels, secondary) — loaded via Google Fonts in index.html

## Critical: Tailwind v4 CSS Cascade Layers
- Tailwind v4 puts all utilities inside `@layer utilities`
- **NEVER add unlayered `*` resets** (e.g. `* { margin: 0; padding: 0; }`) in index.css
- Unlayered styles ALWAYS beat `@layer` styles regardless of specificity — this silently breaks every padding/margin/spacing utility
- Tailwind's preflight (`@layer base`) already includes the box-model reset
- If spacing looks broken, check index.css for unlayered global resets first

## Tailwind v4: `leading-normal` vs `leading-[normal]`
- `leading-normal` = Tailwind theme variable `--leading-normal: 1.5` (line-height: 1.5×)
- `leading-[normal]` = CSS `line-height: normal` (~1.2× depending on font)
- These are NOT the same. Figma's "Auto" line-height maps to CSS `normal`, but use the one that matches the intended design density.

## Figma Integration
- Figma file: `9pbBXxSus03lQbq9ErSCmO` ("Axel One")
- Use `get_metadata` for exact spacing values (padding, gap, positions) — it returns raw node positions
- `get_design_context` generates reference code but **drops auto-layout padding and itemSpacing** — always cross-reference with `get_metadata`
- Capture tool (`generate_figma_design`): bakes CSS into fixed pixel sizes, loses auto-layout properties. Useful as visual reference only.

## Design Language
- Dark theme, 393×852 mobile frame, rounded-[30px]
- Color tokens: bg, bg-2, card-bg, text-1, text-2, green, orange
- Component naming: `ComponentName_claude` (file and export name)

## Spacing (from Figma metadata, node 5079:6386)
- **16px**: section-to-section gap (header→cards, card→card)
- **8px**: between rows within a card
- **4px**: header text line pairs
- Card padding: `px-[16px] py-[12px]`, border-radius `rounded-[8px]`
- CTA: absolute `top-[711px]`, `px-[8px] py-[14px]`, `rounded-[30px]`
