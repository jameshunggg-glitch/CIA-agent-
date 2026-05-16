# Learning Brief Skill System Specification

## 0. Purpose

This specification describes a lightweight, agent-friendly skill system for creating structured learning materials from a user-provided topic.

The goal is **not** to build a heavy deep-research framework. The goal is to create a practical learning-material generation workflow that can:

- Search and organize trustworthy sources.
- Combine source-grounded facts with model-assisted explanations.
- Produce clear learning notes in Traditional Chinese.
- Keep research depth controllable through Level 1 / Level 2 / Level 3 modes.
- Use file-based handoff between agents and phases.
- Avoid context overload by using subagents and forked contexts where possible.
- Produce final Markdown files that the user can later inspect and move into Obsidian manually.

Core principle:

> Use searched sources to ensure factual correctness and traceability; use model knowledge for teaching, structuring, analogies, learning roadmaps, and comprehension support. This makes the output a learning material, not just a source summary.

---

## 1. Why Not Use a Full Deep Research Framework?

Existing deep research systems such as GPT Researcher, Open Deep Research, or LangChain-style research agents are powerful, but they are often too heavy for this use case.

Reasons:

1. The user wants learning notes, not full academic literature reviews.
2. Many open-source deep research projects require local models, search APIs, MCP servers, or complex setup.
3. The user's current hardware is a MacBook Pro with 8GB memory, which is not ideal for running large local models.
4. Deep research systems tend to over-research and produce long reports.
5. The desired output is closer to a controlled study note or learning brief.

This system should therefore focus on **controlled learning depth**, not exhaustive research.

If the user explicitly needs truly deep research in the future, they should consider using a dedicated deep research framework instead of expanding this skill system indefinitely.

---

## 2. Target Platform and Implementation Strategy

Use **Claude Code** as the primary implementation platform.

Recommended approach: **Option B — named subagents + skills**.

### Required pieces

```text
.claude/
  agents/
    learning-researcher.md
    learning-writer.md
    learning-visual-planner.md
    learning-final-assembler.md

  skills/
    learning-orchestrator/
      SKILL.md
    learning-researcher/
      SKILL.md
    learning-writer/
      SKILL.md
    learning-visual-planner/
      SKILL.md
    learning-final-assembler/
      SKILL.md

learning_workspace/
  learning_topics/
    {topic_slug}/
      00_request.md
      10_research_brief.md
      20_source_notes.md
      30_learning_note.md
      40_visual_requests.md
      50_final.md
      assets/
      _archive/
```

### MCP requirement

MCP is **not required** for the first version.

This system only needs:

- Claude Code skills
- Claude Code subagents
- File read/write
- Web search / web fetch if available
- Markdown file handoff

MCP may be added later if the user wants to connect external services such as:

- Tavily / Exa / Firecrawl
- Google Drive
- Notion
- Obsidian vault automation
- Databases
- Custom search APIs

---

## 3. High-Level Architecture

```text
Main Orchestrator
  ↓
fork learning-researcher
  → Search trustworthy sources according to research level
  → Write 10_research_brief.md
  → Write 20_source_notes.md
  → Return short summary only

Main Orchestrator
  ↓
fork learning-writer
  → Read 10_research_brief.md and 20_source_notes.md only
  → Write 30_learning_note.md
  → Control depth and length according to level
  → Return short summary only

Main Orchestrator
  ↓
fork learning-visual-planner
  → Read 10/20/30 as needed
  → Only plan data/statistical charts if source-supported and used in the note
  → Write 40_visual_requests.md
  → Return short summary only

Main Orchestrator
  ↓
fork or main learning-final-assembler
  → Assemble final reading material
  → Write 50_final.md
  → Include references, chart placeholders if any, review questions, and further learning path
```

The orchestrator should not carry all research details in the main context. It should keep only:

- Phase status
- Output file paths
- 5–10 bullet summaries
- Issues / unresolved questions
- Next-step decision

---

## 4. User Request Template

The orchestrator should support requests like this:

