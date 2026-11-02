# Candidate Assessment

Assess the table and workload, not only the instance total. A verdict should distinguish technical eligibility from likely business benefit. First use the capability routing and common evidence contract in [evidence-acquisition.md](evidence-acquisition.md). Use the authorized instance metadata, SQL, monitoring, and documented tool routes available in the current environment.

## 1. Record the Evidence Scope

- Instance, edition, observed version string and source, complete product release when available, database mode, table, and candidate column. List the minimum required product version separately and do not add a pass/fail version verdict.
- Full logical DDL, all index definitions, and dependencies on the target column.
- Measurement time and timezone, sample method/count, table/partition coverage, and collection gaps.
- Typical and peak SQL windows, template counts, returned rows/bytes, latency/error metrics, and the customer's latency/retention goal.
- Existing replication, import/export, backup/restore, and schema-management workflows that touch the table.

Do not expand an advisory request into a connection or a production test. Use the verified endpoint and existing authorization if live inspection is requested. If a read is too expensive or unavailable, report the gap and use bounded customer-provided evidence.

## 2. Metadata and Column Inventory

Replace every uppercase token with a verified value from the current evidence record. If a required identifier or bound is unknown, leave the query as a template and request that value; do not substitute a familiar example. `information_schema.TABLES` sizes and row counts are estimates, not a bill or a physical-space measurement.

```sql
SELECT VERSION();
SHOW CREATE DATABASE `DATABASE_NAME_VALUE`;
SHOW CREATE TABLE `DATABASE_NAME_VALUE`.`TABLE_NAME_VALUE`;
SHOW INDEX FROM `DATABASE_NAME_VALUE`.`TABLE_NAME_VALUE`;

SELECT TABLE_NAME, TABLE_ROWS, DATA_LENGTH, INDEX_LENGTH
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = 'DATABASE_NAME_VALUE'
ORDER BY DATA_LENGTH + INDEX_LENGTH DESC
LIMIT TABLE_LIST_LIMIT_VALUE;

SELECT TABLE_NAME, COLUMN_NAME, COLUMN_TYPE, IS_NULLABLE,
       COLUMN_DEFAULT, CHARACTER_SET_NAME, COLLATION_NAME, EXTRA
FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = 'DATABASE_NAME_VALUE'
  AND TABLE_NAME = 'TABLE_NAME_VALUE'
ORDER BY ORDINAL_POSITION;
```

Read `SHOW CREATE TABLE` as well as column metadata: a NULL-valued metadata field alone does not distinguish every explicit/default declaration. Inspect GSI/clustered indexes and generated expressions in the complete DDL; a convenient index listing alone is not sufficient.

## 3. Bounded Actual-Size Sampling

Start with a bounded sample size chosen from payload size, plan cost, and the agreed load budget. Obtain samples from both recent and historical key ranges and relevant business/partition strata; label each separately. An old/new sample is not a statistically representative full-table estimate by itself.

This template assumes the verified sampling key is an indexed numeric key with known bounds. Confirm the access plan and shard routing before execution. Replace every token from the current table; adapt for composite/string keys. Never use `ORDER BY RAND()`, a deep OFFSET, or an unbounded body scan. `LIMIT` on the result of a full-table aggregate does not bound its input.

