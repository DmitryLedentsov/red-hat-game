# RED — The Woods / Study I

Interactive ink-and-paper visual study. No dependencies or external assets. Open `index.html` in a browser, or run `python3 -m http.server 8080`.

WASD/arrows move, Shift runs, tap/drag chooses destination. H hides UI (double-click restores it). Reset and pause are available.

The forest and paper are seeded procedural Canvas 2D textures. The wolf has a continuous deforming spine, four independent stepping feet, and a head that follows the player; directional hatching is generated in local curve coordinates. The projection is an oblique XZ ground plane with depth sorting. No combat or story yet.

## DPM deployment

Register this private repository with branch `master` and `compose.yml` on a DPM host with Git access, shared `dpm-proxy` network and Traefik HTTPS enabled:

```sh
sudo dpm project add https://github.com/DmitryLedentsov/red-hat-game.git --branch master --compose-file compose.yml
```

Default hostname: `red-hat.81-0-249-184.sslip.io`; override `PUBLIC_HOST` to match the deployment host. Deployment must be performed on the server.
