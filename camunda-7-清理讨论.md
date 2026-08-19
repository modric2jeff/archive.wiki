<html>
<body>
<!--StartFragment--><html><head></head><body><p>有。针对 <strong>Camunda 7.23 + Spring Boot + PostgreSQL</strong>，官方和社区的共识并不是“定期执行一段 SQL 把 <code inline="">ACT_HI_*</code> 删除掉”，而是：</p><blockquote><p><strong>History Level 控制“产生多少历史” → TTL 控制“保留多久” → History Cleanup Job 在 Batch Window 内异步清理 → 监控 Cleanup Job 和 Cleanable Report → 对高负载数据库再考虑分区/归档。</strong></p></blockquote><p>Camunda 官方从 7.7 开始就提供了自动 History Cleanup，用来避免历史库无限增长；它由 Job Executor 后台运行，可以配置 TTL、清理窗口和 batch size。(<a href="https://camunda.com/blog/2017/05/camunda-bpm-770-released/?utm_source=chatgpt.com" title="Camunda BPM 7.7.0 Released | Camunda">Camunda</a>)</p><p>下面结合你们的场景给一个比较完整的最佳实践。</p><hr><h1>一、官方推荐的核心模型</h1><p>Camunda 7.23 的 History Cleanup 是一个<strong>引擎级的生命周期管理机制</strong>。</p><p>清理什么，由这些 TTL 决定：</p><ul><li><p>Process Definition 的 <code inline="">historyTimeToLive</code></p></li><li><p>Decision Definition 的 <code inline="">historyTimeToLive</code></p></li><li><p>Case Definition 的 <code inline="">historyTimeToLive</code></p></li><li><p>Batch Operation 的历史 TTL 等</p></li></ul><p>Camunda 7.23 <code inline="">HistoryService.cleanUpHistoryAsync()</code> 的官方定义明确说明，Cleanup 会依据这些 TTL 来删除已结束流程及其关联历史数据。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/HistoryService.html?utm_source=chatgpt.com" title="HistoryService (Camunda Platform Javadocs 7.23.16-ee)">Camunda 7 文档</a>)</p><p>因此推荐模型是：</p><pre><code class="language-text">                History Level
                     ↓
          决定产生哪些历史数据
                     ↓
             History Time To Live
                     ↓
             决定保留多少天
                     ↓
              Batch Window
                     ↓
          规定什么时间可以清理
                     ↓
             History Cleanup Job
                     ↓
              批量删除历史</code></pre><p>这比直接对数据库表做 <code inline="">DELETE</code> 更符合 Camunda 官方机制。Camunda 官方也明确将自动 History Cleanup 作为管理历史数据库增长的机制。(<a href="https://camunda.com/blog/2017/05/camunda-bpm-770-released/?utm_source=chatgpt.com" title="Camunda BPM 7.7.0 Released | Camunda">Camunda</a>)</p><hr><h1>二、第一原则：先控制“产生”，再控制“删除”</h1><p>这是你们目前最值得做的一件事。</p><p>你们之前说：</p><blockquote><p>需要历史流程变量最终值，但不需要变量中间变化历史。</p></blockquote><p>那么结合前面讨论，<strong>推荐 <code inline="">AUDIT</code>，而不是 <code inline="">FULL</code></strong>。</p><p>逻辑是：</p><pre><code class="language-text">FULL
 ├─ 流程实例历史
 ├─ Activity 历史
 ├─ 最终变量历史
 └─ Variable Update Detail
       ↑
       └── 你们不需要

