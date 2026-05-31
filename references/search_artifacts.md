# Search Artifacts

## search_plan.json

Include:
- review_question
- review_type
- concepts
- source_list
- source_roles
- query_strings
- source_specific_filters
- date_limits
- language_limits
- document_type_limits
- deduplication_rule
- zotero_handoff_rule
- screening_rule_summary
- run_dates
- reproducibility_notes

For each source in `source_list`, include:
- source_name
- role: structured_primary, broad_discovery, citation_index, doi_registry, domain_database, or supplemental
- reproducibility: high, medium, or partial
- access_method: MCP, API, connector, manual_export, browser_search, user_provided_file, or local_file_scan
- mcp_server when applicable
- tool_name when applicable
- local_path, drive_file_id, or export_file when the source is file-based
- rationale

Recommended source roles:
- PubMed: structured_primary for biomedical, medical, life-science, environmental-health, toxicology, microbiome, One Health, and ecology-health overlap topics.
- PMC: structured_primary for open full-text retrieval and reference extraction when full text is available.
- Europe PMC: structured_primary or broad_discovery for biomedical/life-science records, preprints, and open-access recovery.
- OpenAlex: broad_discovery for cross-disciplinary ecology, environmental science, conservation, climate, geography, policy, and social-environmental literature.
- Crossref: doi_registry for DOI resolution, metadata cleanup, and title/author matching.
- Web of Science: citation_index for curated ecological, environmental, global-change, and interdisciplinary searches when access or exports are available.
- Scopus: citation_index for broad abstract/citation coverage across ecology, environment, engineering, social science, and interdisciplinary topics when access or exports are available.
- Google Scholar: supplemental for forward citation chasing, grey literature, books, theses, non-indexed PDFs, and hard-to-find records. Set reproducibility to partial.

## source_log.csv Columns

- source_query_id
- source_name
- source_role
- reproducibility
- access_method
- mcp_server
- tool_name
- query_string
- filters
- tool_parameters
- search_url
- export_file
- local_path
- drive_file_id
- run_date
- retrieval_timestamp
- result_count_reported
- records_exported
- cursor_or_page_token
- notes

For Google Scholar, record:
- browser_search URL
- language and region if known
- page number or result window
- result_rank for each candidate
- data-cid when available
- cited_by_count when captured
- a note that ranking and result availability are partially reproducible only

## screening_decisions.csv Columns

- record_id
- title
- source_database
- source_query_id
- year
- journal_or_source
- doi
- pmid
- pmcid
- openalex_id
- crossref_member
- wos_accession
- scopus_eid
- google_scholar_cid
- result_rank
- url
- search_url
- full_text_status
- duplicate_group_id
- zotero_key
- screen_stage
- decision
- exclusion_code
- rationale
- notes

## candidates.csv Columns

- record_id
- title
- authors
- year
- journal_or_source
- source_database
- source_query_id
- mcp_server
- tool_name
- doi
- pmid
- pmcid
- openalex_id
- crossref_member
- wos_accession
- scopus_eid
- google_scholar_cid
- result_rank
- url
- search_url
- abstract
- abstract_available
- keywords
- publication_type
- source_reproducibility
- source_access_method
- local_path
- drive_file_id
- duplicate_group_id
- duplicate_status
- zotero_key
- notes

## fulltext_manifest.csv Columns

- record_id
- title
- doi
- pmid
- pmcid
- url
- open_access_url
- pdf_url
- full_text_status
- retrieval_source
- local_path
- drive_file_id
- retrieval_date
- zotero_key
- notes

## zotero_import_manifest.csv Columns

- record_id
- title
- doi
- pmid
- pmcid
- url
- import_method: doi, pubmed, pmc, bibtex, csl_json, url, file, or manual
- zotero_collection
- zotero_key
- tags
- attachment_status
- notes

