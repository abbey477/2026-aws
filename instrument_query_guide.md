# Instrument Reconciliation Query: Explained

## Purpose

Finds the **20 most recently changed instruments** that:

- exist in `cerd_corp_cr.ir_instrument`,
- are flagged `from_fg = 'R'` in `refdbo.cerd_instrument`, and
- are **not yet** in `cerd_corporate.ir_instrument`.

In short, it shows which `'R'` instruments haven't made it into the corporate table yet, newest first.

---

## Final Query

```sql
SELECT cr.id_imnt, cr.dt_chg_grd
  FROM cerd_corp_cr.ir_instrument cr
  JOIN refdbo.cerd_instrument r
    ON r.id_imnt = cr.id_imnt
   AND r.from_fg = 'R'
 WHERE NOT EXISTS (
         SELECT 1
           FROM cerd_corporate.ir_instrument c
          WHERE c.id_imnt = cr.id_imnt
       )
 ORDER BY cr.dt_chg_grd DESC NULLS LAST
 FETCH FIRST 20 ROWS ONLY;
```

> `NULLS LAST` is optional. It only matters if `dt_chg_grd` can be null. Without it, Oracle puts nulls **first** in a `DESC` sort, so they could fill the top 20.

---

## Step-by-Step Breakdown

```sql
SELECT cr.id_imnt, cr.dt_chg_grd                 -- 5. columns returned
  FROM cerd_corp_cr.ir_instrument cr             -- 1. starting table
  JOIN refdbo.cerd_instrument r                  -- 2. filter by reference table
    ON r.id_imnt = cr.id_imnt
   AND r.from_fg = 'R'
 WHERE NOT EXISTS (                              -- 3. exclude ones already in corporate
         SELECT 1
           FROM cerd_corporate.ir_instrument c
          WHERE c.id_imnt = cr.id_imnt
       )
 ORDER BY cr.dt_chg_grd DESC NULLS LAST          -- 4. newest first
 FETCH FIRST 20 ROWS ONLY;                       -- 6. top 20
```

| Step | Clause | What it does |
|---|---|---|
| 1 | `FROM cerd_corp_cr.ir_instrument cr` | Starts with every instrument in `cerd_corp_cr`. `cr` is a short alias. |
| 2 | `JOIN refdbo.cerd_instrument r ... AND r.from_fg = 'R'` | Keeps only instruments that also exist in the reference table with flag `'R'`. No `r` columns are selected, so the join is only a filter. |
| 3 | `WHERE NOT EXISTS (SELECT 1 ...)` | Drops any instrument whose `id_imnt` already exists in `cerd_corporate.ir_instrument`. |
| 4 | `ORDER BY cr.dt_chg_grd DESC NULLS LAST` | Sorts by change date, newest first; null dates go to the bottom. |
| 5 | `SELECT cr.id_imnt, cr.dt_chg_grd` | Returns just the instrument ID and its change date. |
| 6 | `FETCH FIRST 20 ROWS ONLY` | Stops after 20 rows (Oracle 12c+, DB2, PostgreSQL syntax). |

---

## Duplicates: Not a Concern

`id_imnt` is **unique in both schemas**, so:

- each instrument matches at most one row in `refdbo.cerd_instrument`;
- the `JOIN` can't multiply rows;
- `NOT EXISTS` never creates duplicates anyway.

Each of the 20 rows returned is a different instrument.

---

## What `SELECT 1` Means

Inside `EXISTS` / `NOT EXISTS`, the database only checks **whether the subquery returns any row at all**. It never looks at the row's contents. SQL requires *something* after `SELECT`, so `1` is just a filler.

```sql
WHERE NOT EXISTS (
    SELECT 1 FROM cerd_corporate.ir_instrument c
     WHERE c.id_imnt = cr.id_imnt
)
```

For each instrument in `cr`:

- **Match found:** the subquery returns a row, `NOT EXISTS` is false, and the instrument is **excluded**.
- **No match:** the subquery returns nothing, `NOT EXISTS` is true, and the instrument is **kept**.

`SELECT *`, `SELECT 'x'` or `SELECT NULL` would give the same result and speed. `SELECT 1` is just the usual habit, because it makes clear that only the existence of a row matters.

---

## Join Types in This Context

