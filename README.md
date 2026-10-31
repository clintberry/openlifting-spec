# OpenLifting Spec

A plain-text format for lifting programs that you can edit by hand and any app can run.

Write your program once in YAML. An app that supports the format can load it, take you through each workout set by set (weights calculated, rest timers running), log what you actually lifted, and suggest next session's weights.

```yaml
- exercise: bench-press
  sets:
    - { warmup: 10,     weight: bar }
    - { warmup: 5,      weight: 55% }
    - { warmup: 1,      weight: 85%, rest: 3-5m }
    - { top: 5-7,       weight: TW,  rest: 3-5m }
    - { backoff: AMRAP, weight: 85% }
    - { drop: AMRAP,    weight: -10lb }
```

## How it works

- **One number per exercise.** You choose a Target Weight (`TW`). Warm-ups, back-offs and drop sets are written relative to it (`85%`, `-10lb`), so when TW changes, the whole exercise updates.
- **Sets are small YAML objects.** The set type is the key and the reps are its value. `weight`, `rest`, `sets`, `optional` and `note` are optional fields.
- **Set types:** `warmup`, `top`, `work`, `backoff`, `drop`, `restpause`.
- **Supersets, fallbacks and optional sets** are built in, for example "do curls during the fly rest", "can't do 10 chin-ups yet?" and "hit 5 reps and the back-off is optional".
- **Progression rules** like `progress: +2.5-5lb`: once you hit the top of the rep range, the app suggests a heavier TW next time.
- **Logs use the same shape** with real numbers filled in, so one parser reads both programs and logs.

## Files

| file | what it is |
|------|-----------|
| [SPEC.md](SPEC.md) | The full format: file structure, set fields, rest rules, progression, log format, and the data model apps should parse into |
| [programs/radically-simple-muscle.yaml](programs/radically-simple-muscle.yaml) | A complete 2-week, 6-workout program written in the format |

## Writing a program

1. Copy the example program.
2. List your exercises under `exercises:` and give each one an id (`bench-press`, `db-hammer-curl`).
3. For each workout, add `blocks:`, either an `exercise:` with its `sets:` or a `superset:` of several exercises.
4. Write one set per line.

Any YAML editor works. Set lines that contain commas or colons in a `note` need quotes.

## Building an app

Load the file with any YAML parser, then normalize it into the parsed model at the end of [SPEC.md](SPEC.md#parsed-model). §5 of the spec covers how to run a workout: expanding repeated sets, ordering supersets, calculating loads, and applying the rest rules.

## Status

Draft v1. The format may still change before it's stable. Open an issue with feedback or with programs that don't fit the format.