```sql
EXPLAIN
SELECT `SAMPLE_KEY_COLUMN_VALUE`, OCTET_LENGTH(`COLUMN_NAME_VALUE`) AS bytes
FROM `DATABASE_NAME_VALUE`.`TABLE_NAME_VALUE`
WHERE `SAMPLE_KEY_COLUMN_VALUE` >= SAMPLE_START_VALUE
  AND `SAMPLE_KEY_COLUMN_VALUE` < SAMPLE_END_VALUE
ORDER BY `SAMPLE_KEY_COLUMN_VALUE`
LIMIT SAMPLE_ROW_LIMIT_VALUE;

-- COUNT operates only on the bounded subquery, not on the full business table.
SELECT COUNT(*) AS sample_rows,
       COUNT(bytes) AS nonnull_rows,
       SUM(CASE WHEN bytes = 0 THEN 1 ELSE 0 END) AS empty_rows,
       AVG(bytes) AS avg_nonnull_bytes,
       MAX(bytes) AS max_bytes
FROM (
    SELECT OCTET_LENGTH(`COLUMN_NAME_VALUE`) AS bytes
    FROM `DATABASE_NAME_VALUE`.`TABLE_NAME_VALUE`
    WHERE `SAMPLE_KEY_COLUMN_VALUE` >= SAMPLE_START_VALUE
      AND `SAMPLE_KEY_COLUMN_VALUE` < SAMPLE_END_VALUE
    ORDER BY `SAMPLE_KEY_COLUMN_VALUE`
    LIMIT SAMPLE_ROW_LIMIT_VALUE
) AS sample;
```

For P50/P95/P99 or workload-specific buckets, retrieve only the bounded numeric length samples and compute them locally; do not assume a percentile SQL function exists. Any bucket boundary is a reporting choice, not an external-column eligibility threshold. Report NULL and empty rates separately. `OCTET_LENGTH` measures bytes; `CHAR_LENGTH` does not. Sampling still reads data and needs a time/load budget. Do not call audit SQL text length, declared type capacity, or an estimate derived from them “实测”.

There is no universal minimum body-size threshold. KiB-scale values are a useful prioritization signal; high row counts can also make shorter values material, but address, staging, object, and cache overhead may consume their benefit. Do not equate declared LONGTEXT capacity with actual bytes. If modeling total payload from sampled averages, show the sampling bias and row-count uncertainty.

## 4. Traffic and Read-Path Assessment

Prefer SQL Insight/audit templates plus counts over a slow-log-only sample. Slow logs are biased toward slow statements; clipped parameter text cannot establish value length. Use redacted templates and length statistics, not sensitive bodies.

For each main template record frequency, projection, target-column reads/writes, predicates/order/group/join expressions, returned rows/bytes, RT distribution, failures, and observation coverage. Include ORM `SELECT *`, batch reads, exports, INSERT/UPDATE, partial updates, UPSERT, REPLACE, functions, and transactions actually used by the business.

Keep each latency value in the source's documented unit and name the source field. When the unit is unavailable, report the raw value as **单位待确认**. Do not infer the unit from magnitude or convert it for presentation. Parameterize all templates and replace captured literals with named tokens; never include real user IDs, session IDs, primary keys, or payload fragments in the report or plan.

- Distinguish metadata-only reads, hot body point reads, historical cold reads, and broad body scans.
- Weight body access by execution count **and** rows/bytes; a rare export can dominate body I/O.
- Separate body write rate from total table write rate, and record concurrent writes and value-size distribution.
- Compare resource/latency signals in the same windows. Correlation with wide writes is not proof that external columns caused the bottleneck or will fix it; describe the causal statement as a hypothesis until isolated by matching evidence or a controlled comparison.
- For strict body-read latency or intensive expression evaluation, require a representative pilot including cold reads. A warm-cache point-read result cannot stand in for that workload.

## 5. Compatibility Gates

Check the target release rather than treating a current source checkout as a deployed capability matrix.

