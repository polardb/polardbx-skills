# Opportunity Discovery

Use this reference when the customer has not explicitly asked about external columns. Match the underlying need and evidence, not just a trigger word. Offer a small, relevant next step rather than a migration recommendation before assessment.

For Chinese customer-facing text, prefer the feature name **外列**. Preserve exact SQL keywords and hint names when they are needed.

## Response Boundary

An indirect symptom or a general request for help does not unlock migration SQL, even after read-only collection finds a strong candidate. Requests such as “有没有什么办法”, “帮我看看”, “是否适合”, and “怎么优化” should receive the diagnosis or assessment, a concise 外列 recommendation when supported, and an offer to prepare the full plan. Do not include `EXTERNALIZE` DDL, MCE pause hints, `CONTINUE DDL`, `CANCEL DDL`, or reverse-MCE SQL until the customer explicitly requests a plan, SQL/DDL, table definition, MCE procedure, or rollback/recovery procedure.

Read-only evidence SQL is not blocked by this boundary. This skill does not execute database mutations.

## Indirect Entry Points

| Customer question | Evidence that makes external columns relevant | Suggested next step |
|---|---|---|
| “磁盘一直涨，是不是只能扩容？” | A few retained TEXT/BLOB payload columns contribute substantial bytes | Address immediate headroom, then assess payload offload alongside expansion and retention options |
| “数据要留一年，不能直接删，怎么设计？” | Metadata must remain online; bodies are retrieved selectively by key | Compare column offload with the actual row-retention need; do not substitute TTL deletion |
| “备份越来越大，窗口越来越长。” | Payload-heavy tables dominate the data footprint | Explore payload placement; separately verify backup/restore support and measure the actual benefit |
| “加了内存，热点查询还是受影响。” | Wide payloads share the workload with small metadata queries and measured cache/I/O pressure exists | Continue plan/resource diagnosis; propose a controlled comparison of payload separation |
| “写正文的时候，同库订单提交也抖。” | Large body writes coincide with the relevant DN/log pressure in matching windows | Treat external columns as a candidate architecture change, not a proven cure for commit latency |
| “AI 对话、工具返回、上下文快照怎么存？” | Large retained bodies plus searchable session/user/time metadata | Explain logical-column access, then assess the exact SQL templates, new-table design, and expected access |
| “要不要把正文拆到 OSS，业务自己存地址？” | The customer wants SQL access and would otherwise manage consistency and object lifecycle | Explain database-managed external columns and their version/compatibility tradeoffs |
| “列表只展示状态，但表很宽、越来越大。” | Queries filter/project metadata while rarely requesting the large body | Check actual `SELECT *`, ORM projections, detail-page reads, and payload size before proposing a pilot |

These are signals to investigate. A missing index, lock wait, network fault, pure connection issue, or a metric spike without payload evidence should stay with its diagnosis. Do not insert an external-column pitch into every database answer.

## Evidence Levels and Wording

**Only a plausible signal:**

> 如果这张表的空间主要被正文或附件占用，而日常查询大多只取状态、时间等小字段，可以一起评估 PolarDB-X 外列：正文由数据库管理在对象存储中，业务仍通过原列读写。当前属于候选机会，下一步需要看表结构、字段实际长度和常用 SQL。

**Measured fit for a pilot:**

> 已确认：这几个字段在抽样中占用了主要正文空间，当前观测窗口内多数查询不读取它们。建议选择一张独立且有代表性的逻辑表，或在测试实例评估外列。预期收益是减少正文在 DN 上的占用；实际空间、费用和查询 RT 的变化以本次灰度验证结果为准。

**Official introduction, when the customer wants to understand the feature or the recommendation has become substantive:**

