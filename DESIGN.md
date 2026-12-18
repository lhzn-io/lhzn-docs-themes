---
version: alpha
name: Long Horizon Observatory
description: >-
  The shared visual system for Long Horizon Observatory websites, documentation and instruments:
  two themes (Day "gilded china", Night "chart room"), status colors, plot series, field scales,
  a chart palette for basemaps, and type.
colors:
  primary: "#decf03"
  light:
    bg: "#faf7f0"
    panel: "#f2ece0"
    ink: "#1c2a48"
    ink-soft: "#24345a"
    dim: "#56657f"
    faint: "#7b8496"
    rule: "rgba(28, 42, 72, 0.16)"
    accent: "#15338a"
    accent-hi: "#0c2366"
    accent-line: "rgba(21, 51, 138, 0.45)"
    mark: "#b89300"
    button-ink: "#fdfbf6"
    delayed: "#a02c84"
    caution: "#a35a00"
    advisory: "#9e2418"
    pegged: "#347a4e"
    series-now: "#a37b00"
    series-measured: "#a37b00"
    series-second: "#8167bd"
    series-third: "#5c5f66"
  dark:
    bg: "#111111"
    panel: "#1a1f24"
    ink: "#ffffff"
    ink-soft: "rgba(255, 255, 255, 0.85)"
    dim: "#9aa8b3"
    faint: "#6f7c86"
    rule: "rgba(255, 255, 255, 0.18)"
    accent: "#decf03"
    accent-hi: "#fde047"
    accent-line: "rgba(222, 207, 3, 0.55)"
    mark: "#decf03"
    button-ink: "#111111"
    delayed: "#ea6cb4"
    caution: "#f0b135"
    advisory: "#d24a37"
    pegged: "#60a874"
    series-now: "#decf03"
    series-measured: "#ad8d00"
    series-second: "#8a6fd0"
    series-third: "#a9afb8"
  slate:
    deep: "#2b4457"
    mid: "#3d5668"
    light: "#6c818f"
  chart:
    light:
      land: "#f6f1e1"
      water: "#d6e5f0"
      depth-50: "#e4eef6"
      depth-200: "#f6f9fc"
      intertidal: "#d9e2c3"
      shore: "#7f8f9b"
      river: "#bed4e4"
      boundary: "hsl(35, 14%, 72%)"
      contour: "#1c2a48"
      water-label: "#3f5f8a"
      island-label: "#5c6470"
      city-label: "#2f3640"
      town-label: "#434b55"
      village-label: "#5f6873"
      halo: "rgba(246, 241, 225, 0.85)"
    dark:
      land: "#0c0c0c"
      water: "#1b1b1d"
      intertidal: "#191c0f"
      shore: "#4d5662"
      river: "#24262a"
      boundary: "hsl(0, 0%, 20%)"
      contour: "#ffffff"
      water-label: "#6f80a3"
      island-label: "#767b82"
      city-label: "#9a9fa6"
      town-label: "#82878e"
      village-label: "#6c7178"
      halo: "rgba(0, 0, 0, 0.75)"
  delta:
    light:
      teal-3: "#2a8582"
      teal-2: "#67b3ae"
      teal-1: "#aedfda"
      zero: "#fbf4c5"
      plum-1: "#c9b6e0"
      plum-2: "#9a83b8"
      plum-3: "#644d82"
    dark:
      teal-3: "#6bd6cd"
      teal-2: "#1d968e"
      teal-1: "#144945"
      zero: "#1f2433"
      plum-1: "#352947"
      plum-2: "#7d63a2"
      plum-3: "#ba9fe3"
typography:
  wordmark:
    fontFamily: Josefin Sans
    fontSize: 18px
    fontWeight: 300
    letterSpacing: 0.32em
  heading:
    fontFamily: Josefin Sans
    fontSize: 22px
    fontWeight: 300
    letterSpacing: 0.2em
  label:
    fontFamily: Josefin Sans
    fontSize: 10px
    fontWeight: 700
    letterSpacing: 0.2em
  body:
    fontFamily: Josefin Sans
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
  body-docs:
    fontFamily: system-ui
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  readout:
    fontFamily: Martian Mono
    fontSize: 11px
    fontWeight: 400
  strip:
    fontFamily: Martian Mono
    fontSize: 9.5px
    fontWeight: 400
    letterSpacing: 0.02em
  figure:
    fontFamily: Martian Mono
    fontSize: 20px
    fontWeight: 500
  code-docs:
    fontFamily: ui-monospace
    fontSize: 0.875em
    fontWeight: 400
rounded:
  none: 0px
  sm: 3px
  md: 6px
  lg: 12px
  pill: 999px
spacing:
  gutter: 26px
  gutter-narrow: 16px
  strip: 24px
