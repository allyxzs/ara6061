# Urban Water & Floods Planner · ARA 6061

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6061/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6061/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Urban Water & Floods Planner logo">

**Registry of known flood-prone spots.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Registry of known flood-prone spots. The demo is offline and deterministic: same input, same output, every time.

- Register each spot with street corner, photo and the rain level when it floods: memory fades, a dated record helps the whole block plan safer routes.
- A flood registry is educational planning, not a forecast: never cross flooded streets, and in an emergency call the emergency services and follow Civil Defense guidance.
- Progress is information, not pressure: a slower city week is data for the plan, and real life sets the pace before any deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your neighbors, your home or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60610> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Known flood-prone spots to register** = `36.0`
- **Already registered with photos** = `12.0`
- **Spots checked per week** = `3.0`
- **Weeks before rainy season** = `8.0`

Outputs:

- **Spots still to register**: `24.0`
- **Needed per week**: `3.0`
- **Projected registered spots**: `36.0`
- **Registry progress (%)**: `33.33`

```console
$ ./bin/ara6061 demo
Urban Water & Floods Planner
{"agent": "ara6061", "name": "Urban Water & Floods Planner", "inputs": [36.0, 12.0, 3.0, 8.0], "result": [24.0, 3.0, 36.0, 33.33]}
$ ./bin/ara6061 calculate 36.0 12.0 3.0 8.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6061","port":60610}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Health and emergencies are educational only: in an emergency, call the emergency services. It does not replace Civil Defense or emergency services: in a flood, follow official guidance and never cross flooded streets. A flood registry is educational planning, not a forecast: never cross flooded streets, and in an emergency call the emergency services and follow Civil Defense guidance.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
