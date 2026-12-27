# Creative Packaging Planner · ARA 4965

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4965/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4965/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Creative Packaging Planner logo">

**Local creative packaging planner with goals, tasks, deadlines and on-device reminders.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Local creative packaging planner with goals, tasks, deadlines and on-device reminders. The demo is offline and deterministic: same input, same output, every time.

- A delivery date becomes a weekly number: pieces left divided by workshop weeks. Adjust the pace, never the sanding, the curing time or the rest day for hands and eyes.
- Prototype the box at real size with the real product inside: drop it, stack it, open it with one hand, and only then refine the artwork.
- Progress is information, not pressure: a slower workshop week is data for the plan, and curing time and rest for hands and eyes come before speed to delivery.
- Everything stays on this device: export a local JSON backup you control; nothing about your home, floor plans, home photos or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:49650> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Planned packaging pieces** = `26.0`
- **Already done** = `6.5`
- **Done per week** = `1.0`
- **Weeks in the plan** = `9.0`

Outputs:

- **Still to do**: `19.5`
- **Needed per week**: `2.17`
- **Projected by the deadline**: `15.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4965 demo
Creative Packaging Planner
{"agent": "ara4965", "name": "Creative Packaging Planner", "inputs": [26.0, 6.5, 1.0, 9.0], "result": [19.5, 2.17, 15.5, 25.0]}
$ ./bin/ara4965 calculate 26.0 6.5 1.0 9.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4965","port":49650}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your floor plans and home photos never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device, and floor plans and home photos stay on this device only. Respect design copyright; use commercial plans under their licence. Structural, electrical and gas work belongs to licensed professionals. Prototype the box at real size with the real product inside: drop it, stack it, open it with one hand, and only then refine the artwork.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (49xx · Design, Objects & Interiors).
