---
type: concept
tags: [workflow, ingest]
created: 2026-06-09
sources: [sources/LLM Wiki Idea.md]
---
# C - Ingest

**Ingest** is the core workflow for adding information to the [[S - LLM Wiki Idea|LLM Wiki]]. 

## Workflow
1. **Source Collection:** A raw document is added to the `sources/` directory.
2. **Analysis:** The LLM reads the source and identifies key takeaways.
3. **Integration:**
   - Create a Source Summary (`wiki/S - ...`).
   - Update `index.md`.
   - Update related Concept (`wiki/C - ...`) and Entity (`wiki/E - ...`) pages.
   - Maintain cross-references.
   - Update `log.md`.

## Goal
The goal of Ingest is not just storage, but *integration*. The new information must be linked to what is already known, either strengthening, challenging, or expanding existing knowledge.
