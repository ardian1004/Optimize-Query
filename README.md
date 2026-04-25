# 🚀 SQL Server Query Optimization Portfolio

Hi, I'm a SQL Server specialist focused on performance tuning, query optimization, and high‑concurrency transactional systems. I help businesses reduce execution time, eliminate bottlenecks, and improve stability under load.

---

## 💼 Core Expertise

* SQL Server Performance Tuning
* Complex Query Optimization (JOIN, Aggregation, MERGE)
* Indexing Strategy (Clustered & Non-Clustered)
* Execution Plan Analysis
* High-Concurrency & Large Dataset Handling (Millions of Rows)

---

# 📊 Case Study #2: Complex OLTP Query Optimization & Concurrency Fix

## 🔍 Context

A production query used for shipment processing joined multiple large tables with aggregation. While execution time was acceptable, it caused **severe blocking (up to 81 sessions)**.

---

## ⚠️ Original Query (Simplified)

```sql
SELECT
    CONVERT(VARCHAR, T.TGLDELIVER, 120) AS sosh_tgldeliver,
    T.RegID,
    T.BraID,
    T.SelID,
    T.NOSO,
    T.NODN,
    SUM(S.QTY_R) AS sosh_qty_ship,
    ISNULL(T.INV_AMOUNT, 0) AS sosh_gross_amt,
    T.NOSEQ,
    T.CUSTNO,
    T.SLSNO
FROM dbo.fl_trx_fdelivered_h AS T
INNER JOIN (
    SELECT a.*, b.QTY_A
    FROM dbo.fl_trx_fdelivered_d a
    INNER JOIN dbo.fdeliver_d b
        ON a.RegID = b.KODEREGION
        AND a.BraID = b.KODEOFFICE
        AND a.SelID = b.KODECABANG
        AND a.TGL = b.TGLASAL
        AND a.CUSTNO = b.CUSTNO
        AND a.DOCNO = b.DOCNO
        AND a.NOSEQ = b.NOSEQ
        AND a.NOSO = b.NOSO
        AND a.PCODE = b.PCODE
        AND CAST(a.QTY_A AS varchar) = CAST(b.QTY_A AS varchar)
) AS S ON ...
INNER JOIN dbo.fdeliver_d2 U ON ...
WHERE
    T.FLAG_PROCESS = 'N'
    AND T.TYPE_DOC = 'SO'
    AND ISNULL(U.STATUS, '') <> '2'
GROUP BY ...
```

---

## 🔴 Key Performance Issues

### 1. JOIN using `CAST` (Index Killer)

* Prevents index usage
* Forces full scans
* Row-by-row conversion overhead

### 2. Late Aggregation (Row Explosion)

* Large intermediate JOIN result
* Aggregation applied too late

### 3. Inefficient Index Strategy

* Overlapping indexes
* No covering index for this query

### 4. Poor Predicate Pushdown

* Filters applied after large JOIN
* Unnecessary data processed

---

## ⚠️ Concurrency Issue

Despite acceptable execution time, the query:

* Blocked up to **81 concurrent sessions**
* Caused heavy lock contention

👉 Root cause: large JOIN + aggregation in OLTP workload

---

## ✅ Optimization Strategy

### Step 1 — Remove `CAST` in JOIN

```sql
a.QTY_A = b.QTY_A
```

---

### Step 2 — Pre-Aggregate Before JOIN

```sql
WITH S AS (
    SELECT
        a.RegID, a.BraID, a.SelID, a.TGL,
        a.CUSTNO, a.DOCNO, a.NOSEQ, a.NOSO,
        SUM(a.QTY_R) AS QTY_R
    FROM dbo.fl_trx_fdelivered_d a
    INNER JOIN dbo.fdeliver_d b ON ...
    GROUP BY
        a.RegID, a.BraID, a.SelID, a.TGL,
        a.CUSTNO, a.DOCNO, a.NOSEQ, a.NOSO
)
```

👉 Reduced JOIN size by **10x–100x**

---

### Step 3 — Early Filtering

```sql
WITH T_FILTERED AS (
    SELECT *
    FROM dbo.fl_trx_fdelivered_h
    WHERE FLAG_PROCESS = 'N'
      AND TYPE_DOC = 'SO'
)
```

---

### Step 4 — Final Query

```sql
SELECT ...
FROM T_FILTERED T
INNER JOIN S ON ...
INNER JOIN dbo.fdeliver_d2 U ON ...
WHERE
    ISNULL(U.STATUS, '') <> '2'
    AND S.QTY_R <> 0;
```

---

## 📈 Indexing Strategy

### Header

```sql
CREATE NONCLUSTERED INDEX IX_T_MAIN
ON dbo.fl_trx_fdelivered_h (
    FLAG_PROCESS, TYPE_DOC,
    RegID, BraID, SelID, TGL,
    CUSTNO, NODN, NOSEQ, NOSO
)
INCLUDE (TGLDELIVER, INV_AMOUNT, SLSNO);
```

### Detail

```sql
CREATE NONCLUSTERED INDEX IX_D_JOIN
ON dbo.fl_trx_fdelivered_d (
    RegID, BraID, SelID, TGL,
    CUSTNO, DOCNO, NOSEQ, NOSO, PCODE
)
INCLUDE (QTY_R, QTY_A);
```

---

## 🚀 Performance Impact

* Eliminated index-blocking operations
* Reduced JOIN cardinality drastically
* Improved execution plan stability

---

## ⚠️ Concurrency Solution (Trade-Off)

### Quick Fix: NOLOCK

```sql
FROM dbo.fl_trx_fdelivered_h WITH (NOLOCK)
```

### Pros

* No blocking
* High concurrency

### Cons

* Dirty reads
* Inconsistent results

---

## 🧠 Expert Insight

`NOLOCK` is not a real fix — it’s a trade-off.

### Recommended Long-Term Solutions:

* Enable **READ COMMITTED SNAPSHOT (RCSI)**
* Reduce transaction scope
* Improve indexing & query design
* Break large queries into smaller batches

---

## 🤝 Let’s Work Together

If you're dealing with:

* Slow queries
* Blocking & deadlocks
* Large transactional systems

I can help optimize performance and scalability.

---

## 🔗 Contact

* GitHub: [https://github.com/ardian1004](https://github.com/ardian1004)
* https://www.linkedin.com/in/ardian-haryanto-b5448a137/
