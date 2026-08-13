# UFest 2026 — UNIverse

A horizontal, presentation-grade deck for Fidelity's UFest 2026 "UNIverse" concept.

*It takes U and I to make the UNIverse.*

## Viewing

Open `index.html` in any modern browser, or visit the published GitHub Pages URL.

It is a self-contained static site — no build step, no dependencies, no network calls. Fonts and images are bundled.

## Controls

| Input | Action |
|---|---|
| `→` / `←` | Next / previous slide |
| `PageDown` / `PageUp` | Next / previous slide |
| `Space` / `Shift+Space` | Next / previous slide |
| `Home` / `End` | First / last slide |
| Mouse wheel | Advances one slide per gesture |
| Swipe | Next / previous slide |
| `R` | Replay the current slide's animation |
| `Ctrl+P` | Export to landscape PDF |

Click the dot rail at the bottom to jump to any slide.

## Interactive slides

- **The Journey** (slide 7) — click any of the six chapters to jump to it.
- **Building the UNIverse** — the six chain nodes link to their day: Gratitude → Day 1, Light → Day 2, Star → Day 3, Connection → the Dedicate a Star feature, Constellation → Day 4, UNIverse → Day 5.
- **The Physical Experience** — three blocks linking to See it / Explore it / The Live Show.
- **Three Stops** — click a city card to replay the light hand-off to that stop.
- **Dedicate a Star** — click the phone to send the star again.

Every animated moment plays automatically on arrival and replays when you return to the slide.

## Structure

```
index.html          the entire deck (markup, styles, engine)
assets/fonts.css    self-hosted Fraunces + Work Sans
assets/img/         34 reference and product images
```

## Design notes

Each slide is a fixed **1600 × 900** stage scaled to fit the viewport, so the deck renders identically on a laptop, an external monitor and a projector.

The palette is sampled from Fidelity source assets:

| Token | Hex |
|---|---|
| Void (night sky) | `#05060B` |
| Glow green | `#8FE05C` |
| Fidelity green | `#1F8020` |
| Starlight | `#F0B94D` |
| Paper | `#F6F1E7` |

Type is Fraunces for display and Work Sans for body, both self-hosted.

The file is deliberately **pure ASCII** — every special character is an HTML entity — so it cannot be corrupted by encoding mishaps in any toolchain.

`prefers-reduced-motion` is respected throughout: all motion collapses to its final state.

## Placeholders

Slide 4 is a frame for the launch film, to be supplied.
