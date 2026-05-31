---
name: literature-search-and-screening
description: Reproducible multi-source literature search design, source logging, deduplication, Zotero handoff, title and abstract screening, full-text screening, and PRISMA-style decision tracking for review projects. Use when Codex must turn a topic or scope note into database queries across PubMed/PMC/Europe PMC, OpenAlex, Crossref, Web of Science, Scopus, Google Scholar, or domain databases, then produce candidate records, inclusion and exclusion decisions, or screening logs in CSV, JSON, Markdown, Zotero-ready, or spreadsheet artifacts.
---

# Literature Search And Screening

Use this skill to build a review corpus without losing provenance. Treat it as the orchestration layer for literature search projects: design the strategy, choose sources, preserve source-level evidence, deduplicate, screen, and prepare a clean handoff to Zotero or downstream extraction.

Do not summarize literature before the search and screening path is documented. Search logs and screening decisions are part of the review method, not optional bookkeeping.

## Local Tool Routing

Prefer configured MCP tools and connectors over ad hoc web searches when they are available. Record the exact server/tool, query, filters, run date, and any returned stable identifiers in `source_log.csv`.

- PubMed MCP: use for PubMed, PMC, Europe PMC, PMID/PMCID/DOI conversion, metadata fetch, and PMC full-text retrieval.
- OpenAlex MCP: use `openalex_search_entities` for broad cross-disciplinary discovery, `openalex_resolve_name` before filtering by author, institution, source, topic, publisher, or funder names, `openalex_analyze_trends` for volume/trend/context checks, and `openalex_get_citation_graph` for one-hop citation expansion.
- Crossref MCP: use `crossref_get_work` for DOI metadata, `crossref_search_works` for DOI/title/author resolution and metadata cleanup, `crossref_get_references` for outgoing reference lists, and journal/funder tools only when the search question needs venue or funder scoping.
- Zotero MCP: use semantic or metadata search to check the user's existing library before external searches when the user asks about known/local literature. Use DOI/PMID/PMCID-rich imports when handing candidates to Zotero, store the returned `zotero_key`, and refresh/search the Zotero index after adding records when that tool is available.
- STAC/GEE/local geospatial tools: use only for environmental, remote-sensing, or dataset-discovery context, such as Sentinel, ERA5, lake, climate, land-cover, or field-site data. Do not count datasets as scholarly records unless the review explicitly includes data products.
- File and Drive connectors: when the user provides local folders, Google Drive files, exported database records, PDFs, RIS/BibTeX, CSV/XLSX, or Word/PDF bibliographies, treat them as `user_provided_file`, `manual_export`, or `local_file_scan` sources. Resolve missing DOI/PMID/OpenAlex IDs through Crossref, PubMed, OpenAlex, and Zotero instead of trusting filenames alone.
- If a configured MCP is unavailable in the current session, fall back to the corresponding public API, official export, or browser workflow and explicitly mark the fallback in the provenance log.

## Workflow

1. Translate the scope into concepts.
- Extract the population, exposure or intervention, mechanism, outcome, context, and study-design constraints when relevant.
- Build synonyms, spelling variants, abbreviations, and older terminology.
- For ecology, environment, global change, conservation, agriculture, geography, or social-environmental topics, include non-biomedical concepts and source-specific vocabulary.

2. Design the search plan before running searches.
- List each source, why it is included, and whether it is a structured primary source, broad discovery source, citation index, registry, or supplemental source.
- Save the exact query string, filters, MCP server/tool name, API URL, exported file name, local path, Drive file ID, or browser URL for each source.
- Record run dates explicitly. For web or browser searches, also record retrieval timestamp, language, region when known, and result page/rank.

3. Choose source tiers deliberately.
- For biomedical, medical, life-science, environmental-health, microbiome, toxicology, One Health, and ecology-health overlap topics, use PubMed, PMC, and Europe PMC as structured sources.
- For ecology, environmental science, climate, biodiversity, conservation, agriculture, geography, environmental social science, and other non-biomedical topics, add broad scholarly sources such as OpenAlex and Crossref, plus Web of Science or Scopus when the user has access or provides exports.
- Use Google Scholar as a supplemental discovery and citation-chasing source, not as the only source for a reproducible search. Mark it as partially reproducible because results can vary by time, location, account state, ranking changes, and CAPTCHA/session behavior.
- Use domain-specific databases when the discipline clearly has them.
- Preserve candidates even when abstracts are missing.

