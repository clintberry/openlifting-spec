# OpenLifting Workout Format — v1

A plain-text format for lifting programs that people can write by hand and apps can run.

- **People** edit plain YAML, one set per line.
- **Apps** load it with any YAML parser, walk you through every set and rest timer, work out the weights, and log the results in the same shape.

```yaml
openlifting: 1
name: Radically Simple Muscle
units: lb

workouts:
  - id: w1-a
    name: Week 1 · A — Bench Focus
    blocks:
      - exercise: bench-press
        sets:
          - { warmup: 10, weight: bar }
          - { warmup: 5,  weight: 55% }
          - { warmup: 1,  weight: 85%, rest: 3-5m }
          - { top: 5-7,   weight: TW,  rest: 3-5m }
          - { backoff: AMRAP, weight: 85% }
```

See [programs/radically-simple-muscle.yaml](programs/radically-simple-muscle.yaml) for a full program.

---

## 1. Core idea: TW, the variable weight

Every exercise in a workout has one **variable weight, TW (Target Weight)**. It is the one number the lifter picks, usually the top set's weight. The set that uses it says so explicitly with `weight: TW`. Most other loads are written relative to it:

- `weight: 85%` means 85% of TW.
- `weight: -10lb` means 10 lb less than the previous set.

The app suggests TW from your history and the progression rule (§6). You can change it before starting the exercise, and every other load updates to match.

---

## 2. File structure

```yaml
openlifting: 1                 # required: format version
name: Radically Simple Muscle   # required
id: rsm                        # optional; a stable id for logs (default: name in kebab-case)
units: lb                      # lb | kg (default lb). Numbers without a unit use this.
schedule: rotate               # rotate = do workouts in listed order, then loop
notes: Free text.

defaults:                      # all optional
  prep: 5-8m light cardio      # general warm-up shown at the start of every workout
  increment: 5lb               # rounding step for calculated loads
  bar: 45lb                    # what `weight: bar` weighs
  progress: +2.5-5lb           # default progression rule (§6)
  rest:                        # rest after a set of this type, if the set doesn't say
    top: 3m
    work: 3m
    backoff: 3m

exercises:                     # optional library, keyed by exercise id
  bench-press:
    name: Bench Press
    equipment: barbell
    options: [Flat, Low-Incline]

workouts:
  - id: w1-a                   # required, unique
    name: Week 1 · A — Bench Focus
    week: 1                    # optional, for display/grouping
    prep: 5-8m light cardio    # overrides defaults.prep
    notes: …
    blocks: [ … ]              # §3
```

### Exercise library fields

| field       | meaning |
|-------------|---------|
| `name`      | Display name. If an exercise id is used but not defined here, the app turns the id into a name (`db-hammer-curl` → "Db Hammer Curl"). |
| `equipment` | `barbell` · `dumbbell` · `cable` · `machine` · `bodyweight` · `weighted-bodyweight` · `plate` · `other`. **Dumbbell loads are per dumbbell.** For `weighted-bodyweight`, TW is the *added* weight (§4). |
| `options`   | Interchangeable variants (grip, bench angle, implement). The lifter picks one and the log records it. |
| `increment` | Smallest load step for this exercise (overrides `defaults.increment`). |
| `bar`       | Bar weight for this exercise (e.g. `25lb` for an EZ bar). |
| `progress`  | Progression rule (§6). |
| `notes`     | Cues and setup notes. |

The **exercise id** is the key for history. Every block that uses `deadlift`, whether a heavy or a light day, logs to the same history.

---

## 3. Blocks

A workout is an ordered list of **blocks**. A block is one exercise, a superset, or a choice between exercises.

### Exercise block