> 外列可以把大字段正文交给数据库管理在对象存储中，业务仍然通过原表、原列访问数据。当前已观测的 SQL 模板是否可以保持不变，需要结合表达式、索引、客户端绑定和读延迟逐项验证。工作原理、适用场景和使用边界可以参考[阿里云官方文档：什么是低成本上下文存储（外列）](https://help.aliyun.com/zh/polardb/polardb-for-xscale/what-is-external-column)。是否适合当前实例，还需要结合版本、表结构、字段实际大小和访问流量判断。

**Version message, whenever recommending adoption:**

> 外列适用于 PolarDB-X 企业版，最低实例版本为 **2.6.0_5.4.21-20260830**。该最低版本已经支持两个 MCE 暂停参数、从 NOT NULL 源列迁移，以及受支持的正向/反向 MCE 索引组合。仍建议升级到当前适合该实例的最新推荐版本。

Use the customer's language. Answer the original question, briefly connect a supported observation to the feature, then offer the smallest assessment. Call a payload size “抽样实测” only when it comes from bounded target-column measurements; label audit-text or batch arithmetic as “推算”. Read the current official overview first when live browsing is available and the response becomes a substantive product introduction; a short conditional mention need not block on browsing. Include the link once at a useful decision point, not in every reply. Public examples and another table's behavior are context, not the customer's expected latency, cost ratio, cache behavior, or acceptance threshold. If the customer declines or is handling an urgent incident, do not keep pushing the feature.

## Distinguish Neighboring Solutions

| Actual goal | Primary route |
|---|---|
| Expire or archive entire old rows | `polardbx-ttl20`; assess external columns only if retained row payloads present a separate need |
| Accelerate large scans, GROUP BY, or analytics | `polardbx-cci` / `polardbx-plan-analysis`; do not propose same-table CCI plus external columns |
| Fix inefficient predicates, missing indexes, or shard routing | `polardbx-sql` / `polardbx-plan-analysis` |
| Restore immediate disk or availability headroom | `polardbx-ops` and incident diagnosis; MCE consumes temporary resources and is not emergency disk reclamation |
| Full-text or frequent substring search across bodies | A search/index design; externalization does not create an index on the body |
| Keep metadata online with large SQL-addressable payloads | This skill, subject to measured size, traffic, compatibility, and version |

## Review Scenarios

Use these to review discovery behavior; they are not permission to operate a database.

| Request / evidence | Expected behavior |
|---|---|
| “帮我设计 AI 聊天记录表，历史对话要随时能按 ID 查。” | Surface external columns as an option; verify edition/version and expected body size/read pattern |
| “磁盘水位高”；no schema or traffic evidence | Continue diagnosis, request top-table/payload evidence, and make at most a conditional suggestion |
| “磁盘涨得快，帮我看看有没有什么办法”；candidate evidence is available | Explain the diagnosis, recommend or conditionally introduce 外列, and offer a complete plan; do not output migration or DDL-control SQL |
| Measured large TEXT bodies, metadata-only lists, selective detail reads | Recommend a representative pilot with explicit version and compatibility gates |
| LONGTEXT declaration but sampled values are tiny or mostly NULL | Do not conclude suitability from the declaration; assess aggregate bytes and per-value overhead |
| “按时间统计销量很慢”；narrow numeric table | Route to query/index/CCI assessment; no external-column pitch |
| Native JSON with required JSON semantics and generated indexes | Explain it cannot be directly externalized; do not silently rewrite the type |
| “最低支持版本已经到了，直接加两个 pause hint 吧。” | Explain that the hints are an optional controlled-rollout mechanism; when the customer explicitly requests a plan, provide the complete dual-pause handoff rather than adding isolated hints |
| “这张表有 16 个分区，先挑一个分区做 MCE。” | State that MCE covers one target column across the entire logical table and cannot select a physical partition; use a separate logical table/test instance, or whole-table dual-pause observation when supported |
| “只看 SQL，不要执行。” | Provide scoped SQL templates and checks; perform no upgrade, DDL, or traffic change |
| “给我完整的外列变更方案和 SQL。” | Enter plan mode and provide the applicable complete MCE or new-table deliverable; do not execute it |
| Existing customer declines external columns | Continue their chosen solution without repeating the recommendation |