4. Execute searches and preserve provenance.
- Keep source-specific raw identifiers: PMID, PMCID, DOI, OpenAlex ID, Crossref DOI/member metadata, Web of Science accession number, Scopus EID, Google Scholar data-cid, and source URL when available.
- For Web of Science and Scopus, prefer exported records with accession IDs and abstracts when direct connector access is unavailable.
- For Google Scholar, record query URL, data-cid, rank, cited-by count, full-text link, and date retrieved. Do not treat Scholar rank as stable evidence.
- For MCP and connector searches, record the server name, tool name, input parameters, returned cursor/page token when relevant, and whether results came from a local library, remote database, or user-provided file.

5. Deduplicate conservatively.
- Deduplicate by DOI first.
- Then use PMID/PMCID, OpenAlex ID, Web of Science accession number, Scopus EID, or other stable IDs.
- Then use normalized title + year + first author fuzzy checks.
- Preserve all source provenance even for merged duplicates.

6. Handoff to Zotero when useful.
- Prefer DOI, PMID/PMCID-derived DOI, or rich metadata imports over bare webpage URLs.
- Create or use a project collection for the candidate set.
- Add tags that reflect workflow state, such as `screen:title-abstract`, `screen:maybe`, `screen:include`, `screen:exclude`, and `exclude:<code>`.
- Store the Zotero item key in the screening table after import so later extraction and citation work can round-trip to the record.

7. Screen in two passes.
- Pass 1: title and abstract screening.
- Pass 2: full-text screening.
- Give every excluded record a code and a short rationale.

## Source Roles

- PubMed: high-quality structured biomedical and life-science metadata; strong for medical, biology, microbiome, environmental health, toxicology, disease ecology, One Health, and some ecology/evolution journals.
- PMC: open full-text subset of PubMed Central; use for full text, references, figures, and methods when available. PubMed presence does not imply PMC full text.
- Europe PMC: broader biomedical/life-science coverage, including preprints and some open-access records missed by PubMed/PMC.
- OpenAlex: broad cross-disciplinary discovery source for ecology, environment, social science, policy, and non-biomedical literature; useful for IDs, concepts, citations, institutions, and open metadata.
- Crossref: DOI registry and metadata resolver; best for DOI/title resolution, metadata cleanup, and filling missing identifiers, but not a complete search database by itself.
- Web of Science: curated citation index useful for ecology, environmental science, global change, and systematic search reproducibility when access or exports are available.
- Scopus: broad curated abstract/citation database useful for ecology, environment, engineering, social science, and interdisciplinary topics when access or exports are available.
- Google Scholar: broad supplemental discovery and citation-chasing source, especially for grey literature, theses, books, non-indexed PDFs, and forward citation expansion. Always flag as partially reproducible.

## Required Fields

For each record, capture at least:

- `record_id`
- `title`
- `authors`
- `year`
- `source_database`
- `source_query_id`
- `doi`
- `pmid`
- `pmcid`
- `openalex_id`
- `wos_accession`
- `scopus_eid`
- `google_scholar_cid`
- `result_rank`
- `url`
- `search_url`
- `abstract_available`
- `full_text_status`
- `duplicate_group_id`
- `zotero_key`
- `screen_stage`
- `decision`
- `exclusion_code`
- `rationale`
- `notes`

## Decision Rules

- Include uncertain records as `maybe` rather than excluding them prematurely.
- Never infer eligibility from journal prestige.
- Separate "full text unavailable" from "full text reviewed and excluded".
- If the review is meant to be systematic or scoping, preserve enough detail for a PRISMA flow summary.

## Outputs

Produce:

- `search_plan.json`
- `source_log.csv`
- `candidates.csv`
- `screening_decisions.csv`
- `fulltext_manifest.csv`
- `manual_retrieval_queue.csv` when needed
- `zotero_import_manifest.csv` when importing or preparing records for Zotero

## Resource

Read `references/search_artifacts.md` for default artifact fields, source log columns, deduplication rules, Zotero tags, and exclusion codes.
