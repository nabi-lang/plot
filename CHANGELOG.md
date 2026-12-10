# Changelog

All notable changes to this package. Versions follow semver, independent of the Nabi toolchain.

## 0.2.0 (2026-12-10)

- Builds with the Nabi 0.2 series (`toolchain: "0.2"`). Projects on 0.1
  keep resolving the 0.1 releases.

## 0.1.1 (2026-11-29)

- The docs say equal figures give equal SVG bytes on one platform: the
  platform's math library can differ in the last bit, and that can move
  a tick or a rounded coordinate on another.

## 0.1.0 (2026-11-22)

First release.

- Declarative figures (`Figure`, `Axes`, layers) built with method chains;
  panels combine with `+` (overlay), `|` (side by side) and `/` (stacked).
- Layers: line, step, scatter, bars, histograms, areas, error bars, box and
  violin plots, heatmaps, contours, vector fields, text and annotations.
- Linear, log, symlog and date axes; extended-Wilkinson ticks and number
  formats; `$..$` math in labels.
- Published colormaps, Okabe-Ito and Tableau 10 cycles, light and dark
  themes from the docs site's tokens.
- Output to deterministic SVG, to PNG (own rasterizer, embedded Geist font,
  own encoder) and to the terminal; `RichDisplay` for the Jupyter kernel.
- The `table` feature: `plot::frame` plots `table::Table` columns by name.
- No C libraries and no system fonts: every target, wasm included. Needs
  Nabi 0.1 or later.
