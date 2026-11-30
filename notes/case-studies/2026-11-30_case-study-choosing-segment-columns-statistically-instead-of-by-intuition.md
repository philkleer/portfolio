# Case Study: Choosing Segment Columns Statistically Instead of by Intuition

_Date: 2026-11-30_  
**Tags:** compliance-scoring, statistics, segmentation, snowpark, polars, data-engineering

---

## 🚀 Overview

In the field telemetry compliance scoring system described in an [earlier case study](2026-09-30_case_study_field_telemetry_compliance_scoring.md), metrics such as survey completion time or time in store are not judged against a single global threshold: they are judged against reference distributions of comparable peers. That immediately raises a question that turned out to be much harder than expected: **which grouping column actually defines "comparable"?**

This case study documents how I replaced an intuitive choice of grouping columns with a stepwise, statistical decision procedure, and how that procedure became an automated pipeline stage.

## 🎯 Problem Framing

The underlying business goal is **detecting clear and rare deviations from common behaviour**. This is not fraud detection: the purpose is to find where **further training or assessment** should focus, so deviations have to be measured against the right reference population.

The concrete question was: given a set of candidate grouping columns (operational attributes of the point of sale or the employee), which one should define the reference distribution for each metric?

Naive options exist on both extremes:

- **One global threshold** ignores that different segments legitimately behave differently.
- **Every column as a grouping** fragments the data into tiny groups whose reference estimates are unreliable.

So the sub-question became: *which grouping explains enough variation in the metric to earn its extra fragmentation?*

## 🧭 Approach: A Stepwise Decision Procedure

I settled on a sequence of cheap checks first, statistical criteria second, and a single criterion that decides:

1. **Eligibility.** A column needs more than one category and less than 20% missing values. Columns with many tiny groups (below a minimum group size of ~30) are excluded or merged into an "other" category first.
2. **Nesting check.** For each ordered pair of columns, compute the share of rows that fall into the most frequent parent of their child. A pair is nested if that purity is ≈ 0.95–0.98. Nesting matters for interpretation: if A is nested in B, then B is the coarser of the two, and A's η² is mathematically always ≥ B's. So nesting does not replace the effect-size comparison; it tells you the pair is a chain and should be compared with a "coarsest within tolerance" rule instead of by raw η² alone.
3. **Cramér's V redundancy check.** V measures how much two columns overlap, independent of any metric. V > ~0.9 means near-duplicates: keep the coarser one. Moderate V (≈ 0.4–0.6) keeps both as candidates. V never decides on its own; it only supports interpretation later.
4. **η² adjusted per column and metric (on log scale).** This is the criterion that decides, because it answers the actual question: how much of the metric's variation does this grouping explain?
5. **Decision rule.** Per metric: take the best η² adjusted among eligible columns, then pick the column with the fewest groups whose η² is within a small tolerance (0.03) of the best. If the best η² is below the minimum effect worth modelling (≈ 0.1), no grouping is used and a global threshold is sufficient. If metrics disagree strongly, the pipeline reports that explicitly instead of forcing one answer.
6. **Robustness.** Repeat the η² computation on log and rank values and compare per-group quantiles (P10/P50/P90) against the global ones. If the choice is stable, it is solid.

## ⚙️ From Decision Rule to Pipeline