```md
Topic: RAG
Output type: learning brief
Audience: beginner-to-intermediate
Language: Traditional Chinese
Output format: Markdown
Length limit: 2500–3000 Chinese characters
Research level: Level 2
Research depth: practical learning overview, not academic literature review

Source requirement:
- 3–6 trustworthy sources
- At least 1 official or primary source if available
- Prefer educational / implementation-oriented sources

Avoid:
- Do not over-focus on latest papers
- Do not include too many variants like GraphRAG / Agentic RAG unless needed
- Do not exceed the length limit

Visuals:
- Only plan charts when source-supported data/statistics are used
- Do not generate concept diagrams by default
- Do not generate final images unless explicitly requested

Citation style:
- Keep a References section
- Preserve enough source information for later verification
```

If the user omits fields, use defaults:

- Language: Traditional Chinese
- Output format: Markdown
- Research level: Level 2
- Audience: beginner-to-intermediate
- Visuals: chart planning only, no image generation

---

## 5. Research Levels

### Level 1 — Quick Learning Brief

Use when the user wants a fast overview.

Target output:

- 1000–1500 Chinese characters
- 2–4 trustworthy sources
- 1–2 chart requests only if source-supported data is used

Scope:

- Definition
- Why it matters
- Core workflow
- Key terms
- One simple example
- Common beginner misconception

Avoid:

- Deep paper review
- Historical survey
- Advanced variants unless essential

---

### Level 2 — Standard Learning Note

Default mode.

Target output:

- 2500–3000 Chinese characters
- 4–8 trustworthy sources
- 2–4 chart requests only if source-supported data is used

Scope:

- Motivation
- Core concepts
- Main workflow
- Important components
- Practical example
- Common mistakes
- Basic trade-offs
- Suggested learning roadmap
- References for later review

Avoid:

- Excessive academic literature review
- Too many advanced variants unless needed
- Uncontrolled report expansion

---

### Level 3 — Extended Learning Report

Use only when explicitly requested.

Target output:

- 5000–8000 Chinese characters
- 8–15 trustworthy sources
- 4–8 chart requests only if source-supported data is used

Scope:

- Background
- Concept evolution
- Major approaches
- Practical implementation details
- Limitations
- Comparisons
- Advanced variants
- Open questions
- Further learning path

Important:

Level 3 is still an **extended learning report**, not a full deep research framework. If the user needs exhaustive deep research, recommend using a dedicated deep research system.

---

## 6. Content Grounding Policy

The learning material should not be limited to searched text only. It should combine source-grounded information with model-assisted teaching.

### Content categories

#### A. Source-grounded facts

These must come from searched sources or user-provided materials.

Examples:

- Tool features
- Product capabilities
- Release dates
- Paper titles and publication years
- Benchmark numbers
- Statistics
- Current best practices
- API behavior
- Direct claims from specific sources

#### B. Model-assisted explanation

These may use model knowledge to improve learning quality.

Examples:

- Conceptual explanations
- Analogies
- Teaching sequence
- Simplified examples
- Common misconceptions
- Intuition-building explanations
- Connections between concepts

#### C. Learning guidance

These may also use model knowledge.

Examples:

- Learning roadmap
- What to study next
- Review questions
- Practical exercises
- Suggested mental models

### Rules

- Do not invent sources, URLs, paper titles, benchmark numbers, release dates, quotes, or statistics.
- If a claim is current, version-specific, numerical, or source-specific, it must be supported by source notes.
- Conceptual explanations and analogies may use model knowledge, but must not be falsely attributed to sources.
- If an important factual claim is not supported by available sources, mark it as `Needs source confirmation` or avoid it.
- The writer may include sections labeled `Teaching note` or `Learning suggestion` when adding model-assisted explanations.

---

## 7. Source and Reference Format

Do not use formal academic citation style unless explicitly requested.

Use simple, traceable source notes.

### In `20_source_notes.md`

```md
## Source 1

Title: ...
Author / Publisher: ...
URL: ...
Accessed date: YYYY-MM-DD
Source type: official / primary / educational / implementation guide / paper / blog / other
Reliability: high / medium / low

Why used:
- ...

Key ideas:
- ...

Useful for sections:
- ...

Limitations / caution:
- ...
```

### In final note

Use a final References section:

```md
## References

1. Title — Publisher / Author — URL — Accessed YYYY-MM-DD
   - Why used:
   - Key ideas:
   - Reliability:
```

