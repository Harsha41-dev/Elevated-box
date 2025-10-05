# Elevated Box

A minimal demo of a single, centered box with a clean black shadow that deepens and moves diagonally on hover, then returns to normal on mouse out. Built with plain HTML/CSS.

## Live Behavior

- Default: White box on white page with a subtle black shadow.
- Hover: Box moves diagonally (up-left) and the black shadow increases.
- Mouse out: Box returns to original position and shadow.

## Files

- `index.html` — self-contained HTML + CSS.

## How to Use

1. Open `index.html` in any modern browser.
2. Hover over the box to see the motion and shadow increase.

## Customization

- Shadow strength: tweak CSS variables:
  - `--shadow-rest` (resting shadow)
  - `--shadow-hover` (hover shadow)
- Movement: adjust `transform` on `.shadow-box:hover` (e.g., `translate(8px, -8px)` for a different direction).
- Size: change `width`/`height` on `.shadow-box`.

## Accessibility

Respects `prefers-reduced-motion` and disables transitions if the user prefers reduced motion.

