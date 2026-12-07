---
name: claim-research
description: Use when working on NHIS/국민건강보험공단 or HIRA/심평원 claims-data research design, variable/code lists, data applications, SAS/R extraction, analysis, errors, cohort construction, or QC.
---

# claim-research

## Trigger and scope

Apply this skill to NHIS or HIRA claims-data research design, data requirements/applications, and SAS/R extraction, analysis, error correction, cohort construction, and QC. Current project `AGENTS.md`, `CLAUDE.md`, approved study documents/SAP, active schema, and current environment evidence outrank this reusable skill and generated knowledge.

## Select the source route first

Before selecting variables, select exactly one route:

1. **HIRA/심평원** for HIRA extract or analysis.
2. **NHIS Wonju/on-site extraction** for secure-center server extraction.
3. **NHIS post-extract analysis** for provided SAS tables processed inside the secure environment or an approved exported layout. Record which delivery stage applies; provided SAS tables do not imply export permission or a universal schema.
4. **NHIS design/reference lookup or application before delivery** for document-backed requirements. A reference-library task does not imply an active study or application. Follow the design guidance below; do not require live SAS tables to read codebooks or draft a sourced variable list. Select route 2 or 3 before writing environment-specific executable code.

Never mix tokens, table semantics, dates, credentials, extraction commands, or privacy assumptions across routes. If the source or phase is ambiguous, stop before selecting executable fields, inspect available evidence, and ask only for the unresolved source, environment, active inventory, study instructions/SAP, extract period or analysis grain needed by the current step. Continue independent work, including sourced candidates on the design route; do not invent the missing study definitions or schema. Never perform a global search-and-replace between NHIS and HIRA tokens.

## Start with authority and evidence

1. Read the current project instructions and applicable approved study documents/SAP. Shared-reference organization alone does not require an active study or SAP.
2. For design/reference work, inspect codebooks, year-specific layouts and available application forms as reference metadata; mark request status not applicable when no application is in progress. Inspect the actual study's selected request documents only for an application-status task. For executable mapping, inspect the active schema and current environment evidence before assuming a table, variable, type, or phase.
3. Read [references/guardrails.md](references/guardrails.md) before mapping fields or writing extraction/analysis code. Its live-inventory checks apply to executable field mapping, not a prerequisite for documenting pre-delivery candidates.
4. Use generated knowledge only for the selected route and recorded scope. Current evidence outranks generated knowledge.

## Connect design requirements to reference evidence

For NHIS design, variable requirements, code lists, operational definitions or applications, read [references/research-design_20261111.md](references/research-design_20261111.md). Build one table in the existing study document: **research item → table/variable → meaning/value codes → applicable years → request status → source workbook/sheet/cells**. Read available source files before asking the user for variable names. Preserve original names and version/year differences; dictionary inclusion, request selection, approval and delivered availability are distinct.

For shared-reference organization, use the existing catalog instead of assuming a current study. An application form is useful for table/variable names, descriptions and future request locations; it does not mean the user is applying. Mark the request-status column **not applicable — reference only** and do not demand a completed application or treat its absence as unfinished work. Only when an actual application is in scope compare selection cells, requested years and submission/approval evidence.

Follow the current project's designated design/reference catalog first. For an accessible maintained library, use the package locator described below to check the sibling `claims-research-plugin/README.md` section `nhis-design-map-20261111`; it links NHIS_code_book, customized_DB_application and basic/screening/institution layouts by use and sheet. The portable reference works without that library, runtime context or original workbooks. It supplies the workflow, not the source contents: if a required document is absent, identify the missing evidence and continue independent items without inventing names, cells or study definitions.

When that library's `nhis-variable-catalog-20261111` section is available, use its integrated variable CSV/Excel and value-code list as a search index before reopening whole workbooks. Filter by source, table, variable and year; retain record kind, original cell references and conditional code context. Check the source/version against the catalog manifest, then confirm the relevant source cells before adopting a study mapping. Counts are source-specific occurrences, not unique delivered variables. Blank study-item fields, unknown table/year fields and all-variable placeholders are intentional; never fill them by inference. The catalog is a local reference asset, not included in this portable skill.

## Read applicable code-generation guidance

Before creating or revising NHIS/HIRA SAS/R code, select the source route above, then read the applicable guidance in this order:

