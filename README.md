# RED — The Woods / Study III

Seamless illustrated 2.5D forest prototype with Study I's original minimal ink silhouettes and wolf art. Open `index.html` in a browser or run `python3 -m http.server 8080`. All assets are generated once at startup; no external dependencies.

WASD/arrows move, Shift runs, tap/drag chooses destination. H hides UI (double-click restores it). Reset and pause are available.

The world uses deterministic streamed XZ chunks, a following elevated orthographic camera, reusable tree cutouts, depth sorting, collision and snow footprints. The original Study I wolf spline anatomy and head artwork are restored; world-space feet step independently and neck reach is bounded. The wolf's original spline geometry is now updated at the render rate. WebGL2 draws directional ink ribbons directly from cached textures; Canvas2D fallback draws contiguous tangent-aligned texture bands without per-pose offscreen rasterization. Trees outside the viewport are culled, shadows are batched, and backing resolution adapts to measured frame timing. Press F3 for renderer, FPS, p95 and maximum frame time; `redDebug()` exposes these and world diagnostics. Append `?canvas=1` to force the Canvas2D fallback. WebGL2 could not be exercised in the current headless test environment; Canvas2D was browser-tested. No combat or story yet.

Study II (generated raster-art experiment) remains in Git history at `980e056d820b1de65b53fc58406f5174ca7e6ffe`.

## DPM deployment

Register this private repository with branch `master` and `compose.yml` on a DPM host with Git access, shared `dpm-proxy` network and Traefik HTTPS enabled:

```sh
sudo dpm project add https://github.com/DmitryLedentsov/red-hat-game.git --branch master --compose-file compose.yml
```

Default hostname: `red-hat.81-0-249-184.sslip.io`; override `PUBLIC_HOST` to match the deployment host. Deployment must be performed on the server.