The join type decides **what happens to rows that don't match** between `cr` (`cerd_corp_cr.ir_instrument`) and `r` (`refdbo.cerd_instrument` where `from_fg = 'R'`).

### `JOIN` / `INNER JOIN` (used here) ✅
Returns only instruments in **both** `cr` and `r` with flag `'R'`. Instruments with no `'R'` row are dropped. This is what we want, because the join acts as a filter.

### `LEFT JOIN`
Returns **every** instrument from `cr`, matched or not; unmatched rows get `NULL` for `r` columns. Since no `r` columns are selected, the `'R'` filter would have **no effect**. You'd get all `cr` instruments missing from corporate, not just the `'R'` ones.

> The `r.from_fg = 'R'` condition is in the `ON` clause, so with a LEFT JOIN it only controls *which rows match*. It doesn't remove any `cr` rows. Moving it to `WHERE` would make it behave like an inner join again.

### `RIGHT JOIN`
The opposite of a LEFT JOIN: returns every `'R'` row from `r`, with `NULL`s for `cr` when the instrument isn't in `cr`. Not useful here.

### `FULL JOIN` / `FULL OUTER JOIN`
Returns everything from both sides, matched where possible and `NULL` where not. Good for comparing two tables side by side, but not for this question.

### `CROSS JOIN`
Pairs every `cr` row with every `r` row, with no matching condition. Almost never wanted here.

### Summary

| Join type | What you'd get |
|---|---|
| **INNER JOIN** ✅ | Instruments in `cr` **and** flagged `'R'` in `r` |
| LEFT JOIN | All `cr` instruments; the `'R'` filter has no effect |
| RIGHT JOIN | All `'R'` instruments, even ones not in `cr` |
| FULL JOIN | Everything from both, with nulls where unmatched |
| CROSS JOIN | Every combination (no matching) |

---

## Alternative: Anti-Join with `LEFT JOIN ... IS NULL`

The `NOT EXISTS` check can also be written as a LEFT JOIN **anti-join**. It returns exactly the same 20 rows; it just finds the missing instruments differently.

```sql
SELECT cr.id_imnt, cr.dt_chg_grd
  FROM cerd_corp_cr.ir_instrument cr
  JOIN refdbo.cerd_instrument r
    ON r.id_imnt = cr.id_imnt
   AND r.from_fg = 'R'
  LEFT JOIN cerd_corporate.ir_instrument c
    ON c.id_imnt = cr.id_imnt
 WHERE c.id_imnt IS NULL
 ORDER BY cr.dt_chg_grd DESC NULLS LAST
 FETCH FIRST 20 ROWS ONLY;
```

### Step-by-Step Breakdown

| Step | Clause | What it does |
|---|---|---|
| 1 | `FROM cerd_corp_cr.ir_instrument cr` | Starts with every instrument in `cerd_corp_cr`. |
| 2 | `JOIN refdbo.cerd_instrument r ... AND r.from_fg = 'R'` | Inner join, unchanged from before: keeps only instruments flagged `'R'`. |
| 3 | `LEFT JOIN cerd_corporate.ir_instrument c ON c.id_imnt = cr.id_imnt` | Tries to match each instrument to corporate. **No rows are dropped.** If there's a match, the `c` columns are filled in; if not, they're all `NULL`. |
| 4 | `WHERE c.id_imnt IS NULL` | Keeps only rows where the corporate side came back empty, meaning the instruments missing from `cerd_corporate`. This line turns the LEFT JOIN into an anti-join. |
| 5 | `ORDER BY ... DESC NULLS LAST` / `FETCH FIRST 20 ROWS ONLY` | Same as before: newest first, top 20. |

### Why a LEFT JOIN (and not an inner JOIN)?

The rows you want are the ones that **don't** match corporate, and a LEFT JOIN is the only join here that keeps those rows.

**With an inner `JOIN`:**

```sql
JOIN cerd_corporate.ir_instrument c ON c.id_imnt = cr.id_imnt
```

An inner join keeps only matched rows, so the missing instruments are **dropped before `WHERE` runs**. Every surviving row has a value in `c.id_imnt`, so `WHERE c.id_imnt IS NULL` finds nothing. You'd get **zero rows**.

**With a `LEFT JOIN`:** every row from `cr` is kept, matched or not:

