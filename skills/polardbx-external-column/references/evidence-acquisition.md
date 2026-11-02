# Evidence Acquisition

Collect the smallest sufficient evidence for an external-column decision. The collection route depends on capabilities available to the current agent deployment; the evidence contract and verdict rules do not.

## 1. Route by Capability, Not by Assumed Deployment

Use this order:

1. Reuse fresh evidence already supplied in the conversation. Record its source, window, timezone, and coverage.
2. If the user asks for a live instance assessment and the current agent has authorized read-only instance, monitoring, SQL Insight/audit, or database-query capabilities, use them in the current conversation.
3. If `polardbx-ops` is installed, use its documented read-only paths for instance metadata/topology, node performance, and slow logs. Load that skill and follow its preflight, authorization, observability, time-format, pagination, and redaction rules; do not reconstruct its CLI commands from memory.
4. If `polardbx-diagnostics`, a SQL-review skill, or an equivalent workload-inspection skill is installed, use it for the applicable traffic and incident evidence. Treat it as optional: do not assume a private skill, internal CLI, company network, or credential exists on every deployment.
5. If a required capability is missing, continue with the bounded SQL in [assessment.md](assessment.md) and the follow-up prompt below. State exactly what remains uncollected.

Do not make the customer start a second conversation when the current agent can safely continue. Conversely, do not claim that another skill was invoked or that the instance was inspected unless its result is present. Collector unavailability means **insufficient evidence**, not healthy, unhealthy, suitable, or unsuitable.

Live read-only collection still needs a verified instance/region or endpoint and applicable authorization. This skill never performs an upgrade, configuration change, test query with unbounded cost, MCE, `CONTINUE DDL`, cancellation, or any other mutation.

## 2. Common Evidence Contract

Every collection route should try to produce the same fields:

| Area | Required evidence | Coverage notes |
|---|---|---|
| Instance identity | Instance ID, region, edition, database mode, observed version string, its source/time, and complete product release when available | Show the minimum required product version separately; `SELECT VERSION()` alone may be a component version |
| Schema | Database/table, complete `SHOW CREATE TABLE`, primary key, all local/GSI/clustered/CCI indexes, generated/FK/partition dependencies, and candidate columns | Base eligibility on the complete table definition and dependency results together |
| Actual payload | Bounded `OCTET_LENGTH` samples by relevant recent/historical/business strata; row count, NULL/empty rates, length buckets or quantiles, and sampling bounds | Never retrieve payload bodies merely to estimate size |
| SQL traffic | Exact window/timezone; parameterized templates; executions; RT; scanned/returned rows when available; whether the target column is read, written, projected, filtered, sorted, grouped, joined, exported, or accessed via `SELECT *` | Slow logs alone are biased; label their coverage |
| Body I/O | Target-column read/write frequency, rows and bytes when measurable, hot point reads, historical cold reads, batch/export traffic, and value-size distribution | Total table QPS is not body access frequency |
| Same-window resources | CN/DN CPU and memory plus relevant latency, errors, slow queries, storage/capacity, and migration headroom | Correlation is not proof of causation |
| Operational paths | CDC/GDN/DTS, backup/restore, import/export, ORM/schema management, retention, and downstream compatibility requirements | Record untested paths rather than promising compatibility |
| Gaps | Missing fields, failed/unauthorized collectors, sample bias, incomplete pages/nodes/templates, and the next smallest safe collection | An access failure is a collection limitation |

For every API, log, or SQL result, retain a compact collection receipt: source/capability, target instance or table, start/end time, timezone, pagination or node coverage, sample count, and errors. Prefer same-window evidence so traffic and resource observations can be compared.

For every RT/latency field, retain the source field name and its documented unit. If the source or CLI does not establish the unit, report the raw value with **单位待确认**. Do not infer `s`, `ms`, or `us` from magnitude, silently rescale values, or compare numbers from different sources until their units are aligned. A correlation between wide payload traffic and latency is a candidate explanation, not a direct cause, unless matching evidence isolates it.

Classify every payload-size statement before using it:

| Label | Allowed source | Customer-facing wording |
|---|---|---|
| Measured sample | Bounded `OCTET_LENGTH` results with sample scope/count | “抽样实测”，followed by scope and distribution |
| Derived estimate | Arithmetic over measured counts/bytes, audit parameter length, or another indirect signal | “推算/估算”，followed by formula and uncertainty |
| Declared capacity | DDL type such as `MEDIUMTEXT`/`LONGTEXT` | “声明类型”，never a stored-size claim |
| Unknown | No usable evidence | “待采集”，with the next bounded collection |