```yaml
- exercise: deadlift           # id (required)
  label: Light Deadlift        # optional display name for this block
  progress: none               # optional override for this block only
  notes: Keep it fast and crisp.
  sets:                        # required (§4)
    - { work: 5, sets: 3, weight: 85% of deadlift, rest: 3m }
  fallback:                    # optional replacement set list
    when: Can't do 10 bodyweight reps yet
    sets:
      - { work: AMRAP, sets: 3, weight: BW, rest: 3m }
```

`fallback` gives a second set list that the lifter can switch to during the workout, for example "can't do this yet" or "machine is taken". The app shows `when` as the reason.

### Choice block

```yaml
- choose:
    - exercise: weighted-chin-up
      sets:
        - { top: 8-10, weight: BW+TW }
        - { backoff: AMRAP, weight: BW }
    - exercise: lat-pulldown
      sets:
        - { top: 8-10, weight: TW }
        - { backoff: 8-10+, weight: 85% }
  notes: Pick one.
```

The lifter picks one of the listed exercise blocks, and the app runs only that one. Each option logs to its own exercise history. Use `choose` when the alternatives are **different exercises** with their own weights. Use `options` (§2) for variants of the same exercise, such as flat vs. incline bench, that share one history.

The app should suggest the option picked last time.

### Superset block

```yaml
- superset:
    - exercise: cable-fly-high-to-low
      sets:
        - { work: 10-15, sets: 3, weight: TW, rest: 3m }
    - exercise: db-hammer-curl
      sets:
        - { top: 8-10, weight: TW }
        - { backoff: AMRAP, weight: 85% }
        - { drop: AMRAP, weight: -10lb }
        - { drop: AMRAP, weight: -10lb }
  notes: Do the curls during the fly rest.
```

How a superset runs:

1. Each member's sets are split into **clusters**. A cluster is one set plus any `drop` or `restpause` sets right after it. The hammer curls above form two clusters: `[top]` and `[backoff, drop, drop]`.
2. The app takes turns between members, one cluster at a time: fly 1 → curl top → fly 2 → curl back-off + drops → fly 3. A member that runs out of clusters is skipped.
3. Inside a superset, **only rests written on the set count**. `defaults.rest` does not apply. A set's rest timer starts when that set ends and keeps running while you do the other member's cluster. In the example, the fly's 3-minute rest includes the curls.

---

## 4. Sets

Each set is a YAML mapping. **The set type is the key and the reps are its value.** Every other setting is a named field:

```yaml
- { top: 5-7, weight: TW, rest: 3-5m }
```

Writing one set per line in `{ … }` style keeps a program compact and lined up like a table. A set can also be written in normal block style; both mean the same thing:

```yaml
- backoff: AMRAP
  weight: 85%
  optional: { top_reps_at_least: 5 }
  note: Hit 5? Back-off is optional — reward!
```

### Fields

| field      | required | meaning |
|------------|----------|---------|
| *type*: reps | yes | Exactly one of the types below, with reps as its value. |
| `weight`   | depends on type | Load for the set (see Weight). |
| `rest`     | no | Rest **after** this set (see Rest). |
| `sets`     | no | Repeat this set N times (default 1). Each copy gets the same rest. |
| `optional` | no | `true`, or `{ top_reps_at_least: N }` (see Optional sets). |
| `note`     | no | A cue shown for this set. Quote it if it contains `,` `:` `{` `}` or `#`. |

### Type

