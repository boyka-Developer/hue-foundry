# Hue Foundry — brand palette generator

Give it a seed colour and it builds a five-colour brand palette: surface, soft, primary, deep and ink. Every colour is checked for contrast before you ship it.

Live demo: https://hue-foundry.pages.dev

## What it does

- Five harmony rules: analogous, complementary, triadic, split complement, tetradic, plus monochrome.
- Five tunings (balanced, vivid, muted, pastel, deep) that shift saturation and lightness together.
- Lock any swatch and shuffle the rest — the locked colour survives.
- Each swatch shows its contrast ratio against the text colour used on it and against white, with AA/AAA marks.
- A live preview of a small product card built from the palette, so you see the colours doing a job.
- Export as CSS custom properties, a Tailwind config, or JSON; copy to clipboard or download the file.

## Run it locally

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Structure

```
index.html   markup, styles, colour maths and UI
```

Contrast is calculated with the WCAG relative-luminance formula, not an approximation. No dependencies, no build step.

Built by [BOYKA](https://boyka-dev.pages.dev).
