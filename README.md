# RED — Graphite Diorama

Visual R&D build focused on a compressed forest corridor, tall trunks, snow-laden graphite canopy, and near-vertical perspective. Open `index.html` directly or run `python3 -m http.server 8080`. Existing Nginx/DPM deployment unchanged. Previous playable build preserved at `archive/before-graphite`.

## Controls

- WASD/arrows or tap/drag — move
- Shift / Бежать — run
- V / Волк — toggle visual study / survival mode
- N / Свет — switch study lighting (day, dusk, night)
- H — toggle interface
- M — map
- F3 — frame statistics and renderer

Visual study starts with the wolf disabled and no death/win condition. The player can explore the existing map. The original survival mode, wolf simulation, river and day/night progression remain accessible with V. Camera altitude is reduced to 660, pitch is 86° downward and yaw is rotated. Trunks are continuous baked graphite cutouts, canopies are cached layered stamps, and shadows use feathered graphite textures. Authored tree walls and taller trees increase framing. The optional WebGL2 atlas compositor batches the study sprites; near the cottage and in survival mode the scene uses Canvas2D. `?canvas=1` forces the fallback. No external dependencies or art assets.

## Verification and limitations

Chromium Canvas2D: movement, projected ground round-trip, light switching and wolf-mode toggle tested; no runtime errors in those tests. At 1500×900 the software renderer showed about 38 FPS and p95 33.4 ms during the final short movement test, not a locked 60 FPS. Idle study can skip unchanged frames. Hardware WebGL2 unavailable in test environment, so that path is not browser-verified. Art and performance are exploratory, not final; survival balance and complete route were not retested after the visual changes.

## DPM deployment

Register this private repository with branch `master` and `compose.yml` on a DPM host with Git access, shared `dpm-proxy` network and Traefik HTTPS enabled:

```sh
sudo dpm project add https://github.com/DmitryLedentsov/red-hat-game.git --branch master --compose-file compose.yml
```

Default hostname: `red-hat.81-0-249-184.sslip.io`; override `PUBLIC_HOST` to match the deployment host.