Suggested Zotero tags:
- screen:title-abstract
- screen:full-text
- screen:include
- screen:maybe
- screen:exclude
- exclude:<exclusion_code>
- source:pubmed
- source:pmc
- source:europe-pmc
- source:openalex
- source:crossref
- source:wos
- source:scopus
- source:google-scholar

## Deduplication Rule

Use this order:
1. Exact DOI match.
2. PMID or PMCID match.
3. Stable source ID match, such as OpenAlex ID, Web of Science accession number, or Scopus EID.
4. Normalized title + publication year + first author fuzzy match.
5. Manual review for near-duplicates, preprint-to-article pairs, translations, corrections, errata, and conference-to-journal expansions.

When merging duplicates:
- keep all source IDs and source_query_id values
- retain the richest metadata record as the canonical candidate
- preserve every source in a provenance note
- assign one duplicate_group_id to the merged set

## Source-Specific Notes

PubMed, PMC, and Europe PMC:
- Prefer stable identifiers and structured metadata.
- Use PubMed/PMC for full-text retrieval only when PMCID or PMC full text is available.
- Remember that PubMed indexed does not mean PMC full text exists.

OpenAlex:
- Use for broad non-biomedical discovery and cross-disciplinary coverage.
- Capture OpenAlex ID, DOI, concepts, source title, publication year, and open-access location when available.
- When OpenAlex MCP is available, prefer `openalex_search_entities` for works, authors, sources, institutions, topics, keywords, publishers, and funders; use `openalex_resolve_name` before name-based filters; use `openalex_analyze_trends` for trend/context checks; use `openalex_get_citation_graph` for one-hop citation expansion.

Crossref:
- Use primarily for DOI and metadata resolution.
- Do not treat Crossref alone as exhaustive topic search coverage.
- When Crossref MCP is available, prefer `crossref_get_work` for DOI metadata, `crossref_search_works` for title/author/DOI resolution, `crossref_get_references` for outgoing reference lists, `crossref_search_journals` for venue checks, and `crossref_search_funders` for funder-scoped searches.

Zotero:
- Use Zotero MCP to search the user's existing library before external searches when the user asks about known, saved, or local literature.
- Prefer DOI, PMID, PMCID, or rich metadata imports over webpage-only imports.
- Store `zotero_key`, collection, tags, and attachment status so later extraction can round-trip to the library.
- After importing new records, refresh or rebuild the Zotero search database when that tool is available before semantic searches.

File, Drive, and local library inputs:
- Treat local folders, Google Drive files, RIS/BibTeX exports, CSV/XLSX sheets, Word bibliographies, and PDF batches as provenance-bearing sources, not as already validated metadata.
- Preserve local path, Drive file ID, source filename, export date, and parser/extraction notes.
- Resolve bibliographic identifiers through Crossref, PubMed, OpenAlex, or Zotero before deduplication when possible.

STAC/GEE and geospatial data:
- Use STAC, Google Earth Engine, or local geospatial scripts for dataset and environmental-context discovery in remote-sensing or ecology reviews.
- Record dataset IDs, collection names, spatial/temporal filters, and access dates separately from scholarly article records.
- Do not merge dataset records into `candidates.csv` unless the review explicitly includes datasets as citable evidence.

Web of Science and Scopus:
- Prefer direct exports when connector/API access is unavailable.
- Preserve accession numbers, EIDs, source query, export date, and database filters.

Google Scholar:
- Use as supplemental discovery, citation chasing, and full-text link discovery.
- Treat as partially reproducible.
- Do not use Scholar ranking alone as an inclusion criterion.
- Preserve data-cid, query URL, result rank, retrieval date, cited-by count, and full-text link when available.

## Suggested Exclusion Codes

- wrong_topic
- wrong_population
- wrong_intervention_or_exposure
- wrong_outcome
- wrong_context
- wrong_study_design
- review_or_editorial
- duplicate
- not_primary_research
- non_target_language
- full_text_unavailable
- no_usable_information
- superseded_by_published_version

## Screening Rule

When uncertain:
- keep the record
- write why it is uncertain
- defer the call to full-text screening
