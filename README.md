# Atlas of Deterministic Forms — Plate VII: The Butterfly

A single-page Quarto document styled as a plate from an imaginary 19th-century
scientific atlas. It presents the **Lorenz system** —

```
dx/dt = σ(y − x)
dy/dt = x(ρ − z) − y
dz/dt = xy − βz
```

— and renders its strange attractor (the "butterfly") in ggplot2 as a hairline
engraving on aged paper.

It is a design showcase of Quarto + R + CSS, not an analytical project. It is a
companion piece to `../edge-of-chaos` (the logistic map, dark editorial theme);
this one is the deliberate opposite — warm paper, ink serifs, atlas framing.

## Files

| File | Purpose |
| ---- | ------- |
| `index.qmd` | The document: frontispiece, prose, and the ggplot2 figure chunk (a hand-written RK4 integrator). |
| `styles.css` | The entire visual identity — vintage-atlas theme that hides all Quarto chrome. |
| `index.html` | Rendered, self-contained output (fonts/CSS/image embedded). |

## Build

```bash
quarto render index.qmd
```

Requires Quarto and R with `ggplot2`, `dplyr`, `showtext`, `sysfonts`, and
`ragg`. No ODE-solver dependency — the Lorenz system is integrated with a
fourth-order Runge–Kutta loop written in base R. The figure uses Google Fonts
(via `showtext`) so its typography matches the page; the first render needs
network access to fetch fonts. Output is `embed-resources: true`, so
`index.html` is a single portable file.

## How the "not a Quarto doc" look is achieved

- `format: html` with `theme: none` + a single custom `styles.css`.
- Raw HTML blocks (` ```{=html} `) for the frontispiece, equation specimen
  card, parameters table, plate frame, and colophon.
- CSS hides Quarto's sidebar, title block, and footer and neutralizes the
  Bootstrap grid so a custom `.wrap` container drives layout.
- A layered paper-grain background and an engraved double-rule `.plate` frame.
- The ggplot2 figure is themed with the same paper tokens and serif/mono fonts
  as the page; line weight is modulated by trajectory speed to mimic a burin.

## Important Disclaimer

**This project contains synthetic data and analysis created for demonstration
purposes only.**

The "atlas" and its plate are an artificial framing. All values are generated
programmatically from the Lorenz equations; no real-world data was used. This
page was produced with AI assistance to demonstrate Quarto's design
capabilities.