| type        | meaning | default weight | counts as a working set? |
|-------------|---------|----------------|--------------------------|
| `warmup`    | Warm-up / ramp-up set | — (required) | no |
| `top`       | The main heavy set. Normally `weight: TW`, and it decides progression. | `TW` | yes |
| `work`      | Ordinary working set (straight sets) | `TW` | yes |
| `backoff`   | Lighter set after the top set | same as previous set | yes |
| `drop`      | Drop set: lower the weight and go again **right away**, with no rest before it | — (required) | yes |
| `restpause` | Same weight, short rest (taken from the previous set's `rest`), go again | same as previous set | yes |

`top` and `work` default to `TW`. In program files, still write `weight: TW` on the top set so the variable weight is easy to spot. If a block has no `top` set, TW is the weight of the first `work` set.

### Reps (the value of the type key)

| value   | meaning |
|---------|---------|
| `5`     | exactly 5 reps |
| `8-10`  | rep range (target the top of it) |
| `AMRAP` | as many reps as possible |
| `5+`    | at least 5, then as many as possible |
| `5-8+`  | aim for 5–8, and keep going if you can |
| `any`   | unspecified; the lifter decides (useful for "1 light set") |

For progression, `5-8+` counts as reaching the top of its range at 8 reps.

### Weight

| value             | meaning |
|-------------------|---------|
| `TW`              | the variable weight for this exercise |
| `85%`             | 85% of TW, rounded to the nearest increment |
| `85% of squat`    | 85% of the **most recent logged `top` set** of exercise `squat`, not counting today. If there is none, the app asks. |
| `-10lb`, `+5`     | relative to the previous set's weight |
| `135`, `60kg`, `45lb` | absolute weight |
| `bar`             | empty bar (`bar` weight of the exercise or program) |
| `light`           | lifter chooses something light; the app doesn't calculate it |
| `BW`              | bodyweight only |
| `BW+TW`           | bodyweight plus TW (weighted dips, chin-ups) |
| `BW+25`           | bodyweight plus 25 |

For `weighted-bodyweight` exercises, TW is the added weight. So `50%` means bodyweight + 50% of the added weight, and `-10lb` takes 10 lb off the added weight.

### Rest

`rest` is the rest **after** the set. It takes either a short form or a nested form:

```yaml
rest: 3m                       # fixed
rest: 3-5m                     # range: target 3m, max 5m
rest: { min: 3m, max: 5m }     # same as above, written out
```

Durations: `90s`, `3m`, `1m30s`.

Rules, applied in this order:

1. The next set is a `drop` → no rest (0s).
2. The set has `rest` → use it.
3. Not in a superset, and `defaults.rest.<type>` exists → use it.
4. Otherwise no timer; the lifter taps "next" when ready.

There is no rest after the last set of a block. Moving between exercises is up to the lifter.

### Optional sets

- `optional: true`: the app offers the set and lets the lifter skip it.
- `optional: { top_reps_at_least: 5 }`: the set is required unless the lifter got at least 5 reps on today's `top` set. In that case the app offers a skip.

---

## 5. Running a workout (for app developers)

1. Show `prep`, if there is one.
2. For each block, in order:
   - For a `choose` block, have the lifter pick an exercise first.
   - Pick the option (if `options`) and confirm TW (suggested by §6, editable).
   - Expand sets with `sets: N` into N copies, and expand supersets into turn order (§3).
   - Calculate each set's load: resolve relative loads (`%`, `-10lb`, `of`) in order, then round to the increment. Show the plates or dumbbell size if the app supports it.
   - For each set: show the target, record the actual weight and reps, then run the rest timer (§4 rules).
3. Save the log (§7).

If the lifter changes a set's actual weight, later sets that use **relative** loads (`-10lb`, `restpause`, `backoff` with no weight) are recalculated from the actual weight. `%` loads stay based on TW.

---

## 6. Progression

```yaml
progress: +2.5-5lb             # add 2.5–5 lb once you hit the top of the rep range
progress: +5-10lb              # lower body
progress: none                 # never suggest a new TW from this block
```

The rule is checked **after each session, separately for each exercise**:

- **Trigger:** the `top` set reached the top of its rep range (`top: 5-7` → 7 reps). If there's no `top` set, every `work` set must reach the top of its range.
- **Increase:** add the amount. For a range (`2.5-5lb`), the app suggests the smallest valid step for the exercise's increment that is ≥ the minimum (with a 5 lb increment that's +5). The lifter can change it.
- Otherwise TW stays the same.