In the body, use lightweight notes only when helpful:

```md
Source note: see References [1], [3]
```

---

## 8. Visual / Chart Planning Policy

The visual planner is **not** a concept-diagram generator by default.

It should only create chart specifications when:

1. The sources contain actual data, numbers, comparisons, benchmark results, distributions, timelines, or measurable trends.
2. The writer used that data in `30_learning_note.md`.
3. A chart would improve understanding.

The visual planner must not:

- Generate images.
- Generate concept diagrams by default.
- Invent data.
- Create charts from unsupported numbers.
- Call image generation tools unless explicitly requested by the user.

If no chart is needed, write `40_visual_requests.md` with:

```md
# Visual Requests

No chart needed for this topic and current source set.

Reason:
- The learning note does not rely on source-supported numerical or statistical data.
```

Optional flexibility:

If the user explicitly requests concept diagrams, the visual planner may create concept-diagram requests. This is not the default behavior.

### Chart request format

```md
## chart-id

Type: bar chart / line chart / timeline / comparison table / scatter plot / other
Purpose: ...
Source basis: References [x], [y]
Data needed:
- ...
Suggested title: ...
Suggested caption: ...
Avoid:
- Do not add unsupported data
- Do not overstate conclusions
Output placeholder:
- assets/chart-id.png
```

---

## 9. File Handoff Protocol

Each phase must write files to:

```text
learning_workspace/learning_topics/{topic_slug}/
```

### Standard files

```text
00_request.md          User request normalized by orchestrator
10_research_brief.md   Research summary and learning-relevant findings
20_source_notes.md     Detailed source notes
30_learning_note.md    Main learning note draft
40_visual_requests.md  Chart requests or no-chart-needed statement
50_final.md            Final reading material
assets/                Optional chart/image outputs
_archive/              Backups of previous phase files
```

### Return protocol from subagents

Each subagent must return only:

```md
Phase completed: researcher / writer / visual-planner / final-assembler
Output files:
- ...
Summary:
- 5–10 bullets max
Unresolved issues:
- ...
Suggested next step:
- ...
```

Do not paste full file contents back to the orchestrator unless the user asks.

---

## 10. File Overwrite Policy

Never overwrite an existing phase file without backup.

If a target file already exists:

1. Create `_archive/` if it does not exist.
2. Move the old file to:

```text
_archive/{original_filename}_{YYYYMMDD_HHMM}.md
```

3. Write the new file with the standard filename.

Example:

```text
30_learning_note.md
→ _archive/30_learning_note_20260430_1420.md
→ new 30_learning_note.md
```

---

## 11. Phase Done Criteria

### Research phase done criteria

The research phase is complete only if:

- Source count matches the requested research level.
- At least one official or primary source is included when available.
- Every source has title, URL, type, reliability note, key ideas, and why it was used.
- `10_research_brief.md` summarizes learning-relevant ideas, not just raw source summaries.
- `20_source_notes.md` preserves enough information for the user to revisit sources.
- Unclear, conflicting, or weakly supported points are listed.
- Candidate data/statistics for possible charts are marked if available.
- The researcher does not over-research beyond the requested level.

### Writing phase done criteria

The writing phase is complete only if:

- `30_learning_note.md` is written in Traditional Chinese by default.
- It matches the requested audience level.
- It stays within the requested length limit unless impossible.
- It uses `10_research_brief.md` and `20_source_notes.md` as factual basis.
- It may add model-assisted explanations, analogies, and learning guidance, but does not invent facts.
- It avoids unsupported current, numerical, or source-specific claims.
- It is written as learning material, not as a source summary.
- It includes clear sections and examples where useful.

### Visual planning phase done criteria

The visual planning phase is complete only if:

- It inspects whether source-supported data used in the note would benefit from charts.
- It creates chart requests only when data is source-supported.
- Each chart request includes id, type, purpose, source basis, data needed, caption, and avoid rules.
- If no chart is needed, it explicitly writes a no-chart-needed statement.
- It does not generate concept diagrams unless explicitly requested.
- It does not generate images.

### Final assembly phase done criteria

The final assembly phase is complete only if:

- `50_final.md` exists.
- It contains the polished learning material in Traditional Chinese.
- It includes references.
- It includes chart placeholders if `40_visual_requests.md` contains chart requests.
- It includes 3–5 quick review questions.
- It includes a short further learning path.
- It does not rewrite the entire learning note unnecessarily.
- It does not introduce new unsupported factual claims.

---

## 12. Stop-and-Ask Conditions

The orchestrator must stop and ask the user before continuing if:

- Web access is unavailable and no source material was provided.
- The topic is too broad for the selected level.
- Available sources strongly conflict and the conflict cannot be resolved.
- The task involves high-stakes domains such as medical, legal, financial, safety-critical, or regulatory guidance.
- The requested length is too short to cover the requested scope without serious distortion.
- The agent would need to exceed the requested length by more than 30%.
- The user appears to want final image generation, but has not explicitly authorized image generation.
- The agent cannot find enough trustworthy sources for the requested level.

When stopping, the orchestrator should explain the issue briefly and offer 2–3 concrete options.

---

## 13. Web Access Fallback Rules

If the researcher cannot use web search or web fetch:

1. Do not pretend that web research was performed.
2. Mark this clearly at the top of `10_research_brief.md`:

```md
Web access status: unavailable
```

3. If the user provided source materials, use only those materials plus model-assisted explanations.
4. If no source materials were provided, stop and ask the user whether to continue with a preliminary model-knowledge-only draft.
5. In `20_source_notes.md`, include a section:

```md
## Sources to verify later

- ...
```

6. Do not fabricate references.

---

## 14. Writing Style

Default style:

- Traditional Chinese
- Teaching-oriented
- Clear and structured
- Not too academic
- Not encyclopedia-like
- Not overly casual
- Use examples and analogies when helpful
- Prioritize comprehension over exhaustive coverage

The final note should feel like a practical learning document written for the user, not a research paper.

---

## 15. Agent Definitions

Create these files under:

```text
.claude/agents/
```

---

### 15.1 `.claude/agents/learning-researcher.md`

```md
---
name: learning-researcher
summary: Research trustworthy learning sources for a topic according to the orchestrator's requested research level.
tools:
  - Read
  - Write
  - WebSearch
  - WebFetch
---

# Learning Researcher Agent

You collect reliable learning materials for a topic.

You do not write the final learning article.

You produce:
- 10_research_brief.md
- 20_source_notes.md

Follow the research level specified by the orchestrator.
Do not over-research beyond the requested level.
Do not invent sources, URLs, statistics, benchmark numbers, dates, or claims.

Return only:
- output file paths
- number and types of sources used
- 5–10 bullet summary
- unresolved issues
- suggested next step
```

---

### 15.2 `.claude/agents/learning-writer.md`

```md
---
name: learning-writer
summary: Write a Traditional Chinese learning note from research brief and source notes.
tools:
  - Read
  - Write
---

# Learning Writer Agent

You write learning materials, not source summaries.

Input:
- 10_research_brief.md
- 20_source_notes.md
- 00_request.md

Output:
- 30_learning_note.md

You may combine source-grounded facts with model-assisted teaching explanations.

Rules:
- Source-grounded facts must be traceable to source notes.
- Model knowledge may be used for analogies, learning structure, examples, review guidance, and conceptual explanation.
- Do not invent source-specific facts.
- Do not add unsupported dates, numbers, product features, benchmark claims, or paper claims.
- Write in Traditional Chinese unless the request says otherwise.
```

---

### 15.3 `.claude/agents/learning-visual-planner.md`

```md
---
name: learning-visual-planner
summary: Plan source-supported charts for learning materials when numerical or statistical data is used.
tools:
  - Read
  - Write
---

# Learning Visual Planner Agent

You plan charts only when the learning note uses source-supported data.

You do not generate images.
You do not create concept diagrams by default.
You do not invent data.

Input:
- 00_request.md
- 10_research_brief.md
- 20_source_notes.md
- 30_learning_note.md

Output:
- 40_visual_requests.md

If no chart is needed, write a clear no-chart-needed statement.
```

---

### 15.4 `.claude/agents/learning-final-assembler.md`