| Check | Assessment consequence |
|---|---|
| Supported TEXT/BLOB family, supported text charset | Candidate; explicit text charset must be in the utf8 family. Keep the exact source type, do not use MCE to change charset/collation, and follow the comment-preservation contract in [migration-plan.md](migration-plan.md) |
| Native JSON, VARCHAR, or other unsupported type | No direct MCE; type conversion is a separately designed semantic change |
| No valid PK, broadcast table, existing CCI | Do not generate a forward-MCE execution plan |
| Column in local/unique/prefix/full-text index, partition key, FK, generated column/dependency, or table functional index | Block the simple plan pending precise compatibility and schema redesign; never silently remove dependencies |
| Existing GSI covering the target, including implicit coverage in a clustered GSI | Forward MCE needs a separate index/dependency plan; do not infer migration compatibility from support for GSI covering on an already-externalized column |
| Source NOT NULL without a declared DEFAULT | Supported from the minimum release; MCE normalizes the resulting external column to nullable/no-default, so obtain an explicit business decision about that semantic change |
| Source with a declared DEFAULT | Do not copy the DEFAULT into the MCE statement; assess the actual default semantics separately before producing executable SQL |
| Existing unfinished MCE or another conflicting DDL | Resolve ownership and task state before scheduling another change |
| Lifecycle operations such as rename, truncate, CTAS, or adding CHECK | Check the release's external-table restrictions and the actual application/tooling workflow |
| Binlog/GDN/DTS, backups and restores | Verify the supported release combination and an acceptance plan for the actual path |

**NOT NULL sources are supported from the minimum release.** A NOT NULL source without a default can enter MCE, and successful MCE normalizes the resulting external column to nullable/no-default. Do not require a preliminary `MODIFY ... NULL`, or promise that MCE preserves NOT NULL. Obtain an explicit business decision about that semantic change. New-table examples intentionally omit NOT NULL/defaults on payload columns.

Validate type limits, NULL/omitted values, character/binary round trips, business functions, and client binding behavior that the application depends on. Continuing to reference the logical column does not prove identical behavior for every expression or constraint.

## 6. Verdict and Benefit Model

| Verdict | Required reasoning |
|---|---|
| Suitable for a pilot | Schema/workload checks pass, payload bytes are material, access patterns fit, and there is enough headroom to migrate; show version strings and requirements separately |
| Conditional | Potential benefit exists but a specific version, dependency, semantics, latency condition, or actual payload-size sample remains |
| Unsuitable for the current design | A hard incompatibility or measured workload tradeoff conflicts with the goal |
| Insufficient evidence | DDL, sizes, traffic, version, or coverage is missing; name the next smallest collection |

Do not use an arbitrary score as a substitute for a hard gate. Distinguish expected DN payload reduction from physical table-space reclamation, provisioned capacity changes, and actual bill changes. Consider remaining DN indexes/addresses, transient double storage, staging/cache, actual compression, OSS storage/requests/traffic, and backup retention. Use current price inputs only when a numerical estimate is requested and verified.

“Suitable for a pilot” requires bounded actual-size measurements on the target column. If payload size comes only from audit text, an INSERT batch calculation, DDL capacity, a similar table, or a public case study, the strongest allowed verdict is **conditional**, and the answer must call that value an estimate. A similar externalized table can support feasibility investigation but does not prove compatibility or benefit for the target.

Customer-facing output template:

> **已确认**：实例与当前可见版本原值及来源；目标表/列及完整 DDL 检查结果；抽样实测的范围、数量和长度分布；流量窗口、主要模板与读写特征。
>
> **推测**：所有推算大小及公式、预期能改善的成本或资源项、推测依据，以及尚未验证的读路径/收益。
>
> **版本信息**：单独列出最低产品版本 **2.6.0_5.4.21-20260830** 和已核实的最新推荐版本；若当前仅有组件版本，注明其来源即可，不替用户给出满足与否的结论。
>
> **待补证据**：具体缺失项及最小采集方式。
>
> **建议**：适合试点 / 有条件 / 当前不适合 / 证据不足；下一步独立逻辑表或测试实例、目标列、版本前提和验收指标。MCE 按目标列覆盖整个逻辑表；需要小范围试点时选择独立逻辑表或测试实例。

When the recommendation is suitable for a pilot or conditional on a concrete gate, include the [official introduction to 外列](https://help.aliyun.com/zh/polardb/polardb-for-xscale/what-is-external-column) once so the customer can review the product behavior and boundaries. Do not use that page as evidence for the instance-specific verdict.