1. **Current project:** follow its designated coding instructions and `code_generation/README.md` when available. Current user decisions, approved study documents/SAP and active schema retain priority.
2. **Available maintained library:** if the installed skill has a readable `runtime-context.json`, use its `canonical_package_root` only as a locator. When reading a canonical skill directly, identify the package root containing `skills/` and `research_learning/`. Check whether `claim_data_with_claude/claims-research-plugin/code_generation/` actually exists beside that package under their common parent, and read its current README if accessible. Do not assume another PC has that layout or search the entire Drive.
3. **Portable bundle:** when no applicable local library is available, read [references/code-generation_20261111.md](references/code-generation_20261111.md) relative to this skill. A portable installation does not require runtime context, a learning engine, a particular drive letter or the original research-example folders. Record which guidance was used; the dated bundle is a reviewed snapshot, not a claim to be the latest local library.

An unreadable project-mandated reference is still missing evidence: identify the specific path and affected decision. Use available guidance for independent work while resolving that dependency. Ask for missing SAP definitions, schema, period, grain or other required study inputs before implementing decisions that depend on them.

### Select only resources for the chosen route

- **HIRA:** follow the shared extraction workflow below. Map each input to the delivered HIRA layout, variables, code types, dates and verified linkage keys. In the maintained library, see §13 (`hira-direct-sql-extraction-20261117`) of `code_generation/README.md`. The bundled guide supplies HIRA requirements for portable use.
  For HIRA drug detail where `DIV_TY_CD='C'` denotes the herbal fee class, count an herbal prescription only when the **same detail row** matches the study drug list and has `DIV_TY_CD='C'`. With four-character `DIV_CD`, use `DIV_CD IN (&drug_codes) AND DIV_TY_CD='C'`. Four digits alone can also match conventional medicines or other fee codes. If the type is unavailable, keep code matches as candidates until the row's class is verified. Apply a claim-form restriction separately when the study calls for it; keep any surgery selection independent of the drug condition.
- **NHIS Wonju:** use the portable guide's Wonju requirements and drafting structure. The local `sas_templates/10_NHIS_wonju_extract_template.txt` is an optional Tibero/ODBC reference only after current environment, request contract and study settings are confirmed. Do not apply it to provided SAS tables.
- **NHIS provided SAS tables:** first read the applicable project style reference or the bundled [concise SAS style example](assets/reference_code_style/nhis_sas_style_20261111.txt). It shows short purpose comments, visible SQL/DATA blocks, nearby QC and small macros for actual repetition. For additional error-stop and progress/QC mechanics, consult [the SQL/QC example](assets/sas_templates/30_NHIS_proc_sql_block_qc_template.txt) as needed. Both use synthetic WORK data and supply no study definitions or verified schema. The large historical Word and its reading parts are optional local references; never require or load all parts for routine drafting. The local `20_NHIS_post_extract_subset_template.txt` has older wrappers; current block/restart rules take precedence and it is not part of this bundle.
- **R:** first read the applicable project style reference or the bundled [concise R style example](assets/reference_code_style/nhis_r_style_20261111.R), alongside the guide's condition-by-condition assignment rules. The example uses synthetic in-memory data and `data.table` to show visible steps, key/join QC, explicit `:=` assignments, preserved unknowns and denominators. It supplies no NHIS schema or study definitions. Original local R scripts, including the Jeong reference, and `project_templates/` are optional detail for the requested analysis; matching, KM/Cox, endpoints, covariates and thresholds require the current SAP. Routine drafting does not require loading the full original scripts.

### Shared extraction workflow for HIRA and NHIS provided claims

1. **Plan the base tables before writing the first extract.** Work back from each output's row grain and denominator. For each delivered source used, identify the base table(s) it feeds, what one row represents, columns to keep (`SELECT`), common inclusion criteria (`WHERE`), linkage keys and downstream uses. For example, drug lines supply prescription codes and amounts, procedure lines supply surgery events, diagnoses establish eligibility, and claim headers supply form, dates and claim totals when the delivered schema supports these roles. Set input libraries and field mappings once in the existing extraction setup.
2. **Extract the common scope, then narrow it for each analysis.** Reuse verified permanent base tables or extract the rows and columns needed across the approved analyses, including their planned alternatives and lookback periods. Retain original codes, classification fields, dates, amounts and keys at the detail level needed to reapply filters. When drug definitions can change, save the eligible drug candidates and apply the current list in a single `WHERE` on that base. A fixed, single-use restriction can go directly into the first extract. When one large source supplies both drugs and procedures, share the read where feasible and filter the two streams independently so surgery-only claims survive. Apply same-line conditions together and apply a form restriction where the form is recorded.
3. **Compose the analysis table from those modules.** Select the required columns, narrow the rows with the study-specific `WHERE`, and `JOIN` only the needed base tables on verified keys. Evaluate cross-table conditions at the join. Keep event restrictions in the `ON` clause of a left join when event-free patients belong in the denominator. Summarize each one-to-many detail first, or use an existence flag, when joining raw rows would multiply claims or amounts. Distinguish a confirmed zero from a failed link or missing value. Tables and figures showing the same measure at the same grain read the same source or aggregate.
4. **Change the filter in one place and rerun its dependents.** When eight drugs leave a list and eight enter, edit the list in the existing drug extraction file. Check coverage by code, period and required columns, including people and claims outside the old treatment cohort. If the stored detail covers the change, filter it directly. Otherwise supplement the identifiable gap or rerun the nearest extraction that covers it. Reconcile added and removed claims and patients, join duplicates and relevant cost totals before replacing an authorized derived table. Keep its library, member name, variables, keys and grain stable. Rerun the original dependent cohort, model, table and figure files in order, checking completion records against the revised input. Give their existing file paths. Unaffected extracts stay reusable.

