# 外列变更计划

Read this before providing a rollout or pause/resume/cancel sequence. Prepare commands for the verified schema and release. Examples use visible uppercase tokens such as `DATABASE_NAME_VALUE`, `TABLE_NAME_VALUE`, `COLUMN_NAME_VALUE`, `SOURCE_TYPE_VALUE`, and `JOB_ID_VALUE`; replace them from the current evidence record before customer execution. Never use angle-bracket placeholders because Markdown/HTML renderers may remove them as tags. Example identifiers, comments, types, numbers, status names, and thresholds are never customer facts. This skill prepares the runbook but never executes a database mutation.

## 1. Version and Preconditions

**First recommend the latest suitable recommended release for the instance. External columns require Enterprise Edition and at least `2.6.0_5.4.21-20260830`.** Show the current observed version string and source, the minimum product version, and the verified latest recommended target as separate facts. Do not add a customer-facing "满足/不满足" verdict. The minimum release already includes both dual-pause hints, migration from a NOT NULL source, and the supported forward/reverse-MCE index combinations. Schedule any chosen upgrade and confirm service health before starting MCE; do not combine an unverified upgrade with a migration.

The two pause hints are available from the minimum release. A manually issued `PAUSE DDL` is a different operation and is not a substitute for the two intended MCE pause boundaries.

Before scheduling:

- Complete the schema, constraints, indexes, and traffic checks in [assessment.md](assessment.md).
- Treat the MCE scope as one target column across the entire logical table. Use a separate representative logical table or test instance when a smaller pilot scope is needed.
- Choose a separate representative logical table or a test instance for a pilot. A smaller table with a different workload is not automatically representative. If no separate representative table exists, state that the target job is whole-table rather than inventing a partition-level or partial-row pilot.
- Record the original DDL, stable primary key sampling strategy, current DDL jobs, technical observation limits, stop conditions, and recovery prerequisites. Preserve customer-provided ownership or scheduling information when relevant without inventing or requiring it.
- Check long transactions/MDL and resource headroom with the relevant ordinary DDL/monitoring tools. MCE is not a type-change OMC job; do not append `ALGORITHM=OMC` or combine other ALTER clauses.
- Allow for old data plus migration copies/staging/cache/OSS usage; do not begin at emergency disk exhaustion. Define business RT/error, resource, replication-lag, and observation-time limits from the customer's baseline/SLO.
- Confirm the applicable backup/restore path and CDC/GDN/DTS compatibility. Preserve the customer's existing topology and operational boundaries.

Keep the default plan technical. Generate approval, signature, owner, RACI, scheduling, or responsibility tables only when the customer explicitly requests change-management content.

### Source Column Contract

Before writing an existing-table ALTER, record the following values from the same target table and collection time:

| Field | Required value |
|---|---|
| Target | exact database, table, and column identifiers |
| Source definition | exact target-column fragment from `SHOW CREATE TABLE` |
| Type | exact `COLUMN_TYPE` |
| Comment | exact `COLUMN_COMMENT`, explicitly recording empty when no comment exists |
| Semantics | exact nullability/default plus charset/collation evidence |
| Dependencies | PK, local/GSI/clustered/CCI indexes, partition key, FK, and generated expressions |

Use this one contract in the forward SQL, expected completion result, cancellation verification, and reverse plan. Never fill a missing value from an example or another table. If collected schema artifacts disagree, report the conflict and keep the SQL conditional until it is resolved.

## 2. New Business: Declare External Columns

After the edition/release and database mode are confirmed, resolve every token from the application's query and partition design:

```sql
CREATE TABLE `DATABASE_NAME_VALUE`.`NEW_TABLE_NAME_VALUE` (
    `PRIMARY_KEY_COLUMN_VALUE` PRIMARY_KEY_TYPE_VALUE NOT NULL,
    `PAYLOAD_COLUMN_VALUE` PAYLOAD_TYPE_VALUE EXTERNALIZE,
    PRIMARY KEY (`PRIMARY_KEY_COLUMN_VALUE`)
) PARTITION_CLAUSE_VALUE;
```

