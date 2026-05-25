# Literature Search And Screening

Version: 0.1.0

`literature-search-and-screening` is a Codex skill for designing and documenting reproducible literature search workflows. It is built for review projects that need more than a quick paper search: source selection, query logging, candidate records, deduplication, Zotero handoff, title/abstract screening, full-text screening, and PRISMA-style decision tracking.

## What It Does

- Translates a review topic or scope note into searchable concepts, synonyms, and source-specific query plans.
- Defines a multi-source search strategy across PubMed, PMC, Europe PMC, OpenAlex, Crossref, Web of Science, Scopus, Google Scholar, and domain-specific databases.
- Treats Google Scholar as a supplemental discovery and citation-chasing source, with explicit notes that it is only partially reproducible.
- Logs source provenance, including query strings, filters, dates, URLs, exported files, result counts, and source-specific identifiers.
- Deduplicates records conservatively using DOI, PMID/PMCID, OpenAlex ID, Web of Science accession number, Scopus EID, and normalized title checks.
- Prepares Zotero-ready candidate manifests with collection, tag, attachment, and item-key tracking.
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

This repository starts at version `0.1.0`.
