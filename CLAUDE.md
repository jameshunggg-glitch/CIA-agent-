# CLAUDE.md

## Project Purpose

This repository is a Claude Code skill template for generating structured learning briefs.

It helps an agent produce practical learning materials for a user-selected topic through a phased workflow:

1. Orchestrator
2. Researcher
3. Learning Writer
4. Visual Planner
5. Final Assembler

The goal is to create useful learning notes, not academic deep research reports.

---

## Required Reading Order

Before modifying or running this project, read:

1. `README.md`
2. `docs/workflow.md`
3. `docs/research_levels.md`
4. `docs/content_grounding.md`
5. `docs/visual_policy.md`
6. `.claude/skills/learning-orchestrator/SKILL.md`
7. Relevant agent files under `.claude/agents/`

Use `learning_brief_skill_spec.md` as the full implementation reference when needed.

---

## Primary Workflow

When the user asks to create a learning note, use:

```text
.claude/skills/learning-orchestrator/SKILL.md
```

The orchestrator should create or update:

```text
learning_workspace/learning_topics/{topic_slug}/
  00_request.md
  10_research_brief.md
  20_source_notes.md
  30_learning_note.md
  40_visual_requests.md
  50_final.md
  assets/
  _archive/
```

The main orchestrator should manage the workflow, phase checks, file handoff, and stop-and-ask conditions. Heavy work should be delegated to the appropriate named agents or forked skills when supported.

---

## Core Content Grounding Rule

Use searched sources to ensure factual correctness and traceability.

Use model knowledge for:

- teaching structure
- conceptual explanation
- analogies
- learning roadmap
- review questions

The final output should feel like learning material, not merely source summaries.

Do not fabricate:

- sources
- URLs
- publication dates
- quotes
- benchmark numbers
- product capabilities
- version-specific claims

If a claim is important, current, numerical, product-specific, or version-specific, it must be grounded in source notes or clearly marked as needing verification.

---

## Research Level Defaults

Use these defaults unless the user specifies otherwise:

### Level 1 — Quick Learning Brief

- Short overview
- 2–4 trustworthy sources
- Best for fast orientation

### Level 2 — Standard Learning Note

- Default mode
- 4–8 trustworthy sources
- At least one official or primary source when available
- Recommended length target: 4000–6000 Traditional Chinese characters
- Best for practical learning materials

### Level 3 — Extended Learning Report

- 8–15 trustworthy sources
- More detailed explanation and comparisons
- Still not a full deep research framework

If the user needs truly deep research, recommend using a dedicated deep research framework instead of expanding this template beyond its intended scope.

---

## Visual Policy

Do not generate images by default.

The visual planner should only create chart requests when the selected sources and the learning note contain source-supported numerical data, such as:

- benchmark tables
- performance comparisons
- timelines
- survey results
- quantitative trade-offs
- source-supported statistics

If no chart is needed, write `no chart needed` in `40_visual_requests.md`.

Concept diagrams are allowed only if the user explicitly requests them.

The visual planner must not invent data, chart values, benchmarks, or trends.

---

## File Safety Rules

Never overwrite existing phase files without archiving the old version.

If a target file exists, move it to:

```text
learning_workspace/learning_topics/{topic_slug}/_archive/
```

Use a timestamped filename, for example:

```text
30_learning_note_20260430_1530.md
```

Do not commit, expose, or include:

- API keys
- tokens
- credentials
- `.env` files
- private user notes
- private learning outputs unless explicitly requested
- local machine-specific paths

This repository should remain shareable as a reusable skill template.

---

## Stop-and-Ask Conditions

Stop and ask the user before continuing if:

- Web access is unavailable and no source material was provided.
- The topic is too broad for the selected research level.
- Sources strongly conflict and cannot be resolved.
- The topic involves medical, legal, financial, or other high-stakes advice.
- The requested output would exceed the length target by more than 30%.
- The user requests image generation but no clear visual policy was provided.
- Required files or directories are missing and cannot be safely created.
- The task would require external APIs, MCP, credentials, or infrastructure that are not configured.

When a stop condition is triggered, report:

1. What condition was triggered
2. Why it matters
3. What options the user can choose next

Do not silently continue through a major uncertainty.

---

## Default Output Language

Final learning materials should be written in Traditional Chinese unless the user requests otherwise.

Internal skill files, agent files, and documentation may be written in English.

---

## Development Notes

This project should remain lightweight.

Do not add MCP, external API dependencies, local LLM requirements, or heavy infrastructure unless the user explicitly asks.

Base version requirements:

- Claude Code
- file read/write
- optional web search / web fetch
- skills
- named agents / subagents where supported

When improving this repository, prefer:

- clearer instructions
- better phase contracts
- better done criteria
- safer fallback behavior
- better examples

Avoid unnecessary complexity.

---

## Recommended User Invocation

A typical request should look like this:

```text
Please use the learning-orchestrator skill to create a Level 2 learning note.

Topic: {topic}
Audience: beginner-to-intermediate
Language: Traditional Chinese
Length target: 4000–6000 Chinese characters
Research depth: practical learning overview, not academic literature review
Sources: 4–8 trustworthy sources, including at least 1 official or primary source when available.

Do not generate images.
Only create chart requests if source-supported numerical data is actually used.
If no chart is needed, write "no chart needed".

Use searched sources for factual correctness and traceability.
Use model knowledge for teaching structure, analogies, conceptual explanation, learning roadmap, and review questions.

Create all standard phase files under:
learning_workspace/learning_topics/{topic_slug}/

After completion, provide a concise run report.
```
