# Learning Brief Skill System

A lightweight Claude Code skill template for generating structured learning
materials from a topic. Output is Traditional Chinese Markdown by default,
designed to be reviewed and pasted into Obsidian (or any note system) by hand.

This is **not** a deep-research framework. It produces controlled-depth
learning notes with traceable sources, not exhaustive literature reviews.
If you need true deep research, use a dedicated framework instead.

## What this gives you

- A `learning-orchestrator` skill that runs a four-phase workflow.
- Four named subagents (researcher, writer, visual planner, final assembler)
  that each work in a forked context so the main conversation stays light.
- File-based handoff between phases under `learning_workspace/learning_topics/`.
- Three research depth presets: Level 1 / Level 2 / Level 3.
- A content-grounding policy that separates source-grounded facts from
  model-assisted teaching.
- A visual planning policy that defaults to "no chart" unless the note
  actually uses source-supported data.

## Folder layout

```text
.claude/
  agents/
    learning-researcher.md
    learning-writer.md
    learning-visual-planner.md
    learning-final-assembler.md
  skills/
    learning-orchestrator/SKILL.md
    learning-researcher/SKILL.md
    learning-writer/SKILL.md
    learning-visual-planner/SKILL.md
    learning-final-assembler/SKILL.md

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
  examples/
    rag_level2_request.md

examples/                 (alternate location for example requests)
docs/
  workflow.md
  research_levels.md
  content_grounding.md
  visual_policy.md
README.md
learning_brief_skill_spec.md
```

## How to use it

### 1. Open this folder in Claude Code

```bash
cd C:/Users/slab/Desktop/Reasercher
claude
```

### 2. Send a request

Either copy the example request from
`learning_workspace/examples/rag_level2_request.md` or write your own using
the template in §4 of `learning_brief_skill_spec.md`. Start with:

> Please use the learning-orchestrator skill to create a Level 2 learning
> note. Topic: ...

### 3. Watch the four phases

The orchestrator will:

1. Normalize your request → `00_request.md`
2. Fork the researcher → `10_research_brief.md`, `20_source_notes.md`
3. Fork the writer → `30_learning_note.md`
4. Fork the visual planner → `40_visual_requests.md`
   (commonly "no chart needed", which is normal)
5. Fork the final assembler → `50_final.md`

It will stop and ask you if any of the eight stop conditions in §12 of the
spec apply (web access unavailable, topic too broad, high-stakes domain,
length-vs-scope mismatch, etc.).

### 4. Review and move

Open `learning_workspace/learning_topics/{topic_slug}/50_final.md`. Tweak
if needed, then copy into Obsidian or wherever you keep notes.

Earlier phase files stay in the topic folder so you can audit how the note
was built. Regenerating overwrites are archived under `_archive/`.

## Defaults

| Field          | Default                                           |
|----------------|---------------------------------------------------|
| Language       | Traditional Chinese (繁體中文)                     |
| Output format  | Markdown                                          |
| Research level | Level 2                                           |
| Audience       | Beginner-to-intermediate                          |
| Visuals        | Chart planning only when source data is used     |
| Length         | L1 1000–1500 / L2 2500–3000 / L3 5000–8000 字     |

## What this system does NOT do

- No MCP servers (Tavily, Exa, Firecrawl, Notion, Obsidian automation).
- No external API keys.
- No local LLMs.
- No image generation. The visual planner writes chart specs only.
- No automatic push into Obsidian — you move files manually.

These are deliberate choices for v1. Add MCP later if you want to connect
external services.

## Further reading

- `learning_brief_skill_spec.md` — full specification.
- `docs/workflow.md` — phase-by-phase walkthrough.
- `docs/research_levels.md` — when to pick L1 / L2 / L3.
- `docs/content_grounding.md` — what must be sourced vs. what may use
  model knowledge.
- `docs/visual_policy.md` — when to plan a chart (and when not to).
