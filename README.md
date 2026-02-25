# Domino Addition

A classroom tool for Year 1 students (ages 5–6) to practise addition. The teacher projects the app on a screen, and students count the dots on each half of a domino, write the two numbers, then write the sum.

## How to Use

1. **Open** — Double-click `index.html` in any browser. No internet, dependencies, or build tools required.
2. **Project** — Display the browser window on the classroom screen.
3. **Students work** — Five dominoes are shown. For each one, students count the dots on the left half and the right half, then add the two numbers together.
4. **Auto-refresh** — After the timer runs out (default 90 seconds), the dominoes automatically transition to a new random set.

## Teacher Controls

A small control bar sits at the bottom of the screen:

| Control | What it does |
|---------|-------------|
| **Pause / Resume** | Freezes or unfreezes the countdown timer |
| **New Dominoes** | Immediately deals a fresh set and resets the timer |
| **Max dots: 6 / 7 / 8 / 9 / 10** | Sets the highest number that can appear on each domino half. Immediately deals a new set when changed. Defaults to 10. |
| **Timer: 90s / 105s / 120s** | Changes how long each set stays on screen |

## Layout

Dominoes are arranged in two rows — 3 on top, 2 on the bottom (centred) — to give each tile enough space for the higher dot counts.

```
   [Domino 1]   [Domino 2]   [Domino 3]
        [Domino 4]   [Domino 5]
```

Each domino is numbered 1–5 underneath so the teacher can refer to specific ones ("What did you get for number 3?").

## Domino Details

- **Orientation**: Horizontal (left half + right half), matching how children read left-to-right.
- **Values**: Each half independently shows 0 up to the selected maximum (6–10, default 10). At the default of 10 this gives 121 possible combinations (11 x 11). Five are randomly selected without replacement each round.
- **Maximum sum**: Twice the selected max dots (e.g. 20 when set to 10, 12 when set to 6).
- **Dot layouts**: Values 0–6 use classic domino/dice patterns. Values 7–9 extend logically. Value 10 uses a distinctive 3-2-2-3 four-row arrangement for easy counting.

### Dot Layout Reference

| Value | Pattern |
|-------|---------|
| 0 | Empty |
| 1 | Centre dot |
| 2 | Diagonal (top-right, bottom-left) |
| 3 | Diagonal (top-right, centre, bottom-left) |
| 4 | Four corners |
| 5 | Four corners + centre |
| 6 | Two columns of 3 |
| 7 | Two columns of 3 + centre |
| 8 | Two columns of 3 + 2 in the middle column |
| 9 | Full 3x3 grid |
| 10 | Four rows: 3, 2, 2, 3 |

## Timer

A circular progress ring in the top-right corner shows the remaining time. In the last 5 seconds it pulses gently as a heads-up to the teacher.

The timer is drift-resistant (uses `Date.now()` rather than accumulated `setInterval` ticks).

## Animations

- **Exit**: Current dominoes fade out and slide down (300ms).
- **Enter**: New dominoes fade in and slide up with a slight bounce, staggered left-to-right (80ms delay per card) — a "dealing cards" effect.
- **Idle**: A subtle breathing shadow on each tile.
- All animations respect the `prefers-reduced-motion` system setting.

## Design

- Warm cream background with Georgia serif typography.
- Realistic domino tiles: white gradient, warm grey border, layered shadows for 3D depth.
- Spherical dots with radial gradients and inset shadows (indented pip look).
- All colours are defined as CSS custom properties at the top of the file for easy tweaking.

## Technical Notes

- Single self-contained HTML file — all CSS and JS are inline.
- No external dependencies, frameworks, or network requests.
- Works offline in any modern browser.
- Responsive sizing via `clamp()` — designed for 1024px+ projection but scales down gracefully.
