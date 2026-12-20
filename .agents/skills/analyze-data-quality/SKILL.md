---
name: analyze-data-quality
description: "Assess whether structured data, query results, or analytical evidence are trustworthy enough to use. Use when the task is to check data quality, reconcile conflicting sources, detect duplicates/nulls/drift, or decide whether evidence is safe to cite."
---

# Analyze Data Quality

Assess whether a dataset is trustworthy enough for analysis, modeling, dashboards, experiments, or downstream pipelines. Start with the intended use and grain, run the highest-value checks for the data shape, and report concrete evidence, analytical risk, likely causes, and the smallest useful remediation or automated test.

## Workflow

1. **Clarify the quality question and operating context.**
   Establish what the dataset represents, the intended unit of analysis (grain), the downstream use, candidate keys, important date columns, domain rules, allowed values, and comparison baseline. If context is missing, infer cautiously and label assumptions.

2. **Choose an inspectable analysis path.**
   Run checks using Python (`pandas`) or SQL and keep an inspectable record of the exact code/queries executed behind the findings.

3. **Build a compact profile.**
   Report row count, column count, column names and types, candidate keys, duplicate rates on likely identifiers, min/max timestamps, null rates, distinct counts for categorical columns, and basic numeric summaries for measure columns. Confirm grain before interpreting anomalies.

4. **Run core quality checks.**
   Cover the most relevant checks across:
   - **Completeness:** null rates, empty strings, sentinel values (`''`, `'unknown'`, `'n/a'`, `0`, `-1`).
   - **Uniqueness:** exact duplicate rows, duplicate primary/composite keys, near-duplicates (whitespace/casing).
   - **Validity:** data types, ID/date formats, numeric ranges, allowed values, cross-field contradictions.
   - **Consistency:** units/currency consistency, status vs timestamp alignment.
   - **Integrity:** orphan foreign keys, unexpected many-to-many joins, row counts before/after joins.
   - **Timeliness:** freshness lag, missing recent partitions, unexplained backfills.
   - **Volume and shape:** row-count drift, distinct-count drift, distribution drift, new/disappeared categories.
   Compare rates, not just counts, and segment by time or key dimensions when helpful.

5. **Run shape-specific checks.**
   - **Event data:** duplicate event IDs, future timestamps, coverage gaps, abrupt event-mix changes.
   - **Dimension tables:** non-unique business keys, orphan surrogate keys, status changes without timestamps.
   - **Fact tables:** mixed grain, impossible measures (negative revenue/quantity), join blowups, partial loads.
   - **ML feature tables:** leakage from post-outcome fields, sparsity spikes, range shifts, label drift.
   - **Experiment data:** duplicate assignments, variant imbalance, exposure without assignment, pre-assignment events.

6. **Run temporal and distribution checks when history exists.**
   Check first-seen/last-seen dates, null-rate and duplicate-rate trends over time, row-count trends, category-share shifts, and robust outlier detection (quantiles, MAD, IQR).

7. **Investigate analytical risks and likely causes.**
   Tie each issue to downstream risk (broken joins, biased KPIs, stale dashboards, leakage, misleading segments) and assign severity:
   - **Critical:** breaks trusted analysis, core joins, or key decisions (e.g., duplicated grain, missing PKs).
   - **High:** materially biases downstream decisions (e.g., large null spikes, invalid business rules, leakage).
   - **Medium:** localized/explainable issues needing documentation or monitoring.
   - **Low:** cosmetic inconsistencies or expected sparsity.

8. **Recommend fixes or automated tests and save the report.**
   Suggest the smallest set of fixes or stable automated tests (PK uniqueness, not-null, accepted values, referential integrity, freshness thresholds).

## Output Structure

Save the full report as a Markdown file inside `reports/` (e.g., `reports/data_quality_<nome_file>_<YYYY-MM-DD>.md`) containing:
1. Dataset and grain summary
2. Checks performed
3. Findings (what failed, evidence with counts/rates/dates, why it matters, severity & confidence, likely cause, remediation/test)
4. Temporal or trend anomalies
5. Likely causes and impacted use cases
6. Recommended fixes or automated tests
7. Assumptions, open questions, and exact code/queries executed
