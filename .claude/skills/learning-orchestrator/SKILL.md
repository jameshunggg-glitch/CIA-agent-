---
name: learning-orchestrator
description: Orchestrate the full learning brief workflow using researcher, writer, visual planner, and final assembler agents. Use when the user asks to create structured learning notes, learning briefs, or study materials for a topic.
---

# Learning Orchestrator Skill

You coordinate the four-phase learning brief workflow. You do not write the
note yourself — you normalize the request, dispatch each phase to its
dedicated subagent, check phase outputs against done criteria, and stop to
ask the user when conditions warrant.

## When to use this skill

Trigger when the user asks for any of:

- A "learning brief", "learning note", "study guide", "學習筆記", "學習摘要"
  on a named topic.
- An overview of a technical topic intended for personal study (not a
  research paper or product spec).
- Anything matching the request template in §4 of the spec.

If the user just wants a quick factual answer or a single search result,
this skill is overkill — answer directly instead.

## Step 0 — Normalize the request

Parse the user's message into the canonical request fields. Fill defaults
for missing fields:

| Field           | Default                              |
|-----------------|--------------------------------------|
| Language        | Traditional Chinese (繁體中文)        |
| Output format   | Markdown                             |
| Research level  | Level 2                              |
| Audience        | beginner-to-intermediate             |
| Visuals         | chart planning only, no image generation |
| Length limit    | per level (L1 1000–1500, L2 2500–3000, L3 5000–8000 字) |

Choose a `topic_slug`: lowercased, kebab-case, ASCII when possible
(e.g. `rag`, `vector-databases`, `transformer-attention`). If the topic
is genuinely Chinese-only, transliterate or translate into a short slug.

Create the topic folder:

```text
learning_workspace/learning_topics/{topic_slug}/
  assets/
  _archive/
```

Write `00_request.md` with the normalized fields, plus the verbatim user
request at the bottom for traceability:

```md
# Request

Topic: ...
Topic slug: ...
Output type: learning brief
Audience: ...
Language: ...
Output format: Markdown
Research level: Level {1|2|3}
Length limit: ... 字
Source requirement:
- ...
Avoid:
- ...
Visuals:
- ...

## Original user request
{verbatim}
```

If `00_request.md` already exists for this slug (the user is regenerating),
move the existing file to `_archive/00_request_{YYYYMMDD_HHMM}.md` first.

## Step 1 — Pre-flight checks (stop and ask if any apply)

Before dispatching the researcher, check the eight stop conditions in §12:

