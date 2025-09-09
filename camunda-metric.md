很好 — 你要测量两类延迟：

1. **流程实例创建 → 被调度（或第一条 job 被执行/激活）的延迟**；
2. **每个 job 从“应当执行/到期”到真正被调度/加锁/开始执行的延迟**。

下面把可行方案按由轻到重、由低侵入到高准确度分组，并给出实现要点、示例 SQL / 代码思路 和优缺点，便于你选取或组合使用。

# 1) 先看 Camunda 自带的与 Job Executor 相关的“低侵入”手段

* **Camunda 内建 runtime metrics / meter tables**：Camunda 会把一些 runtime 指标以 meter 形式写到数据库（`ACT_RU_METER_LOG` / `ACT_RU_TASK_METER_LOG`），可以用来观察 job backlog、job executor 线程数等总体指标。适合做长期趋势/告警（“pending jobs 超过阈值”）。([[docs.camunda.org](https://docs.camunda.org/manual/latest/user-guide/process-engine/metrics/?utm_source=chatgpt.com)][1])
* **Job Executor 文档与 DB 表**：Camunda 的 job 生命周期分为 Job Creation → Job Acquisition (lock) → Job Execution；数据库表 `ACT_RU_JOB`（runtime）含 `DUEDATE_`、`LOCK_OWNER_`、`LOCK_EXP_TIME_`、`CREATE_TIME_` 等列（列名随版本略有差异），可以通过 DB 查询直接计算时差并做统计。([[docs.camunda.org](https://docs.camunda.org/manual/latest/user-guide/process-engine/the-job-executor/?utm_source=chatgpt.com)][2], [[jira.camunda.com](https://jira.camunda.com/secure/attachment/34404/stack-trace-postgres.txt?utm_source=chatgpt.com)][3])

优点：低侵入、立刻可查；缺点：只能事后分析/靠 DB 写入时间精度、无法直接产生 Prometheus-style histogram（需要 ETL）。

# 2) 用 DB / 历史日志做“事后精确计算”（推荐首选之一）

思路：利用 runtime 表 + historic job log 表计算延迟（更推荐用历史 job log，因为它记录了 job 的生命周期事件：created / executed / failed 等）。

* 核心表：`ACT_RU_JOB`（正在运行的 job，含 `CREATE_TIME_`、`DUEDATE_`、`LOCK_EXP_TIME_` 等），以及历史日志 `ACT_HI_JOB_LOG`（记录 job created / executed 等事件）。`ACT_HI_JOB_LOG` 可以用来把“创建时间”与“执行时间”关联起来做延迟计算。([[docs.camunda.org](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.3/org/camunda/bpm/engine/history/HistoricJobLog.html?utm_source=chatgpt.com)][4], [[jira.camunda.com](https://jira.camunda.com/secure/attachment/30791/catalina_engine1.txt?utm_source=chatgpt.com)][5])

示例（伪 SQL，需按你 DB 的列名 / Camunda 版本微调）：

```sql
-- 每个 job: 从创建到第一次执行的延迟（ms）
SELECT
  hj.JOB_ID_,
  MIN(CASE WHEN hj.EVENT_ = 'create' THEN hj.TIMESTAMP_ END) AS created_at,
  MIN(CASE WHEN hj.EVENT_ = 'executed' THEN hj.TIMESTAMP_ END) AS executed_at,
  EXTRACT(EPOCH FROM (MIN(CASE WHEN hj.EVENT_ = 'executed' THEN hj.TIMESTAMP_ END)
     - MIN(CASE WHEN hj.EVENT_ = 'create' THEN hj.TIMESTAMP_ END)))*1000 AS delay_ms
FROM ACT_HI_JOB_LOG hj
WHERE hj.JOB_ID_ IS NOT NULL
GROUP BY hj.JOB_ID_
HAVING MIN(CASE WHEN hj.EVENT_ = 'executed' THEN 1 END) IS NOT NULL;
```

（注：实际表/列名如 `TIMESTAMP_` / `JOB_STATE_` / `EVENT_TYPE_` 在不同版本可能细节不同，请以 `ACT_HI_JOB_LOG` 的实际列为准并加索引以防慢查询。）([[docs.camunda.org](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.3/org/camunda/bpm/engine/history/HistoricJobLog.html?utm_source=chatgpt.com)][4], [[jira.camunda.com](https://jira.camunda.com/secure/attachment/30791/catalina_engine1.txt?utm_source=chatgpt.com)][5])

此外计算“流程实例创建到第一个 job 被调度”的延迟，可把 `act_hi_procinst.start_time_`（或对应历史表 start 时间）与 `ACT_HI_JOB_LOG` 的第一次 job-create/execute 关联起来，得到 per-instance 延迟。

优点：准确、对历史可追溯；缺点：查询/聚合开销（需建索引或导出到时序 DB 做长期分析）。

# 3) Prometheus / Grafana — 在线监控 + 报警（适合生产环境）

* **通过 Micrometer / Actuator / Prometheus**：如果你用 Spring Boot + Camunda，建议把 Camunda 指标通过 Spring Actuator + Micrometer 暴露给 Prometheus；Camunda 社区也有基于 ProcessEnginePlugin 的 Prometheus exporter。[Camunda](https://camunda.com/blog/2022/10/monitoring-camunda-platform-7-with-prometheus/?utm_source=chatgpt.com) 官方 blog 有参考实现/示例。([Camunda][6], [[Maven Repository](https://mvnrepository.com/artifact/com.github.StephenOTT/camunda-prometheus-process-engine-plugin?utm_source=chatgpt.com)][7])
* **推荐采集点（metrics）**：

  * pending\_due\_jobs\_count（`DUEDATE_ <= now()` 的 job 数）
  * job\_acquisition\_rate / job\_acquisition\_latency（job 被 lock 的延迟/耗时）
  * job\_execution\_time (histogram)
  * job\_failure\_rate / retries
  * job\_lock\_duration = lock\_exp\_time - lock\_time (或根据 lock owner 更新时间)
  * process\_instance\_to\_first\_job\_latency (需要在应用层上记录/导出，见下面的应用层注入方法)
* **如何导出流程实例→调度延迟到 Prometheus**：常用方式是在应用层（ExecutionListener / ProcessEnginePlugin / CommandInterceptor）通过 Micrometer 的 `Timer`/`Histogram` 发出 metric；Prometheus 抓取这些指标并在 Grafana 里做 p50/p95/p99 和告警。

优点：实时、支持告警 & dashboard；缺点：需要在应用里插入 metric 采集点或使用 plugin。

# 4) 应用层埋点（最精确，可产生直观 histogram） —— 两种常见实现

A) **ExecutionListener + Job Listener / Task Listener**（BPMN 层埋点）

* 在流程 `start` 事件上添加 ExecutionListener，记录 `startTimestamp`（可以是流程变量或写到专门监控表）；在 async job 执行时（job handler 或 job 执行点）读取该 timestamp，计算差值并通过 Micrometer/Prometheus exporter 发布一个 `process_instance_to_first_job_latency_ms`。这对于“实例创建到首个 job 激活”非常直接。([[docs.camunda.org](https://docs.camunda.org/manual/latest/user-guide/process-applications/process-application-event-listeners/?utm_source=chatgpt.com)][8])

B) **ProcessEnginePlugin / CommandInterceptor（更通用、集中）**

* 在 ProcessEngineConfiguration 注册一个 `ProcessEnginePlugin`，通过 `CommandInterceptor` 拦截 `Insert Job` / `Execute Job` 相关命令，在 job 插入时记录时间戳（直接 emit metric 或写到监控表），在 job 执行时记录执行时间并 emit histogram。这个方式对所有流程一致且无需在每个模型上修改。Camunda 官方文档有 Plugin 扩展点说明。([[docs.camunda.org](https://docs.camunda.org/manual/latest/user-guide/process-engine/process-engine-plugins/?utm_source=chatgpt.com)][9])

示例（伪 Java，结合 Micrometer）：

```java
public class JobMetricsInterceptor extends CommandInterceptor {
  private final MeterRegistry registry;
  public JobMetricsInterceptor(MeterRegistry r){ this.registry = r; }

  @Override
  public <T> T execute(Command<T> command) {
    if (command instanceof CreateJobCmd) {
      // pseudo: after job created, record creation time or emit a counter/histogram
      registry.counter("camunda.job.created").increment();
      // optionally: record job id -> createdTime in a lightweight cache
    }
    if (command instanceof ExecuteJobCmd) {
      // on execute, measure time since creation (if stored) and record histogram
      registry.timer("camunda.job.scheduling_latency_ms").record(Duration.ofMillis(latency));
    }
    return next.execute(command);
  }
}
```

（注意：这段是示意；Camunda 内部命令类名随版本不同，实际实现请参照 engine 源码或用通用的 job-create/job-execute listener。）

优点：精确、可直接发 histogram；缺点：侵入代码、需要测试兼容性。

# 5) 结合 DB + 应用埋点：最好实践（practical recipe）

* **短期/快速**：先从 DB 查询入手（`ACT_RU_JOB` / `ACT_HI_JOB_LOG`），写定时作业每天/每小时产出 p50/p95/p99 报表 —— 快速找到热点。([[jira.camunda.com](https://jira.camunda.com/secure/attachment/34404/stack-trace-postgres.txt?utm_source=chatgpt.com)][3], [[docs.camunda.org](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.3/org/camunda/bpm/engine/history/HistoricJobLog.html?utm_source=chatgpt.com)][4])
* **中期（推荐）**：在应用中放一个 `ProcessEnginePlugin`（或为 Spring Boot 用 Micrometer + ExecutionListener 实现），发布：

  * `process_instance_to_first_job_latency_ms`（histogram）
  * `job_scheduling_delay_ms`（histogram） — job 执行时计算： `execution_time - job_created_time` 或 `execution_time - duedate`（视业务而定）
  * `pending_jobs_due_total`（gauge）
    这些指标由 Prometheus 抓取，Grafana 建 Dashboard & 告警（p95>阈值告警 / backlog 超阈值告警）。([[Camunda](https://camunda.com/blog/2022/10/monitoring-camunda-platform-7-with-prometheus/?utm_source=chatgpt.com)][6])
* **长期**：保留 summary 数据在时序库（Prometheus remote / Mimir / VictoriaMetrics），同时做聚合报警并和 DB 分析交叉验证（用 `ACT_HI_JOB_LOG` 核实异常样本）。

# 6) 你还要同时监控的“外围”指标（常见造成调度延迟的原因）

* DB 锁/慢查询、connection-pool 使用率（peak 时 DB 成为瓶颈会直接导致 job acquisition 慢）
* 应用线程池（job executor threads）利用率 / 阻塞（job executor blocking threads）
* JVM GC、full-GC 经常发生会影响调度
* 事务提交延迟（大量事务并发写 DB 会影响 job 查询/lock）
  [Camunda](https://camunda.com/blog/2019/10/job-executor-what-is-going-on-in-my-process-engine/?utm_source=chatgpt.com) 的 job-executor 诊断文章列出常见排查点。([Camunda][10])

# 7) 快速落地参考清单（行动项）

1. 先用一条 SQL（基于 `ACT_HI_JOB_LOG`）计算近 24 小时 job 的 create→execute 延迟分布，确认是否普遍延迟或仅少数异常。（见上面示例 SQL）([[docs.camunda.org](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.3/org/camunda/bpm/engine/history/HistoricJobLog.html?utm_source=chatgpt.com)][4])
2. 若需要实时告警/Dashboard：在应用中添加 Micrometer（或使用已有的 Actuator）并在 ProcessEngine 插件或 ExecutionListener 中 emit metric；接 Prometheus+Grafana。([[Camunda](https://camunda.com/blog/2022/10/monitoring-camunda-platform-7-with-prometheus/?utm_source=chatgpt.com)][6])
3. 并行做 DB 层检查：监控 `ACT_RU_JOB` 中 `DUEDATE_`、`LOCK_OWNER_`、`LOCK_EXP_TIME_` 的分布，确认是否存在大量 overdue（已到期但未被执行）job。([[docs.camunda.org](https://docs.camunda.org/manual/latest/user-guide/process-engine/the-job-executor/?utm_source=chatgpt.com)][2])
4. 如果你用的是 Camunda Run / Spring Boot Starter，优先看官方示例与社区 prometheus plugin（能最快把 engine-level metrics 挂到 Prometheus）。([[Maven Repository](https://mvnrepository.com/artifact/com.github.StephenOTT/camunda-prometheus-process-engine-plugin?utm_source=chatgpt.com)][7], [[Camunda](https://camunda.com/blog/2022/10/monitoring-camunda-platform-7-with-prometheus/?utm_source=chatgpt.com)][6])

---

如果你愿意，我可以现在帮你做两件事（任选其一或都做）——我会**立刻**在本次回复里完成（不会让你等）：

1. **给出一份针对你当前 Camunda 版本的可执行 SQL 查询模板**（你告诉我用的是 Camunda 7 的哪个小版本 & 数据库类型：Postgres/MySQL/Oracle），我会把 SQL 调整到可直接跑的状态并说明索引建议；
2. **给出一个最小可运行的 `ProcessEnginePlugin`/`CommandInterceptor` Java 模板**（含 Micrometer 的接入示例），可以直接在 Spring Boot + Camunda 项目里 drop-in 使用并把指标暴露给 Prometheus。

你想先看哪一种？或者直接都要（我会把两个都给出）？

[1]: https://docs.camunda.org/manual/latest/user-guide/process-engine/metrics/?utm_source=chatgpt.com "Metrics | docs.camunda.org"
[2]: https://docs.camunda.org/manual/latest/user-guide/process-engine/the-job-executor/?utm_source=chatgpt.com "The Job Executor | docs.camunda.org"
[3]: https://jira.camunda.com/secure/attachment/34404/stack-trace-postgres.txt?utm_source=chatgpt.com "stack-trace-postgres.txt"
[4]: https://docs.camunda.org/javadoc/camunda-bpm-platform/7.3/org/camunda/bpm/engine/history/HistoricJobLog.html?utm_source=chatgpt.com "HistoricJobLog (camunda BPM Javadocs 7.3.7-ee)"
[5]: https://jira.camunda.com/secure/attachment/30791/catalina_engine1.txt?utm_source=chatgpt.com "catalina_engine1.txt"
[6]: https://camunda.com/blog/2022/10/monitoring-camunda-platform-7-with-prometheus/?utm_source=chatgpt.com "Monitoring Camunda Platform 7 with Prometheus"
[7]: https://mvnrepository.com/artifact/com.github.StephenOTT/camunda-prometheus-process-engine-plugin?utm_source=chatgpt.com "Camunda Prometheus Process Engine Plugin"
[8]: https://docs.camunda.org/manual/latest/user-guide/process-applications/process-application-event-listeners/?utm_source=chatgpt.com "Process Application Event Listeners"
[9]: https://docs.camunda.org/manual/latest/user-guide/process-engine/process-engine-plugins/?utm_source=chatgpt.com "Process Engine Plugins"
[10]: https://camunda.com/blog/2019/10/job-executor-what-is-going-on-in-my-process-engine/?utm_source=chatgpt.com "The Job Executor: What Is Going on in My Process Engine?"