motion:
  fade:
    duration: 150ms
    timingFunction: ease-out
components:
  button-primary-dark:
    backgroundColor: "{colors.dark.accent}"
    textColor: "{colors.dark.button-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
  button-primary-light:
    backgroundColor: "{colors.light.accent}"
    textColor: "{colors.light.button-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
  page-dark:
    backgroundColor: "{colors.dark.bg}"
    textColor: "{colors.dark.ink}"
    typography: "{typography.body}"
  page-light:
    backgroundColor: "{colors.light.bg}"
    textColor: "{colors.light.ink}"
    typography: "{typography.body}"
  tooltip-dark:
    backgroundColor: "{colors.dark.panel}"
    textColor: "{colors.dark.ink}"
    typography: "{typography.readout}"
    rounded: "{rounded.none}"
  tooltip-light:
    backgroundColor: "{colors.light.panel}"
    textColor: "{colors.light.ink}"
    typography: "{typography.readout}"
    rounded: "{rounded.none}"
  tile:
    backgroundColor: "{colors.dark.panel}"
    textColor: "{colors.dark.ink}"
    rounded: "{rounded.md}"
---

# Long Horizon Observatory design

## Overview

One visual system for the Observatory's websites (longhorizon.eco, longhorizon.blue), its
documentation sites and its instruments (dashboards, viewers, run reports). This file is the
reference. A site or tool may keep a `DESIGN.md` of its own that holds only what differs and
points here.

Lineage: longhorizon.eco set the brand (Josefin Sans, the slate horizon, maritime yellow).
longhorizon.blue turned it into a data site, "Chart room": two themes, a plot grammar and the rule
that yellow means live. Documentation and instruments adopt it and add only what they need.

- **A chart room, not a cockpit.** Quiet surfaces, wide-tracked uppercase headings, numbers in a
  monospace readout face. Every mark is a reading, a state or a control.
- **Yellow means live and here.** Headings, labels and the selected control take the accent;
  data that is merely shown does not.
- **Calm when healthy.** Color for state appears only when a reader needs to act or wait.

Sources of truth for values: `tokens/lhzn-tokens.css` in this repository (documentation sites);
longhorizon.blue `packages/timecharts/tokens.css` (websites and plots),
`scripts/build-basemap.py` and `apps/web/src/map.ts` (chart palette). Where code and this file
disagree, fix this file.

## Colors

### Themes

| Token | Day ("gilded china") | Night ("chart room") |
| :--- | :--- | :--- |
| bg | `#faf7f0` eggshell | `#111111` |
| panel | `#f2ece0` | `#1a1f24` |
| ink | `#1c2a48` navy, 13.3:1 | `#ffffff`; body text at 0.85 alpha |
| dim | `#56657f`, 5.5:1 | `#9aa8b3` |
| faint | `#7b8496` | `#6f7c86` |
| rule | `rgba(28, 42, 72, 0.16)` | `rgba(255, 255, 255, 0.18)` |
| accent | `#15338a` cobalt, 10.5:1 | `#decf03` maritime yellow |
| accent-hi | `#0c2366` | `#fde047` |
| accent-line | `rgba(21, 51, 138, 0.45)` | `rgba(222, 207, 3, 0.55)` |
| mark | `#b89300`, 2.7:1, decorative only | `#decf03` |

- The accent turns cobalt in Day so yellow text never sits on eggshell.
- Slate band, both themes (mastheads; the wordmark exists only as yellow on dark):
  `linear-gradient(100deg, #2b4457 0%, #3d5668 55%, #6c818f 100%)`.
- Freshness strip: Night `linear-gradient(90deg, #2b4457 0%, #1c2b36 45%, #111111 100%)`; Day
  `linear-gradient(90deg, #dce4f0 0%, #efe9dc 50%, #faf7f0 100%)`.
- Default mode: longhorizon.blue opens in Day; documentation follows the system setting, with an
  Auto / Day / Night switch; instruments open in Night.

### Status

| State | Day | Night | Meaning |
| :--- | :--- | :--- | :--- |
| live | series-now | series-now | reporting now; a flat filled dot |
| delayed | `#a02c84`, 6.2:1 | `#ea6cb4`, 6.6:1 | down, late, stale, missing, failed steps, stand-ins |
| caution | `#a35a00` | `#f0b135` | a condition near a threshold: minor flood, hypoxia, flow far off normal, a resource near its ceiling |
| advisory | `#9e2418`, 7.6:1 | `#d24a37` | NWS Small Craft Advisory and Gale Warning; hardware alerts |
| pegged | `#347a4e`, 4.9:1 | `#60a874`, 6.6:1 | a CPU or GPU at 90% load or more |
| offline | dim | dim | a hollow ring, "not answering" or stopped |

