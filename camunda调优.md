下面给你一套可直接落地的排查 + 调优清单（包含原理说明、具体参数/SQL、可观测指标与实验顺序）。先看结论/快速落地项，然后再给更深的调优点和观测查询/指标。

# 快速结论（优先做这几项）

1. **External Task Client：启用长轮询(long-polling)、提高 `maxTasks`、关闭/减小 backoff、合理设置 `lockDuration` 并使用 `extendLock()` 对于长任务**（这通常能在不改引擎的情况下显著降低调度延迟与 DB 压力）。([[docs.camunda.org](https://docs.camunda.org/manual/latest/user-guide/ext-client/?utm_source=chatgpt.com)][1], [[Camunda Forum](https://forum.camunda.io/t/how-to-performance-tune-externaltaskclient-usage/22932?utm_source=chatgpt.com)][2])
2. **Job Executor：增大作业执行线程池 / 单次采集数量(maxJobsPerAcquisition)、调整等待时间/回退策略**（改动后观察是否出现乐观锁冲突并据此回退）。([[docs.camunda.org](https://docs.camunda.org/manual/latest/user-guide/process-engine/the-job-executor/?utm_source=chatgpt.com)][3], [[Camunda](https://camunda.com/blog/2019/10/job-executor-what-is-going-on-in-my-process-engine/?utm_source=chatgpt.com)][4])
3. **数据库层面：为 ACT\_RU\_JOB / ACT\_RU\_EXTERNAL\_TASK / ACT\_RU\_EXECUTION 常用查询加索引、检查慢查询与 DB 连接池配置、IO/事务延迟**（这是瓶颈常见根因）。([[Camunda](https://camunda.com/blog/2019/10/job-executor-what-is-going-on-in-my-process-engine/?utm_source=chatgpt.com)][4])
4. **减少不必要的 asyncBefore/asyncAfter（异步延续）**：每个异步边界都会写入 job 表并增加调度开销，能合并就合并。([[Camunda](https://camunda.com/blog/2014/07/advanced-asynchronous-continuations/?utm_source=chatgpt.com)][5])
5. **增加可观测性（Prometheus/Grafana 或 Camunda 的 metrics 插件 + 引擎日志）**，先把关键指标能看清再做微调。([[Camunda](https://camunda.com/blog/2022/10/monitoring-camunda-platform-7-with-prometheus/?utm_source=chatgpt.com)][6])

---

# 详细说明与可操作步骤

## A. External Task 层（Worker / Client）

这层通常收益最大、改动最小：

* **启用长轮询（asyncResponseTimeout）**：使用 long-poll（例如 30–60s），可以显著减少轮询频率与 DB/HTTP 请求数，同时保证任务尽快下发。客户端不会频繁拉空。([[Camunda Forum](https://forum.camunda.io/t/how-to-performance-tune-externaltaskclient-usage/22932?utm_source=chatgpt.com)][2])
* **调高 `maxTasks` / 增加并发 worker 数**：一次 fetch 返回更多任务（比如 20、50，根据 worker 能力），减少总的 fetch 次数。注意别让单 worker 过载。([[docs.camunda.org](https://docs.camunda.org/manual/latest/user-guide/ext-client/?utm_source=chatgpt.com)][1])
* **Backoff 策略**：如果启用了 backoff（出现空返回才增加等待），在高负载场景可能把反应速度变慢。开发/调试时先减小或禁用 backoff，观察延迟。论坛实践表明可见效果。([[Camunda Forum](https://forum.camunda.io/t/camunda-7-external-tasks-not-performing-well/45456?utm_source=chatgpt.com)][7])
* **合理的 `lockDuration` 与 `extendLock()`**：lockDuration 不要太短避免频繁重试；但又不能太长阻塞别人。对于长任务，worker 在处理期间定期 `extendLock()`。([[Camunda](https://camunda.com/blog/2017/10/extending_locks_of_external_tasks/?utm_source=chatgpt.com)][8])
* **autoFetching/批量处理**：若 worker 能批量处理，启用批量逻辑降低 DB 连接和事务开销。

> 试验值（非固定，只做参考）：`asyncResponseTimeout = 60000`，`maxTasks = 20~50`。先在性能测试环境验证。

## B. Job Executor（Engine 端）

Job Executor 负责把 async 的 job 拿出来执行，关键配置项（可在 `camunda.cfg.xml`、`bpm-platform.xml` 或 Spring Boot 配置中调整）：

* **maxJobsPerAcquisition**：每次采集多少 job（默认小），提高它能让一次采集拿更多 job 减少采集频率，但也可能增加锁冲突。可从 10→50→100 逐步试。([[docs.camunda.org](https://docs.camunda.org/manual/latest/user-guide/process-engine/the-job-executor/?utm_source=chatgpt.com)][3], [[Camunda Forum](https://forum.camunda.io/t/why-is-the-max-number-of-jobs-to-acquire-increased-when-optimistic-locking-occurs/53991?utm_source=chatgpt.com)][9])
* **线程池大小（执行线程）**：增加执行线程数（Job Executor Pool）以并行执行更多 job。注意 CPU / DB 能力是否支撑。([[docs.camunda.org](https://docs.camunda.org/manual/latest/user-guide/runtime-container-integration/jboss/?utm_source=chatgpt.com)][10])
* **jobExecutorWaitTimeInMillis / backoff 策略**：控制 job采集间隔与回退逻辑（BackoffJobAcquisitionStrategy 会在碰到锁冲突时指数退避）。如果你看到大量回退，说明采集/执行间冲突或 DB 竞争严重，需要调整采集批次或分片部署。([[Camunda Forum](https://forum.camunda.io/t/why-is-the-max-number-of-jobs-to-acquire-increased-when-optimistic-locking-occurs/53991?utm_source=chatgpt.com)][9], [[Camunda](https://camunda.com/blog/2019/10/job-executor-what-is-going-on-in-my-process-engine/?utm_source=chatgpt.com)][4])
* **Job 优先级**（如果适用）：为关键流程/任务设置较高 priority，避免被大量低优先级工作淹没。([[Camunda](https://camunda.com/blog/2015/08/job-prioritization-asynchronous-processing/?utm_source=chatgpt.com)][11])

## C. 进程建模与事务边界

* **少用/合并 async continuations**：只有真正需要把事务拆开的点才标记为 async（async before/after）。每个异步点都产生 job 写入 DB，频繁的 async 会造成 job 表爆炸性增长与调度压力。([[Camunda](https://camunda.com/blog/2014/07/advanced-asynchronous-continuations/?utm_source=chatgpt.com)][5])
* **考虑把并行短任务合并为单个外部任务批处理**（如果业务允许），减少并发 job 数量与调度成本。
* 对于**并行网关**或大量并发分支，尽量在网关出口合并点减少 async 边界。

## D. 数据库与架构

* **检查 DB 慢查询 / 行级锁 / 事务时长**：Camunda 的 job acquisition 与外部任务锁操作都会更新 ACT\_RU\_JOB / ACT\_RU\_EXTERNAL\_TASK。长期事务或慢写会影响其它节点。
* **索引**：确保对 `ACT_RU_JOB`、`ACT_RU_EXTERNAL_TASK`、`ACT_RU_EXECUTION` 等常查询字段（比如 duedate、lock\_owner、lock\_exp\_time、tenantId）有合适索引（视 DB 与查询典型模式）。
* **连接池**：保证足够的 DB 连接用于并发 job 执行与并发采集。
* **避免大型事务在 engine 内部做外部 IO**（长阻塞会导致乐观锁冲突与 job 重试）。

## E. 水平扩展

* **多个 Engine 节点 + 多个 External Worker 进程**：Camunda 支持 job executor 的分布式采集/执行，通过增加 engine 节点与 worker 数可以线性扩展（受 DB 限制）。并行部署时要注意 `maxJobsPerAcquisition` 与回退策略以避免争抢。([[Camunda](https://camunda.com/blog/2015/09/scaling-camunda-bpm-in-cluster-job/?utm_source=chatgpt.com)][12])

---

# 可观测指标 & SQL 查询（先把这些接入监控）

**必须监控/采集的关键指标：**

* ACT\_RU\_JOB 总数 / 未锁定 job 数（job backlog）
* ACT\_RU\_EXTERNAL\_TASK 总数 / 未锁定 external task 数
* job acquisition rate（每分钟采集到的 job 数）与 job 执行耗时分布（P50/P90/P99）
* DB 活动（活跃连接、慢查询、事务时长、IO 等）
* Job Executor 线程池利用率、队列长度、乐观锁异常 / 回退次数
* External worker fetch 请求数、失败率、平均延迟、lock 扩展次数

**示例 SQL（用于临时排查）**：

```sql
-- 未被锁定的 job（候选待执行）
SELECT count(*) FROM ACT_RU_JOB WHERE LOCK_OWNER IS NULL;

-- 被锁定的 job
SELECT count(*) FROM ACT_RU_JOB WHERE LOCK_OWNER IS NOT NULL;

-- external tasks 未被锁定
SELECT count(*) FROM ACT_RU_EXTERNAL_TASK WHERE LOCK_OWNER IS NULL;

-- external tasks 被锁定
SELECT count(*) FROM ACT_RU_EXTERNAL_TASK WHERE LOCK_OWNER IS NOT NULL;

-- 查看最近 10 条 job 执行耗时（如果你有自建审计）
SELECT * FROM ACT_RU_METER_LOG ORDER BY TIMESTAMP_ DESC LIMIT 10;
```

（`ACT_RU_METER_LOG` 与引擎 metrics 有关，详见官方 metrics 说明）。([[docs.camunda.org](https://docs.camunda.org/manual/latest/user-guide/process-engine/metrics/?utm_source=chatgpt.com)][13])

---

# 监控/可视化建议

* **Prometheus + Grafana**：使用 Camunda 的 metrics 导出（或者社区插件/自定义 exporter）采集上面那些指标并做告警（job backlog 增长、DB 延迟升高、乐观锁异常突增等）。官方/社区有关于用 Prometheus 监控 [Camunda](https://camunda.com/blog/2022/10/monitoring-camunda-platform-7-with-prometheus/?utm_source=chatgpt.com) 的参考文章。([Camunda][6])
* **查看引擎日志**：`Acquired X jobs` / `Acquisition had to back off` / `Optimistic locking exception` 等日志能直接反映采集/执行问题，先打开 DEBUG 级别的 job executor 日志短时间观察。([[Camunda](https://camunda.com/blog/2019/10/job-executor-what-is-going-on-in-my-process-engine/?utm_source=chatgpt.com)][4])

---

# 一个安全的实验/回滚顺序（在性能环境或灰度）

1. 在测试环境复现：用负载脚本（批量启动流程）复现延迟/积压。
2. External Worker 改为：开启 long-poll、增大 `maxTasks`、减小 backoff，观察延迟/DB 请求下降（若OK推广到生产部分 worker）。([[Camunda Forum](https://forum.camunda.io/t/how-to-performance-tune-externaltaskclient-usage/22932?utm_source=chatgpt.com)][2])
3. 再调整 jobExecutor：先增加 `maxJobsPerAcquisition`（例如 2x→5x）与线程池，观察乐观锁冲突和 DB 压力；若乐观锁增多，降低采集批次或增加分片。([[docs.camunda.org](https://docs.camunda.org/manual/latest/user-guide/process-engine/the-job-executor/?utm_source=chatgpt.com)][3], [[Camunda Forum](https://forum.camunda.io/t/why-is-the-max-number-of-jobs-to-acquire-increased-when-optimistic-locking-occurs/53991?utm_source=chatgpt.com)][9])
4. 优化 DB（索引、连接池）并观察效果。
5. 若依然瓶颈，考虑减少 async 边界或重构流程为批量任务，或通过水平扩展 Engine/Worker。

---

# 参考（你可以直接看这些官方/社区资源）

* Camunda 官方：Job Executor（解释 job 创建/采集/执行流程）。([[docs.camunda.org](https://docs.camunda.org/manual/latest/user-guide/process-engine/the-job-executor/?utm_source=chatgpt.com)][3])
* Camunda 外部任务客户端文档（参数说明：asyncResponseTimeout、maxTasks、lockDuration 等）。([[docs.camunda.org](https://docs.camunda.org/manual/latest/user-guide/ext-client/?utm_source=chatgpt.com)][1])
* Camunda 博客：Job Executor 常见故障诊断（如何看日志、常见原因）。([[Camunda](https://camunda.com/blog/2019/10/job-executor-what-is-going-on-in-my-process-engine/?utm_source=chatgpt.com)][4])
* 社区讨论（外部任务的 long-poll / backoff 调优经验）。([[Camunda Forum](https://forum.camunda.io/t/how-to-performance-tune-externaltaskclient-usage/22932?utm_source=chatgpt.com)][2])
* 用 Prometheus 监控 Camunda 的实践指南。([[Camunda](https://camunda.com/blog/2022/10/monitoring-camunda-platform-7-with-prometheus/?utm_source=chatgpt.com)][6])

---

如果你愿意，我可以立刻帮你做其中一项具体工作（选一个）并给出可直接应用的配置/脚本/监控面板模板，例如：

* 生成 **ExternalTaskClient** 推荐配置片段（Java/Spring Boot）+ 说明，或
* 给出 **camunda.cfg.xml / bpm-platform.xml** 的 jobExecutor 推荐配置样例，或
* 输出一组 Prometheus + Grafana 面板（JSON）用于监控 `ACT_RU_JOB`、external task、job acquisition 相关指标。

你想先从哪条开始？ (我会直接给出可拷贝的配置/SQL/面板 JSON)

[1]: https://docs.camunda.org/manual/latest/user-guide/ext-client/?utm_source=chatgpt.com "External Task Client | docs.camunda.org"
[2]: https://forum.camunda.io/t/how-to-performance-tune-externaltaskclient-usage/22932?utm_source=chatgpt.com "How to performance tune ExternalTaskClient usage?"
[3]: https://docs.camunda.org/manual/latest/user-guide/process-engine/the-job-executor/?utm_source=chatgpt.com "The Job Executor | docs.camunda.org"
[4]: https://camunda.com/blog/2019/10/job-executor-what-is-going-on-in-my-process-engine/?utm_source=chatgpt.com "The Job Executor: What Is Going on in My Process Engine?"
[5]: https://camunda.com/blog/2014/07/advanced-asynchronous-continuations/?utm_source=chatgpt.com "Advanced Asynchronous Continuations in camunda BPM"
[6]: https://camunda.com/blog/2022/10/monitoring-camunda-platform-7-with-prometheus/?utm_source=chatgpt.com "Monitoring Camunda Platform 7 with Prometheus"
[7]: https://forum.camunda.io/t/camunda-7-external-tasks-not-performing-well/45456?utm_source=chatgpt.com "Camunda 7 external tasks not performing well"
[8]: https://camunda.com/blog/2017/10/extending_locks_of_external_tasks/?utm_source=chatgpt.com "Extending Locks of External Tasks"
[9]: https://forum.camunda.io/t/why-is-the-max-number-of-jobs-to-acquire-increased-when-optimistic-locking-occurs/53991?utm_source=chatgpt.com "Why is the max number of jobs to acquire increased when optimistic ..."
[10]: https://docs.camunda.org/manual/latest/user-guide/runtime-container-integration/jboss/?utm_source=chatgpt.com "The Camunda WildFly Subsystem | docs.camunda.org"
[11]: https://camunda.com/blog/2015/08/job-prioritization-asynchronous-processing/?utm_source=chatgpt.com "Job Prioritization for Asynchronous Processing at Scale"
[12]: https://camunda.com/blog/2015/09/scaling-camunda-bpm-in-cluster-job/?utm_source=chatgpt.com "Scaling Camunda BPM in a Cluster: Job Executors and Coordination"
[13]: https://docs.camunda.org/manual/latest/user-guide/process-engine/metrics/?utm_source=chatgpt.com "Metrics | docs.camunda.org"




# 并行网关（PVM）与 Job 生命周期图解 — 原理 + 关键字段 + 时序说明

下面用\*\*图例（ASCII 时序/结构图）\*\*把核心概念和执行流连成一条清晰的脉络：

* 第一部分：**Camunda PVM（执行模型）如何在并行网关处拆分/合并执行 token**。
* 第二部分：**Job（ACT\_RU\_JOB）何时被创建、什么时候可见、以及 JobExecutor 如何获取并执行它**。
  结尾我给出几个关键字段/事务点与调试时要注意的 race-condition 要点。

---

# 一、并行网关（PVM）执行结构图与说明

## 概念速览（非常重要）

* **Execution（ExecutionEntity）** = 引擎内部的 token/执行上下文。并行网关会为每个分支产生独立的 Execution。
* **ActivityInstance** = 活动实例树（activity 的运行实例，便于 history/instance 查询）。
* 并行网关：到达并行网关 → **split**（产生 N 个子 execution） → 每个 execution 进入各自分支并继续执行；当所有分支到达 join 条件时再合并（join）。

## 结构示意图（静态）

```
ProcessInstance (rootExecution)
  |
  +---> ParallelGateway (split)
           |
           +--> Execution A ----> Activity A1
           |
           +--> Execution B ----> Activity B1
           |
           +--> Execution C ----> Activity C1
```

## 时序示意（并行 split）

```
Engine thread (same transaction)
1. execution = findExecutionAt(parGateway)
2. for each branch:
     childExec = execution.createChildExecution()
     childExec.setActivity(branchStart)
     scheduleExecution(childExec)   <-- this schedules continuation in same tx
3. commit tx (changes persisted; history/activity instances maybe written)
4. each childExec continues independently (may create jobs if asyncBefore set)
```

**要点**：

* 并行是“同时产生多个 Execution 实例”而不是把一个 execution 重新复用。
* 如果某个分支或活动被标为 `asyncBefore=true`，在该 execution 到达该活动时会**生成一个 Job**，并等待 JobExecutor 执行（见下文）。

---

# 二、Job 的创建与调度（时序图 + 解释）

## 关键 DB 表 / 字段（常用）

* `ACT_RU_JOB`

  * `ID_`、`PROC_INST_ID_`、`ACT_ID_`、`DUEDATE_`、`LOCK_OWNER_`、`LOCK_EXP_TIME_`、`RETRIES_`、`SUSPENDED_`
* `ACT_RU_EXTERNAL_TASK`

  * `ID_`、`PROC_INST_ID_`、`TOPIC_NAME_`、`LOCK_EXP_TIME_`、`LOCK_OWNER_`、`RETRIES_`

## Job 创建 — 时机（简化）

* 当执行到 `asyncBefore=true` 的活动时，**引擎在当前 CommandContext（当前事务）中**会 `insert` 一个 job 到 `ACT_RU_JOB`（job 尚属未提交状态）。
* Job 在**事务提交后**才对 JobExecutor 可见（其它线程/进程才能查询到新插入的行）。

## Job 调度时序（最重要的时序图）

```
时间轴 →
[Engine thread / caller]                               [数据库]                       [JobExecutor thread]
1) 执行 reach async point
   -> create JobEntity (in CommandContext)
   -> INSERT into ACT_RU_JOB  (still in tx)
2) Commit transaction
   -> Job row becomes visible in DB (duetime etc)
3) JobExecutor (poll loop) scans ACT_RU_JOB where duedate <= now and suspended = false
4) JobExecutor acquires job:
   -> UPDATE ACT_RU_JOB set LOCK_OWNER_ = 'worker-x', LOCK_EXP_TIME_ = now+lockTime
   -> SELECT ... FOR UPDATE-like semantics to mark lock (actual implementation uses update with conditional)
5) JobExecutor spawns worker thread to execute job handler
6) JobHandler executes (new CommandContext / new transaction)
   -> do the work (e.g. continue process, execute listeners, invoke delegates)
   -> on success: DELETE job row (or if timer, create next)
   -> on failure: decrement RETRIES_ (or set incident if retries exhausted)
```

## 并行分支 + Job 的交互（race 情景）

并行网关后有 N 个分支且每个分支的第一个活动都 `asyncBefore=true` 时，**同一时刻会在数据库出现 N 个 job**。JobExecutor 在下一次扫描中可能**并发**地 `acquire` 多个 job 并并行执行各自分支（这是并行分支并行执行的来源）。

关键 race-window：

* 你在 `AFTER_COMMIT` 回调里做 `runtimeService.suspendProcessInstanceById(piId)`，但 JobExecutor 可能在事务刚提交后立刻执行 step 3→4，抢在你调用 suspend 之前 acquire 并执行 job。结果就是 job 已经“拿到了执行权”，不会因为后续 suspend 而被阻止（会在执行时发现实例已 suspend 并报错，但那次执行仍被调度）。

---

# 三、外部任务（External Task）与 Job 的区别（图示）

```
Engine thread
  -> create ExternalTask row in ACT_RU_EXTERNAL_TASK (when activity is external task)
  -> commit tx -> worker can fetchAndLock

External Worker (polling)
  -> fetchAndLock(...)  (select suitable tasks, lock them by setting lockOwner/lockExpTime)
  -> perform business logic
  -> complete(task) -> engine continues process

注意：ExternalTask 的 fetch 也可能在 job 生成/visibility 的 race-window 中被 worker 抢占。
```

要点：ExternalTask 是另一类可被外部 worker 拉取的异步工作单元；挂起 processInstance 并不总能即时阻止 worker fetch，除非 worker 根据 process variable 或 paused-list 做额外检查。

---

# 四、Job 执行失败 -> 重试 / Incident 流程（简要）

```
JobHandler executes -> throws Exception
   -> engine catches -> decrements RETRIES_ (managementService.setJobRetries)
   -> if RETRIES_ > 0: schedule next attempt (set dueDate = now + retryBackoff)
   -> if RETRIES_ == 0: create Incident (ACT_RU_INCIDENT) for investigation (Cockpit)
```

Incident 是错误/故障信号，不是“调试暂停”的语义。用 incident 做暂停会污染监控与运维流程。

---

# 五、图例汇总：并行网关 + Job 创建/调度的综合时序（one-page）

```
[Thread A: Process Engine (transaction T1)]
  |
  |-- reach ParallelGateway
  |-- create N child Executions (execA, execB, execC)
  |-- for each child:
  |     if branchStart.asyncBefore == true:
  |        INSERT ACT_RU_JOB (jobA/jobB/jobC)  -- (not visible until commit)
  |
  |-- commit T1  -----------------------------> DB now has jobA, jobB, jobC visible

[Thread B: JobExecutor (running poll loop)]
  |
  |-- scan ACT_RU_JOB (sees jobA, jobB, jobC)
  |-- acquire jobA: UPDATE set LOCK_OWNER, LOCK_EXP_TIME
  |-- acquire jobB: UPDATE set LOCK_OWNER, LOCK_EXP_TIME
  |-- spawn executions for jobA/B/C (may be parallel)
      |--> each runs in its own new CommandContext (new tx)
      |--> execute handler (continuation of that branch)
      |--> on success DELETE job row; on failure decrement retries/create incident

[Race window caution]
  - If Thread A in AFTER_COMMIT now calls runtimeService.suspendProcessInstanceById(piId),
    Thread B might have already acquired and be executing jobX -> that execution still runs (may throw suspended exception).
```

---

# 六、关键字段与 API 快速参考（便于排查与控制）

* 查看 jobs：`managementService.createJobQuery().processInstanceId(piId).list()`
* 删除 job：`managementService.deleteJob(jobId)`（仅对未锁定 job 有效）
* 设置重试：`managementService.setJobRetries(jobId, retries)`
* 暂停实例：`runtimeService.suspendProcessInstanceById(piId)`（会使 job 发现实例 suspended 并抛异常）
* ExternalTask 查询：`externalTaskService.fetchAndLock(...)` / `externalTaskService.complete(...)`
* ProcessInstanceModification：`runtimeService.createProcessInstanceModification(piId).startBeforeActivity(...).cancelAllForActivity(...).execute()` — 用于动态插入等待节点或取消 tokens

---

# 七、调试 / “逐步执行” 时必须注意的 race-condition 结论（实用建议）

1. **Job 在事务提交后才可见** → 你在 `AFTER_COMMIT` 做挂起仍可能抢不过 JobExecutor（在极短时间内）。
2. **deleteJob 无法删除已被 JobExecutor lock 的 job**（会报错）。
3. **ExternalTask 需要 worker 协作**：最好在 worker 端加 paused-check（读取流程变量或中心 paused-list）来避免被拉走后执行。
4. **更可靠的暂停实现**：

   * 在并行分支后插入明确的 Pause 节点（UserTask/ReceiveTask/Pause ServiceTask），在该节点上产生真正的等待状态；或
   * 在引擎层拦截 Job 的 acquire/execute（ProcessEnginePlugin）只允许每个 processInstance 同时执行一个 job（高阶方案）；或
   * 使用 `createProcessInstanceModification` 动态插入等待 user task（事务后执行），把并行 token 转为可控的等待点。

---

# 八、示例场景回顾（快速图 + 推荐）

并行网关后你想“逐个放行”：

* **最简单可实现（推荐）**：在每条分支第一个节点改为 `asyncBefore=true` 且为 PauseServiceTask（或 startBefore DEBUG\_USER\_TASK via modification），用户完成对应 UserTask → 放行该分支。
* **引擎层控制（复杂）**：实现 AcquireJobs 拦截器来序列化并行 branches 的 job 获取/执行（需要深度测试）。

---

如果你愿意，我可以接着：

* 把上面**并行网关 + PauseServiceTask** 的 BPMN 片段和对应 `PauseListener`（AFTER\_COMMIT）代码给出，或
* 给出 **AcquireJobs 拦截器** （ProcessEnginePlugin skeleton） 的示例代码（适合不想改模型但接受复杂实现的场景）。

你想要哪个示例我直接贴出来？
