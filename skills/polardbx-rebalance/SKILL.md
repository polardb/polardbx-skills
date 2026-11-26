---
name: polardbx-rebalance
description: |
  Guide PolarDB-X Enterprise Edition DN scale-out and scale-in. Inspect CN rebalance progress, estimate remaining time, configure the maintenance window, and diagnose failed migrations or uneven data and traffic across storage nodes.
  Triggers: add or remove storage nodes, rebalance ETA, SHOW REBALANCE, empty rebalance_progress, rebalance maintenance window, DN disk or traffic skew.
  中文触发词：增加或删除 DN、存储节点扩缩容、均衡进度为空、迁移子任务、逻辑回填、数据均衡还要多久、均衡运维窗口、均衡失败、大表分区不均、DN 磁盘或流量倾斜。
metadata:
  version: "1.1.0"
---

# PolarDB-X DN scaling and rebalance

Guide a storage-node count change from capacity checks through CN migration and verification of the resulting placement.

## Scope

Use the primary instance's CN SQL endpoint for PolarDB-X 2.0 Enterprise Edition. Check the edition and build in the console or inspect `SELECT VERSION();` and `SHOW STORAGE;`. CN-only scaling, Standard Edition and DRDS 1.0 have different workflows. The partition analysis below covers AUTO databases. Check `SHOW CREATE DATABASE db_name;` before applying it. Legacy sharding topology needs a separate analysis.

