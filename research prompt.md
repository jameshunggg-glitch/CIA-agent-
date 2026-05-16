Please use the Learning Brief skill system in this repository to create a learning note.

Use the learning-orchestrator skill and follow the workflow defined in:
- .claude/skills/learning-orchestrator/SKILL.md
- docs/workflow.md
- docs/research_levels.md
- docs/content_grounding.md
- docs/visual_policy.md

Request:

Topic: {topic}
Research level: Level {1/2/3}
Audience: {beginner / beginner-to-intermediate / intermediate / advanced}
Language: Traditional Chinese
Output format: Markdown
Length target: {e.g. 4000–6000 Chinese characters}
Research depth: practical learning overview, not academic literature review

Source requirement:
- Use {N} trustworthy sources.
- Include at least 1 official or primary source when available.
- Prefer official documentation, primary sources, reputable educational materials, and implementation-oriented sources.

Content grounding rule:
- Use searched sources to ensure factual correctness and traceability.
- Use model knowledge for teaching structure, conceptual explanation, analogies, learning roadmap, and review questions.
- Do not fabricate sources, URLs, dates, quotes, benchmark numbers, or product capabilities.

Avoid:
- Do not over-focus on latest papers unless requested.
- Do not include too many advanced variants unless they are necessary for understanding the topic.
- Do not exceed the length target by more than 30% unless you stop and ask first.

Visual policy:
- Do not generate images.
- By default, only create chart requests if the sources and final note contain source-supported numerical data.
- If no chart is needed, write "no chart needed" in 40_visual_requests.md.
- Concept diagrams are allowed only if I explicitly request them.

Please create outputs under:
learning_workspace/learning_topics/{topic_slug}/

Required outputs:
- 00_request.md
- 10_research_brief.md
- 20_source_notes.md
- 30_learning_note.md
- 40_visual_requests.md
- 50_final.md

After completion, report:
- created files
- whether web search was available
- source count
- whether any stop-and-ask condition was triggered
- whether 40_visual_requests.md contains chart requests or "no chart needed"
- any assumptions or deviations from the workflow

## 簡短呼叫版本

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