- Data problems are magenta (`delayed`), never brick or amber: soft magenta for upstream gaps and
  stand-ins, full magenta for gaps of our own. `delayed` is a magenta with a tinge of plum, chosen
  (2026-12-18) to stand apart from the gold for every reader: CIEDE2000 37 Day and 40 Night under
  simulated deuteranopia, where the earlier amber `#a35a00` / `#f0b135` was 7 and 4. Against
  brick it is 30 Day and 29 Night; against the violet second series, 19 and 22.
- Amber is `caution`: something in the water or a machine near a threshold, not a fault in the
  data.
- Brick means weather danger or a hardware alert: a temperature over its threshold, a machine
  down.
- Status has no green: a healthy state carries no color. Two exceptions, both the same sage:
  - a processor at 90% load or more (pegged) is a machine doing its work, solid `pegged`;
  - a data-coverage board marks a complete day with the sage translucent (Night fill
    `rgba(96, 168, 116, 0.30)`, Day `rgba(52, 122, 78, 0.20)`).

### Plot series

| Series | Day | Night | Line |
| :--- | :--- | :--- | :--- |
| now (this year, live; longhorizon.blue) | `#a37b00` | `#decf03` | 1.6 px, boldest |
| measured (instruments, reading sites) | `#a37b00` | `#ad8d00` | 1.6 px, boldest |
| second | `#8167bd` | `#8a6fd0` | 1.2 px |
| third | `#5c5f66` | `#a9afb8` | 1.2 px |

- Gold and violet pass a color-blind check in both themes (worst-case ΔE 24.2 Day, 26.8 Night).
- Day has one gold for every gold line, `#a37b00`, 3.6:1 on eggshell.
- The brand yellow is too light for a line on eggshell and too bright for a measured line on
  `#111111`, which is why instruments use the deeper golds.

### Field scales

- Brand colors never stand in for a field scale.
- Currents: cmocean tempo (reversed in Night). Temperature: thermal. Salinity: haline.
- Scales are fixed per product; a time slider never rescales them.

### Differences

Model minus observation, or a grid minus a reference: the delta ramp, teal through a pale butter
zero to plum, seven flat classes, no red.

| Class | Day | Night |
| :--- | :--- | :--- |
| teal 3 | `#2a8582` | `#6bd6cd` |
| teal 2 | `#67b3ae` | `#1d968e` |
| teal 1 | `#aedfda` | `#144945` |
| zero | `#fbf4c5` | `#1f2433` |
| plum 1 | `#c9b6e0` | `#352947` |
| plum 2 | `#9a83b8` | `#7d63a2` |
| plum 3 | `#644d82` | `#ba9fe3` |

- Each product sets the class width in its own units and states which sign is teal; a ratio
  centers on 1.
- Worst color-blind ΔE between the two sides 7.1 (OKLab ×100).
- Stepped by default; a blended view is an option. Figures for papers may keep cmocean balance.

### Chart palette

Basemap colors in the manner of a paper nautical chart, without its symbols: buff land, pale blue
water, lighter water with depth, and a sage drying zone. All are faint, so the field scales drawn
over them keep their contrast.

| Name | Day | Night | Use |
| :--- | :--- | :--- | :--- |
| land | `#f6f1e1` `rgb(246, 241, 225)` | `#0c0c0c` | land |
| water | `#d6e5f0` `rgb(214, 229, 240)` | `#1b1b1d` | water to 50 m |
| depth 50 | `#e4eef6` `rgb(228, 238, 246)` | none | water deeper than 50 m |
| depth 200 | `#f6f9fc` `rgb(246, 249, 252)` | none | water deeper than 200 m |
| intertidal | `#d9e2c3` `rgb(217, 226, 195)` | `#191c0f` | drying ground, chart datum to high water |
| shore | `#7f8f9b` | `#4d5662` | shoreline stroke |
| river | `#bed4e4` | `#24262a` | rivers and canals |
| boundary | `hsl(35, 14%, 72%)` | `hsl(0, 0%, 20%)` | state and country lines, dashed, land only |
| label halo | `rgba(246, 241, 225, 0.85)` | `rgba(0, 0, 0, 0.75)` | text halos |

Labels and contours:

| Name | Day | Night | Use |
| :--- | :--- | :--- | :--- |
| water label | `#3f5f8a` | `#6f80a3` | sounds, bays, harbors, rivers; italic |
| island label | `#5c6470` | `#767b82` | islands; italic |
| city label | `#2f3640` | `#9a9fa6` | cities |
| town label | `#434b55` | `#82878e` | towns |
| village label | `#5f6873` | `#6c7178` | villages |
| contour | `#1c2a48` | `#ffffff` | depth contours: 200 m at 0.32 opacity and 0.8 px, others at 0.20 and 0.6 px |
| contour depth | contour at 0.40 opacity | contour at 0.40 opacity | depths along the lines, from zoom 7 |
| marine name | contour at 0.42 opacity | contour at 0.42 opacity | banks, canyons, basins; italic, no halo |