This is a shape, not a complete business table. Resolve the primary-key type, all omitted business columns and constraints, and the entire partition clause from the verified design. If those inputs are incomplete, list them and keep the SQL conditional instead of presenting a one-key/two-column example as the final DDL. Keep searchable metadata in ordinary columns, choose keys/indexes/partitioning from verified queries, and avoid silently changing key uniqueness. Payloads are nullable and have no declared default. Native JSON is not supported directly; selecting a TEXT representation for a new application requires an explicit semantics decision.

For an additional payload on an existing compatible table:

```sql
ALTER TABLE `DATABASE_NAME_VALUE`.`TABLE_NAME_VALUE`
    ADD COLUMN `NEW_PAYLOAD_COLUMN_VALUE` PAYLOAD_TYPE_VALUE EXTERNALIZE;
```

Existing rows receive NULL. Validate creation, representative writes/reads, and the customer's expressions before onboarding full traffic.

## 3. Existing Business: Forward MCE

Capture the source definition with `SHOW CREATE TABLE`, then keep the column name and data type exactly unchanged and add `EXTERNALIZE`. The safe public contract does not use MCE to modify other column attributes or perform an unrelated schema change. The current implementation's explicit `COMMENT` override is a version-specific exception, not something required to preserve the existing comment. This is a specialized MCE contract, not the ordinary MySQL rule of restating a complete `MODIFY COLUMN` definition.

Attribute rules for generated MCE SQL:

- **Type:** copy the exact source TEXT/BLOB family type. Never substitute `LONGTEXT` for `MEDIUMTEXT`, `TEXT`, or a BLOB type.
- **Comment:** in the verified MCE implementation, omit `COMMENT` to preserve the source column comment. An explicit `COMMENT '...'` is an override, and `COMMENT ''` clears it. Do not generate an override unless the customer explicitly requests a comment change and the target release is confirmed to support that behavior.
- **NULL/default:** a NOT NULL source without a declared default is supported from the minimum release, and successful MCE normalizes the external column to nullable/no-default. Do not copy `NOT NULL` or `DEFAULT` into the MCE statement in an attempt to preserve them. Obtain the business decision about the resulting nullable/no-default semantics before generating executable SQL. A declared DEFAULT requires separate semantic assessment.
- **Charset/collation:** the source charset must be omitted or in the utf8 family. Do not use MCE to change charset/collation or promise they remain independently meaningful after externalization; verify the target release and application semantics.
- **Post-check:** use `SHOW CREATE TABLE` before and after completion for the customer-visible comparison of logical type, comment, and `EXTERNALIZE`. The expected comment is the exact captured source value; when the source comment is empty, say “仍为空” and never insert descriptive example text. If the target release's behavior is unverified, present the SQL as conditional rather than guessing.

Basic syntax, for a column already meeting the verified release's requirements:

```sql
-- SOURCE_TYPE_VALUE is copied exactly from the captured source column contract.
-- COMMENT is omitted so the captured comment value, including empty, is preserved.
ALTER TABLE `DATABASE_NAME_VALUE`.`TABLE_NAME_VALUE`
    MODIFY COLUMN `COLUMN_NAME_VALUE` SOURCE_TYPE_VALUE EXTERNALIZE;
```

Ordinary MCE needs no pause hint and proceeds directly to completion. On the minimum release or later, when the business wants staged observation and a cancellation window, use the following optional controlled-rollout form:

```sql
/*+TDDL:CMD_EXTRA(
  ENABLE_ASYNC_DDL=true,
  PURE_ASYNC_DDL_MODE=true,
  RETURN_JOB_ID_ON_ASYNC_DDL_MODE=true,
  MCE_PAUSE_BEFORE_READ_CUTOVER=true,
  MCE_PAUSE_BEFORE_WRITE_CUTOVER=true
)*/
ALTER TABLE `DATABASE_NAME_VALUE`.`TABLE_NAME_VALUE`
    MODIFY COLUMN `COLUMN_NAME_VALUE` SOURCE_TYPE_VALUE EXTERNALIZE;
```

Capture the returned job ID and original statement. Observe that exact job; never use `ALL`, infer the ID from another table's job, or resubmit the ALTER because the client disconnected. DDL listings are scoped to the current database even when the ALTER used a qualified table name. Select the target database in the observation/control connection and again after reconnecting.