Which TW the app suggests next time: use the most recent logged session for this exercise from a block **without** `progress: none`, then apply the rule. Light days (`progress: none`, `85% of …`) get logged but don't change TW.

Exercise `progress` overrides `defaults.progress`, and block `progress` overrides both. Bodyweight-only AMRAP work (no load to add) should use `progress: none`.

---

## 7. Log format

Logs use the **same set shape** with real numbers filled in, so one loader handles programs and logs.

```yaml
openlifting-log: 1
program: rsm
workout: w1-a
started: 2026-10-31T07:02:00-06:00
finished: 2026-10-31T08:01:00-06:00
units: lb
bodyweight: 192
entries:
  - exercise: bench-press
    option: Flat
    tw: 205
    sets:
      - { warmup: 10, weight: 45 }
      - { warmup: 5,  weight: 95 }
      - { top: 7,     weight: 205, rest: 4m10s, rpe: 9 }
      - { backoff: 11, weight: 175 }
  - exercise: weighted-dip
    tw: 45
    sets:
      - { top: 9,  weight: BW+45, rest: 3m }
      - { work: 8, weight: BW+35, note: "dropped 10, shoulder felt tight" }
      - { drop: 14, weight: BW }
  - exercise: front-plate-raise
    sets:
      - { work: 0, weight: 45, skipped: true }
notes: Gym was packed, swapped order of flys and curls.
```

Differences from program sets:

- Reps and weight are always concrete numbers (`BW`, `BW+45` allowed). No `%`, `TW`, ranges, `+`, `AMRAP`, or `any`.
- `rest` is the rest actually taken.
- Optional extra fields: `rpe`, `rir`, `skipped: true`.
- No `sets: N`. Each performed set gets its own entry.

---

## Parsed model

What a loader should produce after normalizing the YAML. Apps should work with this, not the raw values.

```ts
type Kind = "warmup" | "top" | "work" | "backoff" | "drop" | "restpause";
type Unit = "lb" | "kg";

interface Range { min: number; max: number }          // exact 5 → {min:5,max:5}

type Reps =
  | (Range & { open?: true })  // open = "+": keep going past max (5+ → {min:5,max:5,open:true})
  | "amrap" | "any";

type Load =
  | { type: "tw" }
  | { type: "percent"; value: number; of?: string }    // of = exercise id
  | { type: "relative"; delta: number; unit: Unit }
  | { type: "absolute"; value: number; unit: Unit }
  | { type: "bar" } | { type: "light" }
  | { type: "bodyweight"; plus?: "tw" | { value: number; unit: Unit } }
  | { type: "inherit" };                               // same as previous set

interface SetSpec {
  kind: Kind;
  reps: Reps;
  load: Load;                // defaults from §4 applied
  restSec?: Range;           // after rest rules (§4) are applied; undefined = untimed
  optional?: true | { topRepsAtLeast: number };
  note?: string;
}

interface ExerciseBlock {
  type: "exercise";
  exercise: string;          // id
  label?: string;
  progress?: Progress;
  notes?: string;
  sets: SetSpec[];           // `sets: N` already expanded
  fallback?: { when: string; sets: SetSpec[] };
}

interface SupersetBlock { type: "superset"; members: ExerciseBlock[]; notes?: string }

interface ChoiceBlock { type: "choose"; options: ExerciseBlock[]; notes?: string }

type Block = ExerciseBlock | SupersetBlock | ChoiceBlock;

type Progress = "none" | { add: Range; unit: Unit };
```

### Validation rules

- Each set has exactly one type key (`warmup`, `top`, `work`, `backoff`, `drop`, `restpause`).
- `warmup` and `drop` must have `weight`.
- A block has at most one `top` set, unless the extra copies come from `sets: N`.
- `% of <id>` must name an exercise id.
- Unknown keys are allowed but ignored, so apps can add their own (prefix them with `x-`, e.g. `x-tempo: 3-1-1`).