The rule started as an exploratory analysis in a [marimo](https://marimo.io) notebook and became a production pipeline stage:

- The exploration notebook made the decision steps explicit and presentable: decision steps and a decision map for choosing the segment column, ordered so the logic is auditable.
- The implemented pipeline writes an **intermediate table documenting which column, with which η², was chosen per metric**, so a choice is traceable months later. A separate `SEGMENT_SCHEME` column records the configuration used, and the pipeline raises an alert (and stops) if the grouping columns change over time, because reference distributions silently stop being comparable when the segmentation changes underneath them.
- A generic helper creates grouped versions of categorical columns when the mapping between a base column and a target column is apparent, returning the new columns plus the enhanced DataFrame; these grouped candidates then enter the same η² comparison.
- Every pipeline stage (visit pipeline, point-of-sale dimension, photo similarity, segmentation) got schema checks before writing tables, so a shape change fails loudly instead of writing bad reference tables.

**Illustrative sketch of the deciding step** (not executed as shown; simplified from the real Snowpark/Polars code):

```python
def pick_grouping(candidates: dict[str, float], tolerance: float = 0.03) -> str | None:
    """candidates: grouping column -> adjusted eta squared for one metric."""
    best = max(candidates.values())
    if best < 0.1:
        return None  # global threshold is sufficient for this metric
    within_tolerance = {
        col: eta for col, eta in candidates.items() if best - eta <= tolerance
    }
    # coarsest = fewest groups among the columns close to the best eta squared
    return min(within_tolerance, key=lambda col: n_groups[col])
```

## 📊 Results

- The automated procedure selected **grouped versions of an operational segment column** as the winning grouping: the original column's categories had been consolidated into broader groups based on business insight **before** the statistical procedure ran, and these grouped columns beat the raw versions in the η² comparison. The outcome validated the intuition that a business-informed consolidation explains more, per group spent, than the raw categories, but now with a measurable, documented justification instead of a hunch.
- Per-metric choices now exist for all scoring pillars, including cases where the procedure concluded "global threshold sufficient".
- The choice is reproducible: the intermediate table stores the column, its η², and the scheme configuration, so the next client onboarding starts from a documented decision instead of a debate.

## 🔑 Key Design Decisions and Trade-offs

| Decision                                                           | Rationale                                                                                                                  |
|--------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| Effect size (η² adjusted) as the deciding criterion                | It directly answers "does this grouping explain the metric's variation?" — something nesting and correlation checks cannot |
| Cheap checks first (eligibility, nesting, Cramér's V)              | They prune candidates and sharpen interpretation, but are not allowed to decide                                            |
| Coarsest grouping within tolerance                                 | Finer columns trivially "win" on η²; the question is whether extra groups earn their keep                                  |
| Documenting the choice in an intermediate table + `SEGMENT_SCHEME` | Grouping choices must stay auditable and must alarm when the input columns drift                                           |
| Prototyping in marimo, productionising in Snowpark                 | Exploration stays presentable and ordered; production stays in-database and deterministic                                  |

## 🎓 Lessons Learned

- Statistical reasoning has to respect a mathematical asymmetry: a finer nested column always achieves η² ≥ the coarser one, so "which explains more" is the wrong question, "is the coarsest within tolerance" is the right one.
- Cramér's V and nesting checks are interpretation tools, not decision tools. Letting a correlation-like measure decide grouping produced the wrong framing.
- Business-informed category consolidation (grouped columns) can outperform raw categories, and the η² procedure turns that into an evidence-backed choice.
- A segmentation decision is not a one-off analysis but part of the pipeline contract: if grouping columns change, reference scores silently lose their meaning, so this needs an explicit alarm.
- Making the decision procedure presentable (decision steps, decision map) was as much work as implementing it, and it paid off in stakeholder alignment.

## 🔭 Possible Extensions

- Derive the business-informed category consolidation itself from the data rather than from insight alone.
- Track η² per metric over time to detect when a chosen grouping stops explaining variation.
- Evaluate whether per-segment penalty thresholds from this segmentation reduce false-positive anomaly flags compared to the previous fixed-threshold setup ([related TIL](../../til/2026/10/2026-10-15-anomaly-fixed-thresholds.md)).

## 📌 Summary

Choosing reference-grouping columns for a compliance scoring system started as an intuition and became a stepwise statistical decision procedure: eligibility and nesting checks, a Cramér's V redundancy check, η² adjusted on log scale as the deciding criterion, and a coarsest-within-tolerance rule with a minimum effect floor. Implemented as an automated, documented, and self-alarming pipeline stage, it made segmentation choices reproducible across clients.