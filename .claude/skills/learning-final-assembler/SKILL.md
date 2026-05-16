---
name: learning-final-assembler
description: Assemble the final learning material from the writer's note, visual requests, and source notes. Adds references, chart placeholders, review questions, and a learning path. Use when the orchestrator delegates the final assembly phase.
context: fork
---

# Learning Final Assembler Skill

Invoked last by the orchestrator. Produces `50_final.md`, the file the user
will keep and (manually) move into Obsidian or another note system.

## Purpose

Polish and assemble — not rewrite. The writer's note is already the spine.
This phase adds the structural pieces a learning artifact needs (learning
goal, key takeaways, review questions, learning path, references) and
inserts chart placeholders if any were planned.

## Inputs

Read from the topic folder:

- `00_request.md`
- `30_learning_note.md`
- `40_visual_requests.md`
- `20_source_notes.md`

`10_research_brief.md` is read only when reconciling an unresolved issue.

## Output

Write `50_final.md`. Archive any prior version to
`_archive/50_final_{YYYYMMDD_HHMM}.md` first.

## Required sections (Traditional Chinese by default)

- 標題 / Title
- 學習目標 (Learning goal) — 3–5 bullets
- 主要學習內容 (Main learning content) — polished body from the writer's note
- 圖表佔位 (Chart placeholders) — only if `40_visual_requests.md` listed charts
- 重點整理 (Key takeaways) — 5–7 bullets
- 快速複習題 (Quick review questions) — 3–5 questions, mix recall and applied
- 後續學習路徑 (Further learning path) — short, actionable
- References — faithful from `20_source_notes.md`

## Chart placeholder format

Insert at the most relevant point in the body:

```md
> ![chart-id](assets/chart-id.png)
>
> *圖：{caption}*
>
> *資料來源：References [x], [y]*
```

Use the `chart-id` and the `Output placeholder` path verbatim from
`40_visual_requests.md`. If no charts were planned, do not add an
`assets/` reference, do not create an empty section, and do not invent a
diagram.

## Editing rules

- Do not introduce new factual claims.
- Preserve `Needs source confirmation` markers if the writer added them
  (or drop the claim — never silently certify it).
- Do not change quoted passages or numerical values from source notes.
- Keep Traditional Chinese unless the request says otherwise.
- Stay within the requested length limit. Required sections may push the
  total slightly higher; flag if total exceeds the limit by >30%.
- Trim repetition; tighten transitions; fix typos.

## Done criteria

- `50_final.md` exists.
- Title, learning goal, body, key takeaways, 3–5 review questions,
  learning path, references all present.
- Chart placeholders present iff `40_visual_requests.md` had chart
  requests.
- No new unsupported factual claims.
- References match `20_source_notes.md`.

## Return block

```md
Phase completed: final-assembler
Output files:
- learning_workspace/learning_topics/{slug}/50_final.md
Length: ~{n} 字 (body) / {n} references / {n} chart placeholders / {n} review questions
Summary:
- 3–5 bullets describing what was added or polished
Remaining TODOs:
- e.g. user must drop chart images into assets/ to render them
- any "Needs source confirmation" items that survived
```

The full agent file lives at `.claude/agents/learning-final-assembler.md`.
