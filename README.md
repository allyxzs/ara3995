# Family Money Planner · ARA 3995

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Family Money Planner logo">

**Financial planner for family money education with adjustable goals, deadlines and priorities.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Financial planner for family money education with adjustable goals, deadlines and priorities. The demo is offline and deterministic: same input, same output, every time.

- A goal with a deadline turns into a monthly number: remaining divided by months left.
- Priorities are yours to rank: this planner only does the arithmetic you ask for.
- If the monthly amount does not fit, change the deadline or the goal, not the math.
- Review monthly: progress percent shows whether the pace still matches the plan.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:39950> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Goal amount** = `6000.0`
- **Already set aside** = `600.0`
- **Monthly contribution** = `300.0`
- **Months until the deadline** = `18.0`

Outputs:

- **Still to set aside**: `5400.0`
- **Monthly amount needed**: `300.0`
- **Projected at deadline (current pace)**: `6000.0`
- **Progress so far (%)**: `10.0`

```console
$ ./bin/ara3995 demo
Family Money Planner
{"agent": "ara3995", "name": "Family Money Planner", "inputs": [6000.0, 600.0, 300.0, 18.0], "result": [5400.0, 300.0, 6000.0, 10.0]}
$ ./bin/ara3995 calculate 6000.0 600.0 300.0 18.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3995","port":39950}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your financial numbers never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational organization tool only: no personalized financial advice, no bank connection, no promise of return, and no product, investment, loan, tax or insurance recommendation for your case. Every number is one you type, rates are assumptions you choose, and scenarios are arithmetic, not forecasts. Real decisions need your own research and, when it matters, a qualified professional and official sources (bank statements, contracts, tax authority, insurer).

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked financial case, variant factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (39xx · Personal Finance & Everyday Economy).