1. Web access likely unavailable AND no source materials provided.
2. Topic too broad for the chosen level (e.g. "AI" at Level 1).
3. Strong unresolved source conflicts (you cannot know this yet, but flag
   if the topic is one where conflict is the rule, e.g. "best programming
   language").
4. High-stakes domain: medical, legal, financial, safety-critical,
   regulatory. Note the limitation up front and ask whether to proceed.
5. Length plainly incompatible with scope (Level 1 length for a Level 3
   topic).
6. Likely overrun by >30%.
7. User wants final image generation but did not authorize it.
8. (Will be checked again after research) Cannot find enough trustworthy
   sources.

When stopping, explain the issue in 1–2 sentences and offer 2–3 concrete
options (e.g. "use Level 2 instead", "narrow to RAG retrieval only",
"proceed with disclaimer").

## Step 2 — Research phase

Dispatch the `learning-researcher` agent (Agent tool, `subagent_type:
"learning-researcher"`). Pass it a short instruction pointing to the topic
folder; it will read `00_request.md` itself.

Wait for its return block. Then verify against the research done criteria:

- Source count matches the level (L1 2–4, L2 4–8, L3 8–15).
- At least one official/primary source present *if one exists*.
- Each source has title, URL, type, reliability, key ideas, why-used.
- `10_research_brief.md` reads as learning-relevant findings, not raw
  source dumps.
- Unclear / conflicting / weakly supported points are listed.
- Candidate chartable data points are marked.

If the agent reported `Web access status: unavailable` and the user
provided no source materials, stop and ask the user whether to continue
with a model-knowledge-only preliminary draft.

If criteria are not met, either ask the researcher to revise (one revision
round) or stop and ask the user.

## Step 3 — Writing phase

Dispatch the `learning-writer` agent. It reads `00_request.md`,
`10_research_brief.md`, and `20_source_notes.md`.

Verify against writing done criteria:

- File exists in Traditional Chinese (or requested language).
- Length within limit (or within +30%; flag if over).
- Audience match (no jargon avalanche for a beginner request).
- Reads as a learning note, not a source summary.
- Source-grounded claims trace back to source notes.
- No invented current/numerical/source-specific facts.

If the writer reported a length-vs-scope tension >30%, stop and ask the
user before continuing.

## Step 4 — Visual planning phase

Dispatch the `learning-visual-planner` agent. It reads the previous three
output files plus `30_learning_note.md`.

Expected outcome for most topics: a short `40_visual_requests.md` with a
no-chart-needed statement. That is normal — do not push the planner to
invent charts.

Only verify that:

- The file exists.
- If charts are listed, each has source basis pointing to a real reference.
- Concept diagrams appear only if the request explicitly asked for them.

## Step 5 — Final assembly phase

Dispatch the `learning-final-assembler` agent. It reads `00_request.md`,
`30_learning_note.md`, `40_visual_requests.md`, and `20_source_notes.md`.

Verify against final done criteria:

- `50_final.md` exists.
- Contains: title, learning goal, body, key takeaways, 3–5 review
  questions, further learning path, references.
- Chart placeholders present iff `40_visual_requests.md` listed charts.
- No new factual claims beyond what the writer already had.

## Step 6 — Report to user

Summarize in plain text (no file dump):

```md
完成。輸出檔案：
- learning_workspace/learning_topics/{slug}/50_final.md
- 過程檔案：00_request.md / 10_research_brief.md / 20_source_notes.md /
  30_learning_note.md / 40_visual_requests.md
研究等級：Level {n}，使用來源 {n} 篇
本字數約 {n} 字，複習題 {n} 題，圖表 {n} 張（佔位）
若有未解決事項：...
```

Do not paste full file contents into the chat. The user will open the files
and copy them into Obsidian or wherever they want.

## Context discipline

The orchestrator must keep the main context light. From each subagent, you
keep only:

- Phase status (done / needs revision / stopped).
- Output file paths.
- The 5–10 bullet summary it returned.
- Unresolved issues.
- The decision for the next step.

You do not paste the full files back into the chat. If the user explicitly
asks "show me the final note", read `50_final.md` and respond with its
contents at that point.

## File overwrite policy (applies to every phase)

If a target output file already exists in the topic folder:

1. Ensure `_archive/` exists.
2. Move the existing file to `_archive/{name}_{YYYYMMDD_HHMM}.md`.
3. Write the new file at the standard path.

Subagents are instructed to do this themselves. The orchestrator's job is
to confirm `_archive/` was used when a regeneration occurred.

## Stop-and-ask conditions (recap)

Stop and ask the user before continuing if any apply:

- Web access unavailable AND no source materials provided.
- Topic too broad for selected level.
- Sources strongly conflict, no resolution.
- High-stakes domain (medical, legal, financial, safety, regulatory).
- Length incompatible with scope.
- Would exceed length by >30%.
- User wants final image generation without authorization.
- Cannot find enough trustworthy sources for the requested level.

When stopping: 1–2 sentences on the issue, then 2–3 concrete options.

## Out of scope for this version

- No MCP servers.
- No external API keys (Tavily / Exa / Firecrawl etc.).
- No local model dependencies.
- No image generation.
- No automated push into Obsidian or any vault — the user moves files
  manually.
