# 🧤 Spot Kick — Keeper Mode

A retro, pixel-art penalty shootout where **you are the goalkeeper**. There's no random guessing: the striker's body telegraphs where he's going, and you have to **read his run-up and commit your dive before he strikes**.

Everything is a single self-contained `index.html` — no build step, no dependencies, no network. Just open it.

## How to play

- Each shootout is **10 kicks**. The striker jogs up in the foreground with his back to you.
- **Watch his body**, then pick where to dive — click a zone on the goal or press keys **`1`–`5`**:

  | Key | Dive |
  |-----|------|
  | `1` | top-left |
  | `2` | bottom-left |
  | `3` | centre |
  | `4` | top-right |
  | `5` | bottom-right |

- You must commit **before he strikes** — the reaction window shrinks and the tells get subtler as the shootout goes on.

## Reading the striker

The tells are honest, but you have to know where to look:

- **His hips / torso lean** telegraph **left / centre / right**.
- **His backlift height** telegraphs **high vs low**.
- **His head is a liar.** On the harder kicks he'll glance the *wrong* way to bait you. Watch the hips, not the head.

Match the exact zone for a clean **SAVE**; a dive to a neighbouring zone can still earn a lucky fingertip stop. Finish with more saves than goals for a clean-sheet win (and some confetti).

## Tech

- Pure HTML5 `<canvas>`, rendered at a **224×176 internal resolution** and upscaled with `image-rendering: pixelated` for genuine crunchy pixels.
- A hand-authored **5×7 bitmap font** so all the text is pixel-art too.
- NES-ish 16-colour palette, CRT scanlines + vignette, procedural sprite animation (run-up walk cycle, plant/wind-up, strike, diving keeper, perspective ball flight).
- Respects `prefers-reduced-motion`.

## Run it

Open `index.html` in any modern browser, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

### GitHub Pages

Enable Pages (Settings → Pages → deploy from `main`, root) and the game is live at your Pages URL.

## License

MIT — see [LICENSE](LICENSE).
