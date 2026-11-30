# TIL: Using Adjusted Eta Squared to Choose a Grouping Column

*Date: 2026-11-28*

While building the segmentation stage of a compliance scoring pipeline, I had to decide which categorical column should define reference distributions for each metric: candidates like operational channel, point-of-sale type, or employee group all plausibly "explain" behaviour, but every extra group fragments the data and makes the reference estimates noisier. I learned a stepwise procedure, with adjusted eta squared as the deciding criterion, that turned this from a judgement call into a rule.

---

## 🎯 1. The question is not "which column explains most"

A finer nested column always achieves η² ≥ a coarser one: that is a mathematical property, not an empirical finding. If a fine-grained operational column is nested in a coarser one, the finer column "wins" on raw η² every time.

So the real question is: **does the extra granularity earn its keep?** This reframing was the single biggest correction to my reasoning.

## 🔍 2. Check nesting and redundancy first, but let them only interpret

- **Nesting:** for each ordered pair of columns, compute the share of rows falling into the most frequent parent of their child. Purity ≥ ~0.95–0.98 means A is nested in B, so B is coarser and the pair is a chain, to be compared with a "coarsest within tolerance" rule.
- **Cramér's V:** measures how much two columns overlap, independent of any metric. V > ~0.9 means near-duplicates: keep the coarser one. Moderate V (≈ 0.4–0.6) keeps both as candidates.

Neither check decides on its own. V never touches the metric, and nesting, as noted above, cannot break the η² tie. They prune candidates and support interpretation later ("this column adds little beyond that one").

## 📐 3. Adjusted eta squared on log scale decides

η² adjusted per column **and per metric** answers the actual question: how much of the metric's variation does the grouping explain? Computing it on log scale makes the comparison robust for skewed metrics like durations.

```python
# Illustrative snippet, not the production code
def eta_squared_adj(df: pl.DataFrame, group_col: str, metric_col: str) -> float:
    stats = df.select(
        n=pl.len(),
        grand_var=pl.col(metric_col).var(),
    ).row(0, named=True)
    per_group = (
        df.group_by(group_col)
          .agg(n=pl.len(), mean=pl.col(metric_col).mean())
    )
    between = (per_group["n"] * (per_group["mean"] - df[metric_col].mean()) ** 2).sum()
    return between / (stats["n"] - 1) / stats["grand_var"]
```

## ⚖️ 4. The decision rule: coarsest within tolerance

Per metric:

1. Take the best η² adjusted among eligible columns (more than one category, < 20% missing, minimum group size ≈ 30, or rare categories merged into "other" first).
2. Pick the column with the **fewest groups** whose η² is within a tolerance (0.03) of the best.
3. If the best η² is below ~0.1, **no grouping is used**: a global threshold is sufficient for that metric.
4. If metrics disagree strongly on the winner, report that explicitly instead of forcing one grouping.

## 🧪 5. Robustness before trusting the choice

Repeat the η² computation on log and rank values, then compare each group's P10/P50/P90 against the global quantiles. If the chosen column is stable under both perturbations, the choice is solid. This caught nothing dramatic in my case, which is exactly what a robustness check is supposed to show.

## 💾 6. A grouping decision is a pipeline contract

The chosen column and its η² now land in an intermediate configuration table, and a `SEGMENT_SCHEME` column records which scheme was used. If the grouping columns change over time, the pipeline exits with an alarm, because reference scores silently become incomparable when segmentation drifts underneath them.

## 📈 Key Takeaways

- Finer nested columns always win on raw η², so ask "is the coarsest within tolerance?", not "which explains most?".
- Nesting purity (≥ ~0.95–0.98) and Cramér's V (> ~0.9 for near-duplicates) prune and interpret; they never decide.
- η² adjusted on log scale, per column and per metric, is the deciding criterion.
- Below η² ≈ 0.1, skip grouping: a global threshold is sufficient.
- Validate the choice on log and rank values with per-group quantiles before trusting it.
- Persist the choice (column, η², scheme) and alarm on drift: segmentation is a pipeline contract, not a one-off analysis.

## 🧠 Final Insight

> Choosing a grouping column is a trade-off between explained variation and estimate stability, and making the trade-off explicit with adjusted eta squared beats deciding by intuition.