| `cr.id_imnt` | In corporate? | `c.id_imnt` after LEFT JOIN |
|---|---|---|
| 101 | Yes | 101 |
| 102 | No | **NULL** |
| 103 | Yes | 103 |
| 104 | No | **NULL** |

`WHERE c.id_imnt IS NULL` then keeps 102 and 104, the missing ones.

**Why the first join stays inner:** the two joins do different jobs.

- `JOIN r`: "the instrument **must** be flagged `'R'`." You want to drop non-matches, so you use an inner join.
- `LEFT JOIN c`: "keep the instrument whether or not it's in corporate, so I can **check** for the missing ones." You want to keep non-matches, so you use a LEFT JOIN.

The LEFT JOIN plus the `IS NULL` check together mean "not in corporate," which is what `NOT EXISTS` does.

### Why check `c.id_imnt` for NULL?

`c.id_imnt` is the **join key**. When there's a match it must equal `cr.id_imnt`, so it can't be null. That means `NULL` can only come from "no match." If you checked a different `c` column that can legitimately be null, you'd wrongly keep instruments that *are* in corporate.

### Common mistake: `WHERE` vs. `ON`

Any extra condition on `c` must go in the **`ON`** clause, not `WHERE`:

```sql
LEFT JOIN cerd_corporate.ir_instrument c
       ON c.id_imnt = cr.id_imnt
      AND c.some_status = 'A'      -- ✅ "missing from active corporate rows"
WHERE c.id_imnt IS NULL
```

If you put `c.some_status = 'A'` in `WHERE` instead, it would require `c` to have a value. That contradicts `c.id_imnt IS NULL`, so you'd get **zero rows**.

### `NOT EXISTS` vs. `LEFT JOIN ... IS NULL`

| | `NOT EXISTS` | `LEFT JOIN ... IS NULL` |
|---|---|---|
| Result | Same | Same |
| Readability | Says the intent directly ("doesn't exist") | Takes a moment to see that it's an anti-join |
| Duplicate risk | None | None here (`id_imnt` is unique, and matched rows are filtered out anyway) |
| Pitfalls | Few | `WHERE` vs. `ON` mistake; checking the wrong null column |
| Performance | In Oracle, both usually become the same **hash anti-join** plan | Same |

**Bottom line:** both versions are correct and should perform about the same. `NOT EXISTS` is a bit safer and easier to read, so it's the preferred version. The LEFT JOIN form is handy when you also want to **see** the corporate columns, for example by removing the `WHERE` to compare matched and unmatched instruments side by side.

> **Tip:** to confirm they perform the same on your data, run `EXPLAIN PLAN` on both and look for `HASH JOIN ANTI` (or `NESTED LOOPS ANTI`) in each plan.

---

## Checklist

