# Constellate

> The sky, mapped for one exact moment.

Constellate is a single-page marketing site for an AI celestial-cartography
product. Visitors give a date, time, and place; the product plots the real
sky above that moment and turns it into a printable star chart. This repo
contains the front-end landing experience — a self-contained, animated,
single-file HTML site with no build step and no external framework.

## Live demo

Open `constellate.html` directly in a browser — it has no dependencies to
install and no server to run.

## Features

- **Animated starfield background** — a full-screen `<canvas>` with
  flickering stars, parallax on mouse move, and occasional shooting stars
  (disabled automatically for `prefers-reduced-motion`).
- **Procedural astrolabe / star-chart generator** — a seeded pseudo-random
  generator (`mulberry32`) draws a unique constellation of points and lines
  inside a radial astrolabe SVG, reused for the hero graphic and each Atlas
  card.
- **Four-screen app-like navigation** — Home, Atlas, Ritual, and Begin,
  switched via a fixed dot-navigation rail with a "warp" flash transition
  between screens (no page reloads, no router).
- **Animated stat counters** — eased count-up animations for headline
  numbers (skies charted, countries reached, average chart time).
- **The Atlas** — a gallery of example charts, each with a procedurally
  generated star pattern, name, location/time, and mood tags.
- **The Ritual** — a three-step "how it works" explainer with an
  animated connecting line and a pull-quote.
- **Begin / chart form** — a demo intake form (name, date of birth, place)
  that generates a randomized, typewriter-animated reading client-side.

## Tech stack

- Plain HTML5, CSS3, and vanilla JavaScript (ES6) — no frameworks, no
  bundler, no build tooling.
- Google Fonts: **Cormorant Garamond** (serif headings), **Work Sans**
  (body), **Space Mono** (labels/mono UI text), loaded via `<link>` in
  `<head>`. Requires network access to `fonts.googleapis.com` /
  `fonts.gstatic.com`; without it, the browser falls back to system fonts.
- All graphics are inline SVG or `<canvas>` — no image assets.

## Project structure

```
constellate.html   — entire site: markup, styles, and script in one file
```

Everything lives in one file by design: styles are in a single `<style>`
block, all four screens are `<section class="page">` elements inside
`<main>`, and behavior lives in one `<script>` block at the end of the
file.

## Key sections of the code

| Concern | Where |
|---|---|
| Design tokens (colors, easing) | `:root` CSS custom properties |
| Starfield animation | `#stars` canvas + `draw()` loop |
| Star-chart generator | `buildAstrolabe()` / `mulberry32()` |
| Screen navigation + transitions | `goTo()`, `.dotnav-item`, `.warp-overlay` |
| Stat counters | `animateCount()` |
| Demo chart reading | `runReading()` / `generateBtn` |

## Browser support

Targets evergreen desktop and mobile browsers (modern CSS Grid, `clamp()`,
`aspect-ratio`, Canvas 2D, `IntersectionObserver`-free scroll-less nav).
Respects `prefers-reduced-motion` by disabling shooting stars and the
mouse-tilt/parallax effects.

## Notes

- This is front-end only: the "Generate my chart" button and the stat
  counters use hard-coded/randomized demo data — there is no backend or
  real astronomical calculation wired up.
- Content (copy, example chart names, testimonial) is placeholder/demo
  content for the landing page.
