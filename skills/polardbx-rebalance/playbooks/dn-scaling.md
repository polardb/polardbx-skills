# Operating a DN count change

Use the section that matches the operator's question. The SQL in this playbook is read-only. Replace example schema names, storage IDs and job IDs with observed values.

## Before submitting a change

Verify the console's full product version against the [node-count requirements for its release series](../SKILL.md#scope).

Record the scaling direction, current and target writable DN IDs, eligible storage pools, and the intended window in scheduler-local time. Capture `SHOW STORAGE;` and the console's **per-DN** free disk, CPU, IOPS, replica lag and application latency during a representative business peak. Save the sample time so that the same metrics can be compared after migration.

| Decision | Expansion | Shrink |
|---|---|---|
| Which objects can move? | Resolve the largest tables' and GSIs' locality against the new DNs. Count physical leaves. A four-leaf table on six eligible DNs can occupy at most four of them. | Identify the leaves on each retiring DN. Verify that each restricted table group or partition has an eligible destination. Check `DELETABLE` and any pool's `UNDELETABLE_DN_ID` for the proposed target. |
| Is there enough capacity? | Check whether a new DN can accept the largest eligible leaf and whether moving it addresses the observed disk or traffic imbalance. | Estimate incoming bytes **per surviving destination**. For each, subtract planned incoming allocation, temporary copy space and expected growth from current free disk. Compare the projected free space with the instance's operational reserve. If destinations are unknown, state that only an aggregate lower bound is available. |
| Can the workload fit? | Compare per-DN load and slow SQL. A hot key confined to one leaf can remain hot after adding a DN. | For equally sized DNs, four-to-three shrink at unchanged throughput increases mean load per survivor by about one third. Check the busiest eligible survivor and observed peak headroom. |

To inventory the largest objects on a retiring DN, run the following against each affected AUTO schema. It returns the top contributors within the visible schema. For a capacity total, use the per-DN aggregate in the skew reference.

```sql
SELECT table_schema, table_group_name, table_name, index_name,
       COUNT(*) AS leaves_to_move,
       SUM(data_length + index_length + data_free) AS allocated_bytes
FROM information_schema.table_detail
WHERE table_schema = 'app_db' AND storage_inst_id = 'retiring_dn'
GROUP BY table_schema, table_group_name, table_name, index_name
ORDER BY allocated_bytes DESC LIMIT 20;
```

For example, if a retiring DN holds 240 GiB in one pool and the three surviving DNs each have 100 GiB free, the pool has 60 GiB aggregate spare before temporary space and growth. A single 120 GiB leaf still exceeds every destination's free space. Resolve that placement constraint before relying on the pool total.

Before ordering, check each affected business schema for transactions older than 15 seconds. Metadata cutover during either expansion or shrink can interrupt those transactions. On builds exposing `POLARDBX_TRX`, run:

```sql
USE `app_db`;
SELECT trx_id, process_id, start_time,
       ROUND(duration_time / 1000000, 1) AS duration_seconds
FROM information_schema.polardbx_trx
WHERE `schema` = DATABASE() AND duration_time > 15000000
ORDER BY duration_time DESC LIMIT 10;
```

If long transactions are present, coordinate with the workload owner and select a slot after they finish. Check recurring batch or export schedules even if this snapshot is empty. If the view is unavailable, use console transaction diagnostics and disclose any remaining uncertainty before choosing the slot.

