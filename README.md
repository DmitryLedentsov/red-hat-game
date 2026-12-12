# RED — The Red Path

Playable ink-and-paper 2.5D adventure, inspired by Little Red Riding Hood. Open `index.html` directly or run `python3 -m http.server 8080`. All assets are baked at startup, with no external dependencies.

## Play

Find the stone with the red ribbon, the frozen lake, and grandmother's cottage. Follow the subtle snow trail and directions in the HUD. The wolf has its own patrol, sight with tree occlusion, hearing, memory, tracks and bait investigation. Its moods include roaming, watching, stalking, circling, approaching, threatening, chasing and retreating. Quiet movement reduces detection; running makes noise. Ice leaves no tracks. Three bread pieces can distract the wolf. Getting caught allows retry from the last landmark.

- WASD/arrows or tap/drag: move
- Shift: run
- C / Тихо: toggle quiet walking
- E / Хлеб: drop bread
- H: hide UI; double-click restores it
- F3: renderer, FPS, p95/max frame time, visible objects, quality, wolf state and sensory reason

The existing arched wolf silhouette, paper texture and minimalist deciduous forest are preserved. Added cached ink pine variants, brush, rocks, stumps, lake and landmarks. The world uses deterministic chunks and an elevated orthographic camera. WebGL2 and adaptive Canvas2D fallback remain available (`?canvas=1` forces fallback). `redDebug()` exposes simulation and performance diagnostics.

Verified in Chromium Canvas2D: keyboard/touch, full route via movement simulation, win/catch, bread investigation/retreat and ice tracks. Hardware WebGL2 and physical mobile performance not verified in the headless environment. Difficulty and art are prototype tuning, not final.

## DPM deployment

Register this private repository with branch `master` and `compose.yml` on a DPM host with Git access, shared `dpm-proxy` network and Traefik HTTPS enabled:

```sh
sudo dpm project add https://github.com/DmitryLedentsov/red-hat-game.git --branch master --compose-file compose.yml
```

Default hostname: `red-hat.81-0-249-184.sslip.io`; override `PUBLIC_HOST` to match the deployment host. Deployment must be performed on the server.
