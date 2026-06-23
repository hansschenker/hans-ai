# RxJS Marble Diagram Pattern

Three-diagram composite for visualizing RxJS operator pipelines and stream timing.

## Label Abbreviations

Use these abbreviations consistently in all diagram labels (section names, milestone labels, timeline entries):

| Full form | Abbreviation |
|-----------|-------------|
| `source$` | `ss$` |
| `inner$` | `is$` |
| `next()` / emit | `n` |
| `complete()` | `c` |
| `error()` | `e` |

**Conceptual model:** An Observable is an infinite sequence of `{T, a}` pairs — time and value. Emissions are written as `n(T, a)` to make this pair explicit and self-documenting.

**Inner observable color coding:** When a diagram has multiple inner observables, assign each a distinct color so values can be traced from source to output. Apply to: the `is$` label, the value chars in the `is$` marble string row, and the same value chars in the `output$` row.

| Inner observable | Color | CSS class |
|-----------------|-------|-----------|
| `is$(1)` | amber `#f59e0b` | `.from-1` |
| `is$(2)` | green `#10b981` | `.from-2` |
| `is$(3)` | purple `#a855f7` | `.from-3` |

CSS to add:
```css
.from-1 { color: #f59e0b; font-weight: 700; }
.from-2 { color: #10b981; font-weight: 700; }
.from-3 { color: #a855f7; font-weight: 700; }
.label.is1 { color: #f59e0b; }
.label.is2 { color: #10b981; }
.label.is3 { color: #a855f7; }
```

Note: these colors intentionally match the `stroke` color on the corresponding inner node in the flowchart (`inner1` = amber, `inner2` = green, `inner3` = purple), creating a consistent visual identity across all three diagrams.

**Examples:**
- Section name: `ss$` (not `source$`), `is$ (from 1)` (not `inner$ (from 1)`)
- Milestone label for a next emission of value `1` at 10ms: `n(10ms,1)`
- Milestone label for a next emission of value `a` at 20ms: `n(20ms,a)`
- Milestone label for complete at 70ms: `c(70ms)`
- Milestone label for error at 30ms: `e(30ms)`
- Timeline entry: `ss$ n(10ms,1)` (not `source emits 1`)
- The `T` in `n(T,a)` is the absolute wall-clock ms position in the diagram

## Marble Notation Spec

| Symbol | Meaning |
|--------|---------|
| `-` | 10ms frame (no emission) |
| `a`, `1`, any char | `next()` emission with that value |
| `\|` | `complete()` |
| `#` | `error()` |
| `(abc)` | Synchronous group — all values emitted at same frame |
| `^` | Subscription point (hot observables) |

**Parsing rule:** Walk the marble string left to right. Each `-` or emitting character advances the clock by 10ms. Characters inside `()` are synchronous — all share the same timestamp, clock advances by 10ms after the closing `)`.

### Examples

```
-1--2---3-|       → next(1)@10ms, next(2)@30ms, next(3)@60ms, complete@70ms
--a-b-c-|         → next(a)@20ms, next(b)@40ms, next(c)@60ms, complete@80ms
---#              → error@30ms
(123)|            → next(1)@0ms, next(2)@0ms, next(3)@0ms, complete@10ms
-^--a-b-|         → subscribed@10ms, next(a)@30ms, next(b)@50ms, complete@70ms
```

---

## Three-Diagram System

### Diagram 1: Flowchart (operator pipeline)

Shows the chain of operators — the *structure* layer.

```mermaid
flowchart LR
    src(["source$"])
    op1["map(x => x * 2)"]
    op2["filter(x => x > 2)"]
    out(["output$"])

    src --> op1 --> op2 --> out

    style src fill:#1a1a2e,stroke:#7c3aed,color:#e2e8f0
    style op1 fill:#1e293b,stroke:#3b82f6,color:#e2e8f0
    style op2 fill:#1e293b,stroke:#3b82f6,color:#e2e8f0
    style out fill:#1a1a2e,stroke:#10b981,color:#e2e8f0
```

**Rules:**
- Use `flowchart LR` (left to right) — matches reading direction of marble strings
- Source observable: rounded stadium shape `([...])`, purple border
- Operators: rectangle `[...]`, blue border
- Output observable: rounded stadium shape `([...])`, green border
- Include the operator's full expression as label (e.g. `map(x => x * 2)` not just `map`)
- For `switchMap`/`mergeMap`/`concatMap`, add a note node below showing the inner observable

### Diagram 2: Gantt (time lanes)

Shows emissions over time — the *timing* layer.

