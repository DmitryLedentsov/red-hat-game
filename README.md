# RED — До темноты

A self-contained browser survival adventure, rebuilt around a 79-degree downward perspective camera. Run `index.html` directly or `python3 -m http.server 8080`. Existing Nginx/DPM deployment works unchanged. The previous camera experiment is preserved on `archive/bird-eye-study`.

## Play

Reach grandmother's cottage alive. Open the illustrated map with M. A river separates the forest into two banks; use either bridge or the open ice shortcut. Running drains stamina and attracts the wolf. Dense groves slow movement and obstruct sight. Day turns to dusk at 42 seconds and night at 86 seconds; the wolf becomes faster and more perceptive. Night is not an instant loss. The map pauses simulation.

- WASD/arrows or tap/drag — move
- Shift / Бежать — run
- M — map
- F3 — FPS, p95 frame time, visible tree count, quality and wolf state
- H — toggle interface

## Rendering and simulation

One XYZ perspective projection for ground, trunks, horizontal pine boughs, character, house and articulated wolf; parts are sorted by camera depth. Baked graphite/pine textures and nine intermediate palette sets, adaptive Canvas2D resolution. Four directional antialiased geometric character sprites with independent idle/walk/run animation. Finite 3000×5350 world, seeded trees organized into authored groves and paths. Wolf has a rotating spine, independently planted feet, sensory memory, tracks, stalking, hunting and a committed bite with windup/recovery. The creature can cross the river. No external dependencies or assets.

## Verification

Chromium: no runtime errors in tested cases; perspective/inverse round trip, keyboard movement, map, phase transitions, river blocking and BFS route to cottage, controlled stationary bite and lateral dodge, win condition. Full natural playthrough, physical mobile and hardware performance not validated. Art and difficulty are experimental. The new implementation uses Canvas2D only.

## DPM deployment

Register this private repository with branch `master` and `compose.yml` on a DPM host with Git access, shared `dpm-proxy` network and Traefik HTTPS enabled:

```sh
sudo dpm project add https://github.com/DmitryLedentsov/red-hat-game.git --branch master --compose-file compose.yml
```

Default hostname: `red-hat.81-0-249-184.sslip.io`; override `PUBLIC_HOST` to match the deployment host.