Before a cloud console node-count order, read the **full instance product version** from the console and compare it within its release series. The CN version from SQL alone cannot establish order eligibility. [Cloud node change requirements](https://help.aliyun.com/zh/polardb/polardb-for-xscale/add-or-remove-nodes)

| Product series | Minimum full instance version for adding or removing nodes |
|---|---|
| 2.4.0 | `polardb-2.4.0_5.4.19-20250923_xcluster5.4.20` |
| 2.5.0 | `polardb-2.5.0_5.4.20-20251022_xcluster8.4.20-20250908` |

If the instance falls below its series minimum, report the required build before proceeding to ordering. For an unlisted series, verify support in the current product documentation. The separate `5.4.18-17152226` requirement below applies to configuring the rebalance window.

## Core workflow

1. Choose the row below that matches the question. Answer general how-to questions directly. For a live diagnosis use the supplied results or an authorized CN connection. If a sample is missing, give the smallest read-only query that resolves the question.
2. Follow the linked procedure. For an existing change, correlate samples with its cloud task, CN plan or DDL attempt as appropriate. Restrict a progress or failure investigation to reads.
3. Report the observation and its scope. For a requested topology change, finish with the [verification checks](playbooks/dn-scaling.md#verify-the-requested-topology).

| Operator question | Start with | Follow-up |
|---|---|---|
| How do I add or remove DNs? | Region, instance product version, current and target writable DN counts | [Check capacity, locality and transactions over 15 seconds](playbooks/dn-scaling.md#before-submitting-a-change) to choose the change time. Present region, instance, before/after DN counts and billing impact to the user. For shrink, disclose historical backup-set invalidation. Submit only after the user explicitly confirms that order. The same confirmation applies to the optional `polardbx-ops` CLI path. |
| How far has migration progressed? | Existing job ID or start time and [CN progress](#read-only-progress-and-remaining-time) | A missing physical row leads to the backfill-mode check. A request for the exact running step leads to the [business-schema scheduler](#which-migration-task-is-running-in-the-target-database). |
| How do I avoid peak hours? | Current [rebalance window](#reduce-business-impact-with-a-maintenance-window) and intended off-peak interval | Explain the pause/resume effect. Apply the proposed hours only for a requested configuration change. |
| Why did it pause, fail or never start? | [Current DDL and recent results](#a-task-fails-stalls-or-never-starts), affected schema and incident time | Match the exact error to lag, a competing DDL, the window or a cutover wait. |
| Why is one DN still full or busy? | Target DN if known, visible schemas and [per-DN distribution](references/skew-analysis.md) | Rank contributing objects and compare space, leaf placement and recent read/write deltas for the same object. |

## Quick reference

### Read-only progress and remaining time

```sql
USE polardbx;
SELECT NOW() AS sampled_at;
SHOW DDL;
SELECT * FROM information_schema.rebalance_progress;
```

Identify the target DDL by job ID, schema, statement and start time. Rows belonging only to another job count as an empty progress view for this job.

If a query returns an unknown-view or access error, capture the error and CN build. Use the available DDL, rebalance or console observations. A query error gives no evidence about whether a task is running.

#### SHOW DDL lists the rebalance but its progress row is missing

First check whether physical backfill is enabled. Keep the hint attached to the statement in the SQL client.

```sql
/*+TDDL:SHOW_ALL_PARAMS=true*/
SHOW VARIABLES LIKE 'physical_backfill_enable';
```

- **False:** physical copying is disabled. Follow the logical row backfill with the read-only command below. Logical backfill usually takes longer for comparable data volumes. An empty physical progress view is expected on this path.
- **True:** the setting permits physical copying. The actual path also depends on storage and connection capabilities, and the view needs reportable physical tasks. Run the same command below. Use row counters if returned, or physical stages if present. If both reads are empty, check the DDL state, window and results.
- **Missing value or query error:** retain the error and CN build, check that the client sent the hint, and try the read-only progress command. Leave the mode unknown until the output identifies it. A current parameter value may also differ from the configuration used when an older job began.

```sql
SELECT NOW() AS sampled_at;
SHOW REBALANCE;
```

**Logical output.** Use `SHOW REBALANCE` to identify logical backfill. Some CN builds sum rows and speed across jobs and display a single job ID. Even a matching ID in that summary cannot establish the target job's speed. For a logical ETA, substitute the current DDL attempt's ID and sample this query twice during active execution:

```sql
SELECT NOW() AS sampled_at, ddl_job_id, SUM(finished_rows) AS finished_rows,
       MAX(approximate_total_rows) AS estimated_job_rows
FROM information_schema.rebalance_backfill
WHERE ddl_job_id = 123456789
GROUP BY ddl_job_id;
```

Each backfill contributes its own completed rows and repeats the job-level total. Compare samples with a stable estimated total and the same attempt. Divide the remaining estimated rows by the observed increase in finished rows per second. If the view is unavailable, yields no target row, or the total is missing, zero or below the finished count, report the available progress and withhold a numeric ETA. For a changing task set, inspect [per-backfill details](playbooks/dn-scaling.md#while-the-console-order-is-running).

For example, an increase from 1,200,000 to 1,500,000 finished rows in five minutes gives 1,000 rows/s. For an estimated 3,000,000 rows, about 25 active minutes of backfill remain. A flat or falling counter, revised total or new job ID calls for fresh samples. Report the sampling interval and exclude validation and cutover from this estimate.

#### Physical progress rows are present

Match `JOB_ID`, `TABLE_SCHEMA` and `STAGE` across timestamped samples. Read `STATE`, `PROGRESS` (0–100), `FINISHED_TASK`, `TOTAL_TASK`, `RUNNING_TASK`, `NOTSTARTED_TASK`, `FAILED_TASK` and `INFO`. `DATA_COPY` reports copied volume against an estimated total. `DATA_IMPORT` and `DATA_VALIDATION` track finished tasks, whose sizes can differ. Report stages separately. Their percentages have different denominators and may advance concurrently.

- For an advancing `DATA_COPY` row, `INFO` can report estimated size, finished MB and average MB/s. Prefer two or more in-window samples with stable totals. Compute recent speed as the change in finished MB divided by elapsed seconds. Remaining active seconds ≈ (estimated MB − latest finished MB) / recent MB/s. A single positive reported speed supports a rough estimate if labeled as a historical average.
- Example: from 01:00 to 01:10, copied MB rose from 20,000 to 26,000 of 50,000. At 10 MB/s, copying has about 40 active minutes left. Import, validation, cutover and console finalization can still take time. If the window closes in 20 minutes, report about 20 further active minutes in the next window, assuming the same rate and no repeated work.
- Without byte counters, two advancing percentages for the same stage and stable scope give a rough active-time estimate: `(100 − p2) × elapsed / (p2 − p1)`. For task-based stages, state the equal-duration assumption. With no movement, a retry/reset, changing totals, a closed window or implausible counters, withhold the ETA and identify the next comparable sample. Never average stage percentages into a job ETA.
- Once copying reaches 100%, inspect import and validation task counts, then check the DDL result and the cloud scaling task. If the job has disappeared from both active commands, use plan history and results to distinguish completion, retry and rollback.

#### Which migration task is running in the target database?

Switch the same CN session to the business database whose data is moving. The scheduler uses the session's current schema even though the view is in `information_schema`. Replace `app_db` with the actual database name. Repeat for each affected database when a rebalance spans several schemas.

```sql
USE `app_db`;
SELECT * FROM information_schema.ddl_scheduler WHERE task_state = 'active';
```

Use `JOB_ID` and `DDL_STMT` to associate rows with the migration when other DDL is running. Read `TASK_NAME` and `TASK_INFO` for the operation, and `TASK_ID`, `EXECUTION_TIME` and `NODE_IP` to follow it across samples. A long-running task can still be making progress: compare the same interval with copied MB or finished rows. An empty result means no active task was visible in that schema at sampling time. Check the selected schema, current DDL state and maintenance window before drawing a conclusion.

### Reduce business impact with a maintenance window

For cloud Enterprise builds **5.4.18-17152226 and later**, choose off-peak hours in the instance scheduler's time zone. The console path is **instance → Configuration and Management → Parameter Settings → compute-layer parameters**. Read the switch and both endpoints before changing them, diagnosing a pause or projecting a clock-time ETA:

```sql
/*+TDDL:SHOW_ALL_PARAMS=true*/
SHOW VARIABLES LIKE 'REBALANCE_MAINTENANCE_%';
```

If `REBALANCE_MAINTENANCE_ENABLE` is `false`, CN bypasses the time restriction. If its value is missing, report enforcement as unknown. In either case, report active-time estimates without adding a scheduled pause. With the switch confirmed `true`, an authorized CN administrator can set the two endpoints together. This example allows seven hours overnight. Rerun the hinted read to verify the switch and both times. To restore the earlier hours, apply the recorded endpoints and verify again.

```sql
SET GLOBAL REBALANCE_MAINTENANCE_TIME_START = '23:00',
    GLOBAL REBALANCE_MAINTENANCE_TIME_END = '06:00';
```

Use 24-hour `HH:MM`. Start before end selects a same-day window. Start after end spans midnight. Equal endpoints allow continuous execution (defaults are both `00:00`). The settings take effect immediately. An unfinished rebalance outside the new window pauses and resumes in the next one. Size the window to exceed the duration of a subtask: short windows can force repeated work. Alibaba Cloud generally recommends more than five hours. [Maintenance window settings](https://help.aliyun.com/zh/polardb/polardb-for-xscale/scaling-data-balancing-o-m-window-settings)

### A task fails, stalls or never starts

```sql
SHOW STORAGE;
/*+TDDL:SHOW_ALL_PARAMS=true*/
SHOW VARIABLES LIKE 'PHYSICAL_BACKFILL_MAX_SLAVE_LATENCY';
USE polardbx;
SHOW FULL DDL;
SHOW DDL RESULT;
```

1. **Replica lag.** For a `Seconds_Behind_Master` submission error, CN compares the maximum reported lag across the instance with `PHYSICAL_BACKFILL_MAX_SLAVE_LATENCY`. Inspect every storage node reporting `DELAY` (seconds), including DNs outside the migration pair. Compare the incident-time maximum with the threshold effective at submission. Use per-node lag history and parameter change history if today's readings differ, and record the node ID, time, lag and threshold. Missing lag is unknown.
2. **Competing DDL.** Check current DDL in both `polardbx` and the affected user schema. Correlate active, queued or previously paused jobs by ID, object/table group, time and any resource-conflict message. An old unfinished DDL may still hold a resource. A completed historical row alone does not identify a blocker. Record the owning job and conflict before proposing recovery.
3. **Maintenance pause.** Confirm the switch is enabled and the endpoints differ before attributing a pause to the window. Compare scheduler-local time with the configured interval and check progress after the next opening. A pause inside the window needs the DDL state and error text. If identical work restarts every night, compare the longest subtask with the window length.
4. **Failure detail.** In `polardbx`, match the rebalance `JOB_ID` in `SHOW DDL RESULT` and preserve `RESULT_TYPE` and `RESULT_CONTENT`. Check the affected schema for child-job errors as needed. If submission failed before a DDL existed, capture the console or submitter error. Where supported, this read-only plan history can link a plan to its latest job attempt:

   ```sql
   SELECT plan_id, job_id, table_schema, state, retry_count, result, gmt_modified
   FROM information_schema.ddl_plan
   WHERE ddl_type = 'REBALANCE'
   ORDER BY gmt_modified DESC LIMIT 20;
   ```

   The latest 20 rows are a discovery sample. For an older incident, filter by the known `plan_id` or the incident's time range before applying the limit.

5. **Other blockers.** Check target disk headroom and storage-pool membership against the actual error. If copying finished and cutover is waiting, [inspect long transactions in the affected schema](playbooks/dn-scaling.md#check-a-suspected-cutover-wait). Preserve the observed lock or resource conflict before proposing recovery. [DDL states](https://help.aliyun.com/zh/polardb/polardb-for-xscale/show-ddl) · [DDL results](https://help.aliyun.com/zh/polardb/polardb-for-xscale/show-ddl-result)

### DNs remain uneven

Start with the alarmed DN's top space or traffic contributors, or compare all DNs if no target is named. Use `information_schema.table_detail` to group by schema, logical table, index and DN. Keep the base table and each GSI separate. Rank by allocated bytes (`DATA_LENGTH + INDEX_LENGTH + DATA_FREE`) and measure reads and writes separately. Use the queries in the reference for the overview and partition drill-down.

For each large partitioned object, let **P** be its physical leaf partition count and **D** its eligible writable DN count after scaling. Resolve table-group, partition and storage-pool locality first. Count each DN once, exclude metadata nodes, followers and retiring nodes, and include eligible DNs with zero leaves. During a drain, show partitions still on the departing DN separately and include them in the target allocation projection. Evaluate independently any subsets of leaves with different eligible DN sets.

- With equally sized leaves and equally capable DNs, the closest count split assigns `floor(P/D)` to each DN plus one extra to `P mod D` DNs. For 10 leaves on 3 DNs, 4/3/3 is expected. For 12 leaves, 6/6/0 warrants a placement check if all three DNs are eligible. If P < D, some DNs must be empty for that object. Divisibility permits equal counts but guarantees neither equal bytes nor equal traffic.
- Compare per-DN leaf counts, bytes, read and write deltas. Counts and bytes skewing together suggest placement; balanced counts with a few very large leaves point to the key or partition boundaries. Balanced bytes with concentrated recent reads or writes warrant a hot-key or SQL investigation. Review the largest absolute contributors before recommending partition moves or repartitioning.
- One occupied DN can mean a single table, a locality-bound partitioned table or too few partitions. Verify table DDL and locality. Treat broadcast replicas separately. After HA, restart or migration, historical row counters may reset or move. Use stable-placement interval deltas and DN TPS/IO plus slow SQL to validate traffic findings.

## Reporting the result

For an incident or ETA request, answer in the operator's language. Fill only the relevant lines. Quote the matched job's error when reporting a failure. If an ETA is unavailable, name the missing sample or condition that would make it possible.

```text
任务与状态：{库、任务号、采样时间、当前阶段和状态}
进度与估时：{两次采样的行数或 MB、速率、剩余有效执行时间、窗口对完成时刻的影响}
故障判断：{对应任务的错误原文、同一时段的佐证、仍待核实的原因}
下一步：{要复查的任务、时间或验收条件}
```

## References

| Reference | Use |
|---|---|
| [references/skew-analysis.md](references/skew-analysis.md) | Read-only queries for instance-wide or single-DN ranking, per-object placement, traffic deltas and partition-level evidence. |

## Playbooks

| Playbook | Use |
|---|---|
| [playbooks/dn-scaling.md](playbooks/dn-scaling.md) | Capacity and locality checks for expansion and shrink, per-job logical backfill sampling, window-aware ETA, failure triage and completion evidence. |
