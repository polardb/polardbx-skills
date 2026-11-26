# Diagnosing space and traffic skew after DN scaling

Use a CN connection to the primary instance. Run the relevant queries sequentially. On large instances, start with the affected schema. The examples use `app_db`, `orders` and `dn_a` as values to replace. For a whole-instance survey remove the schema predicate in the first two queries. State which schemas were visible to the account. A top-N result bounds output but can still require collecting metadata across many physical tables.

## 1. Compare DNs, then identify contributing tables

Take a DN baseline and record the collection time. Compare table allocation to the console's actual disk used/free and capacity per node. Logs, temporary files and other schemas can account for a gap. For a CPU alert, check slow SQL, CPU, TPS and read/write IOPS over the alert interval.

```sql
SHOW STORAGE;
SELECT NOW() AS sampled_at;
SELECT storage_inst_id, COUNT(*) AS physical_leaves,
       SUM(data_length + index_length + data_free) AS allocated_bytes,
       SUM(rows_read) AS read_rows,
       SUM(rows_inserted + rows_updated + rows_deleted) AS written_rows
FROM information_schema.table_detail
WHERE table_schema = 'app_db'
GROUP BY storage_inst_id
ORDER BY allocated_bytes DESC;
```

For a global survey, use the query below to find the 20 largest **object and DN pairs**. One object can occupy several rows. For a DN alarm, add `AND storage_inst_id = 'dn_a'` alongside the schema predicate to rank local contributors. Divide the object's bytes on the DN by that DN's total from the first query for the same schemas. To answer how concentrated the object itself is, divide by its total across all DNs from step 2. For example, an object with 60 GiB on a DN holding 300 GiB of visible table data accounts for 20% of that DN. If the object totals 80 GiB across DNs, that same DN holds 75% of the object.

For a traffic alarm, take two snapshots of the same candidate set, including active traffic-heavy objects regardless of their size. Rank reads and writes by interval deltas. For discovery, order by `read_rows` or `written_rows` to find candidates outside the disk top 20.

```sql
SELECT table_schema, table_name, index_name, storage_inst_id,
       COUNT(*) AS physical_leaves,
       SUM(data_length + index_length + data_free) AS allocated_bytes,
       SUM(rows_read) AS read_rows,
       SUM(rows_inserted + rows_updated + rows_deleted) AS written_rows
FROM information_schema.table_detail
WHERE table_schema = 'app_db'
GROUP BY table_schema, table_name, index_name, storage_inst_id
ORDER BY allocated_bytes DESC
LIMIT 20;
```

## 2. Measure each candidate across all eligible DNs

Remove any target-DN filter for this comparison. Inspect object type and placement restrictions in the user schema. If locality names a pool, resolve its member DNs. Use console topology if the pool view is unavailable.

```sql
USE app_db;
SHOW CREATE TABLE orders;
SHOW LOCALITY;
SELECT name, dn_id_list, undeletable_dn_id
FROM information_schema.storage_pool_info;
```

```sql
SELECT index_name, table_group_name, storage_inst_id,
       COUNT(*) AS leaf_count,
       SUM(data_length + index_length + data_free) AS allocated_bytes,
       SUM(rows_read) AS read_rows,
       SUM(rows_inserted + rows_updated + rows_deleted) AS written_rows
FROM information_schema.table_detail
WHERE table_schema = 'app_db' AND table_name = 'orders'
GROUP BY index_name, table_group_name, storage_inst_id
ORDER BY index_name, storage_inst_id;
```

An empty index name identifies the base table. Analyze each GSI against its own table group and locality. One returned row in `TABLE_DETAIL` represents one physical leaf, including a subpartition where defined. The count of occupied DNs answers a different question. Record the observed placement and the eligible target DN list side by side. For confirmed complete metadata, fill missing eligible DNs with zero leaves and zero bytes. Preserve missing counter samples as unknown unless absence of the object on that DN is established.

For each object and placement scope, compute population CV as `100 × STDDEV_POP(per_DN_value) / AVG(per_DN_value)` for counts, bytes, read deltas and write deltas. A zero mean gives no CV. Compare the **same eligible DNs** and show raw values alongside CV. For example, eight evenly sized leaves on two eligible DNs at 4/4 have a count CV of 0%. After expansion to three eligible DNs, 4/4/0 has a count CV of about 71%, and the closest equal-count placement is 3/3/2. During a move, mark this as an interim observation. Unequal DN capacities or partition sizes can justify a different placement.

## 3. Identify the partitions responsible

Use the result to compare top byte, read and write contributors. For a precise live-traffic ranking, capture all leaves for the selected object twice by omitting `LIMIT 20`. Match samples by schema, table, index, partition, subpartition, physical table and DN. Rank positive deltas over the same interval. Exclude moved or replaced leaves and intervals crossing HA, restart or counter resets.

```sql
SELECT index_name, partition_name, subpartition_name, physical_table,
       storage_inst_id, data_length + index_length + data_free AS allocated_bytes,
       rows_read, rows_inserted + rows_updated + rows_deleted AS written_rows
FROM information_schema.table_detail
WHERE table_schema = 'app_db' AND table_name = 'orders'
ORDER BY allocated_bytes DESC
LIMIT 20;
```

| Evidence | Interpretation and next action |
|---|---|
| Largest objects have similar bytes per leaf, but some eligible DNs have excess leaves | Compare actual counts with the achievable split and the current migration stage. Verify placement again after the job finishes. |
| Counts match the achievable split, but a few leaves dominate bytes | Inspect key distribution and range/list boundaries. Evaluate a targeted split or repartition for those objects. |
| One DN owns the object | Check DDL for single, broadcast or partitioned layout and resolve effective locality. Many single-DN objects may indicate pool-level placement. Assess capacity and table assignment within those pools. |
| GSI accounts for the imbalance | Inspect that index's partition key, locality and usage independently of the base table. |
| Recent traffic is concentrated despite balanced bytes | Identify the busiest leaves and SQL/key values in the same interval. TPS and IOPS confirm DN pressure but cannot identify a hot table by themselves. |
| Disk or CPU alert persists while object totals look balanced | Compare non-table disk use, disk capacity, slow SQL and workload per DN. If counters changed across migration, collect a fresh stable interval before attributing traffic. |

Use only the lines relevant to the request in a Chinese operator summary:

```text
观测范围：{实例、库、采样时段、告警节点或全局}
均衡任务：{任务号、阶段、已完成量、预计剩余运行时间及估算依据}
主要贡献对象：{库表、主表或索引、占目标节点容量或流量的比例}
分布证据：{物理分区数、可用节点数、各节点实际分区数和字节数、同期读写增量}
判断与复核：{根因、待验证项、下一次采样或变更后的验收条件}
```
