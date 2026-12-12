# RED — The Woods / Study II

Seamless illustrated 2.5D forest prototype. Open `index.html` in a browser or run `python3 -m http.server 8080`. All assets are embedded; no external dependencies.

WASD/arrows move, Shift runs, tap/drag chooses destination. H hides UI (double-click restores it). Reset and pause are available.

The world uses deterministic streamed XZ chunks, a following elevated orthographic camera, depth-sorted tree sprites, collision and snow footprints. The art includes six hand-drawn-style generated tree cutouts, character views, a wolf head and cached ink textures. The wolf has deformable spline anatomy, independently stepping feet and a tracking head. Canvas 2D with cached assets and bounded rendering resolution. No combat or story yet.

## DPM deployment

Register this private repository with branch `master` and `compose.yml` on a DPM host with Git access, shared `dpm-proxy` network and Traefik HTTPS enabled:

```sh
sudo dpm project add https://github.com/DmitryLedentsov/red-hat-game.git --branch master --compose-file compose.yml
```

Default hostname: `red-hat.81-0-249-184.sslip.io`; override `PUBLIC_HOST` to match the deployment host. Deployment must be performed on the server.