```mermaid
gantt
    title Stream Timing
    dateFormat x
    axisFormat %Lms

    section source$
    1        :milestone, m_s1, 10, 0
    2        :milestone, m_s2, 30, 0
    3        :milestone, m_s3, 60, 0
    complete :milestone, m_sc, 70, 0

    section map(x => x*2)
    2        :milestone, m_m1, 10, 0
    4        :milestone, m_m2, 30, 0
    6        :milestone, m_m3, 60, 0
    complete :milestone, m_mc, 70, 0

    section output$
    4        :milestone, m_o1, 30, 0
    6        :milestone, m_o2, 60, 0
    complete :milestone, m_oc, 70, 0
```

**Rules:**
- `dateFormat x` = Unix ms timestamp as integer
- `axisFormat %Lms` = shows values as milliseconds on axis
- Each `section` = one observable stream (source, each operator stage, output)
- Each emission = `:milestone, <unique-id>, <time_ms>, 0`
- Milestone IDs must be unique — use prefix + index (e.g. `m_s1`, `m_op1_2`)
- Label milestones with the emitted value; use `complete` for `|` and `error` for `#`
- For higher-order operators (`switchMap`, `mergeMap`): add separate sections for each inner observable, prefixed with `inner$ (from X)`
- Time unit: 1 `-` = 10ms. Group `(abc)` = all at same ms

### Diagram 3: Timeline (annotations)

Shows what happens at each key moment — the *narrative* layer.

```mermaid
timeline
    title Operator Phases
    section map(x => x*2)
        10ms : source emits 1
             : map produces 2
        30ms : source emits 2
             : map produces 4
        60ms : source emits 3
             : map produces 6
        70ms : stream completes
```

**Rules:**
- One `section` per operator (or phase if the pipeline is long)
- Each timestamp entry = the ms position of a key event
- Multiple items under one timestamp = synchronous chain (source emits → operator transforms)
- For filtering operators, note what was blocked: `filter blocks 2 (≤ 2)`
- For errors: `30ms : source throws — error propagates`
- Keep entries terse — one line per event

---

## HTML Output Template

