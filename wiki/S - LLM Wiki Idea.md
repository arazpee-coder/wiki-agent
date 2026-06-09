---
type: source
tags: [architecture, llm, wiki, workflow]
created: 2026-06-09
sources: [sources/LLM Wiki Idea.md]
---
# S - LLM Wiki Idea

## Overview
The **LLM Wiki** is a pattern for building personal knowledge bases where an LLM incrementally maintains a persistent, structured, and interlinked collection of markdown files. Unlike traditional RAG, knowledge is *compiled* and *integrated* as it is added, creating a compounding artifact.

## Key Principles
- **Persistence:** Knowledge is not re-derived on every query.
- **Compounding:** The wiki gets richer with every source and interaction.
- **Agent-Managed:** The LLM handles the "grunt work" of bookkeeping, cross-referencing, and maintenance.
- **Human-Curation:** The human provides sources, asks questions, and directs exploration.

## Core Operations
- [[C - Ingest]]: Integrating a new source into the wiki.
- [[C - Query]]: Asking questions and potentially filing answers back into the wiki.
- [[C - Lint]]: Health-checking for contradictions and gaps.

## Strategic Value
- Solves the "maintenance burden" that causes humans to abandon personal wikis.
- Provides a "Second Brain" that evolves alongside the user.
- Uses Obsidian as the IDE, the LLM as the programmer, and the wiki as the codebase.
