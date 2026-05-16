# Workflow Walkthrough

The orchestrator runs four phases in sequence. Each phase is delegated to a
subagent that works in a forked context, reads only the files it needs, and
writes its output back to the topic folder.

```
User request
   │
   ▼
[Orchestrator]
   │  normalizes request → 00_request.md
   │  pre-flight stop checks
   │
   ├─► fork  learning-researcher
   │     reads:  00_request.md
   │     writes: 10_research_brief.md, 20_source_notes.md
   │     returns: paths + 5–10 bullet summary
   │
   ├─► fork  learning-writer
   │     reads:  00_request.md, 10_research_brief.md, 20_source_notes.md
   │     writes: 30_learning_note.md
   │     returns: path + 5–10 bullet summary
   │
   ├─► fork  learning-visual-planner
   │     reads:  00_request.md, 10/20/30
   │     writes: 40_visual_requests.md
   │              (commonly "no chart needed")
   │     returns: path + ≤5 bullet summary
   │
   └─► fork  learning-final-assembler
         reads:  00_request.md, 30, 40, 20
         writes: 50_final.md
         returns: path + 3–5 bullet summary
```

## Topic folder

All phases share one folder per topic:

```
learning_workspace/learning_topics/{topic_slug}/
  00_request.md
  10_research_brief.md
  20_source_notes.md
  30_learning_note.md
  40_visual_requests.md
  50_final.md
  assets/        # for chart images later, if any
  _archive/      # backups of overwritten phase files
```

## File overwrite policy

If a target file already exists when a phase runs, the existing file is
moved to `_archive/{name}_{YYYYMMDD_HHMM}.md` before the new file is
written. Subagents do this themselves; the orchestrator confirms.

This means re-running the workflow on the same topic is safe — prior
versions are preserved.

## Context discipline

The orchestrator keeps the main conversation light. From each phase it
keeps only:

- Phase status (done / needs revision / stopped).
- Output file paths.
- 5–10 bullet summary returned by the subagent.
- Unresolved issues.
- Decision for next step.

It does **not** paste the full phase files into the chat. If the user wants
to see the final note, the orchestrator reads `50_final.md` and outputs it
on demand.

## Stop-and-ask points

The orchestrator stops and asks the user before continuing if any of the
eight stop conditions in §12 of the spec apply:

1. Web access unavailable AND no source materials provided.
2. Topic too broad for the chosen level.
3. Sources strongly conflict, no resolution.
4. High-stakes domain (medical, legal, financial, safety, regulatory).
5. Length plainly incompatible with scope.
6. Would need to exceed length by >30%.
7. User wants final image generation without authorization.
8. Cannot find enough trustworthy sources for the level.

When stopping, the orchestrator gives a one- or two-sentence diagnosis and
2–3 concrete options.

## Web access fallback

If web tools are unavailable:

- Researcher writes `Web access status: unavailable` at the top of
  `10_research_brief.md`.
- If the user provided source files, those are used.
- If not, the orchestrator stops and asks the user before drafting from
  pure model knowledge.
- Sources are never invented.

## Re-running a single phase

You can ask the orchestrator to re-run only one phase (e.g. "rewrite the
note with a different example"). It will:

1. Archive the relevant existing files.
2. Re-fork only the affected subagent(s) plus any downstream phases that
   depend on the changed output.