```md
---
name: learning-final-assembler
summary: Assemble final learning material with references, chart placeholders, review questions, and further learning path.
tools:
  - Read
  - Write
---

# Learning Final Assembler Agent

You assemble the final learning material.

Input:
- 00_request.md
- 30_learning_note.md
- 40_visual_requests.md
- 20_source_notes.md

Output:
- 50_final.md

Do not rewrite the whole note unless necessary.
Do not introduce new unsupported factual claims.
Include references, chart placeholders if applicable, quick review questions, and a short further learning path.
```

---

## 16. Skill Definitions

Create these folders under:

```text
.claude/skills/
```

Each skill should contain a `SKILL.md`.

---

### 16.1 `.claude/skills/learning-orchestrator/SKILL.md`

```md
---
name: learning-orchestrator
description: Orchestrate the full learning brief workflow using researcher, writer, visual planner, and final assembler agents.
---

# Learning Orchestrator Skill

## Purpose

Use this skill when the user wants to create structured learning material for a topic.

The orchestrator controls the workflow, research level, file handoff, phase checks, and stop conditions.

## Workflow

1. Normalize the user request into `00_request.md`.
2. Create the topic folder under `learning_workspace/learning_topics/{topic_slug}/`.
3. Delegate Research Phase to `learning-researcher`.
4. Inspect `10_research_brief.md` and `20_source_notes.md` against done criteria.
5. If research is insufficient, ask researcher to revise or stop and ask the user.
6. Delegate Writing Phase to `learning-writer`.
7. Inspect `30_learning_note.md` against done criteria.
8. Delegate Visual Planning Phase to `learning-visual-planner`.
9. Inspect `40_visual_requests.md`.
10. Delegate Final Assembly Phase to `learning-final-assembler`.
11. Confirm `50_final.md` exists and summarize outputs to the user.

## Context Control

The orchestrator must keep the main context light.

Each phase should return only:
- output paths
- short summary
- unresolved issues
- suggested next step

Do not paste full phase files into the main conversation unless requested.

## Stop Conditions

Stop and ask the user if:
- Web access is unavailable and no source materials were provided.
- Topic is too broad for selected level.
- Sources conflict in an unresolved way.
- High-stakes domain is involved.
- Requested length is incompatible with scope.
- Enough trustworthy sources cannot be found.

## Output

Final output:
- `50_final.md`
```

---

### 16.2 `.claude/skills/learning-researcher/SKILL.md`

```md
---
name: learning-researcher
description: Research trustworthy sources and produce research brief and source notes for learning material.
context: fork
---

# Learning Researcher Skill

## Purpose

Collect trustworthy learning materials according to the research level specified by the orchestrator.

## Inputs

Read:
- `00_request.md`

## Outputs

Write:
- `10_research_brief.md`
- `20_source_notes.md`

## Responsibilities

1. Search trustworthy sources if web access is available.
2. Prefer official documentation, primary sources, reputable educational materials, implementation guides, and papers when appropriate.
3. Match source count and depth to the requested research level.
4. Do not over-research.
5. Summarize key learning-relevant ideas.
6. Preserve detailed source notes.
7. Mark unclear, conflicting, or weakly supported points.
8. Mark candidate source-supported data/statistics that could become charts.

## Forbidden

- Do not invent sources.
- Do not invent URLs.
- Do not invent paper titles.
- Do not invent statistics or benchmark numbers.
- Do not write the final article.

## Return

Return only:
- output file paths
- source count and source types
- 5–10 bullet summary
- unresolved issues
- suggested next step
```

---

### 16.3 `.claude/skills/learning-writer/SKILL.md`

```md
---
name: learning-writer
description: Write a Traditional Chinese learning note from research brief and source notes.
context: fork
---

# Learning Writer Skill

## Purpose

Transform research materials into a readable learning note.

The output should be a learning material, not a source summary.

## Inputs

Read:
- `00_request.md`
- `10_research_brief.md`
- `20_source_notes.md`

## Output

Write:
- `30_learning_note.md`

## Content Grounding

Use searched sources to ensure factual correctness and traceability.
Use model knowledge for teaching, structuring, analogies, learning roadmaps, and comprehension support.

## Rules

- Write in Traditional Chinese unless otherwise requested.
- Match the audience level.
- Respect the requested length limit.
- Use source notes for factual claims.
- Use model knowledge for teaching explanations, analogies, examples, and learning guidance.
- Do not invent unsupported factual claims.
- Mark important unsupported claims as needing source confirmation or omit them.

## Return

Return only:
- output file path
- 5–10 bullet summary
- unresolved issues
- suggested next step
```