Reuse suitable existing extracts before supplementing missing rows/columns, preserve the candidate population and study windows, and keep creation, immediate QC and restart boundaries visible. Templates do not supply the study's clinical definitions, constants, paths or verified schema.

**Scope QC to the analysis being delivered.** For a new study, check the current inputs and outputs where an error would change the result. Examples include key uniqueness at the intended grain, denominator changes after a join, missing dates or amounts, and reconciliation of events or costs with their source. Add prior-release lookups, old/new cohort joins, transition tables or checks against historical totals only for a requested comparison or a documented reanalysis requirement.

**Build shared treatment and follow-up tables once.** When several outputs use the same annual treatment definition, save one row per patient and study year with that year's treatment group. When models or figures share follow-up, save the cohort key, index date, exposure, follow-up start and end, and event or censoring status at the unit specified by the study (patient, episode or interval). Downstream tables, figures and models read these permanent tables. Reuse a table only for matching input versions, populations, time windows and definitions. If a sensitivity analysis changes one definition, derive the affected field or table from the common input. Keep any independent QC required by the study.

**Prefer `PROC SQL` when results and performance are comparable.** Use `SELECT`, `WHERE`, `JOIN` and `GROUP BY` for straightforward filtering, joins and summaries. Compare equivalent row grain, duplicate and missing-value handling, and QC, accounting for sorting and intermediate writes. Choose SQL when expected costs or measured runtimes are similar. If a DATA step offers a concrete advantage, such as emitting several outputs in one scan or computing in row order, state the reason briefly.

**Review the first SAS submission across the actual files in execution order.** Trace each large input or derived table marked for reuse through copied blocks and QC subqueries. Combine compatible counts, missingness and sums over the same rows in one `SELECT`. When a later file repeats an aggregate, reuse the verified upstream result if its input version, cohort, period, keys, grain and definitions match. Count distinct people at the required denominator when subgroups overlap. Retain a separate calculation where it provides independent validation or needs different detail, and identify that purpose. Treat source references as a static finding; use step-level `FULLSTIMER` logs when the faster implementation is uncertain.

### Check the exact delivery set

Prefer the current project's approved SAS checker, including a maintained library explicitly designated by that project. Otherwise use [scripts/validate_sas_preflight.py](scripts/validate_sas_preflight.py) relative to this skill on the exact SAS/TXT delivery set. Retain input/annotated pair comparisons and previously reviewed hash-manifest checks where applicable. Resolve errors and record the applicability of review findings; do not replace study-specific checks with the bundled checker.

The checker performs static SAS checks; it does not run SAS/R, inspect real research data or validate study results. Record separately which static, mock, runtime and real-data checks were performed. If a required checker, runtime or input is unavailable, name the missing item, keep its dependent verification pending and continue independent work.

## Route static references

- After the HIRA route is selected, read [references/hira-semantic-layer.md](references/hira-semantic-layer.md) for HIRA table, variable, join, or code-matching detail. For any reusable HIRA fact, read [references/hira-evidence.md](references/hira-evidence.md) and revalidate it against the active schema, study SAP, current issue sources, and current environment. Never load or apply the HIRA semantic/evidence files on an NHIS route.
- After an NHIS route is selected, read [references/nhis-semantic-layer.md](references/nhis-semantic-layer.md) for that phase's tables, fields, and delivery boundaries. After NHIS is selected, read [references/nhis-evidence.md](references/nhis-evidence.md) before relying on or updating a reusable NHIS fact, then revalidate it against the applicable design documents or active inventory/layout, approved request contract, study SAP, and current environment. Never load or apply the NHIS semantic/evidence files on a HIRA route.
- Read [references/common-code-qc.md](references/common-code-qc.md) only when the work involves SAS/R code, joins, QC, output, publication, or analytic-validity checks.

