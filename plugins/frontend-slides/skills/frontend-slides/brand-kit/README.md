# Brand Kit

This folder lets the **frontend-slides** skill keep all of its design
**principles** — the anti-"AI slop" taste, the fixed 1920×1080 stage, the
density modes, the animation craft — while building every deck from **your own
fonts, colors, backgrounds, and layouts**.

The skill provides the *how* (good typography, hierarchy, motion, fitting). You
provide the *what* (the actual brand). Nothing here invents a competing
aesthetic on top of yours.

## Two ways to supply your brand (use either or both)

### 1. Specs — edit [`brand.md`](brand.md)
Fill in the fields you care about (fonts, hex colors, background treatment,
layout positions, logo, voice). Delete what you don't. Set `active: true` at the
top to turn the kit on. Anything left blank is filled by the skill's own taste.

### 2. Files — drop assets into [`assets/`](assets/)
```
assets/
  fonts/         your .woff2 / .woff / .ttf / .otf  → @font-face, embedded in the deck
  backgrounds/   your .jpg / .png / .svg / .webp    → base64-embedded or shipped alongside
  logos/         your logo .svg / .png              → placed per brand.md > logo.placement
```
Reference each file by name in `brand.md` (e.g. `fonts.display.file: "ClashDisplay.woff2"`).

You can also drop a raw [`brand.css`](brand.css) here — `:root` variables and
`@font-face` rules that get included **verbatim** in every deck. Use this when
you already have brand CSS and don't want to re-describe it as specs.

## Precedence

1. **Files** in `assets/` win for that specific asset (a real font file beats a
   font name; a background image beats a CSS gradient).
2. **`brand.css`** is included verbatim and overrides matching tokens from `brand.md`.
3. **`brand.md`** specs fill everything you defined.
4. **Skill principles** fill every gap you left — tastefully, never with generic defaults.

## How the skill uses it

- **`active: false`** (default) → the skill behaves exactly as upstream: 3-style
  visual discovery from the built-in presets / bold templates.
- **`active: true`, `mode: "default"`** → your brand becomes the preferred
  direction. Instead of three unrelated styles, the skill previews your brand
  (e.g. title + content + a second layout) and confirms, keeping the built-in
  library available only if you ask for something different.
- **`active: true`, `mode: "only"`** → every deck is built in your brand. Built-in
  presets/templates are used only as *principle references*, never as the look.

## Self-contained output

Decks are still single, zero-dependency HTML files. Local fonts and background
images from `assets/` are base64-embedded by default so the file stays portable.
If your assets are large, the skill will offer to ship them in a folder next to
the HTML instead.
