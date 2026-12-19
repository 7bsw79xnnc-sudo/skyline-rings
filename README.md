# Skyline Rings — Offline Flight

An original, self-contained desktop flight game built for a make.fun bounty.
No external assets, libraries, fonts, images, or network requests: everything
is drawn procedurally on an HTML canvas.

## Play

Open `index.html` in any modern browser (double-click works — fully offline),
or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Objective

1. Throttle up on the coastal runway and rotate at ~65 knots.
2. Fly through all **8 golden rings** (numbered, with a minimap).
3. Return and land on the runway to complete the flight.

## Controls

| Key | Action |
|---|---|
| ↑ / ↓ | Pitch up / down |
| ← / → | Bank and turn |
| W / S | Throttle up / down |
| Space | Boost |
| R | Reset flight |

Touch buttons appear automatically on touch devices.

## HUD

Live **altitude (ft)**, **speed (knots)**, **heading (° + compass)**,
ring counter, status messages, and a circular minimap showing the runway,
remaining rings, and aircraft orientation.

## Files

- `index.html` — the entire game (markup, styles, engine)
- `LICENSE` — MIT
- `SESSION_NOTES.md` — build/session notes for the bounty submission

## License

MIT — see `LICENSE`. All artwork is original and generated in code.
