# Mojo Design System · Starter

The shared **brand + component layer** behind the MonkeyBars tools. Copy this to start any new tool — client-facing or internal — so everything stays visually consistent instead of drifting.

It's a single self-contained `index.html` that doubles as a **live style guide**: open it and you see the tokens, type roles, buttons/pills/chips, the card grid, and the click-into detail modal with score bars — all rendered from one small demo data model.

## Run it

```bash
open index.html
```

Needs network for placeholder images (pravatar) and Google Fonts.

## The three layers (steal each one differently)

1. **Brand layer** — `:root` tokens + fonts + base classes (`.display`, `.kicker`, shell). *Take verbatim, every tool.* This is what makes anything feel MonkeyBars.
2. **Component layer** — cards (`.tmini`/`.tgrid`), detail modal (`.tcard`/`.tmodal`), score bars (`barsHTML`), pills (`.tplat`), chips (`.chip`), buttons (`.btn`), toast. *Take the CSS **plus** its render function **plus** the data fields it reads.* Rename labels for your domain.
3. **Product layer** — your actual screens and flows. *Build fresh; reuse the patterns, not the code:* one data model → many views · compact card → rich detail · real data only · no build step.

Every block is labelled in the CSS with a `═══ 1 · BRAND` / `═══ 2 · COMPONENT` banner so you know which layer it belongs to.

## Starting a new tool from this

1. Copy `index.html` into your new tool's folder.
2. Delete the `<section id="style-guide">` and its two renderers (`renderSwatches`, `renderDemoGrid`) — everything else stays.
3. Rename the shell: brand text, nav tabs, header actions.
4. Replace the `ITEMS` demo array with your real data model — it's the single source of truth; cards, detail, and bars all read from it.
5. Build your product screens using the components that already exist.

## Reuse strategy

Don't fork a *product* repo (e.g. `Monkeybars-Client-Linkedin`) to start an internal tool — you'd inherit product code you don't want. Fork / "Use this template" **from this repo** instead, so each tool is an instance of the same base. Existing instances:

- `Monkeybars-Client-Linkedin` — client-facing LinkedIn roster tool
- `mojo-creator-tool` — internal creator sourcing + staffing tool

## Components at a glance

| Component | Class / fn | Reads |
|---|---|---|
| Card grid | `.tgrid` / `cardHTML()` | `name, handle, img, score, end, tags[]` |
| Detail modal | `.tcard` / `detailHTML()` | above + `meta, note, bars[]` |
| Score bars | `.tcard-bars` / `barsHTML([{lab,val,col}])` | `val` 0–100 |
| Pills / chips | `.tplat` / `.chip` | — |
| Buttons | `.btn` (`-primary`/`-ghost`/`.soft`) | — |
| Toast | `.toast` / `toast(msg)` | — |
