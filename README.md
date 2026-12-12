# RED — Graphite Diorama

Playable browser survival adventure and visual R&D build focused on a compressed snowy graphite forest. Open `index.html` directly or run `python3 -m http.server 8080`. Existing Nginx/DPM deployment unchanged. Previous Graphite renderer is preserved at commit `379b262d0c796f40e9f732af49be0b90d8bf985d`.

## Controls

- WASD/arrows or tap/drag — move
- Shift / Бежать — run
- V / Волк — toggle visual study / survival mode
- N / Свет — switch study lighting (day, dusk, night)
- H — toggle interface
- M — map
- F3 — frame statistics

The game starts in survival mode with the wolf enabled. Reach grandmother's cottage alive. V toggles the peaceful visual study. The existing wolf AI, world geometry, river crossings and day/night progression remain. Wolf anatomy and attack rules are unchanged; its graphite pattern now follows its pose and paws have ground contact shadows.

## Rendering

A small procedural XYZ mesh replaces the four-direction character sprites. Its world-space yaw follows actual movement continuously; legs step independently and the cape and pointed hood have flat-shaded facets. The camera retains its close perspective with a 69-degree downward pitch so the figurine remains readable. Trunk silhouettes now extend to their ground anchor, with small irregular root footprints and soft contact shadows rather than radial root strokes. Footprints follow movement direction in world space. Cached texture mip levels and a cached ground/shadow pass when the camera is settled reduce repeated resampling. All geometry is sorted in one Canvas2D pass; the old study-only WebGL atlas is removed from this revision to avoid conflicting layering. No external dependencies.

## Verification and limitations

Chromium software Canvas2D at 1500×900: keyboard movement in different directions, continuous yaw, inverse ground projection, wolf-mode toggle, and transition from watch to hunt/windup observed; no runtime errors in these checks. Short movement sample about 40–43 FPS with p95 33.4 ms after adaptive quality reduction; not locked 60 FPS. Full survival playthrough, physical mobile and hardware performance not tested. The 3D character and tree contact art remain experimental.

## DPM deployment

Register this private repository with branch `master` and `compose.yml` on a DPM host with Git access, shared `dpm-proxy` network and Traefik HTTPS enabled:

```sh
sudo dpm project add https://github.com/DmitryLedentsov/red-hat-game.git --branch master --compose-file compose.yml
```

Default hostname: `red-hat.81-0-249-184.sslip.io`; override `PUBLIC_HOST` to match the deployment host.