Produce a single self-contained HTML file with all three diagrams stacked vertically.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{OPERATOR_NAME}} — RxJS Marble Diagram</title>
    <script src="https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.min.js"></script>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body {
            font-family: -apple-system, system-ui, sans-serif;
            background: #0f172a;
            color: #e2e8f0;
            padding: 32px 24px;
            max-width: 1100px;
            margin: 0 auto;
        }
        h1 {
            font-size: 1.5rem;
            font-weight: 700;
            color: #f8fafc;
            margin-bottom: 6px;
        }
        .subtitle {
            font-family: 'JetBrains Mono', 'Fira Code', monospace;
            font-size: 0.85rem;
            color: #7c3aed;
            margin-bottom: 32px;
            letter-spacing: 0.02em;
        }
        .marble-string {
            font-family: 'JetBrains Mono', 'Fira Code', monospace;
            background: #1e293b;
            border: 1px solid #334155;
            border-left: 3px solid #7c3aed;
            padding: 12px 16px;
            border-radius: 6px;
            margin-bottom: 32px;
            font-size: 0.9rem;
            line-height: 1.8;
        }
        .marble-string .label {
            color: #64748b;
            display: inline-block;
            width: 120px;
        }
        .marble-string .stream { color: #e2e8f0; }
        .marble-string .stream .emit { color: #10b981; font-weight: 600; }
        .marble-string .stream .complete { color: #3b82f6; }
        .marble-string .stream .error { color: #ef4444; }
        .section {
            background: #1e293b;
            border: 1px solid #334155;
            border-radius: 10px;
            padding: 24px;
            margin-bottom: 24px;
        }
        .section h2 {
            font-size: 0.75rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.08em;
            color: #64748b;
            margin-bottom: 16px;
        }
        .section h2 span {
            color: #3b82f6;
        }
        .mermaid { width: 100%; }
        .key-points {
            background: #1e293b;
            border: 1px solid #334155;
            border-radius: 10px;
            padding: 24px;
            margin-top: 8px;
        }
        .key-points h2 {
            font-size: 0.85rem;
            font-weight: 600;
            color: #94a3b8;
            margin-bottom: 16px;
        }
        .key-points ul {
            list-style: none;
            display: flex;
            flex-direction: column;
            gap: 8px;
        }
        .key-points li {
            font-size: 0.85rem;
            color: #94a3b8;
            padding-left: 16px;
            position: relative;
            line-height: 1.5;
        }
        .key-points li::before {
            content: '→';
            position: absolute;
            left: 0;
            color: #7c3aed;
        }
        code {
            font-family: 'JetBrains Mono', 'Fira Code', monospace;
            background: #0f172a;
            padding: 1px 5px;
            border-radius: 3px;
            font-size: 0.85em;
            color: #7dd3fc;
        }
    </style>
</head>
<body>
    <h1>{{OPERATOR_NAME}}</h1>
    <p class="subtitle">{{DESCRIPTION}}</p>

    <!-- Marble notation strings -->
    <div class="marble-string">
        <div><span class="label">source$</span> <span class="stream">{{SOURCE_MARBLE}}</span></div>
        <!-- Add one line per intermediate stream if needed -->
        <div><span class="label">output$</span> <span class="stream">{{OUTPUT_MARBLE}}</span></div>
    </div>

    <!-- Diagram 1: Operator Pipeline -->
    <div class="section">
        <h2>Operator <span>Pipeline</span></h2>
        <div class="mermaid">
{{FLOWCHART_CODE}}
        </div>
    </div>

    <!-- Diagram 2: Time Lanes -->
    <div class="section">
        <h2>Stream <span>Timing</span></h2>
        <div class="mermaid">
{{GANTT_CODE}}
        </div>
    </div>

    <!-- Diagram 3: Phase Annotations -->
    <div class="section">
        <h2>Event <span>Narrative</span></h2>
        <div class="mermaid">
{{TIMELINE_CODE}}
        </div>
    </div>

    <!-- Key points -->
    <div class="key-points">
        <h2>Key Points</h2>
        <ul>
            {{KEY_POINTS}}
        </ul>
    </div>

    <script>
        mermaid.initialize({
            startOnLoad: true,
            theme: 'dark',
            themeVariables: {
                primaryColor: '#1e293b',
                primaryTextColor: '#e2e8f0',
                primaryBorderColor: '#3b82f6',
                lineColor: '#475569',
                secondaryColor: '#0f172a',
                tertiaryColor: '#334155',
                background: '#0f172a',
                mainBkg: '#1e293b',
                nodeBorder: '#3b82f6',
            },
            gantt: {
                titleTopMargin: 20,
                barHeight: 18,
                barGap: 6,
                topPadding: 40,
                leftPadding: 140,
                fontSize: 12,
                axisFormat: '%Lms'
            },
            flowchart: {
                useMaxWidth: true,
                htmlLabels: true,
                curve: 'basis'
            }
        });
    </script>
</body>
</html>
```

---

## Common Operator Examples

### map(fn)

```
source$:  -1--2--3-|
output$:  -2--4--6-|    (fn = x => x * 2)
```

Pipeline: `source$ → map(x => x*2) → output$`

### filter(predicate)

```
source$:  -1--2--3--4-|
output$:  ------3--4-|    (predicate = x => x > 2)
```

Filtered emissions have no milestone — the lane stays empty at those timestamps.

### switchMap(fn)

```
source$:    -1------2-|
inner$(1):    -a-b-|
inner$(2):          -c-d-|
output$:    --a-b---c-d-|
```

Sections: `source$`, `inner$ (from 1)`, `inner$ (from 2)`, `output$`.
Note in key points: when source emits `2`, inner$(1) is unsubscribed immediately.

### mergeMap(fn)

```
source$:    -1--2-|
inner$(1):    -a--b-|
inner$(2):       -c--d-|
output$:    --a-c-b-d-|
```

All inner observables run concurrently — no cancellation.

### combineLatest([a$, b$])

```
a$:      -1-----3-|
b$:      ---2-----4-|
output$: ---12--32-34-|
```

Emits only after both sources have emitted at least once. Each emission from either source triggers with the latest from both.

### debounceTime(30ms)

```
source$:  -1-2-----3-|
output$:  ------2-----3-|    (30ms silence window = 3 frames)
```

Only the last value in a burst passes through after silence.

---

## Parsing Algorithm (for AI to follow)

Given a marble string, compute millisecond timestamps:

1. Initialize `clock = 0`
2. Walk each character:
   - `-` → `clock += 10`
   - `(` → start sync group; all chars until `)` share current `clock`; after `)` → `clock += 10`
   - `|` → record `{type: 'complete', time: clock}`; `clock += 10`
   - `#` → record `{type: 'error', time: clock}`; `clock += 10`
   - `^` → record `{type: 'subscribe', time: clock}`; `clock += 10`
   - any other char → record `{type: 'next', value: char, time: clock}`; `clock += 10`
3. Use the resulting event list to populate Gantt milestones and Timeline entries

**Milestone ID convention:** `m_<stream_prefix>_<index>` — e.g. `m_src_1`, `m_map_2`, `m_out_1`. Prefix must be alphanumeric only (no `$` or special chars in Gantt IDs).
