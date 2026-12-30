# effects-psychedelic — Unicorn Viz effect pack

**Version 0.9.1**


Category pack of trippy, hypnotic procedural visuals for
[unicorn-viz](https://github.com/unicorntearsproject/unicorn-viz).

## Effects
- **Plasma** — classic sin/cos colour-field
- **Kaleidoscope** — mirrored radial symmetry
- **Psychedelic** — neon palette-sine field

Each effect subclasses `unicornviz.effects.base.BaseEffect` and is auto-discovered.

## Changelog

- **0.9.1** — Plasma no longer raises when it is drawn before its first update (audit 2026-11-26 P3-31; core always updates first, so nothing changes in normal running).
- **0.9.0** — initial versioned release.