- [x] Duplicates: not possible (`id_imnt` unique in both schemas)
- [ ] Confirm that comparing `cerd_corp_cr` against `cerd_corporate` is intentional (similar names, so check one isn't a typo)
- [ ] Keep `NULLS LAST` if `dt_chg_grd` can be null; otherwise it's optional

---
---

# Part 2: CR Retirement Impact Analysis

## Purpose

Decide whether the **CR source** (`from_fg = 'R'`) can be retired by measuring what would actually be lost **today**.

**Key idea:** don't look at *all history* in `refdbo`; look only at what's **currently live**. That narrows the question to "which active records would disappear today if CR went away?"

> **What "live" means here:** `lri_eff_until_dt = 9999-12-31` marks the **current version** of a record. Rows with any other end date are historical versions that have already been replaced.

---

## Step 1: Is CR contributing to the current live state?

```sql
SELECT COUNT(*) AS live_cr_rows
  FROM refdbo.cerd_instrument
 WHERE from_fg = 'R'
   AND lri_eff_until_dt = TO_DATE('99991231', 'YYYYMMDD');
```

| Line | What it does |
|---|---|
| `COUNT(*) AS live_cr_rows` | Counts the matching rows and names the result column `live_cr_rows`. |
| `from_fg = 'R'` | Only rows that came from the CR source. |
| `lri_eff_until_dt = 9999-12-31` | Only the **current** version of each record (no history). |

**How to read the result:**

| Result | Meaning | Next step |
|---|---|---|
| **0** | CR contributes nothing to today's active data. | **Drop CR, zero impact.** Stop here. |
| **> 0** | CR still feeds some live records. | Continue to Step 2. This number is now small (not 18.5M), so the next check is cheap and precise. |

---

## Step 2: Of those live CR rows, how many would vanish (no CORPORATE fallback)?

```sql
SELECT COUNT(*) AS live_cr_rows_with_no_corporate_fallback
  FROM refdbo.cerd_instrument r
 WHERE r.from_fg = 'R'
   AND r.lri_eff_until_dt = TO_DATE('99991231', 'YYYYMMDD')
   AND NOT EXISTS (
         SELECT 1
           FROM cerd_corporate.instrument c
          WHERE c.id_imnt = r.id_imnt
       );
```

| Line | What it does |
|---|---|
| `from_fg = 'R'` + `lri_eff_until_dt = 9999-12-31` | Same as Step 1: live CR rows only. |
| `NOT EXISTS (SELECT 1 ...)` | Keeps only instruments that are **not** in `cerd_corporate.instrument`, meaning there's no corporate copy to fall back on. (Same `NOT EXISTS` / `SELECT 1` pattern as Part 1.) |

> ⭐ **This is the number that matters for the decision.** It counts *active records, today, in the table people query, that only exist because of CR*. It isn't the 18.5M raw orphans or the 2,541 historical ones; it's the **live, current-impact** count.

---

## Step 3: How fresh or stale are those rows?

```sql
SELECT r.id_imnt,
       r.dt_expy_imnt,
       r.status,
       r.lri_eff_asof_dt
  FROM refdbo.cerd_instrument r
 WHERE r.from_fg = 'R'
   AND r.lri_eff_until_dt = TO_DATE('99991231', 'YYYYMMDD')
   AND NOT EXISTS (
         SELECT 1
           FROM cerd_corporate.instrument c
          WHERE c.id_imnt = r.id_imnt
       )
 ORDER BY r.lri_eff_asof_dt DESC
 FETCH FIRST 20 ROWS ONLY;
```

Same filter as Step 2, but it **lists** the rows instead of counting them, so you can inspect them.

| Column | Why it's useful |
|---|---|
| `id_imnt` | Which instrument. |
| `dt_expy_imnt` | Instrument expiry date: is it about to expire anyway? |
| `status` | Is it still active, or already matured or cancelled? |
| `lri_eff_asof_dt` | When this version became effective: is CR still **actively refreshing** it? |

Sorting by `lri_eff_asof_dt DESC` puts the **most recently updated** rows first. Recent dates mean CR is still actively feeding them.

---

## Decision Rule

| Step 2 result | Step 3 shows | Decision |
|---|---|---|
| **0** | — | ✅ **Retire CR.** |
| **Near 0** | All rows near expiry or inactive | ✅ **Retire CR.** |
| **Meaningful number** | Recent `lri_eff_asof_dt`, active status | ⚠️ **Retain CR**, or **migrate those specific instruments** to corporate before retiring. |

**Run Step 1 first** and check the number before going further.

---

## Notes and Things to Check

1. **Table name differs from Part 1.** These queries use `cerd_corporate.instrument`, while Part 1 used `cerd_corporate.ir_instrument`. Confirm which one is the right corporate table; if it's the wrong one, Step 2's count will be wrong.

2. **`id_imnt` uniqueness and history.** The `lri_eff_until_dt` column suggests `refdbo.cerd_instrument` keeps **history** (several versions per instrument). If so, `id_imnt` is unique only among the **live** rows, not across the whole table. The `9999-12-31` filter is what keeps the counts at one row per instrument, so don't remove it.

3. **`NULLS LAST` in Step 3.** If `lri_eff_asof_dt` can be null, add `NULLS LAST` to the `ORDER BY` so null rows don't take up the top 20 (same reasoning as Part 1).

4. **Date literal: optional shorter form.** `TO_DATE('99991231', 'YYYYMMDD')` can also be written as the ANSI literal `DATE '9999-12-31'`. Both give the same result.

5. **Step 3 shows only 20 rows.** It's a sample to sanity-check freshness. To see everything, remove `FETCH FIRST 20 ROWS ONLY`; Step 2's count tells you how many rows that would be.

6. **Why this approach is efficient:** Step 1 shrinks the problem from 18.5M rows to just the live CR rows, so Steps 2 and 3 run against a much smaller set.
