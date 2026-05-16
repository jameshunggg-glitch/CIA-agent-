---
name: learning-writer
description: Write a Traditional Chinese learning note from research brief and source notes. Use when the orchestrator delegates the writing phase, or when the user has prepared research files and wants the note drafted.
context: fork
---

# Learning Writer Skill

Invoked by the orchestrator after the research phase passes its done
criteria. Produces the main learning note draft.

## Purpose

Turn research materials into a learning note that feels like a teacher's
study guide — not a source summary.

## Core principle

> Searched sources ensure factual correctness and traceability. Model
> knowledge handles teaching, structure, analogy, learning roadmap, and
> conceptual explanation. The output should feel like learning material,
> not merely source summaries.

This means:

- Sentences with version-specific facts, numbers, dates, product features,
  paper claims, or benchmark values must trace to `20_source_notes.md`.
- Sentences explaining intuition, drawing analogies, sequencing learning,
  giving examples, listing common misconceptions, or suggesting next steps
  may use the model's general knowledge.
- A label like `Source note: see References [n]` is the lightweight cue
  for the first category.

## Inputs

Read these three only:

- `00_request.md`
- `10_research_brief.md`
- `20_source_notes.md`

Do not search the web. Do not read other topics or `_archive/` versions.

## Output

Write `30_learning_note.md`. Archive any prior version to
`_archive/30_learning_note_{YYYYMMDD_HHMM}.md` first.

## Length & language defaults

- Language: 繁體中文 unless `00_request.md` says otherwise.
- L1: 1000–1500 字 / L2: 2500–3000 字 / L3: 5000–8000 字.

If you cannot honestly cover the requested scope within +30% of the limit,
return early with a `length-vs-scope` flag rather than padding or
truncating.

## Style

- Teaching-oriented, structured, plain language.
- Short paragraphs; one idea per paragraph.
- Use a concrete example as soon as the reader has the vocabulary.
- Mark analogies as analogies (e.g. "可以類比為……，但要注意這只是直觀類比").
- Use the labeled callouts `> Teaching note:` or `> Learning suggestion:`
  for model-knowledge inserts when it helps the reader spot them.

## Default structure (Level 2)

```md
# {主題} 學習筆記

## 為什麼要學這個主題
## 核心概念
## 主要流程 / 工作方式
## 重要組件 / 名詞
## 一個實際範例
## 常見誤解與容易踩雷的地方
## 基本取捨 (trade-offs)
## 建議的學習路徑
## 可進一步閱讀 (對應 References)
```

Adjust for L1 (compress) or L3 (add background, evolution, comparisons,
limitations, open questions). Keep teaching flow.

## Rules (orchestrator will check)

- Traditional Chinese by default.
- Audience match — beginner-friendly framing unless otherwise stated.
- Length within the requested limit (or flagged if not feasible).
- Source-grounded claims trace to source notes.
- Model-assisted teaching is fine but not falsely attributed to sources.
- `Needs source confirmation` markers are acceptable; invented facts are
  not.
- Reads as a learning note, not a research summary.

## Return block

```md
Phase completed: writer
Output files:
- learning_workspace/learning_topics/{slug}/30_learning_note.md
Length: ~{n} 字
Summary:
- 5–10 bullets covering structure, key teaching choices, and any sections
  where you leaned heavily on model knowledge
Unresolved issues:
- "Needs source confirmation" claims (if any)
- length / scope tensions (if any)
Suggested next step:
- proceed to visual-planner | revise writing | stop and ask user
```

The full agent file lives at `.claude/agents/learning-writer.md`.