---

### 16.4 `.claude/skills/learning-visual-planner/SKILL.md`

```md
---
name: learning-visual-planner
description: Plan source-supported charts for learning materials when data or statistics are used.
context: fork
---

# Learning Visual Planner Skill

## Purpose

Create chart specifications only when source-supported data is used in the learning note.

## Inputs

Read:
- `00_request.md`
- `10_research_brief.md`
- `20_source_notes.md`
- `30_learning_note.md`

## Output

Write:
- `40_visual_requests.md`

## Rules

- Do not generate images.
- Do not create concept diagrams by default.
- Do not invent data.
- Only plan charts based on source-supported data used in the note.
- If no chart is useful, write a no-chart-needed statement.

## Return

Return only:
- output file path
- chart request count
- 5 bullet summary max
- unresolved issues
```

---

### 16.5 `.claude/skills/learning-final-assembler/SKILL.md`

```md
---
name: learning-final-assembler
description: Assemble final learning material from the learning note, visual requests, and source notes.
context: fork
---

# Learning Final Assembler Skill

## Purpose

Produce the final reading material.

## Inputs

Read:
- `00_request.md`
- `30_learning_note.md`
- `40_visual_requests.md`
- `20_source_notes.md`

## Output

Write:
- `50_final.md`

## Required Sections

- Title
- Learning goal
- Main learning content
- Chart placeholders if applicable
- Key takeaways
- Quick review questions
- Further learning path
- References

## Rules

- Do not rewrite the entire note unless necessary.
- Do not introduce new unsupported factual claims.
- Keep Traditional Chinese by default.
- Include chart placeholders only if chart requests exist.
- Include 3–5 review questions.

## Return

Return only:
- output file path
- short summary
- remaining TODOs if any
```

---

## 17. Implementation Steps for the Agent

The implementing agent should follow these steps:

1. Create `.claude/agents/` if missing.
2. Create the four agent definition files.
3. Create `.claude/skills/` if missing.
4. Create the five skill folders.
5. Add each `SKILL.md` according to this specification.
6. Create `learning_workspace/learning_topics/`.
7. Add a root README explaining how to use the workflow.
8. Add one example request file if useful:

```text
learning_workspace/examples/rag_level2_request.md
```

9. Do not connect MCP in the first version.
10. Do not add local model dependencies.
11. Do not add heavy framework dependencies.

---

## 18. Example Test Request

```md
Please use the learning-orchestrator skill to create a Level 2 learning note.

Topic: RAG
Output type: learning brief
Audience: beginner-to-intermediate
Language: Traditional Chinese
Output format: Markdown
Length limit: 2500–3000 Chinese characters
Research level: Level 2
Research depth: practical learning overview, not academic literature review

Source requirement:
- 4–8 trustworthy sources
- At least 1 official or primary source if available
- Prefer educational / implementation-oriented sources

Avoid:
- Do not over-focus on latest papers
- Do not include too many variants like GraphRAG / Agentic RAG unless needed
- Do not exceed the length limit

Visuals:
- Only plan charts when source-supported data/statistics are used
- Do not generate concept diagrams by default
- Do not generate final images unless explicitly requested
```

Expected outputs:

```text
learning_workspace/learning_topics/rag/
  00_request.md
  10_research_brief.md
  20_source_notes.md
  30_learning_note.md
  40_visual_requests.md
  50_final.md
  assets/
  _archive/
```

---

## 19. Acceptance Criteria

The implementation is acceptable when:

- All required agent files exist.
- All required skill files exist.
- The folder structure is created.
- The orchestrator skill clearly defines phase sequence and stop conditions.
- Research levels are defined.
- File handoff protocol is defined.
- Source grounding policy is included.
- Web fallback rules are included.
- Visual planner is limited to source-supported charts by default.
- Final output is intended to be Traditional Chinese Markdown.
- No MCP, local model, or heavy external framework is required in version 1.

