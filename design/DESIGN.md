# Marquee design language

The reference implementation is the home screen prototype in [`prototype/index.html`](prototype/index.html).
Open it in a browser in full screen. Every new screen should look like it belongs next to it.

## Direction

A console dashboard with the restraint of Apple Arcade: thin, calm, minimal, premium.

- **The game art is the design.** Full-screen artwork of the selected game sits behind the interface.
  The UI itself is almost monochrome and stays out of the way.
- **Thin lines, not fills.** Active and focused states use 1–2 px white outlines and pills.
  Filled white is reserved for the focused button.
- **Glass for floating surfaces.** Toasts, menus and secondary tiles use frosted glass
  (dark translucent fill, background blur, hairline border).
- **One thing at a time.** One row of games, one title, one description, one primary action.
  If a screen needs more, it is a new screen or a sheet.
- **Built for the couch.** Everything is readable from 3 m on a TV and fully usable with a controller.

## Layout (16:9, values in rem)

The root font size scales with the window: `min(100vh / 60, 100vw / 106.67)`, so 1 rem = 18 px at 1080p.

| Element | Position / size |
|---|---|
| Side margin | 6 rem |
| Clock (left) and status + avatar (right) | top 3.25 rem |
| Tabs row | under the clock, pills 2.6 rem tall, L1 / R1 bumpers on both sides |
| Game row | top 12 rem; tiles 13 rem, focused tile 16.5 rem, gap 1.25 rem |
| Focused tile | always at the left margin; previous tiles slide off the left edge |
| Title block | under the row: title, meta line, two-line description, actions |
| Actions | `Play` pill (13 rem wide) and a round `…` button, 3.3 rem tall |

## Tokens

**Color**

| Token | Value | Use |
|---|---|---|
| `--bg` | `#060607` | background, text on white |
| `--text` | `#ffffff` | primary text, focus fill |
| `--text-2` | `rgba(255,255,255,.72)` | secondary text, inactive tabs |
| `--text-3` | `rgba(255,255,255,.5)` | meta line |
| `--line` | `rgba(255,255,255,.92)` | focus outlines, active tab |
| `--line-soft` | `rgba(255,255,255,.3)` | bumpers, quiet outlines |
| `--glass` | `rgba(36,36,42,.45)` + `blur(30px) saturate(1.5)` | floating surfaces |

No brand accent color. Color comes from the game artwork.

**Type** — Inter (fallback: Segoe UI Variable, system UI), weights 400 / 500 / 600 only.

| Role | Size | Weight |
|---|---|---|
| Title | 2.75 rem, tracking −0.028 em | 600 |
| Body / description | 1.1 rem, line height 1.55 | 400 |
| Tabs | 1.15 rem | 500 |
| Meta, clock, captions | 1 rem | 500–600 |

**Spacing** — 0.5 / 1 / 1.5 / 2 / 6 rem.

**Radius** — tiles 1 rem, pills fully rounded, small chips 0.6 rem.

**Motion** — easing `cubic-bezier(.22, 1, .36, 1)`; 180 ms for color, 440 ms for size and movement,
900 ms for background crossfades. The background art drifts slowly (40 s). Respect reduced motion.

## Components

- **Game tile** — square, Steam `library_hero` art cropped to the subject, the game's `logo.png` on top,
  a soft dark gradient at the bottom. Focused: grows to 16.5 rem and gets a thin white outline
  with a 0.4 rem gap. No fake titles drawn on the art.
- **Background** — `library_hero_blur` shows instantly, the full `library_hero` fades in over it.
  Dark gradients at the top, bottom and left keep text readable.
- **Tabs** — plain text; the active tab has a thin white outline; the focused tab is filled white.
- **Play button** — glass pill with a play icon; filled white when focused; three pulsing dots while launching.
- **Toast** — glass pill at the top center, optionally with a small cover.
- **Library tile** — last tile in the row, glass with a grid icon; its background is a tilted wall of covers.

## Controls

Left / right moves along a row, up / down moves between the tabs, the game row and the actions.
`A` / `✕` / Enter starts the focused game (also directly from its tile), `B` / `○` / Esc goes back,
`Y` / `△` / Tab opens game options, `LB` / `RB` switch tabs.

## Don't

- No on-screen button hint bar. Actions are visible as buttons; Back is self-explanatory.
- No gradients-as-decoration, emoji, colored badges or bright accent buttons.
- No bold fills for selection — outlines and white fill on focus only.
- No placeholder art. Use real artwork from the library, with a graceful fallback when it is missing.
- No more than one row of games on the home screen.
