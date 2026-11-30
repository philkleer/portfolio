# TIL: Why Checking the Latest Date Is Not Enough for Incremental ETL

*Date: 2026-10-30*

During the implementation of a new table, I integrated multiple calculations into a recurring ETL pipeline in Snowflake.

The pipeline needed to process a rolling six-month window while avoiding unnecessary recalculation. This applied to different scoring components.

One important lesson: a table containing yesterday's data is not necessarily up to date.

---

## ⚙️ 1. The Simplest Freshness Check Can Be Misleading

A naive implementation might check the latest available date:

```python
latest_date = get_latest_date(target_table)

if latest_date < yesterday:
    update_pipeline()
```

This detects some missing data, but it does not establish completeness.

Imagine a table containing records for:

- October 26
- October 27
- October 28
- October 30

The latest date is October 30, but October 29 is missing.

A simple maximum-date check would not detect that gap.

The same problem occurs when individual records are missing, when late-arriving data changes historical values, or when an upstream source has not finished processing.

**Takeaway:** Freshness and completeness are related, but they are not the same thing.

---

## 📅 2. Define What "Up to Date" Actually Means

For a daily pipeline, the expected processing boundary should be explicit.

For example:

```python
from datetime import date, timedelta

yesterday = date.today() - timedelta(days=1)
```

This is only an illustrative business-date calculation. Production implementations should use the intended business timezone and calendar.

The important questions are:

- What is the expected latest processing date?
- Are weekends and holidays included?
- Can data arrive late?
- Can historical records be corrected?
- Does the pipeline require complete daily coverage?
- Is freshness evaluated by business date or timestamp?

For this pipeline, I implemented the general approach of initially processing a historical window and subsequently processing missing days through yesterday.

The correct expected coverage depends on the specific source and indicator.

---

## 🔍 3. Check Missing Days, Not Just the Maximum Date

A better approach is to compare expected and available dates.

```python
from datetime import timedelta

expected_dates = {
    start_date + timedelta(days=i)
    for i in range((end_date - start_date).days + 1)
}

available_dates = set(
    get_available_dates(target_table)
)

missing_dates = expected_dates - available_dates
```

If the target requires continuous daily coverage, this reveals gaps that a maximum-date check misses.

However, date-level coverage is still not enough when a date can be partially processed.

For example, a day may exist in the table while some entries are missing.

Depending on the pipeline, completeness may need to be checked at a finer grain:

- Date.
- other relevant identifiers

**Takeaway:** Validate completeness at the same grain at which the pipeline promises completeness.

---

## 🧱 4. Incremental Processing Requires Idempotency

An incremental pipeline should be safe to rerun.

Suppose a processing step calculates a daily score.

If rerunning the same input creates duplicate rows or changes the result unpredictably, recovery becomes difficult.

A useful pattern is to:

1. Identify the processing window.
2. Calculate the required output.
3. Validate the output.
4. Merge or replace the affected partition.
5. Record successful completion.

For key-based data, a conceptual Snowflake pattern is:

```sql
MERGE INTO target AS t
USING staged_results AS s
    ON t.business_key = s.business_key

WHEN MATCHED THEN
    UPDATE SET
        score = s.score

WHEN NOT MATCHED THEN
    INSERT (
        business_key,
        score
    )
    VALUES (
        s.business_key,
        s.score
    );
```

The correct merge key and update strategy depend on the output's grain.

A merge alone does not guarantee idempotency if the source contains duplicate keys or if the business logic changes between runs.

---

## 🔄 5. Late-Arriving Data Requires a Reprocessing Strategy

Missing days are not the only reason to rerun calculations.

A record from three days ago may be corrected today.

If the pipeline only processes dates that have never existed in the target, that correction may never reach the final score.

Possible strategies include:

- Reprocessing a rolling lookback window.
- Detecting changes through source update timestamps.
- Comparing source and target versions.
- Using change data capture where available.
- Explicitly invalidating affected downstream calculations.

For example:

```python
processing_start = max(
    initial_start_date,
    yesterday - timedelta(days=lookback_days - 1),
)
```

This illustrates a rolling lookback approach.

It is not sufficient by itself: the pipeline must also handle records outside the lookback window that are corrected later.

The right strategy depends on the source's correction behavior and the cost of recalculation.

---

## 📸 6. Different Pipeline Components Need Different Freshness Logic

During this pipeline implementation, I introduced incremental processing and conditional execution for two different components.

The first workflow illustrates why component-level freshness matters.

It has two intermediate outputs:

- `INTERMEDIATE_HASH`
- `INTERMEDIATE_COMPARISON`

A useful processing strategy is:

1. Identify eligible photos from the relevant historical window.
2. Find photos missing from the feature table.
3. Calculate hashes only for missing features.
4. Generate only the required new comparisons.
5. Process eligible candidates further.
6. Merge results and validate coverage.

However, the definition of missing work depends on the dependency graph.

If a photo feature changes, previously calculated comparisons involving that photo may also become stale.

Therefore, freshness checks should consider both missing records and invalidated dependencies.

---

## 📈 Key Takeaways

- A recent maximum date does not guarantee complete data.
- Define expected coverage explicitly.
- Check gaps at the appropriate data grain.
- Make incremental processing idempotent.
- Account for late-arriving data and historical corrections.
- Track dependencies between intermediate outputs.
- Separate successful execution from verified data completeness.

## 🧠 Final Insight

> A pipeline is not up to date because it ran successfully or contains yesterday's data. It is up to date when its outputs satisfy an explicit completeness and freshness contract.
