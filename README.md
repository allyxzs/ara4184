# Young Pets Guide · ARA 4184

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4184/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4184/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Young Pets Guide logo">

**Interactive guide to young pets with educational guidance, myths vs facts and FAQs.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Interactive guide to young pets with educational guidance, myths vs facts and FAQs. The demo is offline and deterministic: same input, same output, every time.

- Myths travel faster than facts: check any tip against your veterinarian or a trusted animal-health source before trying it.
- Young pets grow fast and can get sick fast: feeding, vaccines and socialization timing belong in a plan made with your veterinarian.
- Progress is information, not pressure: a slower week is data for the plan, never a failure of care.
- Everything stays on this device: export a local JSON backup you control; nothing about your pet or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:41840> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Guide topics** = `24.0`
- **Topics read** = `11.0`
- **Topics per week** = `4.0`
- **Weeks of reading** = `5.0`

Outputs:

- **Topics remaining**: `13.0`
- **Needed per week**: `2.6`
- **Projected topics read**: `24.0`
- **Read so far (%)**: `45.83`

```console
$ ./bin/ara4184 demo
Young Pets Guide
{"agent": "ara4184", "name": "Young Pets Guide", "inputs": [24.0, 11.0, 4.0, 5.0], "result": [13.0, 2.6, 24.0, 45.83]}
$ ./bin/ara4184 calculate 24.0 11.0 4.0 5.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4184","port":41840}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Data about your pet and about you never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: it does not replace a veterinarian and gives no diagnosis or treatment. Health decisions belong with your vet; in an emergency, seek veterinary care immediately. Young pets grow fast and can get sick fast: feeding, vaccines and socialization timing belong in a plan made with your veterinarian.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (41xx · Pets, Domestic Animals & Animal Care).