Never relabel an estimate as measured. SQL/audit text may be clipped, escaped, encoded, normalized, or parameterized; its length is not an actual payload-byte measurement. A value observed on another table or instance is a precedent only and cannot fill the target's evidence record.

## 3. What Each Optional Route Can Establish

| Route | Useful evidence | Does not establish by itself |
|---|---|---|
| `polardbx-ops` | Instance attributes/topology where supported, CN/DN performance, slow-log records | Complete SQL-template frequency, target-column projection, actual payload bytes, or MCE compatibility |
| SQL Insight/audit or workload skill | Parameterized SQL templates, counts, RT, scan/return statistics when exposed | Full DDL, actual column lengths, cold-read latency, or causal proof; SQL-text length remains an estimate |
| Authorized SQL connection | Full DDL/indexes, bounded byte-length samples, SQL-visible version, and job observation | Complete product release in every deployment, historical traffic mix, or cloud billing |
| Customer-provided artifacts | Whatever the artifact explicitly contains | Freshness, completeness, or live-state facts not shown in it |

Join evidence across routes rather than stretching one source beyond its meaning. In particular, cumulative counters are historical until interval deltas are measured, slow-query samples do not represent all traffic, and declared `LONGTEXT`/`LONGBLOB` capacity is not actual stored size.

## 4. Privacy and Load Boundaries

- Prefer parameterized or redacted SQL templates. Do not expose literal parameters, credentials, endpoints, tenant data, or payload bodies in the report.
- Customer-facing SQL examples must replace audit literals with named tokens such as `USER_ID_VALUE`, `SESSION_ID_VALUE`, and `ROW_ID_VALUE`. Never use angle-bracket placeholders in Markdown or artifacts because renderers may remove them as tags.
- Concrete values in this skill's examples are not collected evidence. Never copy example identifiers, comments, sizes, time windows, RT values, status names, or thresholds into a customer report.
- Request raw SQL/audit samples only when needed for a specific compatibility question and authorized; minimize and redact them immediately.
- Use bounded primary-key/routing-key samples, inspect `EXPLAIN`, and agree on an execution window/load budget before reading production data. `LIMIT` after a full-table aggregate does not bound the scan.
- Do not enable SQL audit, change retention, open network access, create an account, or modify monitoring merely to complete this assessment.

## 5. Ready-to-Send Fallback Prompt

When this deployment cannot inspect the live instance, give the customer a filled-in prompt rather than only saying "use the diagnostics skill":

```text
请评估 PolarDB-X 实例 INSTANCE_ID_VALUE（地域 REGION_VALUE）中 DATABASE_VALUE.TABLE_VALUE 的 COLUMN_VALUE 是否适合使用外列。

分析窗口：START_TIME_VALUE 至 END_TIME_VALUE，时区 TIMEZONE_VALUE。

请返回：
1. 当前可见版本原值及来源；单独列出最低要求 2.6.0_5.4.21-20260830 和当前可升级的最新推荐版本，不替用户给出版本满足与否的结论；
2. 完整建表语句和目标列的主键、索引、GSI/CCI、生成列、外键、分区键依赖；
3. 按明确键范围限定的 OCTET_LENGTH 样本（样本数、NULL/空值率、长度分布、范围和偏差）；将其他来源得到的大小明确标为推算，不写成实测；
4. 参数化 SQL 模板及执行次数、RT、扫描/返回行数，并标注目标列的读写、投影、过滤、排序、聚合、JOIN、SELECT *、批量/导出使用；
5. 同窗口 CN/DN CPU、内存、慢查询、错误和容量/迁移余量；
6. CDC/GDN/DTS、备份恢复、导入导出和 ORM/Schema 工具等依赖；
7. 采集来源、时间、节点/分页/样本覆盖和所有缺口。

请分别说明已确认的信息、推测和待补证据，并给出当前建议及下一步最小动作。
```

Fill every known placeholder before presenting it. If the customer cannot run another agent or collector, provide only the relevant read-only SQL from [assessment.md](assessment.md), ask them to return the result with sensitive values removed, and keep the verdict at **insufficient evidence** until the missing fields arrive.
