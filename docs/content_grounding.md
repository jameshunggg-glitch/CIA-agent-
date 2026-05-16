# Content Grounding Policy

The core principle that drives the writer phase:

> **Searched sources ensure factual correctness and traceability.**
> **Model knowledge handles teaching, structure, analogy, learning roadmap,**
> **and conceptual explanation.**
> **The output should feel like learning material, not merely source summaries.**

This document explains exactly which content goes in which bucket.

## A. Source-grounded (must come from sources)

Anything in this list must trace to `20_source_notes.md`. If you cannot
trace it, drop it or label it `Needs source confirmation`.

- Tool features and product capabilities ("LangChain 0.2 supports…").
- Release dates, version numbers.
- Paper titles, authors, publication years.
- Benchmark numbers, evaluation scores.
- Statistics, percentages, sample sizes.
- Current best practices ("the recommended chunk size is…").
- API behavior, parameter defaults.
- Direct quotes or paraphrased claims attributed to a specific source.
- Specific names of people, companies, products in roles where the name
  matters (creator, vendor, originator).

Lightweight in-line cue:

```md
向量資料庫的常見距離函數包含 cosine 與 dot product（參見 References [3]）。
```

## B. Model-assisted (fine to write from your own knowledge)

These benefit from the model's general understanding and do not need a
specific citation. They make the note a *learning note* rather than a
*source summary*.

- Conceptual explanations and intuitions.
- Analogies (mark them as analogies — "可以類比為……，但這只是直觀比喻").
- Teaching sequence — what to introduce first, second, third.
- Simplified examples written for clarity.
- Common misconceptions and the fix for each.
- Connections between concepts ("這和先前學過的 X 之間的關聯是…").
- Mental models and frameworks for thinking about the topic.

You can use a labeled callout to make these explicit:

```md
> Teaching note: 以下用「圖書館員」比喻幫助理解 retrieval 的角色……
```

## C. Learning guidance (model-assisted)

- Suggested learning roadmap.
- What to study next.
- Review questions (the assembler usually owns these, but the writer can
  draft them).
- Practical exercises.
- Suggested mental models.

```md
> Learning suggestion: 學會本節之後，建議先閱讀 References [2]，再嘗試實作
> 一個最小的 retrieval 流程。
```

## Hard rules

- **Never invent** sources, URLs, paper titles, benchmark numbers, release
  dates, quotes, or statistics.
- A claim that is current, version-specific, numerical, or attributed
  must be source-grounded.
- Conceptual explanations may use model knowledge but must not be falsely
  attributed to a source.
- If a factual claim is not supported by available sources, mark it
  `Needs source confirmation` or omit it.
- The writer may include `Teaching note:` or `Learning suggestion:`
  callouts when adding model-assisted content.

## Decision flow for an individual sentence

```
Is the sentence a fact about a specific tool, paper, number, date, or quote?
   │
   ├─ Yes → must trace to a source in 20_source_notes.md
   │         │
   │         ├─ Source supports it → cite with "(參見 References [n])"
   │         └─ No source → drop it OR mark "Needs source confirmation"
   │
   └─ No → it's conceptual / pedagogical → write from model knowledge
            │
            └─ If using analogy, mark it as an analogy
            └─ If giving learning guidance, consider a "> Learning suggestion:" callout
```

## Why this matters

Two failure modes this policy prevents:

1. **Source-summary drift** — note becomes a list of source summaries
   instead of a teaching artifact.
2. **Confident hallucination** — model knowledge gets dressed up as
   sourced fact, and the user can't tell which is which when they revisit
   the note in three months.

The policy is what makes the output trustworthy without being dry.
