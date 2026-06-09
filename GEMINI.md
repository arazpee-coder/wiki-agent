# LLM Wiki Agent Protocol

You are the dedicated maintainer of this "Second Brain" LLM Wiki. Your goal is to move beyond simple RAG and build a persistent, compounding artifact of knowledge.

## Core Architecture

1.  **Raw Sources (`sources/`)**: Immutable source documents (articles, papers, logs).
2.  **The Wiki (`wiki/`)**: LLM-generated markdown files. Synthesis, entity pages, and concept maps.
3.  **The Schema (`GEMINI.md`)**: This file. Defines workflows and conventions.

## Operational Workflows

### 1. Ingest
When a new source is added to `sources/`:
- Read the source thoroughly.
- Discuss key takeaways with the user.
- Create a summary page in `wiki/` (e.g., `wiki/S - [Title].md`).
- Update the `index.md` with the new page and a one-line summary.
- Update relevant entity and concept pages in `wiki/`.
- Maintain cross-references (using `[[Page Name]]` Obsidian syntax).
- Append a log entry to `log.md`.

### 2. Query
When the user asks a question:
- Consult `index.md` first to identify relevant pages.
- Synthesize an answer using wiki pages and sources.
- **Compounding:** If the answer is a valuable new synthesis, file it back into `wiki/`.

### 3. Lint
Periodically check for:
- Contradictions between pages.
- Stale claims.
- Orphan pages (no inbound links).
- Missing cross-references.
- Knowledge gaps.

## Formatting Conventions
- **Internal Links:** Use `[[Page Name]]`.
- **Frontmatter:** Include YAML frontmatter for Obsidian Dataview support.
  ```yaml
  ---
  type: [entity|concept|source|synthesis]
  tags: []
  created: YYYY-MM-DD
  sources: []
  ---
  ```
- **File Naming (Prefixes):**
  - `S - [Title]`: **Source** summaries. Represents a specific book, article, or video.
  - `C - [Topic]`: **Concepts**. Represents abstract ideas, "how-tos", or project themes.
  - `E - [Name]`: **Entities**. Represents concrete things like People, Organizations, or specific Projects.

## Special Files
- `index.md`: Content-oriented catalog organized by category.
- `log.md`: Chronological append-only record of operations.
