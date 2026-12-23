# Radial Gauges

Two radial gauges built as dependency-free web components (custom elements + SVG). There is no build step: open `index.html`.

**Live demo:** https://ekkohng.github.io/radial-gauges/

## Animated preview

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/radial-gauges-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/radial-gauges-light.svg">
  <img alt="Animated analog ammeter and threshold gauges" src="assets/radial-gauges-light.svg" width="900">
</picture>

[Light preview](assets/radial-gauges-light.svg) · [Dark preview](assets/radial-gauges-dark.svg) · [Interactive demo](https://ekkohng.github.io/radial-gauges/)

## `<analog-ammeter>`

A 90° square panel ammeter for a CT input, with the pivot in the bottom-right corner.

- The main 0 → `range` scale is slightly cramped near zero, like a moving-iron meter.
- Above `range` there is a log-compressed overload zone, marked at 1.2× range and at `overload`.
- The needle is spring-damped: it overshoots slightly, settles and stops at the ends of the scale.
- An optional red rated-current `marker`.
- A single square status indicator changes from green (normal) to amber (at the rated-current marker, or 80% of range if omitted) to red (at or above full scale). The accessible meter value also reports the status.

```html
<analog-ammeter value="182" range="250" overload="500" ratio="250/5 A" marker="200"></analog-ammeter>
```

| Attribute | Default | Notes |
|---|---|---|
| `value` | 0 | Current in A (also `.value`) |
| `range` | 250 | Full scale of the main scale |
| `overload` | 2 × range | End of the compressed overload zone |
| `ratio` | `range/5 A` | Dial text, e.g. CT ratio |
| `marker` | – | Red rated-current pointer |
| `unit` | `A` | Dial unit letter |
| `theme` | System preference | `light` or `dark`; dark uses a black dial with white markings and needle |

## `<threshold-gauge>`

A dashboard gauge with a 240° sweep. An outer ring shows the threshold bands, and the value arc and the big number take the colour of the band the value is in. The value tweens to each new reading.

```html
<threshold-gauge value="80" min="0" max="100" unit="%"
                 thresholds="0:#73bf69, 75:#ff9830, 90:#f2495c"></threshold-gauge>
```

| Attribute | Default | Notes |
|---|---|---|
| `value` | 0 | Also `.value` |
| `min` / `max` | 0 / 100 | |
| `unit` | – | Suffix, e.g. `%` |
| `thresholds` | `0:#73bf69, 80:#f2495c` | `start:colour` pairs |
| `decimals` | 0 | Decimal places shown |

Both elements expose `role="meter"` with `aria-valuenow`.
