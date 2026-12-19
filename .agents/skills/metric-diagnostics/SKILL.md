---
name: metric-diagnostics
description: "Diagnose why a business metric changed or differs from expectation. Use when the task is to identify likely drivers of a metric movement, anomaly, gap, or discrepancy."
---

# Metric Diagnostics

Use this skill to diagnose why a metric changed or differs from expectation. Reproduce the metric, define the comparison, quantify the movement, validate likely drivers, and state what is verified, likely, unresolved, and useful to do next.

Clarify with the user when a missing input would materially change the analytical frame or recommendation. Otherwise make a reasonable assumption, state it, and proceed.

## Source Discovery And Data Quality Guardrail

1. **Inspect all available sources first.** Run a fresh schema/metadata inspection on every provided file (CSV, Excel, SQL/database) to verify columns, data types, date range, row count, and grain before running diagnostics.
2. **Check data trust before explaining movement.** Verify missing values, duplicate keys, incomplete recent periods, schema drift, outliers, and unexpected categories. If a measurement issue explains the change, flag it explicitly as a driver.
3. **Compare conflicts.** If multiple sources overlap or disagree, compare freshness, grain, and definitions, state which source controls the answer, and note material gaps.

## Workflow

### 1. Define The Diagnostic Question
Frame clearly:
- what the metric means in business terms
- the focal time window and baseline comparison (e.g., YoY, MoM, QoQ, vs target)
- the population and grain that determine what counts
- the controlling source
- the diagnostic question type (movement, spike/regression, concentration, or reconciliation)

### 2. Validate Definition And Source
Confirm aggregation logic, filters, joins, exclusions, freshness, and duplicates using Python (`pandas`) or SQL. Keep an inspectable record of the exact code/queries executed.

### 3. Establish The Metric Pattern
Quantify the metric in both focal and baseline periods before searching for causes. Reproduce exact absolute change and percentage change, and verify scope and timing.

### 4. Choose The Diagnostic Plan
Select the smallest set of business-relevant cuts (e.g., customer, product category, segment, region, channel, intercompany vs external):
- **Metric change**: compare focal vs baseline, rank segment contributions, separate mix shift from within-segment movement.
- **Spike/regression**: pin down onset, peak, recovery, distribution shape, and broad vs localized impact.
- **Concentration / largest contributors**: rank entities, compare share of total and share of change, identify entrants/exits.
- **Reconciliation**: align definitions/filters/grain and quantify every gap component plus any residual.

### 5. Decompose And Validate Drivers
- Quantify each major driver with absolute impact and share of total change (`contribution %`).
- For additive metrics, reconcile contributions exactly or explicitly size the residual.
- For rates/ratios, separate numerator vs denominator effects.
- Distinguish composition effects (*mix shift*) from within-segment performance effects.
- Clearly separate verified factual findings from plausible hypotheses. Do not claim causality from timing alone.

### 6. State Implications And Save The Report
Lead with the answer to the diagnostic question, then provide:
- headline metric movement (verified numbers)
- ranked driver table with contribution share and exact reconciliation
- what is verified, likely (hypothesis), and still unresolved
- practical business implications and recommended next checks
- exact code/SQL executed and any data-quality caveats

Save the full diagnostic report as a Markdown file inside `reports/` (e.g. `reports/diagnostic_<YYYY-MM-DD>.md`), and include charts saved alongside it if visual verification helps.