In the console select **storage nodes** and prepare the order preview. Show the user the region, instance ID, current → target writable DN counts, planned time and billing impact shown on the order. For scale-in, disclose that historical backup sets will become invalid and plan a fresh backup after completion. Wait for explicit confirmation of these details before submitting the order. Record the returned task or order ID. The change triggers rebalance automatically. If an order already exists or submission timed out, look up its state before considering another submission. [Cloud node change procedure](https://help.aliyun.com/zh/polardb/polardb-for-xscale/add-or-remove-nodes)

## While the console order is running

Keep the cloud task ID, CN `PLAN_ID` and DDL `JOB_ID` in separate fields. The console task includes provisioning or removal and finalization. One CN plan can acquire a new DDL job ID after a retry. Record a new baseline when that happens. If an already running order has no CN job yet, check its console phase and any submission error before attributing elapsed time to data copying.

When `SHOW DDL` has the job but the physical progress view is empty, follow the parameter check and `SHOW REBALANCE` branch in the skill entrypoint. Always use its job-filtered aggregate for a logical ETA. To see which tasks contributed to that aggregate, sample the details for the same job:

```sql
SELECT NOW() AS sampled_at, ddl_job_id, backfill_id, table_schema, status,
       finished_rows, approximate_total_rows,
       `CURRENT_SPEED(ROWS/SEC)` AS current_rows_per_second
FROM information_schema.rebalance_backfill
WHERE ddl_job_id = 123456789
ORDER BY backfill_id;
```

Compare samples by `DDL_JOB_ID` and `BACKFILL_ID`. Each detail row carries completed rows for that backfill and may repeat the **job-wide** estimated total. Never sum `APPROXIMATE_TOTAL_ROWS` across these rows. For a stable attempt, increases in per-backfill finished rows show which work is advancing even when the displayed instantaneous rate is zero. If the task set or attempt changes, use a fresh baseline. Keep the summary and detail series separate because the summary can include completed work from previous attempts.

### Converting an active-time estimate to a clock time

For either row-based or byte-based progress, project only the measured phase. Check the maintenance switch and endpoints first. With enforcement confirmed and distinct endpoints, consume the active time before close and carry the remainder into subsequent openings. A disabled switch or equal endpoints allows continuous execution. With unknown enforcement, give active time only. State the scheduler time zone, the rate assumption and whether work may repeat at the boundary.

Example: the daily window is 23:00–06:00. At 05:40 a logical backfill has 90,000,000 estimated rows and 54,000,000 finished. At a recent 10,000 rows/s, 60 active minutes remain. Twenty fit before 06:00 and forty resume at 23:00, giving approximately **23:40 that day for backfill** if the rate holds and work is retained. Validate the estimate against the first advancing sample after reopening.

## If progress disappears or stops advancing

| Observation | Evidence to collect | Interpretation and next action |
|---|---|---|
| `SHOW REBALANCE` has row counters and the physical view is empty | Two samples from `information_schema.rebalance_backfill` filtered to the target DDL job ID | Increasing finished rows for that attempt show active logical backfill. Use its row delta and one job-wide estimated total for the conditional ETA. |
| A current DDL exists but neither command returns counters | Switch to the migrating business schema and inspect [active scheduler tasks](../SKILL.md#which-migration-task-is-running-in-the-target-database). Compare the task details with `SHOW FULL DDL`, window parameters and the latest DDL result. | A queued job may have no backfill task yet. A running job may be before copy or in finalization. Check for a conflicting job or error when the state persists inside an open window. |
| Replication delay was reported at submission | Compare all nodes with lag data in `SHOW STORAGE` and the console lag history with the effective `PHYSICAL_BACKFILL_MAX_SLAVE_LATENCY` at submission | A third DN can supply the instance-wide maximum. Attribute the failure to the reported maximum exceeding the threshold at the error time. |
| A previous DDL appears in the history | Compare its ID, schema, object, state and resource-conflict message with the current DDL and submission error | An unfinished holder on the same resource supports a blocker. A finished DDL on another table provides no such evidence. |
| The same plan has a new job ID or increasing retry count | Record the old and new IDs, window boundaries, and `SHOW DDL RESULT` under `USE polardbx` for the failed attempt | Preserve the original error. Track the latest attempt and use a new rate sample. A rollback result describes the individual attempt. |
| The job repeatedly stops near the end of the window | Compare successive days' opening and closing samples, durations of the longest subtasks and work retained on restart | If the same work repeats, propose a longer off-peak interval that fits it. If it stops well inside the window, use the DDL result, storage health and available disk to investigate. |

### Check a suspected cutover wait

If copying is complete but cutover appears to be waiting, repeat the [pre-order transaction query](#before-submitting-a-change) in the affected business schema. Match the transaction's timing and the migration's object with the observed lock wait or DDL error before naming a blocker. The duration filter alone establishes only that a transaction was open.

## Verify the requested topology

For expansion, compare the actual writable DN IDs with the target and re-run the skew reference on large movable objects. Explain a new DN with zero leaves using eligibility and leaf counts. For shrink, run the following in every affected AUTO schema and check that the retired DN has also left `SHOW STORAGE`. Take samples after topology convergence with an account that can see the objects.

```sql
SELECT table_group_name, COUNT(*) AS remaining_leaves
FROM information_schema.table_detail
WHERE table_schema = 'app_db' AND storage_inst_id = 'retiring_dn'
GROUP BY table_group_name;
```

No rows here means no visible leaves on that DN in the queried schema. Verify the console task outcome, service availability, surviving DNs' free disk and peak load before reporting the shrink complete. Compare application latency, DN CPU/IO and replica lag with the pre-change baseline. After DN removal, Alibaba Cloud advises taking a fresh backup because historical backup sets become invalid. [Cloud node change procedure](https://help.aliyun.com/zh/polardb/polardb-for-xscale/add-or-remove-nodes)

Example operator update for a logical migration:

> 均衡任务仍在运行。物理回填参数为 false，SHOW REBALANCE 显示正在逻辑回填。按目标任务号汇总回填明细，最近 5 分钟完成 30 万行，预计还剩 150 万行。按当前约 1,000 行/秒计算，回填还需约 25 分钟。后续校验和实例变更收尾时间需另看任务状态。