AUDIT
 ├─ 流程实例历史
 ├─ Activity 历史
 └─ 历史变量最终值</code></pre><p>这一步比单纯缩短 TTL 的效果更根本。</p><p>因为：</p><pre><code class="language-text">FULL + 7天 TTL</code></pre><p>仍然可能每天产生巨量 <code inline="">ACT_HI_DETAIL</code>，只是 7 天以后删掉。</p><p>而：</p><pre><code class="language-text">AUDIT + 30天 TTL</code></pre><p>首先就减少了很多无意义的 Detail 产生。</p><hr><h1>三、官方推荐：每个流程定义都应该有明确 TTL</h1><p>Camunda 官方历史清理机制最核心的配置就是 <code inline="">historyTimeToLive</code>。</p><p>例如 BPMN：</p><pre><code class="language-xml">&lt;process id="orderProcess"
         name="Order Process"
         camunda:historyTimeToLive="30"&gt;</code></pre><p>这意味着：</p><blockquote><p>已完成的这个流程实例，其历史数据保留 30 天，然后进入可清理范围。</p></blockquote><p>官方也支持在 Engine 层设置一个默认 <code inline="">historyTimeToLive</code>。这个默认值会应用到<strong>新部署且没有明确配置 TTL 的定义</strong>；它不会自动修改已经部署的流程定义。Camunda 官方特别强调了这一点。(<a href="https://camunda.com/blog/2019/05/camunda-bpm-7110-alpha4-released/?utm_source=chatgpt.com" title="Camunda BPM 7.11.0-alpha4 Released | Camunda">Camunda</a>)</p><p>所以最佳实践是：</p><h3>第一优先级</h3><p>在 BPMN 中显式配置：</p><pre><code class="language-xml">camunda:historyTimeToLive="30"</code></pre><h3>第二优先级</h3><p>Engine 设置默认 TTL，防止开发人员忘记：</p><pre><code class="language-yaml">camunda:
  bpm:
    history-time-to-live: 30</code></pre><p>实际配置键在不同 Spring Boot starter / 版本组合中可能通过 generic properties 暴露，因此生产环境建议以你们当前 starter 解析到的实际 Engine property 为准。</p><hr><h1>四、TTL 不应该“一刀切”</h1><p>Camunda 社区和官方功能设计其实鼓励你根据业务设置不同 TTL。</p><p>例如：</p>
流程 | 建议 TTL
-- | --
高频订单流程 | 7～30 天
普通业务流程 | 30～90 天
财务/审批流程 | 90～180 天
合规/审计流程 | 按法规要求
临时技术流程 | 1～7 天

<p>再加一层：</p><pre><code class="language-text">监控
 ├── cleanup configuration
 ├── cleanup jobs
 ├── cleanable process report
 ├── ACT_HI_* 行数
 ├── 表大小
 └── PostgreSQL dead tuples / vacuum</code></pre><p>这才是比较完整的生产级方案。</p><h3>官方/社区依据</h3><p>Camunda 7.23 官方 API 明确规定 History Cleanup 会依据各类 Definition 的 TTL 清理历史，并提供 Cleanup Job、Cleanup Configuration 和 Cleanable Process Instance Report。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/HistoryService.html?utm_source=chatgpt.com" title="HistoryService (Camunda Platform Javadocs 7.23.16-ee)">Camunda 7 文档</a>)</p><p>Camunda 官方从 7.7 开始就将自动化 History Cleanup 定位为防止历史数据库持续膨胀的机制，并支持 TTL、Batch Window 和 Batch Size。(<a href="https://camunda.com/blog/2017/05/camunda-bpm-770-released/?utm_source=chatgpt.com" title="Camunda BPM 7.7.0 Released | Camunda">Camunda</a>)</p><p>Camunda 官方也明确介绍了在高负载场景下可以使用数据库 Partitioning 来进一步提高历史数据清理的吞吐并降低碎片问题。(<a href="https://camunda.com/blog/2019/02/t-mobile-austria-lessons-in-successful-database-partitioning/?utm_source=chatgpt.com" title="T-Mobile Austria: lessons in successful database partitioning | Camunda | Camunda">Camunda</a>)</p><p>社区实践中同样反复强调：<strong>不要只改 History Level；必须同时处理 TTL 和已有历史数据的生命周期。</strong>(<a href="https://forum.camunda.io/t/database-quickly-growing-issue/10443?utm_source=chatgpt.com" title="Database quickly growing issue - Discussion &amp; Questions - Camunda Forum">Camunda Forum</a>)</p><hr><p>对于你们目前这个“<strong>几千万历史数据 + PostgreSQL</strong>”的情况，我认为下一步最有价值的不是继续讨论理论，而是直接做一次<strong>现状体检</strong>。你把下面 5 个结果贴出来：</p><pre><code class="language-sql">SELECT relname,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size,
       pg_total_relation_size(relid) AS bytes