Verify `PROC CONTENTS` or an equivalent inventory, types, lengths, missingness, cardinality, and match rates before mapping executable fields. Pre-delivery design tables remain document-backed candidates until that check. Require explicit clinical definitions and analysis grain. Preserve raw-before-summary dependencies, bounded scans, progress output, and QC checkpoints.

On the pre-delivery design route, the active-inventory prerequisites in the static semantic/evidence references govern claims about delivered fields and execution. They do not prohibit documenting what an inspected source workbook says. Revalidate those candidates against the actual delivery before executable use.

## Enforce executable output QC

A document-only design requirements table needs source/cell, year, request-status and consistency checks; it contains metadata, not calculated research results. The numerical release gate below and in common code/QC applies when the artifact includes research counts, derived metrics, estimates or other analytic results. Do not require a production aggregate contract merely to deliver a sourced candidate-variable table, and do not use this distinction to exempt numerical research outputs.

For any task that reviews, finalizes, regenerates, or releases a report, table, CSV/XLSX, SAS/R result, or an unexpectedly small or large value, read [references/common-code-qc.md](references/common-code-qc.md) and apply its executable output-QC gate automatically. Do not wait for the user to name or request the validator.

- Discover the current project's approved plausibility validator and study contract; prefer the repository's canonical implementation over ad hoc arithmetic.
- Run an eligible contract with diagnostic output in a temporary or task-local path that does not overwrite study artifacts.
- Never treat a test fixture, missing production contract, missing authoritative aggregate, or missing independent approval registry as release evidence.
- Treat every nonzero release-gate result as release-blocking while continuing the document-to-code-to-data lineage review.
- Do not let the executable gate replace definition, denominator, period, grain, provenance, or causal-interpretation checks.

## SAS incident closure and prevention

For SAS error or warning work, update the existing project research log and error catalogue before closing the task: record the sanitized signature, evidence, confirmed cause versus uncertainty, applicability, minimal correction, regression check, and verification status. Reuse the existing issue ID for recurrences. Generalize language/runtime patterns; keep study definitions, server paths and patient/claim details local.

Before writing or delivering another SAS script, consult the relevant project issue IDs and SAS guidance, then apply the checker selection and exact-delivery-set checks above. Include input/annotated pairs and the previously reviewed hash manifest where available. Resolve errors and document the applicability of review findings. Preserve the project's analysis and split-order tests; a static checker is not SAS execution or real-data validation.

For a new mechanically detectable failure, add a failing case and valid counterexamples to the existing checker/tests. When common enforcement would be misleading, keep a project-specific check and record why. Distinguish observed errors from preventive risks, and mark runtime/real-data verification pending until evidence arrives. Do not regenerate a baseline hash merely to silence drift. This is a task-time workflow, not a background watcher or an automatic promotion of research knowledge.

## Decide whether to learn

After a reproducibly verified correction or potentially reusable discovery, read [references/learning-contract.md](references/learning-contract.md). Use managed capture only when its runtime context, canonical engine and authorization are available; use profile `nhis-hira` and the exact machine fields. In a portable-only installation, keep sanitized lessons in the existing project research log without capture, promotion, synchronization or automation. If privacy, provenance, route or required metadata is uncertain, refuse capture and keep the lesson local/unpromoted.

Human-authored content and static guardrails are never auto-rewritten. The five semantic/evidence/common files—HIRA semantic, HIRA evidence, NHIS semantic, NHIS evidence, and common code/QC—are human-authored static references and are never automatically rewritten. Generated knowledge stays only in the three renderer-owned references, not in this marker block or any static reference.

## Route generated knowledge

- Read [references/learned-code-fixes.md](references/learned-code-fixes.md) for verified low-risk compatibility fixes that match the current environment.
- Read [references/verified-discoveries.md](references/verified-discoveries.md) for source-approved facts within their recorded version, date, route, and scope.
- Read [references/workflow-lessons.md](references/workflow-lessons.md) for staged or reviewed process lessons; revalidate them against current evidence.

## Protected proposal block

Only the proposal integrity gate may stage bounded learned bullets between these markers. Never place renderer-owned generated knowledge here and never adopt a proposal automatically.

<!-- SKILLOPT-SLEEP:LEARNED:START -->
<!-- SKILLOPT-SLEEP:LEARNED:END -->
