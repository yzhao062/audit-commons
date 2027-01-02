# Resource Catalog Specification & Provenance

This document records the provenance, licensing, schema contract, and synchronization process for the Audit Commons Resource Catalog (`content/resources.json`).

---

## 1. Upstream Source, Pinned Revision & Integrity

The Resource Catalog imports curated entries from the companion [Awesome Auditable AI](https://github.com/yzhao062/awesome-auditable-ai) repository.

- **Upstream Repository**: [`https://github.com/yzhao062/awesome-auditable-ai`](https://github.com/yzhao062/awesome-auditable-ai)
- **Pinned Commit Revision**: `bf8062c88d488e0eef8ab856b572ffa27aae8fdc`
- **Normalized LF UTF-8 SHA256**: `280ed6fb22de3b413056d9dbc1e1b818fcc523ed01d3a4988d79fe53fcdaa7fe`
- **Snapshot Review Date**: `2027-01-01`
- **Upstream License**: Creative Commons Zero v1.0 Universal (CC0 1.0) Public Domain Dedication ([`awesome-LICENSE`](https://creativecommons.org/publicdomain/zero/1.0/))
- **Site-Wide License Status**: Site-wide license selection for Audit Commons remains **pending**. Upstream catalog metadata is imported under CC0 1.0 attribution, but Audit Commons does not inherit another site's license or bind unpublished sections.

---

A scoped sync on October 27 adds four records: SciΠvot from merged community PR #44, submitted by its first author, Youran Sun; agent-claimcheck from issue #45, suggested by its author, Andrii Boiko; and V³AST-Bench and Concordat, which the list maintainer selected from new arXiv papers that release code. No author of the four is an Audit Commons maintainer, so each keeps the External resource relationship. The SciΠvot summary limits its below-chance result to models given the project record at medium reasoning effort, on the selected cases. Its Hugging Face project records require a name and affiliation, with automatic approval, so its data link does not mean anonymous download. The agent-claimcheck summary identifies its 300-trace benchmark as synthetic and co-designed with its rule packs. All 219 prior records remain unchanged, including dates, pinned sources, links, disclosures, and translations. Because the importer does not carry the independent editorial additions `mcp-granite` and `agent-collusion`, only the four new records are applied and both additions are preserved, for 223 records with no removals. A bilingual digest records the batch in both Atom feeds.

All four summaries are editorial rewrites of the importer output: the V³AST-Bench summary omits the upstream 20.9% figure, the SciΠvot summary adds the gated-access caveat, and the agent-claimcheck summary retains the limit that its benchmark is synthetic and co-designed with its rule packs. Concordat receives an editorial Tool membership, reflecting its runnable library, where the importer yields Paper only, and the owner labels Milad Sikaroudi and Andrii Boiko replace the importer defaults. These enrichments must survive future scoped syncs.

A scoped sync on November 9 adds seven tools and revises one paper record. Agent Role Contracts, `Ponder`, Tracekit, and SealedRun come from community PRs #47 through #50, which the companion list merged on November 5; deja-vu, meilynx-verify, and mnema come from PRs #51, #52, and #55. Each was submitted by the project's author, its maintainers, or a disclosed affiliate; the meilynx-verify submitter disclosed a co-founder role at Meilynx. None is affiliated with Audit Commons. All seven keep the External resource relationship and the importer's default owner labels, with Tool as their only format. The arXiv 2607.13304 record keeps its stable ID, `where-does-the-noise-come-from-a-variance-componen`, and takes the version 2 title, *Query Language Sensitivity in Automated Sentiment Scores of LLM Responses*. Its summary now follows the corrected analysis, which finds the variance decomposition highly sensitive to including English answers, identifies no causal English effect, adds no human validation, and removes the earlier brand-ranking and query-budget recommendations. Only these eight records receive the `2026-11-09` review date and the new snapshot revision. The other 222 prior records remain unchanged, including dates, pinned sources, links, disclosures, and translations, and `mcp-granite` and `agent-collusion` are preserved, for 230 records with no removals. A bilingual digest records the batch in both Atom feeds.

All eight summaries are editorial rewrites of the importer output, and each tool summary keeps its project's stated limit. Tracekit does not record calls that bypass its hooks, adapters, and gateway, and its default dev mode leaves the key reachable by the agent's user. SealedRun captures only steps that reach its recorder, and self-reported steps remain the agent's account. A deja-vu review match is file evidence, not proof of authorship. An intact meilynx-verify chain does not show completeness. Removing the newest events together with their checkpoint goes undetected by mnema. An Agent Role Contracts pass grants no execution authority, and `Ponder`'s convergence verdicts are advisory. The 2607.13304 summary names the English-inclusion finding instead of the upstream "causal language effect" wording. These rewrites must survive future scoped syncs.

A scoped sync on November 16 adds four records from community PRs #56 through #59, which the companion list merged that day at `a2e3603`: HOL Guard, Mycelium Trails, TRACES.md, and EC2-Bench. Each was submitted by the project's author or maintainer; the HOL Guard submitter disclosed a leadership role at HOL, which maintains it. None is affiliated with Audit Commons. The three tools keep the External resource relationship, the importer's default owner labels, and Tool as their only format; EC2-Bench is a Benchmark with Paper and Dataset memberships from its arXiv and Hugging Face links. All four summaries are editorial rewrites that keep each project's limit: HOL Guard's coverage varies by agent integration, a Mycelium Trails digest covers four metadata fields rather than action payloads, TRACES.md's append-only property is a convention rather than tamper evidence, and EC2-Bench scores privacy exposure with an LLM judge. Only these four records receive the `2026-11-16` review date and the new snapshot revision. The other 230 records remain unchanged, including `mcp-granite`, `agent-collusion`, and the stable ID of the arXiv 2607.13304 record, which a full import would replace, for 234 records with no removals. A bilingual digest records the batch in both Atom feeds.

A scoped sync on November 21 adds three records from community PRs merged at `64cd665`: agent-qa (#54, merged November 16), Ironheights (#61), and agentrecount (#62). Each was submitted by the project's author or owner, and none is affiliated with Audit Commons. All three keep the External resource relationship, the importer's default owner labels, and Tool as their only format. The summaries are editorial rewrites that keep each project's limit: agent-qa records only its own runs and is source-available under FSL-1.1-ALv2, Ironheights reports detecting about half of one malicious-skill benchmark and treats a clean grade as no proof of safety, and agentrecount recomputes claims only after a person or coding agent has encoded them. Only these three records receive the `2026-11-21` review date and the new snapshot revision. The other 234 records remain unchanged, including `mcp-granite`, `agent-collusion`, and the stable ID of the arXiv 2607.13304 record, which a full import would replace, for 237 records with no removals. A bilingual digest records the batch in both Atom feeds.

A scoped sync on November 26 adds EPI (epi-recorder) from community PR #64, merged at `b837db2` with maintainer edits, and removes OpenClaw Monitor, whose repository and owner account returned HTTP 404 on November 26; the companion list removed the entry in the same merge. EPI was submitted by its maintainer and is not affiliated with Audit Commons. Its summary is an editorial rewrite that keeps the project's verification limit: a plain warning exits with status 0, so pass or fail checks need the strict policy with the signing key pinned. Only the EPI record receives the `2026-11-26` review date and the new snapshot revision. The other 236 records remain unchanged, including `mcp-granite`, `agent-collusion`, and the stable ID of the arXiv 2607.13304 record, which a full import would replace, for 237 records. A bilingual digest records the addition and the removal in both Atom feeds.

A scoped sync on November 30 adds five tools at `bd5232a`. At `2e46f13` on November 26, the list maintainer added ARQUÍA-EVAL-001 (issue #63) and Agent Retry Rodeo (issue #53); on November 30 agentest (PR #65) and minerva-verify (PR #67) were merged with maintainer edits, and the maintainer wrote the Parley entry from issue #68. Their authors proposed all five, and none is affiliated with Audit Commons; the minerva-verify author works on MINERVA, the closed-source product whose packets it verifies. All five keep the External resource relationship, the importer's default owner labels, and Tool as their only format. Each summary is an editorial rewrite that keeps its project's limit: ARQUÍA-EVAL-001 tests its own reference policy by default, Agent Retry Rodeo ships scripted baselines, two agentest rules report not assessed on traces without ordering information, a minerva-verify pass shows only that an exported packet is internally consistent, and Parley keeps constraint sheets private only with one HTTP process per owner. Only these five records receive the `2026-11-30` review date and the new snapshot revision. The other 237 records remain unchanged, including `mcp-granite`, `agent-collusion`, and the stable ID of the arXiv 2607.13304 record, which a full import would replace, for 242 records with no removals. A bilingual digest records the batch in both Atom feeds.

A scoped sync on December 5 adds three tools at `c2e091b`, where the companion list merged PRs #69 (DevLab MCP Scanner), #70 (whatileaked), and #71 (punchtape) that day with maintainer edits. Each was proposed by its project's author, and none is affiliated with Audit Commons. All three keep the External resource relationship, the importer's default owner labels, and Tool as their only format. The summaries are editorial rewrites that keep each project's limit: DevLab returns `UNKNOWN` only when a required analyzer fails and its open repository is the Community edition, whatileaked's wipe leaves two agents' databases untouched and its maker sells a redaction proxy, and punchtape's journal can be rewritten consistently by an agent, so independent verification runs outside the agent's reach. Only these three records receive the `2026-12-05` review date and the new snapshot revision. The other 242 records remain unchanged, including `mcp-granite`, `agent-collusion`, and the stable IDs that a full import would replace, for 245 records with no removals. A bilingual digest records the batch in both Atom feeds.

A scoped sync on December 13 adds one tool at `d0e9645`, where the companion list merged PR #74 (LEEVAR Battery) that day with maintainer edits. Its author proposed it and is not affiliated with Audit Commons. The record keeps the External resource relationship, the importer's default owner label, and Tool as its only format. Its summary is an editorial rewrite that keeps the project's limits: a grade is withheld when evidence coverage falls below 67% after judge errors are excluded, transcripts that match tool-output markers lose six tests and so cannot earn a grade, the tuned prompts are private, and the bundled GitHub Action sends transcripts to the maker's hosted service by default. Only this record receives the `2026-12-13` review date and the new snapshot revision. The other 245 records remain unchanged, including `mcp-granite`, `agent-collusion`, and the stable IDs that a full import would replace, for 246 records with no removals. A bilingual digest records the batch in both Atom feeds.

A scoped sync on December 16 adds one tool at `c3cc360`, where the companion list merged PR #77 (Eval Coverage Check) that day with a maintainer edit that cut the entry to one sentence. Hermes Labs, which maintains the tool, proposed it and is not affiliated with Audit Commons. The record keeps the External resource relationship, the importer's default owner label, and Tool as its only format. Its summary is an editorial rewrite that keeps the project's limits: for Inspect logs it supports format 2 from two Inspect versions, and it counts cases without judging whether a score is right. Only this record receives the `2026-12-16` review date and the new snapshot revision. The other 246 records remain unchanged, including `mcp-granite`, `agent-collusion`, and the stable IDs that a full import would replace, for 247 records with no removals. A bilingual digest records the batch in both Atom feeds.

A scoped sync on December 19 adds two tools at `26e2c3b`, where the list maintainer wrote entries from two resource suggestions that day: Workgrade evaluation harness (issue #76) under Tools and Platforms and NeoMundi Evidence Verify (issue #79) under Audit Trails and Decision Records. Each was suggested by a person affiliated with the project's maker, Utlyze and NeoMundi respectively, and neither maker is affiliated with Audit Commons. Both records keep the External resource relationship, the importer's default owner label, and Tool as their only format. Their summaries are editorial rewrites that keep the projects' limits: Workgrade grades supplied records without running an agent, its reviewed scores cap a breach at 49 of 100 where the local grader gives zero, and 168 of its 240 authored cases are held out; NeoMundi verifies archives produced by a closed-source engine against keys NeoMundi governs, and a run shows neither completeness nor the truth of recorded answers. Only these two records receive the new snapshot revision. The same sync corrects the `catchbench` record, whose release link moves from the v0.1.2 page that the maintainer removed on December 19 to the v0.1.4 release, so three records carry the `2026-12-19` review date. The other 246 records remain unchanged, including `mcp-granite`, `agent-collusion`, and the stable IDs that a full import would replace, for 249 records with no removals. A bilingual digest records the batch in both Atom feeds.

On December 26, the editors synced [the merged list](https://github.com/yzhao062/awesome-auditable-ai/commit/d9ebdb11387da1e6c9a771467aacdabc8ebe10ef) and added seven tools, the VAP draft and AuditTraceBench. The ZTAC record retains its ID but now points to the paper because the original repository returned 404. The FAIAS and CatchBench entries link to the reviewed releases. Yue Zhao coauthored AuditTraceBench. The bilingual [digest](https://auditcommons.org/updates/catalog-2026-12-26/) lists all twelve changes.

On January 1, 2027, the editors synced [the merged list](https://github.com/yzhao062/awesome-auditable-ai/commit/bf8062c88d488e0eef8ab856b572ffa27aae8fdc) and added five records: FinAudit-Benchmark and Caprock from community PRs #92 and #93, Meat Map, which the list maintainer wrote from issue #90, LangWatch from PR #95, and a study of how agent papers use the long-horizon label from PR #96. Each was proposed by its project's author, except LangWatch, whose proposer disclosed working at LangWatch. None of the five is affiliated with Audit Commons, so each keeps the External resource relationship. The study codes published papers and releases no benchmark, so the catalog lists it as a Paper, like three other papers in the same upstream section. The other 258 records remain unchanged. A full import would omit `mcp-granite` and `agent-collusion` and change the ID of `where-does-the-noise-come-from-a-variance-componen`. The bilingual [digest](https://auditcommons.org/updates/catalog-2027-01-01/) lists the five additions.

## 2. Provenance, Affiliation & Review Disclosure

### Review Scope & Date Semantics
The Resource Catalog records snapshot review dates via the `checked` field:
- **Baseline Curated Entries (`checked: "2026-09-15"`)**: The original 6 curated baseline resources retain their original review date from the initial site launch.
- **Earlier Snapshot Entries (`checked: "2026-09-16"`)**: Unchanged records retain their earlier review date and per-record `catalog_source` revision.
- **Independent Editorial Additions (`checked: "2026-09-22"`)**: `mcp-granite` and `agent-collusion` retain their existing records, translations, and links.
- **September 28 Changes (`checked: "2026-09-28"`)**: `agent-watch`, `openclaw-monitor`, `who-when-pro`, and `orcareplay` use the September 28 snapshot revision. Their destinations were checked against the source repositories. Software was not executed.

The October 9 sync adds TraceDance, Vestige, Impri, and FAIAS, updates sofagent to 28 registered rules, and pins PrefixGuard to the v1 source matching its summary. Only these six records receive the new review date and snapshot revision. FAIAS is an independently authored framework; the catalog's Standard format includes risk frameworks and does not assert ratification or certification.

The October 13 scoped sync adds centrol, Terminal Wrench / verifier hardening, and ZTAC. All 209 prior records remain unchanged, including dates, pinned sources, links, disclosures, and translations. Terminal Wrench receives an editorial Dataset membership based on the released task and trajectory artifacts linked as Data; the importer recognizes the narrower Dataset label. Its Benchmark and Paper memberships remain, without Tool membership for the unreleased hardening runner. Owner labels retain importer defaults. The bilingual catalog digest records this three-item batch in both Atom feeds.

A scoped sync on October 18 adds the Praesidia audit verifier from merged community PR #40 and the maintainer recount at `cf984ea`. The contributor disclosed an affiliation with Praesidia, whose export format the tool checks; the record keeps the importer's External resource relationship and default owner label. All 212 prior records remain unchanged, including dates, pinned sources, links, disclosures, and translations. As at earlier revisions, a disposable full import would have removed `mcp-granite` and `agent-collusion`, so only the new record was applied. The bilingual catalog digest records this one-item batch in both Atom feeds.

A second scoped sync on October 18 adds four papers co-authored by the maintainer at `aa9a2a9`: Auditable Claims about AI Agents, agent-risk, The Autonomy Tax, and WeClawArena. Each carries the Maintainer project relationship; because Auditable Claims, The Autonomy Tax, and WeClawArena link no `yzhao062` repository, the importer's maintainer identity list now names all four arXiv records and their repositories. CatchBench gains its paper link, a `Preprint 2026` venue, and Paper membership, with its review date and other fields unchanged. Both EMNLP venues rest on the program chairs' decision notifications to the authors, since the conference has not yet published its accepted-paper lists. All 212 other records remain unchanged, and only this batch was applied. A separate bilingual digest records it in both Atom feeds.

A scoped sync on October 24 adds three records checked at `ca82c34`: solvi from merged community PR #43, and the VeritasChain Protocol (VCP) and AgentLeak, which the list maintainer added from issues #37 and #41. The solvi author submitted its entry, VSO submitted VCP, and an AgentLeak co-author proposed AgentLeak; all three disclosed the relationship, and none is affiliated with Audit Commons, so each keeps the External resource relationship. Owner labels name the solvi maintainer and VSO; AgentLeak keeps the paper-author default. VCP uses the Standard format, which covers independently issued frameworks and does not assert ratification; its summary carries the maintainer's statement that there are no external implementations or standards-body adoption. This sync pins `a9e0529`, which removes the Praesidia audit verifier from the companion list because `praesidia-ai/audit-verifier` now returns 404, and its record and translation are removed here. The other 216 prior records remain unchanged, and only these changes were applied. A bilingual digest records the batch in both Atom feeds.

The September 28 sync adds two tools, repairs the Who&When Pro code link, and preserves OrcaReplay's inline OrcaPromptVault companion link as a secondary link. OrcaPromptVault remains part of the OrcaReplay record. Its description distinguishes directly captured instructions from model-reported text; it makes no archive-wide license claim.

The `checked` date indicates that a catalog entry was verified against the pinned snapshot records and confirmed for:
- Destination URL syntax and canonicalization (e.g. arXiv `/abs/` over `/pdf/`, root repository trailing slash normalization).
- Upstream curation alignment, category classification, and semantic format determination.
- Absence of promotional hype or unsubstantiated vendor marketing language in summaries.

**Provenance Clarification**: The `checked` date verifies upstream snapshot record consistency and URL syntax. It does **not** constitute independent empirical replication of paper findings, live network endpoint probing, or runtime safety testing of software packages. Summaries reflect upstream catalog curation.

### Affiliation & Maintainer Project Disclosure
In accordance with [`CONTRIBUTING.md`](../CONTRIBUTING.md), transparent affiliation disclosure is strictly enforced to avoid undisclosed self-promotion:
- **Maintainer Projects (`"relationship": "Maintainer project"`)**: Any tool, benchmark, catalog, or research paper authored, co-authored, or maintained by Audit Commons maintainer Yue Zhao is explicitly classified as a Maintainer project. Exactly **14** records carry this designation:
  1. `awesome-auditable-ai`: Companion upstream curated catalog maintained by Yue Zhao.
  2. `auditable-agents`: Auditable Agents ecosystem portal and community registry.
  3. `catchbench`: Benchmark for behavioral consistency and failure detection in tool-using agents.
  4. `auditable`: Runtime auditing library and trace instrumentation engine.
  5. `auditable-agents-paper`: Auditable Agents framework paper (arXiv:2604.05485).
  6. `grade`: Research paper on graph representation of agent execution dependencies (arXiv:2606.22741).
  7. `aegis-runtime`: Runtime policy enforcement and kill switch wrapper (Justin0504/Aegis, co-authored paper arXiv:2603.12621).
  8. `agent-audit-paper`: Static security analysis system for agent applications (CAIS 2026, arXiv:2603.22853).
  9. `agent-audit`: Static security scanner for LLM agents mapping to OWASP Agentic Top 10 (HeadyZhang/agent-audit).
  10. `auditable-claims-about-ai-agents`: Paper on fixing a claim's policy, scope, records, and decision rule before checking it (arXiv:2610.07459).
  11. `agent-risk`: Paper and package for assessing changes to deployed agents from existing logs (arXiv:2610.16280).
  12. `the-autonomy-tax`: Paper on agent failures caused by prompt-injection defense training (EMNLP 2026, arXiv:2603.19423).
  13. `weclawarena`: Sandbox and benchmark for cross-user agent collaboration and security (EMNLP Findings 2026, arXiv:2608.03499).
  14. `audittracebench`: Benchmark for selective trace disclosure (arXiv:2612.32716).
- **External Resources (`"relationship": "External resource"`)**: All independent research papers, open-source platforms, benchmarks, datasets, and standards are classified as External resources (**249** records).

### Attribution Policy
- For academic research papers without a single institutional author, the `owner` field neutrally records `"Authors listed in the paper"` rather than inventing speculative or partial author rosters.
- Formal standards credit their publishing bodies (e.g. NIST, ISO/IEC, MITRE, OWASP, OpenTelemetry / CNCF, IETF, European Union, Cloud Security Alliance).
- Open-source platforms and tools credit their maintainer organizations or developer communities.

---

## 3. Catalog Data Contract

Every record in `content/resources.json` conforms to the following schema contract:

| Field | Type | Requirement | Description | Permitted Values / Format |
|---|---|---|---|---|
| `id` | string | Required | Unique kebab-case slug | `^[a-z0-9]+(-[a-z0-9]+)*$` |
| `name` | string | Required | Plain-text resource title | Clean string, stripped of Markdown |
| `category` | string | Required | Legacy topic grouping | `Evaluation`, `Security`, `Governance`, `Reading`, `Tools` |
| `format` | string | Optional for legacy entries; supplied by importer | Semantic resource format; legacy default is `Collection` | `Paper`, `Tool`, `Benchmark`, `Dataset`, `Standard`, `Collection` |
| `formats` | string[] | Optional for legacy entries; supplied by importer | All supported formats, including the primary `format`; non-empty and duplicate-free | Same six format names |
| `summary` | string | Required | Factual, concise summary | Plain text stripped of Markdown markup |
| `url` | string | Required | Canonical primary URL | Valid HTTP/HTTPS URL |
| `owner` | string | Required | Publisher or neutral attribution | Institution, organization, or `"Authors listed in the paper"` |
| `relationship` | string | Required | Affiliation disclosure | `"Maintainer project"` (14 items) or `"External resource"` (249 items) |
| `source_urls` | string[] | Required | Primary source URLs | Non-empty array of valid URLs |
| `checked` | string | Required | Record-specific review date | `YYYY-MM-DD`; retain the prior date when the record is unchanged |
| `source_section` | string | Optional | Upstream section heading | Exact section heading name from source snapshot |
| `venue` | string | Optional | Publication venue | E.g. `ICML 2025`, `Preprint 2026`, `CAIS 2026` |
| `links` | object[] | Optional | Secondary links | Array of `{"label": string, "url": string}` |
| `catalog_source` | string | Optional | Pinned upstream README link | URL with pinned commit and section anchor |

---

## 4. Coverage & Deduplication Statistics

Across 9 substantive sections, the snapshot contains 264 raw entries. Importing it with the original 6 curated resources produces 261 unique records. The catalog retains two independent editorial additions for a total of 263 records.

### Deduplication & Baseline Preservation
1. **Original 6 Preservation**: The 6 baseline entries are identified by explicit IDs (`nist-ai-rmf`, `inspect-aisi`, `agentdojo`, `awesome-auditable-ai`, `catchbench`, `auditable-agents`) and preserved at indices `0..5` of `content/resources.json` to keep homepage featured resources intact.
2. **Upstream Matching against Original 6**: 4 entries in the 264 raw items duplicated original resources and were enriched in-place rather than inserted as duplicates:
   - `NIST AI 100-1, AI Risk Management Framework` &rarr; enriched `nist-ai-rmf`
   - `Inspect` &rarr; enriched `inspect-aisi`
   - `AgentDojo` &rarr; enriched `agentdojo`
   - `CatchBench` &rarr; enriched `catchbench`
3. **Cross-Listed Deduplication**: 5 papers cross-listed between topical sections and the *Datasets and Benchmarks* section were deduplicated into single canonical records with combined paper and benchmark/dataset links:
   - `ReliabilityBench` (Reliability and Robustness &harr; Datasets and Benchmarks)
   - `TRAIL` (Failure Attribution and Diagnosis &harr; Datasets and Benchmarks)
   - `Which Agent Causes Task Failures and When?` (Failure Attribution &harr; Datasets and Benchmarks)
   - `Aegis: Automated Error Generation` (Failure Attribution &harr; Datasets and Benchmarks)
   - `τ-bench` (Reliability and Robustness &harr; Datasets and Benchmarks)

### Exact Counts
- **Total Raw Items Parsed**: 264
- **Preserved Original Entries**: 6
- **Deduplicated vs Original Entries**: 4
- **Deduplicated Cross-Listed Entries**: 5
- **Unique Snapshot Entries beyond the Baseline**: 255
- **Import-Only Catalog**: 261
- **Preserved Independent Editorial Additions**: 2
- **Added in This Sync**: 5
- **Updated in This Sync**: 0
- **Removed in This Sync**: 0
- **Unchanged Existing Records**: 258
- **Total Resources in Catalog**: **263**

### Breakdown by Relationship (`relationship`)
| Relationship | Count | Description |
|---|---|---|
| `External resource` | 249 | Independent academic research, industry tools, benchmarks, and standards |
| `Maintainer project` | 14 | Resources authored, co-authored, or maintained by Yue Zhao |
| **Total** | **263** | |

### Breakdown by Primary Format (`format`)

These mutually exclusive primary labels preserve the original classification. The interface filters on `formats`, so its tab counts overlap instead of using this table.
| Format | Count | Semantic Definition |
|---|---|---|
| `Paper` | 101 | Standalone research papers, diagnostic studies, and surveys |
| `Tool` | 87 | Software libraries, runtime platforms, debuggers, scanners, or guardrails |
| `Benchmark` | 50 | Evaluative testbeds, benchmark suites, and testing environments |
| `Standard` | 21 | Formal specifications, protocols, regulatory articles, and risk frameworks |
| `Collection` | 3 | Curated catalogs, ecosystems, or reading list collections |
| `Dataset` | 1 | Standalone corpora and annotated trajectory datasets |
| **Total** | **263** | |

### Tab Memberships (`formats`)

Paper 156, Tool 88, Benchmark 51, Dataset 11, Standard 21, Collection 3. The All tab contains 263 unique resources. A paper with a released dataset appears in both tabs, with one card per tab.

The importer merges format memberships from cross-listed records. A linked paper or arXiv abstract adds Paper membership. Dataset requires a specifically identified dataset link or a Hugging Face dataset URL. It does not classify a code repository as a tool or dataset merely because it has code. Plain-text mentions and venue names alone do not add Dataset membership. Inline summary links enter the same membership inference as other secondary links, so review their classification before publication. Legacy records without `formats` use their single `format`, or Collection if both fields are absent.

The MAST dataset link was added during editorial review on September 16, 2026, following the [authors' repository](https://github.com/multi-agent-systems-failure-taxonomy/MAST) to [MAST-Data](https://huggingface.co/datasets/mcemri/MAST-Data). It supplements the pinned catalog record. Eleven records carry Dataset membership: Who&When, MAST-Data, TRAIL, AEGIS (attribution), PALADIN, GAIA, PACT, Terminal Wrench, WeClawArena, SciΠvot, and EC2-Bench. A dataset label indicates an identified artifact, not unrestricted access, licensing approval, or independent validation of its contents.

### Breakdown by Category (`category`)
| Category | Count | Topic Focus |
|---|---|---|
| `Evaluation` | 78 | Benchmarks, failure attribution, and reliability measurement |
| `Governance` | 71 | Audit trails, decision records, specifications, and regulatory frameworks |
| `Tools` | 57 | Tracing platforms, telemetry instrumentation, and runtime execution |
| `Security` | 47 | Prompt injection, sandboxing, vulnerability scanners, and guardrails |
| `Reading` | 10 | Surveys, foundational literature, and curated reading lists |
| **Total** | **263** | |

### Breakdown by Section (`source_section`)
| Section | Count |
|---|---|
| Tools and Platforms | 46 |
| Runtime Monitoring and Guardrails | 32 |
| Datasets and Benchmarks | 36 |
| Failure Attribution and Diagnosis | 26 |
| Standards and Governance | 28 |
| Security Auditing and Scanners | 28 |
| Audit Trails and Decision Records | 43 |
| Reliability and Robustness | 14 |
| Surveys and Foundations | 9 |
| The Auditable Agents Ecosystem | 1 |
| **Total** | **263** |

The two editorial additions use existing topic headings in `source_section`. Those headings describe their classification; they do not imply inclusion in the pinned README.

---

## 5. Catalog Synchronization & Refresh Workflow

The importer script (`scripts/import_awesome.py`) is zero-dependency, reproducible, and strictly deterministic.

### Running the Importer
```bash
# Dry-run validation check:
python scripts/import_awesome.py --source-file <path-to-awesome-source.md> --check-only

# Execute import and update content/resources.json:
python scripts/import_awesome.py --source-file <path-to-awesome-source.md>
```

### Fail-Closed Integrity & Validation Invariants
- **Mandatory `--source-file`**: The importer requires an explicit `--source-file` argument. Ambient path guessing or default search paths are prohibited to avoid reading arbitrary files.
- **Fail-Closed Snapshot Verification**: Before parsing, the importer computes the normalized LF UTF-8 SHA256 checksum of the source snapshot and asserts exact match with `EXPECTED_SNAPSHOT_SHA256` (`fef7ee7e3d9fe51f5dbdb0b34c405a0d9bdca33eb8d020b2171f29deae50c610`). If the hash differs, the script aborts immediately with a non-zero status without modifying `content/resources.json`.
- **Lockstep Constant Updates**: On future snapshot updates, the three metadata constants in `scripts/import_awesome.py` must be updated together in lockstep:
  1. `PINNED_REVISION`: Commit SHA of the upstream snapshot (`d9ebdb11387da1e6c9a771467aacdabc8ebe10ef`).
  2. `EXPECTED_SNAPSHOT_SHA256`: Normalized LF UTF-8 SHA256 digest of the new snapshot file.
  3. `SNAPSHOT_REVIEW_DATE`: Date of snapshot review and verification (`YYYY-MM-DD`).
- **Output Path Safety**: The output path cannot match the source path, preventing accidental source destruction. Output files must have `.json` extension.
- **Pre-Write Baseline Verification**: Before writing, the importer inspects existing `content/resources.json` to verify the presence of all 6 expected original resource IDs (`nist-ai-rmf`, `inspect-aisi`, `agentdojo`, `awesome-auditable-ai`, `catchbench`, `auditable-agents`). If the file is missing, invalid JSON, or missing any expected ID, the script errors out before any write occurs.
- **Preserved Order & Baseline**: The 6 baseline entries are preserved at indices `0..5` with `checked: "2026-09-15"`.
- **Scoped Refresh Policy**: For a few changes, compare parsed records and integrate only reviewed additions or corrections. Keep existing IDs, links, disclosures, translations, media mappings, and reading-list references. The importer copies every inline Markdown link in a text entry's summary into `links`, including companion archives. Inline arXiv and Hugging Face dataset links can add Paper and Dataset memberships; review those classifications before publication.
- **Full Import Limitation**: The importer anchors only the 6 baseline resources. Before replacing the working catalog, review its output in a disposable copy and reconcile all other editorial additions and secondary links. At revision `2d8c50b`, a direct full import would remove `mcp-granite` and `agent-collusion`. It would omit the second `source_urls` entry of `who-when-pro` and `orcareplay`, and restamp `checked` and `catalog_source` on unchanged records. It would also extract the existing `Regulation (EU) 2026/1744` link for `eu-ai-act-regulation-2024-1689-article-12-record-k`.
- **Zero Network Invariant**: The script operates purely on local files with no network access during build or import.
- **Portable Output**: No private machine paths, user names, or environment-specific strings are emitted to output files.

### Verification Suite
After any catalog modification, run the static build and validation suite:
```bash
# 1. Build static output
python scripts/build.py

# 2. Run full schema, link, and accessibility validation
python scripts/check.py
```
All 246 resources are checked for schema compliance and rendered internal links. External link reachability is checked separately for changed destinations, outside this static suite. Also run `scripts/check_localization.py`, `scripts/check_navigation.py`, and `scripts/check_reading_lists.py` before publication.

The `aegis-runtime` paper link (arXiv:2603.12621) was added during editorial review to document co-authorship; it is not part of the pinned README record. Imported sentence fragments otherwise retain the upstream wording and capitalization, except in the four October 27 summaries, the eight November 9 summaries, the four November 16 summaries, the three November 21 summaries, the November 26 EPI summary, the five November 30 summaries, the three December 5 summaries, and the December 13 LEEVAR Battery summary, which are editorial rewrites.

The October 9 scoped sync adds editorial owner labels for Vestige (`samvallad33 / Vestige contributors`), Impri (`sekera-radim / Impri contributors`), and FAIAS (`Wonder Attah`). TraceDance also carries a direct arXiv PDF download link. These enrichments differ from the importer's normalized output and must survive future scoped syncs.

---

## 6. Task-Oriented Resource Selections (Reading Lists)

To help practitioners navigate the catalog for specific operational tasks, Audit Commons publishes three curated reading paths in `content/reading-lists.json` under the heading **Start with a task** (**从任务开始**):

1. **Evaluate an agent before deployment** (`evaluate-agent-deployment`): Select realistic tasks, measure tool-use consistency, and review failure traces before release.
2. **Secure tool use and prompt injection** (`secure-tool-use-prompt-injection`): Test injection resistance, separate instructions from untrusted data, and scan tool configurations.
3. **Governance and evidence foundations** (`governance-evidence-foundations`): Identify audit questions, document model bounds, map decision provenance, and capture OpenTelemetry execution traces.

### 6.1 Schema Contract (`content/reading-lists.json`)

`content/reading-lists.json` is a JSON array of selection objects adhering to the following schema:

| Field | Type | Requirement | Description |
|---|---|---|---|
| `id` | string | Required | Unique kebab-case slug matching `^[a-z0-9]+(-[a-z0-9]+)*$` |
| `title` | object | Required | Bilingual titles with non-empty `en` and `zh` strings |
| `purpose` | object | Required | Bilingual summary of selection scope with non-empty `en` and `zh` strings |
| `items` | object[] | Required | Ordered array of 4 to 6 curated resource items |
| `items[].resource_id` | string | Required | Existing catalog `id` in `content/resources.json` |
| `items[].rationale` | object | Required | Bilingual action-oriented justification (one sentence) with non-empty `en` and `zh` strings |

### 6.2 Editorial Curation Rules & Invariants

1. **Catalog Truth & No Fabricated URLs**: Every `resource_id` must match an existing record in `content/resources.json`. Metadata (title, canonical URL, format, relationship, owner) is pulled directly from the catalog. Direct canonical URLs prevent filter-hidden anchor navigation bugs.
2. **Action-Oriented Rationales**: Rationale text must instruct the reader on what to do with each resource (e.g. choose task &rarr; measure &rarr; review evidence) rather than restating a generic abstract. Each rationale is exactly one sentence.
3. **Reading Suggestions, Not Certification**: Selections are reading suggestions to orient practice and testing, not formal certifications, compliance guarantees, or institutional endorsements.
4. **Maintainer Project Cap & Tag Disclosure**: To prevent undisclosed self-promotion, each selection enforces a hard cap of **at most 1 maintainer project** (`relationship: "Maintainer project"`). Maintainer affiliation is disclosed via the existing card tag, never duplicated in rationale prose. External resources (such as OpenInference) are preferred whenever suitable.
5. **Item Boundaries**: Each selection contains between 4 and 6 items arranged in logical sequence.
6. **Bilingual Completeness**: English and Chinese texts must be supplied for every `title`, `purpose`, and item `rationale`. Translations must not be empty or whitespace-only.
7. **Accessible Static Presentation**: Selections render as native `<details>` and `<summary>` rows on the Resources page (`/resources/`, `/zh/resources/`), remaining fully functional without JavaScript. Summary children use valid phrasing elements (`<span>`). The markup does not use the `.resource-card` CSS class to preserve catalog filter isolation and tab counts.
8. **Concise Learn Bridge**: A single sentence on `/learn/` and `/zh/learn/` links directly to `/resources/#curated-selections` without duplicating another learning curriculum or adding parallel promotional CTA buttons.

### 6.3 Validation & CI Enforcement

Curated selections are strictly verified prior to any output modification:
```bash
python scripts/check_reading_lists.py
```
This suite verifies JSON schema compliance, cross-checks all resource IDs against `content/resources.json`, tests negative fail-closed rejection cases (unknown IDs, duplicate IDs, missing translations, maintainer cap breaches), and inspects emitted HTML in `_site` for both language editions.