FROM pg_catalog.pg_statio_user_tables
WHERE relname LIKE 'act_hi_%'
   OR relname = 'act_ge_bytearray'
ORDER BY bytes DESC;</code></pre><pre><code class="language-sql">SELECT TYPE_, COUNT(*)
FROM ACT_HI_DETAIL
GROUP BY TYPE_
ORDER BY COUNT(*) DESC;</code></pre><pre><code class="language-sql">SELECT NAME_, COUNT(*)
FROM ACT_HI_DETAIL
WHERE NAME_ IS NOT NULL
GROUP BY NAME_
ORDER BY COUNT(*) DESC
LIMIT 30;</code></pre><pre><code class="language-sql">SELECT KEY_, VERSION_, HISTORY_TTL_
FROM ACT_RE_PROCDEF
ORDER BY VERSION_ DESC;</code></pre><p>以及：</p><pre><code class="language-http">GET /history/cleanup/configuration
GET /history/cleanup/jobs</code></pre><p>我可以据此直接帮你判断 <strong>从 <code inline="">FULL → AUDIT</code> 后哪些表会明显下降、TTL 应该如何分档、现有几千万数据怎么安全消化，以及 PostgreSQL 是否需要针对 Camunda 历史表调整 autovacuum</strong>。</p></body></html><!--EndFragment-->
</body>
</html>有。针对 **Camunda 7.23 + Spring Boot + PostgreSQL**，官方和社区的共识并不是“定期执行一段 SQL 把 `ACT_HI_*` 删除掉”，而是：

> **History Level 控制“产生多少历史” → TTL 控制“保留多久” → History Cleanup Job 在 Batch Window 内异步清理 → 监控 Cleanup Job 和 Cleanable Report → 对高负载数据库再考虑分区/归档。**

