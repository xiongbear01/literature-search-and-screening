# Literature Search And Screening

Version: 0.2.0

`literature-search-and-screening` is a Codex skill for designing and documenting reproducible literature search workflows. It is built for review projects that need more than a quick paper search: source selection, local tool routing, query logging, candidate records, deduplication, Zotero handoff, title/abstract screening, full-text screening, and PRISMA-style decision tracking.

## What It Does

- Translates a review topic or scope note into searchable concepts, synonyms, and source-specific query plans.
- Defines a multi-source search strategy across PubMed, PMC, Europe PMC, OpenAlex, Crossref, Web of Science, Scopus, Google Scholar, and domain-specific databases.
- Routes searches through configured MCP tools and connectors when available, including PubMed, OpenAlex, Crossref, Zotero, file/Drive connectors, and geospatial tools.
- Treats Google Scholar as a supplemental discovery and citation-chasing source, with explicit notes that it is only partially reproducible.
- Logs source provenance, including MCP server/tool names, tool parameters, query strings, filters, dates, URLs, exported files, local paths, Drive file IDs, result counts, cursor/page tokens, and source-specific identifiers.
- Deduplicates records conservatively using DOI, PMID/PMCID, OpenAlex ID, Web of Science accession number, Scopus EID, and normalized title checks.
- Prepares Zotero-ready candidate manifests with collection, tag, attachment, and item-key tracking.
- Treats local folders, Google Drive files, exported database records, RIS/BibTeX files, spreadsheets, Word/PDF bibliographies, and PDF batches as provenance-bearing sources.
- Supports environmental and remote-sensing review context through STAC/GEE/local geospatial tooling without mixing dataset records into article screening unless the review explicitly includes datasets.
- Supports two-pass screening: title/abstract screening followed by full-text screening.
- Provides default artifact schemas for search plans, source logs, candidate tables, screening decisions, full-text manifests, manual retrieval queues, and Zotero import manifests.

## Included Files

- `SKILL.md`: core workflow and source-selection guidance.
- `references/search_artifacts.md`: default columns, source roles, reproducibility notes, deduplication rules, Zotero tags, and exclusion codes.
- `agents/openai.yaml`: Codex UI metadata for the skill.

## Typical Outputs

- `search_plan.json`
- `source_log.csv`
- `candidates.csv`
- `screening_decisions.csv`
- `fulltext_manifest.csv`
- `manual_retrieval_queue.csv`
- `zotero_import_manifest.csv`

## Version

Current version: `0.2.0`.

### 0.2.0

- Added local tool routing guidance for configured MCP tools and connectors.
- Added provenance fields for MCP server/tool names, tool parameters, local paths, Drive file IDs, cursor/page tokens, and file-based sources.
- Expanded source-specific guidance for OpenAlex, Crossref, Zotero, file/Drive inputs, and STAC/GEE geospatial context.

### 0.1.0

- Initial release with multi-source search planning, deduplication, Zotero handoff, and screening artifact schemas.