- Night land and water are OpenFreeMap Dark's; Night has no depth tints.
- Place labels inland of the coastal band draw at 0.75 opacity.
- Contours and marine names sit above surface fields and below every data mark and pin.
- Intertidal sits as far from land and water as they sit from each other, so no tint stands out.
  OKLab distances (×100): Day 6.5 from land and 5.9 from water (land to water 6.1); Night 6.9
  from land and 2.8 from water (6.9). Both at hue 120°. Check field scales that pass through
  sage, such as tempo, against it.

## Typography

| Surface | Headings and labels | Body | Figures and code |
| :--- | :--- | :--- | :--- |
| Websites | Josefin Sans | Josefin Sans | Martian Mono |
| Documentation | Josefin Sans | system sans-serif | system monospace |
| Instruments | Josefin Sans | Josefin Sans | Martian Mono |

- Headings: weight 300, uppercase, 0.2em tracking, in the accent; 18 to 26 px on instruments.
- Labels, tabs and buttons: weight 700, 9.5 to 12 px, 0.2em tracking, uppercase.
- Wordmark: weight 300, 0.32em tracking, uppercase, in the accent.
- Martian Mono for every figure a reader compares or watches change: fixed widths keep updating
  numbers still. Documentation uses the system monospace, because Martian Mono pushes ordinary
  code lines into sideways scrolling at 1280 px.
- Documentation and instruments bundle their fonts (SIL Open Font License 1.1) and make no font
  CDN request.

## Layout

- Freshness strip (24 px, mono), masthead, then content in a 26 px gutter (16 px below 520 px).
- Totals first: a row of readouts (label over a mono figure), then the groups.
- No horizontal scroll at 375 px.

## Elevation & Depth

Flat. Rules and one step of surface separate things. Tooltips and popups are square, on the panel
color, with a 2 px accent bar on the left edge.

## Shapes

- Hanging tags (`border-radius: 0 0 999px 999px`) for tabs and toggles that hang from a rule.
- Pills for the one primary button in a view and for stage badges.
- Tiles: 6 px corners and a rule border. Website cards: 12 px corners, translucent fill.
- Lines 1.6 px for the main series, 1.2 px for others; markers at least 8 px; hit targets larger
  than the marks.

### Map markers

One grammar for every station mark on a map, a status table or a key. Shape carries the state;
color confirms it; words name it.

| State | Mark |
| :--- | :--- |
| reporting | filled dot in `series-now` |
| partial (some sensors reporting) | dot half `series-now`, half the page color, ringed in `series-now` |
| down (listed by its operator, not reporting) | filled dot in `delayed`, with "down since" in words |
| stopped or not answering | hollow ring in `dim`, page color inside |
| virtual (a computed point, not an instrument) | dashed ring in ink |
| advisory | brick, on the zone, not the station |

- Flat marks: a thin ring of the page color (1.5 px) to lift a dot off the basemap; no glow, halo
  or pulse.
- Kinds of station differ by shape, not color: buoys round, shore stations square, river gauges
  triangles.
- A map with more than two states carries a key, folded by default.

## Motion

Opacity fades of about 150 ms. Under `prefers-reduced-motion`, no transitions beyond opacity.

## Voice & Content Strategy

- Plain scientific voice: what a thing is or does, with numbers where they exist, in the fewest
  words. No marketing language.
- American English (color, gray, meters, harbor).
- No em dashes and no emojis.
- Status in words beside every color: "stale", "down since 09:02", "not answering".
- Credit data sources by name where their data appears.

## Components

- **Freshness strip:** what the page shows and how fresh it is, in the strip font on the
  freshness gradient.
- **Wordmark:** light, widely tracked capitals in the accent, on dark only.
- **Theme switch:** a moon or sun at the right end of the strip.
- **Tabs:** hanging tags; dim until selected; selected in the accent with an accent-line outline.
- **Readout:** a label over a mono figure, unit or denominator in dim text.
- **Primary button:** accent fill, button ink, label type, pill.
- **Tooltip:** readout type on the panel color, square, 2 px accent bar.
- **Legend:** a short line and a labeled key; longer explanations behind an (i) or in the docs.

## Do's and Don'ts

- Do keep text at 4.5:1 or better and marks at 3:1 or better in both themes.
- Do pair every color state with a word, a glyph or a shape (lit or hollow).
- Do carry a chart's reading in its `aria-label` and hover readout.
- Don't put yellow text on eggshell; use cobalt.
- Don't use brick or amber for data problems, or green for healthy status (exceptions: pegged
  load, a data-coverage board).
- Don't recolor the wordmark or use brand colors as a data scale.