Camunda 官方从 7.7 开始就提供了自动 History Cleanup，用来避免历史库无限增长；它由 Job Executor 后台运行，可以配置 TTL、清理窗口和 batch size。([[Camunda](https://camunda.com/blog/2017/05/camunda-bpm-770-released/?utm_source=chatgpt.com)][1])

下面结合你们的场景给一个比较完整的最佳实践。

---

# 一、官方推荐的核心模型

Camunda 7.23 的 History Cleanup 是一个**引擎级的生命周期管理机制**。

清理什么，由这些 TTL 决定：

* Process Definition 的 `historyTimeToLive`
* Decision Definition 的 `historyTimeToLive`
* Case Definition 的 `historyTimeToLive`
* Batch Operation 的历史 TTL 等

Camunda 7.23 `HistoryService.cleanUpHistoryAsync()` 的官方定义明确说明，Cleanup 会依据这些 TTL 来删除已结束流程及其关联历史数据。([[Camunda 7 文档](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/HistoryService.html?utm_source=chatgpt.com)][2])

因此推荐模型是：

```text
                History Level
                     ↓
          决定产生哪些历史数据
                     ↓
             History Time To Live
                     ↓
             决定保留多少天
                     ↓
              Batch Window
                     ↓
          规定什么时间可以清理
                     ↓
             History Cleanup Job
                     ↓
              批量删除历史
```

这比直接对数据库表做 `DELETE` 更符合 [Camunda](https://camunda.com/blog/2017/05/camunda-bpm-770-released/?utm_source=chatgpt.com) 官方机制。Camunda 官方也明确将自动 History Cleanup 作为管理历史数据库增长的机制。([Camunda][1])

---

# 二、第一原则：先控制“产生”，再控制“删除”

这是你们目前最值得做的一件事。

你们之前说：

> 需要历史流程变量最终值，但不需要变量中间变化历史。

那么结合前面讨论，**推荐 `AUDIT`，而不是 `FULL`**。

逻辑是：

```text
FULL
 ├─ 流程实例历史
 ├─ Activity 历史
 ├─ 最终变量历史
 └─ Variable Update Detail
       ↑
       └── 你们不需要

AUDIT
 ├─ 流程实例历史
 ├─ Activity 历史
 └─ 历史变量最终值
```

这一步比单纯缩短 TTL 的效果更根本。

因为：

```text
FULL + 7天 TTL
```

仍然可能每天产生巨量 `ACT_HI_DETAIL`，只是 7 天以后删掉。

而：

```text
AUDIT + 30天 TTL
```

首先就减少了很多无意义的 Detail 产生。

---

# 三、官方推荐：每个流程定义都应该有明确 TTL

Camunda 官方历史清理机制最核心的配置就是 `historyTimeToLive`。

例如 BPMN：

```xml
<process id="orderProcess"
         name="Order Process"
         camunda:historyTimeToLive="30">
```

这意味着：

> 已完成的这个流程实例，其历史数据保留 30 天，然后进入可清理范围。

官方也支持在 Engine 层设置一个默认 `historyTimeToLive`。这个默认值会应用到**新部署且没有明确配置 TTL 的定义**；它不会自动修改已经部署的流程定义。[Camunda](https://camunda.com/blog/2019/05/camunda-bpm-7110-alpha4-released/?utm_source=chatgpt.com) 官方特别强调了这一点。([Camunda][3])

所以最佳实践是：

### 第一优先级

在 BPMN 中显式配置：

```xml
camunda:historyTimeToLive="30"
```

### 第二优先级

Engine 设置默认 TTL，防止开发人员忘记：

```yaml
camunda:
  bpm:
    history-time-to-live: 30
```

实际配置键在不同 Spring Boot starter / 版本组合中可能通过 generic properties 暴露，因此生产环境建议以你们当前 starter 解析到的实际 Engine property 为准。

---

# 四、TTL 不应该“一刀切”

Camunda 社区和官方功能设计其实鼓励你根据业务设置不同 TTL。

例如：

| 流程      |   建议 TTL |
| ------- | -------: |
| 高频订单流程  |   7～30 天 |
| 普通业务流程  |  30～90 天 |
| 财务/审批流程 | 90～180 天 |
| 合规/审计流程 |    按法规要求 |
| 临时技术流程  |    1～7 天 |

[Camunda](https://camunda.com/blog/2022/04/camunda-automation-platform-7-17-0-released/?utm_source=chatgpt.com) 7.17 的官方说明也强调，TTL 是一个**强力的数据生命周期控制项**，错误修改可能导致重要历史数据被删除，因此应该谨慎管理。([Camunda][4])

所以不要简单规定：

```text
所有流程 = 30 天
```

更合理的是：

```text
按业务价值 / 查询需求 / 合规要求
制定 TTL
```

---

# 五、你们的 22:00～04:00 清理窗口是合理的

这是很典型的生产环境配置。

例如：

```yaml
camunda:
  bpm:
    generic-properties:
      properties:
        historyCleanupEnabled: true
        historyCleanupBatchWindowStartTime: "22:00"
        historyCleanupBatchWindowEndTime: "04:00"
```

Camunda 7.23 官方 REST API 可以直接查看当前 Cleanup Batch Window：

```http
GET /history/cleanup/configuration
```

会返回：

```json
{
  "batchWindowStartTime": "...",
  "batchWindowEndTime": "...",
  "enabled": "true"
}
```

官方 API 同时提供：

```http
GET /history/cleanup/jobs
```

用于查看实际存在的 Cleanup Jobs。([[Camunda 7 文档](https://docs.camunda.org/rest/camunda-bpm-platform/7.23/?utm_source=chatgpt.com)][5])

所以：

> **不要只验证配置文件，要验证 Engine 中最终生效的配置和实际 Job。**

---

# 六、推荐使用 Engine 自己的 Cleanup，不建议自己定时 DELETE `ACT_HI_*`

这是我比较强烈建议你们遵循的一条。

不要设计成：

```text
22:00
↓
Spring Scheduler
↓
DELETE FROM ACT_HI_DETAIL ...
DELETE FROM ACT_HI_PROCINST ...
DELETE FROM ACT_HI_ACTINST ...
```

原因是 Camunda 历史数据不是简单的孤立表。

一个历史流程实例关联：

```text
ACT_HI_PROCINST
ACT_HI_ACTINST
ACT_HI_TASKINST
ACT_HI_VARINST
ACT_HI_DETAIL
ACT_HI_IDENTITYLINK
ACT_HI_COMMENT
ACT_HI_ATTACHMENT
ACT_HI_OP_LOG
ACT_HI_INCIDENT
ACT_HI_JOB_LOG
ACT_GE_BYTEARRAY
...
```

官方 `HistoryService.deleteHistoricProcessInstance()` 的定义明确说明，它删除流程历史时，会级联删除相关 historic activities、tasks、details 等。([[Camunda 7 文档](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/HistoryService.html?utm_source=chatgpt.com)][2])

所以应用层如果真的需要手工删除，也应该通过 Camunda `HistoryService` / 异步 Batch API，而不是自己拼 SQL。

---

# 七、特别推荐：监控 Cleanable Process Instance Report

这是 Camunda 官方提供的一个非常实用的功能。

REST API：

```http
GET /history/process-definition/cleanable-process-instance-report
```

官方返回类似：

```json
[
  {
    "processDefinitionKey": "invoice",
    "historyTimeToLive": 30,
    "finishedProcessInstanceCount": 100000,
    "cleanableProcessInstanceCount": 40000
  }
]
```

这个 Report 的意义不是简单统计数据，而是帮助你：

> **判断当前 TTL 设置到底产生了多少“应该清掉但还没清”的数据。**

Camunda 7.23 官方 REST API 专门提供这个报告来帮助调整 TTL。([[Camunda 7 文档](https://docs.camunda.org/rest/camunda-bpm-platform/7.23/?utm_source=chatgpt.com)][5])

这其实非常适合你们以后做监控。

例如可以监控：

```text
finishedProcessInstanceCount
cleanableProcessInstanceCount
```

然后设一个告警：

```text
cleanable / finished > 30%
```

说明 Cleanup 可能积压。

---

# 八、要监控 Cleanup Job，而不是“每天晚上等它跑”

官方 API：

```http
GET /history/cleanup/jobs
```

需要重点检查：

```text
dueDate
retries
exceptionMessage
suspended
```

例如正常：

```text
retries = 3
suspended = false
exceptionMessage = null
```

如果发现：

```text
retries = 0
exceptionMessage != null
```

或者 Job 长时间不消失，那么 Cleanup 本身已经出现故障。

Camunda 7.23 官方 REST 文档明确提供这个接口，而且旧的：

```http
GET /history/cleanup/job
```

已经 deprecated，应使用：

```http
GET /history/cleanup/jobs
```

([[Camunda 7 文档](https://docs.camunda.org/rest/camunda-bpm-platform/7.23/?utm_source=chatgpt.com)][5])

---

# 九、数据库负载大的情况下，要控制 Cleanup 的批量和并发

这是 PostgreSQL 环境尤其重要的一点。

清理历史数据本质上就是：

```text
大量 DELETE
        ↓
产生 WAL
        ↓
产生 dead tuples
        ↓
VACUUM
        ↓
IO / CPU / Lock 竞争
```

所以不能理解为：

> 清理越快越好。

更合理的是：

> **在业务低峰期，用足够大的窗口持续、平滑地删除。**

[Camunda](https://camunda.com/blog/2017/05/camunda-bpm-770-released/?utm_source=chatgpt.com) 从 7.7 开始就支持 Cleanup 的 batch window 和 batch size，目的就是控制清理吞吐，而不是一次性全库删除。([Camunda][1])

因此你们的：

```text
22:00 ~ 04:00
```

比：

```text
每天 02:00 瞬间清几千万条
```

合理得多。

---

# 十、PostgreSQL 最容易被忽略：DELETE 后磁盘不会马上变小

这个点对你们尤其重要。

即使 Camunda Cleanup 成功：

```sql
DELETE ...
```

PostgreSQL：

```text
逻辑行数 ↓
```

但：

```text
磁盘文件大小
```

通常不会马上下降。

因为 PostgreSQL 的 MVCC 会留下 dead tuples。

所以：

```text
Camunda Cleanup 成功
≠
PostgreSQL df 立刻下降
```

正常情况下需要：

```text
DELETE
 ↓
dead tuples
 ↓
autovacuum / VACUUM
 ↓
空间复用
```

如果你的数据库已经几十 GB / 几百 GB，这一点必须纳入运维方案。

---

# 十一、不建议用 `VACUUM FULL` 做常规运维

生产环境不要把：

```sql
VACUUM FULL;
```

当成每天凌晨的例行操作。

因为它会重写表，并需要更强的锁，可能造成明显业务影响。

比较合理的是：

```text
[Camunda](https://camunda.com/blog/2019/02/t-mobile-austria-lessons-in-successful-database-partitioning/?utm_source=chatgpt.com) Cleanup
      +
PostgreSQL Autovacuum
      +
必要时针对特定大表进行维护
```

对于持续高速增长的大表，再进一步评估：

```text
partitioning
```

Camunda 官方也提到，如果普通 History Cleanup 对你的工作负载不够，或者希望减少数据库碎片，可以考虑数据库分区等方案。([Camunda][6])

---

# 十二、什么时候需要考虑 PostgreSQL 分区？

如果你们以后达到这种量级：

```text
每天新增几十万 / 几百万历史记录
```

而且：

```text
History Cleanup
+ TTL
```

仍然给数据库造成非常大的 DELETE/WAL/VACUUM 压力，那么才值得考虑 partitioning。

[Camunda](https://camunda.com/blog/2019/02/t-mobile-austria-lessons-in-successful-database-partitioning/?utm_source=chatgpt.com) 官方的案例也提到：

> History Cleanup 可以直接删除历史，但如果吞吐量不足或希望减少碎片，可以使用数据库 partitioning。([Camunda][6])

但这属于**第二阶段优化**。

对于你们现在的情况，我不会第一步就做 PostgreSQL 分区。

优先级应该是：

```text
1. FULL → AUDIT
2. 明确 TTL
3. 开启 Cleanup
4. 22:00~04:00 Batch Window
5. 观察 Cleanable Report
6. PostgreSQL Autovacuum
7. 最后才考虑 Partition
```

---

# 十三、对于已有几千万历史数据，不能简单“等 Cleanup 慢慢处理”

这是你们当前特别需要注意的地方。

假设当前：

```text
ACT_HI_DETAIL = 30,000,000
```

而你把：

```text
FULL → AUDIT
```

之后：

**旧的 `ACT_HI_DETAIL` 不会自动消失，仅仅因为 History Level 改了。**

Cleanup 删除的是“满足 TTL 条件的历史实例及其关联数据”。

所以旧数据是否能清掉，关键看：

```text
历史流程是否完成
+
该流程定义是否设置 TTL
+
数据是否进入 cleanable 范围
```

Camunda 社区里也有类似案例：从 `FULL` 改成 `AUDIT` 后，历史数据库仍然很大，因为旧数据的生命周期条件没有正确配置。社区建议按照官方 History Cleanup / TTL 机制处理，而不是仅靠改变 History Level。([[Camunda Forum](https://forum.camunda.io/t/database-quickly-growing-issue/10443?utm_source=chatgpt.com)][7])

---

# 十四、不要用“直接 DELETE SQL”作为第一方案

Camunda 官方历史上确实有过 SQL/归档方案示例，甚至介绍过客户把旧历史数据复制到 Archive Table 后再删除，并支持 rollback。([[Camunda](https://camunda.com/blog/2015/07/how-to-clean-uppurge-camunda-history/?utm_source=chatgpt.com)][8])

但这是：

> **归档场景 / 特殊数据生命周期场景**

而不是现在默认的首选 Cleanup 方案。

所以可以这样区分：

### 标准场景

```text
Camunda History Cleanup
```

### 强审计/归档场景

```text
Camunda History
      ↓
Archive DB / Archive Table
      ↓
Camunda DB 删除
```

### 超大规模场景

```text
Partition
+
Retention
+
Archive
```

---

# 十五、针对你们这个系统，我建议最终落成这样

结合你们已经确认的需求：

> Camunda 7.23 + Spring Boot + PostgreSQL
> 查询历史流程变量最终值
> 不需要变量中间变化
> 历史数据已经达到几千万

我建议：

```text
History Level
    ↓
AUDIT
    ↓
保留最终变量历史
减少 Variable Update Detail
    ↓
每个 Process Definition 设置 TTL
    ↓
例如 30 天 / 90 天 / 180 天按业务分类
    ↓
History Cleanup Enabled
    ↓
22:00 ~ 次日 04:00
    ↓
Cleanup Job
    ↓
Cleanable Process Instance Report
    ↓
持续监控
    ↓
PostgreSQL Autovacuum
```

对应配置可以先按这个方向：

```yaml
camunda:
  bpm:
    history: audit

    generic-properties:
      properties:
        historyCleanupEnabled: true
        historyCleanupBatchWindowStartTime: "22:00"
        historyCleanupBatchWindowEndTime: "04:00"

        # 第一阶段建议使用 endTimeBased，
        # 便于理解和治理
        historyCleanupStrategy: endTimeBased
```

然后 BPMN：

```xml
<process
    id="yourProcess"
    camunda:historyTimeToLive="30">
```

TTL 具体是 30 天、90 天还是更长，不应该由 [Camunda](https://camunda.com/blog/2015/07/how-to-clean-uppurge-camunda-history/?utm_source=chatgpt.com) 技术团队单独决定，应由“历史查询需求 + 审计要求 + 数据合规要求”决定。Camunda 官方也把“历史数据需要保留多久”视为业务侧的问题，而不是固定技术默认值。([Camunda][8])

---

# 十六、还有一个我建议你们专门做的优化：Cleanup Job 自己的历史

Camunda 7.14 引入了：

```text
historyCleanupJobLogTimeToLive
```

用于清理 History Cleanup Job 自己产生的历史 Job Log。官方明确指出，如果长期执行 Cleanup，这些 Job 本身也会产生历史日志；这个属性可以控制其保留时间，而且该功能与 `removal-time based` Cleanup 配合使用。([[Camunda](https://camunda.com/blog/2020/09/camunda-bpm-runtime-7-14-0-alpha3-released/?utm_source=chatgpt.com)][9])

所以如果你们采用 `removalTimeBased`，可以进一步考虑：

```text
historyCleanupJobLogTimeToLive
```

这属于容易遗漏的 housekeeping 项。

---

# 十七、最终可以把最佳实践归纳成“四层治理”

| 层次    | 推荐做法                                | 目的               |
| ----- | ----------------------------------- | ---------------- |
| 数据产生  | `AUDIT` 而不是 `FULL`                  | 从源头减少无用 Detail   |
| 数据保留  | Process/DMN/CMMN 设置 TTL             | 控制历史生命周期         |
| 数据删除  | Engine History Cleanup              | 官方安全删除机制         |
| DB 运维 | PostgreSQL Autovacuum，必要时 Partition | 控制 DELETE/WAL/碎片 |

再加一层：

```text
监控
 ├── cleanup configuration
 ├── cleanup jobs
 ├── cleanable process report
 ├── ACT_HI_* 行数
 ├── 表大小
 └── PostgreSQL dead tuples / vacuum
```

这才是比较完整的生产级方案。

### 官方/社区依据

Camunda 7.23 官方 API 明确规定 History Cleanup 会依据各类 Definition 的 TTL 清理历史，并提供 Cleanup Job、Cleanup Configuration 和 Cleanable Process Instance Report。([[Camunda 7 文档](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/HistoryService.html?utm_source=chatgpt.com)][2])

Camunda 官方从 7.7 开始就将自动化 History Cleanup 定位为防止历史数据库持续膨胀的机制，并支持 TTL、Batch Window 和 Batch Size。([[Camunda](https://camunda.com/blog/2017/05/camunda-bpm-770-released/?utm_source=chatgpt.com)][1])

Camunda 官方也明确介绍了在高负载场景下可以使用数据库 Partitioning 来进一步提高历史数据清理的吞吐并降低碎片问题。([[Camunda](https://camunda.com/blog/2019/02/t-mobile-austria-lessons-in-successful-database-partitioning/?utm_source=chatgpt.com)][6])

社区实践中同样反复强调：**不要只改 History Level；必须同时处理 TTL 和已有历史数据的生命周期。**([[Camunda Forum](https://forum.camunda.io/t/database-quickly-growing-issue/10443?utm_source=chatgpt.com)][7])

---

对于你们目前这个“**几千万历史数据 + PostgreSQL**”的情况，我认为下一步最有价值的不是继续讨论理论，而是直接做一次**现状体检**。你把下面 5 个结果贴出来：

```sql
SELECT relname,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size,
       pg_total_relation_size(relid) AS bytes
FROM pg_catalog.pg_statio_user_tables
WHERE relname LIKE 'act_hi_%'
   OR relname = 'act_ge_bytearray'
ORDER BY bytes DESC;
```

```sql
SELECT TYPE_, COUNT(*)
FROM ACT_HI_DETAIL
GROUP BY TYPE_
ORDER BY COUNT(*) DESC;
```

```sql
SELECT NAME_, COUNT(*)
FROM ACT_HI_DETAIL
WHERE NAME_ IS NOT NULL
GROUP BY NAME_
ORDER BY COUNT(*) DESC
LIMIT 30;
```

```sql
SELECT KEY_, VERSION_, HISTORY_TTL_
FROM ACT_RE_PROCDEF
ORDER BY VERSION_ DESC;
```

以及：

```http
GET /history/cleanup/configuration
GET /history/cleanup/jobs
```

我可以据此直接帮你判断 **从 `FULL → AUDIT` 后哪些表会明显下降、TTL 应该如何分档、现有几千万数据怎么安全消化，以及 PostgreSQL 是否需要针对 Camunda 历史表调整 autovacuum**。

[1]: https://camunda.com/blog/2017/05/camunda-bpm-770-released/?utm_source=chatgpt.com "Camunda BPM 7.7.0 Released | Camunda"
[2]: https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/HistoryService.html?utm_source=chatgpt.com "HistoryService (Camunda Platform Javadocs 7.23.16-ee)"
[3]: https://camunda.com/blog/2019/05/camunda-bpm-7110-alpha4-released/?utm_source=chatgpt.com "Camunda BPM 7.11.0-alpha4 Released | Camunda"
[4]: https://camunda.com/blog/2022/04/camunda-automation-platform-7-17-0-released/?utm_source=chatgpt.com "Camunda Automation Platform 7.17.0 Released | Camunda"
[5]: https://docs.camunda.org/rest/camunda-bpm-platform/7.23/?utm_source=chatgpt.com "Camunda Automation Platform 7.23.16 REST API"
[6]: https://camunda.com/blog/2019/02/t-mobile-austria-lessons-in-successful-database-partitioning/?utm_source=chatgpt.com "T-Mobile Austria: lessons in successful database partitioning | Camunda | Camunda"
[7]: https://forum.camunda.io/t/database-quickly-growing-issue/10443?utm_source=chatgpt.com "Database quickly growing issue - Discussion & Questions - Camunda Forum"
[8]: https://camunda.com/blog/2015/07/how-to-clean-uppurge-camunda-history/?utm_source=chatgpt.com "How to clean up/purge the camunda history tables | Camunda"
[9]: https://camunda.com/blog/2020/09/camunda-bpm-runtime-7-14-0-alpha3-released/?utm_source=chatgpt.com "Camunda BPM Runtime 7.14.0-alpha3 Released | Camunda | Camunda"