```sql
USE `DATABASE_NAME_VALUE`;
SHOW FULL DDL;
SHOW FULL DDL ENGINE STATUS;
SHOW DDL RESULT JOB_ID_VALUE;
```

Match schema/table/job/statement, phase, expected pause task, and any exception. Treat the job as an intended observation point only when all of these match the plan; otherwise obtain support confirmation.

### Mandatory Customer Control Handoff

Treat the dual-pause ALTER and its control runbook as one atomic customer deliverable. Whenever the response includes the two pause hints or recommends this rollout, include all of the following in that same response:

1. How to capture the returned `job_id` and reselect the target database after reconnecting.
2. The exact `SHOW FULL DDL`, `SHOW FULL DDL ENGINE STATUS`, and `SHOW DDL RESULT JOB_ID_VALUE` checks used before every control action.
3. The first `CONTINUE DDL JOB_ID_VALUE` command, explicitly described as advancing the same whole-table job from the first intended pause to the second intended pause.
4. The second `CONTINUE DDL JOB_ID_VALUE` command as a separate, explicitly authorized action, with the CDC-marker/non-cancelable warning immediately beside it.
5. The `CANCEL DDL JOB_ID_VALUE` command for an eligible intended pause, plus the checks proving cancellation and restoration actually completed.
6. The recovery path after completion: a new reverse MCE with its own prerequisite checks.

Do not replace these items with prose such as "continue after observation" or "roll back if there is a problem." Do not call the plan complete or ready to run when the customer cannot tell which command to execute at each gate or where cancellation stops being available. Keep continuation and cancellation blocks separate rather than presenting a paste-and-run batch.

## 4. Two Observation Gates

Explain the customer value before listing stages or hint names. After the first continuation, the second gate gives the business a controlled way to let normal traffic exercise the real external-column read path before the irreversible cutover, observe day-to-day read latency, errors, and SQL compatibility, and request cancellation if the result is unacceptable. Cancellation starts a rollback process whose completion must be verified from the job and restored schema. This turns the migration into a business-controlled release instead of a one-shot cutover.

The first gate establishes that backfill, checking, and dual writes are healthy before changing reads. The second gate is the main production-observation window: reads use the real external-column path, writes remain dual, and rollback remains available until the customer chooses the final continuation. Treat this as steady external-column read-path evidence; final write latency and post-cleanup resource behavior still require validation after completion.

Describe the two stages with that distinction. Do not summarize them as "two opportunities to verify external-column performance": the first pause does not exercise the external-column read path.

| Stage | Actual path | What to observe | What is still unproven |
|---|---|---|---|
| Before MCE | Ordinary-column reads/writes | Representative SQL, warm and historical reads, RT distribution, errors, resources, downstream lag | Migration and external-path behavior |
| First pause: before read cutover | Backfill/checking complete; ordinary-column reads; dual writes | Backfill/checker success, sampled correctness, business writes, resources, and downstream progress | Real external-column read RT and compatibility |
| Second pause: before write cutover | External-column reads; dual writes; before CDC marker | Actual hot/cold body reads, metadata-only controls, expressions, batch traffic, errors, resources, replication | Final external-only write behavior and post-marker downstream behavior |
| Completed steady state | Final externalized layout and normal write path | Repeat business/data/downstream checks; measure storage and overhead after settling | Unmeasured workloads, future lifecycle events, or billing savings |

The two hints add observation stages to the same whole-logical-table MCE. Use a separate representative logical table or test instance for a smaller pilot. Discuss application-managed traffic splitting only when the customer requests that separate design.

Observe for a window that covers the relevant traffic and read paths; specify counts and peak coverage, not just elapsed minutes. Treat each gate as a business decision, not an automatic timer. Fill stop criteria from the customer's recorded baseline/SLO: correctness differences, new errors, agreed RT regressions, resource limits, or non-advancing downstream progress. When a limit is unavailable, write “待业务确认” rather than supplying a typical percentage, duration, latency, CPU, or lag value.

When the first pause passes and continuation is authorized:

```sql
/*+TDDL:CMD_EXTRA(PURE_ASYNC_DDL_MODE=true)*/
CONTINUE DDL JOB_ID_VALUE;
```

Verify the **same job** reaches the second intended pause. When that gate passes and final cutover is authorized, execute the same continuation command once more.

**Continuing from the second pause proceeds to the CDC marker and the non-rollback portion of the job.** Tell the customer this before final release. Complete the final validation after the job finishes because the pause checks cover only their respective observation stages.

## 5. Failed Gates, Cancellation, and Reverse MCE

For a failed observation gate, do not continue. First establish that the job is still before the non-rollback boundary and that cancellation is supported in its actual state. At a verified intended pause, an authorized cancellation uses:

```sql
/*+TDDL:CMD_EXTRA(PURE_ASYNC_DDL_MODE=true)*/
CANCEL DDL JOB_ID_VALUE;
```

If a running job must be stopped, first use the authorized pause operation and verify the result; it may have advanced before pausing:

```sql
USE `DATABASE_NAME_VALUE`;
PAUSE DDL JOB_ID_VALUE;
SHOW FULL DDL;
SHOW FULL DDL ENGINE STATUS;
```

At a generic pause, first confirm the intended task and rollback eligibility. After requesting cancellation, report the exact observed job state and verify the original logical DDL plus ongoing business/data correctness; command acceptance is not completion. Do not guess terminal state names or say that `COMPLETED` proves rollback. After the CDC-marker boundary, coordinate forward recovery with support.

After successful externalization, restore a regular column with a **new reverse MCE**:

```sql
-- Separate plan: verify release, DN capacity, dependencies, and authorization.
ALTER TABLE `DATABASE_NAME_VALUE`.`TABLE_NAME_VALUE`
    MODIFY COLUMN `COLUMN_NAME_VALUE` SOURCE_TYPE_VALUE;
```

Inspect every GSI/clustered index: an index covering the target can block reversal, while a non-clustered GSI that does not cover it is allowed in the supported combination. Never drop all GSIs automatically. Recheck CCI and other constraints, preserve supported column attributes, reserve space for returned payloads, and validate separately. The default reverse-MCE template contains no `MCE_PAUSE_*` hint. Add pause hints only when the customer chooses the optional controlled-rollout form, and include the same complete control handoff.

## 6. Completion and Benefit Acceptance

Use `SHOW CREATE TABLE` before and after MCE as the default customer-visible schema acceptance. Confirm that the logical column has the expected type and original comment and that the completed definition contains `EXTERNALIZE`:

```sql
USE `DATABASE_NAME_VALUE`;
SHOW CREATE TABLE `DATABASE_NAME_VALUE`.`TABLE_NAME_VALUE`;
```

Keep job-state observation in the DDL-control steps and validate representative business reads/writes separately. The default customer-facing schema acceptance block contains the before-and-after `SHOW CREATE TABLE` results. Expected column attributes must come from the frozen source contract, never from prose or an example.

Require a completed job, expected logical externalized DDL, successful backfill/checking, and business correctness/traffic/downstream acceptance. If task or cleanup details require privileged access, have support confirm them. A completed job alone does not prove application compatibility.

Compare the same templates and representative traffic with the baseline, including sample counts, QPS, P50/P95/P99, errors/timeouts, returned rows/bytes, resources, and downstream progress. Bounded correctness samples should include existing and newly updated rows, NULL/empty values, business-critical expressions, and actual client bindings. Do not expose payload contents or captured literal parameters in reports. Customer-visible example SQL must use named placeholders such as `ROW_ID_VALUE`, `USER_ID_VALUE`, and `SESSION_ID_VALUE`.

Separate these outcomes:

- Successful migration and business acceptance.
- Observed DN physical-space change, sampled at comparable scope after any approved reclamation work.
- Actual OSS occupancy and requests/traffic, cache/staging overhead, and retained backups.
- Provisioned-capacity or billing changes, which may require a separate scaling decision.

External-column `*_WRITTEN` counters are cumulative writes, not current OSS occupancy. Estimated table bytes, compression ratio, or a completed job cannot prove disk-space or bill savings. Do not automatically run OPTIMIZE, shrink nodes, purge objects, or change backups to demonstrate a benefit.

