# Visual Planning Policy

The visual planner is intentionally minimal. By default it produces a
**no-chart-needed** statement, and that is the right answer for most
learning notes.

## Why a strict policy

Without restraint, the planner would happily generate a flow diagram for
every topic. The result: every note ends up with a generic concept diagram
that adds no comprehension value, costs context, and risks falsely
visualizing relationships the sources did not actually establish.

So the policy is built around two ideas:

1. Charts are for **source-supported data**, not for concepts.
2. Concept diagrams are an **opt-in extra**, not the default.

## The three-condition rule

For each candidate chart, all three must be true:

1. The numbers, comparisons, distributions, or timelines come from a real
   source listed in `20_source_notes.md`.
2. The writer **actually used those numbers** in `30_learning_note.md`
   (not just acknowledged in the brief).
3. A chart would help comprehension beyond what the prose already does.

If even one fails, no chart for that data point.

## What counts as source-supported data

Good candidates:

- Benchmark scores ("model X scored 78.4 on MMLU per their paper").
- A timeline of releases or events with explicit dates.
- A side-by-side comparison the source presents as a table.
- Distribution data (latency percentiles, accuracy spreads) the source
  measures.

Not candidates:

- An author's general claim that "approach A is faster" without numbers.
- A vague trend ("usage has grown") without a specific dataset.
- Conceptual structure (e.g. "the RAG pipeline has retriever and
  generator") — that's a concept diagram, not a data chart.

## Default outcome

For most conceptual or introductory topics — RAG, attention, vector
databases, prompt engineering basics — the correct file is:

```md
# Visual Requests

No chart needed for this topic and current source set.

Reason:
- The learning note does not rely on source-supported numerical or
  statistical data.
- {1–2 sentences specific to this topic, e.g. "本主題以概念與流程為主，
  尚未引用基準測試比較數據。"}
```

This is **not** a failure or a missing piece. It is the planner doing its
job correctly.

## When charts do make sense

Topics where charts often clear the bar:

- Benchmark comparisons across models or methods (with source numbers).
- Cost / latency analyses (with source measurements).
- Adoption or release timelines (with source-attributed dates).
- Empirical scaling laws or ablation results (with source data).

For these, the planner writes a chart request with: type, purpose, source
basis (referencing `20_source_notes.md` by number), data needed,
suggested title, suggested caption, avoid list, output placeholder path.

The chart is **not generated**. The planner produces a spec only. The user
(or a later step the user authorizes) renders the chart.

## Concept diagrams (opt-in only)

If the user explicitly asks for concept diagrams in the request, the
planner adds them in a separate section:

```md
## Concept diagrams (explicitly requested)

### concept-diagram-id
Type: flow diagram | architecture sketch | sequence diagram | other
Purpose: ...
Components / nodes:
- ...
Edges / relations:
- ...
Notes for renderer:
- ...
Output placeholder:
- assets/concept-diagram-id.png
```

Without an explicit request: no concept diagrams. Period.

## What the planner never does

- Generate images.
- Call image-generation tools.
- Invent values to "round out" a chart.
- Plan a chart for data the writer did not use in the note.
- Add concept diagrams unless explicitly requested.

## Final assembler behavior

If `40_visual_requests.md` lists charts, the assembler inserts placeholders
inline in `50_final.md`:

```md
> ![chart-id](assets/chart-id.png)
>
> *圖：{caption}*
>
> *資料來源：References [x], [y]*
```

If the file says "no chart needed", the assembler adds nothing — no empty
section, no placeholder image, no apologetic note. The final document
simply does not have figures.
