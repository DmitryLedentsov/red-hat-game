# RED — The Hunt

Playable ink-and-paper 2.5D adventure, inspired by Little Red Riding Hood. Open `index.html` directly or run `python3 -m http.server 8080`. All assets are baked at startup, with no external dependencies.

## Play

Reach grandmother's cottage by any route. The stone and frozen lake are optional waypoints and checkpoints. The HUD points toward the cottage; the small bar shows stamina. The wolf has its own patrol, sight with tree occlusion, hearing, memory, tracks and bait investigation. Its moods include roaming, watching, stalking, circling, approaching, threatening, chasing and retreating. Quiet movement reduces detection; running makes noise and drains stamina. Dense groves slow pursuit. The wolf winds up, commits to a bite target, lunges, then recovers; dodging or breaking sight can defeat an attack. Ice leaves no tracks. Three bread pieces can distract the wolf. Getting caught allows retry from the last landmark.

- WASD/arrows or tap/drag: move
- Shift / Бег: run while stamina lasts
- C / Тихо: toggle quiet walking
- E / Хлеб: drop bread
- H: hide UI; double-click restores it
- F3: renderer, FPS, p95/max frame time, visible objects, quality, wolf state and sensory reason

The existing arched wolf silhouette, paper texture and minimalist deciduous forest are preserved. Four directional geometric character sprites use 52 cached low-resolution frames (idle, walk, run); the independent stepped animation clock is adapted from Liminal Concept. Added cached ink pine variants, brush, rocks, stumps, lake and landmarks. The world uses deterministic chunks and an elevated orthographic camera. WebGL2 and adaptive Canvas2D fallback remain available (`?canvas=1` forces fallback). `redDebug()` exposes simulation and performance diagnostics.

Verified in Chromium Canvas2D: four keyboard directions and idle transitions, a stationary target caught by the telegraphed bite, a lateral dodge surviving it, direct cottage completion, and a short matched movement benchmark (old and new approximately 60 FPS, p95 16.7 ms at 1280×800). The attack tests used controlled simulation states rather than a full natural playthrough. Hardware WebGL2 and physical mobile performance not verified. Difficulty and art remain prototype tuning.

## DPM deployment

Register this private repository with branch `master` and `compose.yml` on a DPM host with Git access, shared `dpm-proxy` network and Traefik HTTPS enabled:

```sh
sudo dpm project add https://github.com/DmitryLedentsov/red-hat-game.git --branch master --compose-file compose.yml
```

Default hostname: `red-hat.81-0-249-184.sslip.io`; override `PUBLIC_HOST` to match the deployment host. Deployment must be performed on the server.