## Plan Consistency Check

Before sending a customer plan, verify all seven items mechanically:

1. Every database/table/column/type/comment and numeric value is present in the current evidence record, or is visibly marked as a token/to be confirmed.
2. Forward SQL, completion expectations, cancellation verification, and reverse SQL all use the same source column contract. An empty source comment stays empty in every expected result.
3. “Measured” payload values come from bounded target-column measurements; estimates stay labeled as estimates with their formula.
4. Observation windows and stop limits come from the customer's baseline/SLO; missing values say “待业务确认”.
5. The default reverse-MCE block contains no forward `MCE_PAUSE_*` hint, and the cancellation section names only statuses actually observed from the target job.
6. No public case-study figure, similar-table value, or example token is presented as a target-instance result.
7. Every emitted SQL statement has all required tokens resolved from the current source record. Otherwise it is labeled as a non-executable conditional template and the missing inputs are listed beside it.

If any item fails, fix the inconsistency or downgrade the plan to a conditional template before sending it.

## Customer Plan Template

> **已确认**：实例、当前可见版本原值与来源、目标表/列、当前结构、数据和流量证据。
>
> **推测与待验证**：预期收益、读路径变化、语义或链路风险及证据缺口。
>
> **版本信息**：当前可见版本原值和来源；最低产品版本 **2.6.0_5.4.21-20260830**；已核实的最新推荐版本。三项并列展示，不替用户给出满足与否的结论。最低版本已包含双暂停能力。
>
> **官方文档**：[什么是低成本上下文存储（外列）](https://help.aliyun.com/zh/polardb/polardb-for-xscale/what-is-external-column)，用于了解产品原理和公开边界；当前实例是否适合仍以本次结构、数据和流量证据为准。
>
> **试点对象**：MCE 按目标列覆盖整个逻辑表；需要小范围试点时，选择独立逻辑表或测试实例。
>
> **列属性合同**：逐项列出本次采集到的列名、精确类型、注释原值或空、NULL/default、字符集/排序规则和依赖；只增加 `EXTERNALIZE`，完成、取消和反向方案都引用同一份合同。
>
> **可选的双暂停**：普通 MCE 可以直接执行到完成；业务需要分阶段观察时，可增加双暂停，让正常业务流量在最终切换前进入真实外列读取路径，观察日常查询 RT、错误率和兼容性，同时保留可立即发起回退的窗口；确认稳定后再完成切换。
>
> **变更步骤**：默认路径为基线 → 独立逻辑表/测试实例试点（如有）→ 提交普通 MCE → 等待完成 → `SHOW CREATE TABLE` 结构验收 → 代表性业务读写验证。业务选择可控观察方案时，使用第一暂停验收 → 第二暂停业务观察 → 最终放行 → 完成后复核。
>
> **SQL**：目标结构对应的完整语句、确切 job ID 的查询与继续/取消模板；标明执行授权范围。
>
> **验收与停止条件**：默认用变更前后的 `SHOW CREATE TABLE` 做结构验收，并单独完成任务状态和代表性业务读写验证；使用双暂停时，各阶段的指标、观察覆盖和来自业务基线/SLO 的停止条件缺失则标为待业务确认，并说明第二次继续后的不可取消边界与后续恢复安排。

## 官方资料

- [什么是低成本上下文存储（外列）](https://help.aliyun.com/zh/polardb/polardb-for-xscale/what-is-external-column)：面向客户的产品介绍、原理、适用场景和公开边界。
- [创建和使用外列](https://help.aliyun.com/zh/polardb/polardb-for-xscale/create-and-use-external-columns)：语法和限制。
- [外列性能与使用案例](https://help.aliyun.com/zh/polardb/polardb-for-xscale/external-column-performance-and-use-cases)：限定范围内的示例，不能作为客户收益承诺。

Maintenance note: the minimum release includes both dual-pause hints, migration from a NOT NULL source, and the supported forward/reverse-MCE index combinations. When source behavior and a public guide differ on another capability, verify the customer's release and state the uncertainty; do not silently choose the more permissive rule.
