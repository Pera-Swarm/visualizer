# AGENT.md

Guidance for AI coding agents working in this repository.

## Project

`pera-swarm-visualizer` — a browser GUI that renders the Pera Swarm robot arena in 3D
with Three.js. It is a static, client-only app: it subscribes to an MQTT broker over
WebSockets and draws the robots, obstacles and arena it is told about. There is no
backend in this repo.

## Commands

| Command | Purpose |
| --- | --- |
| `pnpm install` | Install dependencies (pnpm only — `packageManager` is pinned, Node >= 24) |
| `pnpm run dev` | Build dev bundle, then start webpack-dev-server on :8080 with HMR |
| `pnpm run build` | Clean, lint, copy assets, build production bundle into `build/` |
| `pnpm run lint` | ESLint over `src/js/` |
| `pnpm run format` | Prettier over the repo |
| `pnpm run deploy` | Publish `build/` to GitHub Pages |

There is no test suite. `pnpm run lint` plus `pnpm run build` is the verification step
for any change.

## Running it

The app needs MQTT credentials. Pass them once as query parameters; they are cached in
`localStorage` afterwards:

```
http://localhost:8080/?username={user}&password={password}
```

Optional overrides also read from `localStorage`: `pera-swarm-server`,
`pera-swarm-port`, `pera-swarm-path`, `pera-swarm-channel`.

## Layout

```
src/js/app.js                  entry point
src/js/app/main.js             wires every component together
src/js/app/components/         Three.js objects: robot, obstacle, camera, light,
                               renderer, controls, environment, animation, label
src/js/app/managers/           mqttClient.js (all broker I/O), datGUI.js, interaction.js
src/js/app/model/              scene model and textures
src/js/app/loaders/            STL / GLTF loaders
src/js/app/helpers/            stats, mesh and URL helpers
src/js/data/config.js          single mutable app-state/config object
src/css/                       SCSS, compiled by webpack
src/public/                    dev-server document root; assets/ is copied into build/
build/                         generated — never edit
```

## Conventions

- ES modules, ES2018 syntax, Babel + webpack. Browser only — no Node APIs in `src/js`.
- Formatting is enforced by Prettier: 4-space indent, single quotes, semicolons,
  90-column width, no trailing commas. Run `pnpm run format` rather than hand-aligning.
- `src/js/data/config.js` is the shared state object. Most components read from and
  mutate it directly; follow that pattern instead of introducing a new store.
- Robots and obstacles carry a *reality* flag (`R` real, `V` virtual, `M` mixed).
  Anything that creates or filters scene objects must respect `config.selectedReality`
  and `config.mixedReality`.
- All broker topics are declared and subscribed at the top of
  `src/js/app/managers/mqttClient.js`. Add new message handling there, next to the
  existing `topic == ...` branches.
- `src/public/js/*.bundle.js` are build output that happens to be committed. Do not
  edit them by hand.

## Notes for agents

- Do not add dependencies for things Three.js, the DOM or the standard library already
  do. The bundle is shipped to browsers.
- Changes that affect rendering cannot be proven by lint alone; say so, and state what
  you checked, rather than claiming visual behaviour is verified.
- `pnpm-lock.yaml` is authoritative. Do not regenerate it as a side effect of unrelated
  work.
