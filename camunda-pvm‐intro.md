太好了 — 我把一份可直接拿去团队分享（PPT / 30–45min + demo）的 **完整大纲、要点提示、演示/练手建议、关键代码/SQL片段、以及推荐资料** 都整理好了。你可以直接复制到幻灯片里，或让我帮你把它做成一套 slides（如果需要我可以生成大纲版的 Markdown / PPT 文件）。

下面是为 **Camunda PVM（Process Virtual Machine）** 技术分享准备的整套材料 —— 中文呈现，包含每部分时长建议与重点提示。

# 一、分享目标与建议时长

* 目标听众：熟悉 Java 的后端工程师 / 平台运维，对 BPMN 有基础理解但不一定懂引擎内部实现。
* 总时长建议：**40–50 分钟**（含 20–25 分钟讲解 + 10–15 分钟 demo/演示 + 5–10 分钟 Q\&A）。
* 幻灯片数量建议：**20–25 张**（每张控制在 1–2 分钟讲述）。

---

# 二、PPT 大纲（按页/模块划分，含每段时长与讲稿要点）

## 1. 封面 & 目标（1页，1分钟）

* 标题、讲者、日期、目标（理解 PVM 核心模型、事务/异步边界、调度/调优要点）。

## 2. 为什么关注 PVM？（1页，2分钟）

* PVM 是 [Camunda](https://docs.camunda.org/manual/latest/?utm_source=chatgpt.com) 的轻量执行引擎，实现 BPMN 语义；理解它能帮助定位流程性能、并发、事务与失败场景。([Camunda][1])

## 3. 高层架构概览（1页，2分钟）

* 引擎组件：解析器、PVM（核心执行）、Job Executor、历史/持久化、REST/引擎 API。强调 JobExecutor 与 PVM 的职责分离（调度 vs 执行）。([[Camunda](https://docs.camunda.org/manual/latest/user-guide/process-engine/the-job-executor/?utm_source=chatgpt.com)][2])

## 4. 核心概念与数据模型（3页，6分钟）

* ProcessDefinition / Activity / Transition / FlowNode
* Execution（ExecutionImpl / PvmExecutionImpl）、Execution Tree（execution 树）与 ActivityInstance 的区别（运行时实体 vs 模型）。展示关键 DB 表：`ACT_RE_PROCDEF`、`ACT_RU_EXECUTION`、`ACT_RU_TASK`、`ACT_RU_JOB`。([[Camunda](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.3/org/camunda/bpm/engine/impl/pvm/runtime/ExecutionImpl.html?utm_source=chatgpt.com)][3])

## 5. PVM 的“原子操作”（Atomic Operations）与执行流程（3页，6分钟）

* 解释 AtomOperation 的概念（engine 内部以一系列原子操作推进执行），举例常见操作如 transition notify / listener take / start activity 等，并展示典型顺序（到达活动 → 触发监听器 → 创建子执行 → 进入活动）。引用具体类/接口示例。([[Camunda](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.15-SNAPSHOT/org/camunda/bpm/engine/impl/pvm/runtime/operation/PvmAtomicOperationTransitionNotifyListenerTake.html?utm_source=chatgpt.com)][4])

## 6. 事务边界与异步（Asynchronous Continuations）（2页，4分钟）

* `asyncBefore` / `asyncAfter` 的语义：作为事务边界，触发 Job 创建并由 JobExecutor 异步继续执行；为什么要用（解耦长事务、跨线程、故障恢复）。举例常见陷阱（卡住的 Job / 丢失执行权）。([[Camunda](https://camunda.com/blog/2014/07/advanced-asynchronous-continuations/?utm_source=chatgpt.com)][5])

## 7. Job Executor：创建 / 获取 / 执行（2页，4分钟）

* 三个阶段：Job 创建 → Job 获取（acquisition）→ Job 执行。并发/优先级/独占执行说明与常见配置项（max jobs per acquisition 等）。提及 Job 优先级支持（历史演进）。([[Camunda](https://docs.camunda.org/manual/latest/user-guide/process-engine/the-job-executor/?utm_source=chatgpt.com)][2])

## 8. 并发、锁与多实例（2页，4分钟）

* 并发执行策略：并发 branch 的 Execution 分配、Job 独占执行、并发 Job 导致的数据库锁竞争场景；如何通过 async + job 优化并发吞吐。([[谷歌群组](https://groups.google.com/g/camunda-bpm-users/c/j-kMGHZcXjw?utm_source=chatgpt.com)][6])

## 9. 监听器、事件通知与回调（1页，2分钟）

* ExecutionListener / TaskListener 的触发点（哪些 AtomOperation 会触发事件）以及事件处理的事务语义（同步 vs 异步）。([[Camunda](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.15-SNAPSHOT/org/camunda/bpm/engine/impl/pvm/runtime/operation/PvmAtomicOperationTransitionNotifyListenerTake.html?utm_source=chatgpt.com)][4])

## 10. 故障、重试与可观测性（2页，4分钟）

* Job retry 机制、常见故障（锁、死循环、无限重试）、如何通过 DB 表 + Job Executor 日志 + jstack 诊断。推荐指标：未处理 job 数、job acquisition 延迟、线程数、DB 队列堆积。([[Camunda](https://camunda.com/blog/2019/10/job-executor-what-is-going-on-in-my-process-engine/?utm_source=chatgpt.com)][7])

## 11. 实战问题与调优清单（2页，4分钟）

* 常见问题与解决方案：卡在 asyncBefore、JobExecutor 争抢、长事务、事务与混合 IO、索引与查询慢、批量部署导致的 DB 峰值。给出优先排查步骤。([[Camunda](https://camunda.com/blog/2019/10/job-executor-what-is-going-on-in-my-process-engine/?utm_source=chatgpt.com)][7])

## 12. Demo / Hands-on（1–2页，10–15分钟）

* Demo1：Modeler 中创建一个 Service Task（标记 asyncBefore/asyncAfter），用 JavaDelegate 打点日志，展示 DB 中 job 创建与被 JobExecutor 执行的流程（show ACT\_RU\_JOB / ACT\_RU\_EXECUTION 行变更）。
* Demo2：人为制造一个“卡住”的 Job（抛异常并观察 retry / dead letter 行为），展示如何用 SQL / API 重新触发/删除 job。
  （下面给出 demo 的代码与 SQL 模板）

## 13. Q\&A & 深入阅读（1页，2分钟）

* 推荐文档与文章列表（见下方资料）。

---

# 三、Demo + 代码片段（可直接复制到项目）

### 示例 JavaDelegate（Spring Boot + camunda-bpm-spring-boot-starter）

```java
public class LoggingDelegate implements JavaDelegate {
    @Override
    public void execute(DelegateExecution execution) {
        System.out.println(">>> execute: processInstanceId=" + execution.getProcessInstanceId()
            + " activityId=" + execution.getCurrentActivityId()
            + " executionId=" + execution.getId());
        // 模拟耗时或异常
        // throw new RuntimeException("模拟失败");
    }
}
```

### 在 Modeler 中配置：

* 对 Service Task 选择 “Asynchronous Before” 或 “Asynchronous After”（transaction boundary）。

### 常用 SQL（观察运行时状态）

```sql
-- 查看未完成的执行树
SELECT * FROM ACT_RU_EXECUTION WHERE PROCESS_INSTANCE_ID_ = 'yourProcInstId';

-- 查看等待执行的 job
SELECT * FROM ACT_RU_JOB WHERE PROCESS_INSTANCE_ID_ = 'yourProcInstId';

-- 查看任务
SELECT * FROM ACT_RU_TASK WHERE PROC_INST_ID_ = 'yourProcInstId';
```

### 通过 REST API 查看 Job

```
GET /engine-rest/job?processInstanceId=...
POST /engine-rest/job/{id}/retries
```

---

# 四、分享重点建议（给讲者的“讲法”与 Demo 注意点）

1. **用流程实例与 DB 变更做线索**：演示“执行发生了什么”时，现场打开 `ACT_RU_EXECUTION` / `ACT_RU_JOB` 表对比，是最直观的证据。引用 Job 的创建时刻，能把异步/事务边界讲清楚。([[Camunda](https://docs.camunda.org/manual/latest/user-guide/process-engine/the-job-executor/?utm_source=chatgpt.com)][2])
2. **把“原子操作序列”画成时序图**：画出到达 ServiceTask → 执行 Delegate → asyncBefore/after 行为 → 创建 Job → JobExecutor 获取 → 恢复执行 的序列（很容易让人恍然大悟）。可用一张图展示 AtomOperation 的调用顺序。([[Camunda](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.15-SNAPSHOT/org/camunda/bpm/engine/impl/pvm/runtime/operation/PvmAtomicOperationTransitionNotifyListenerTake.html?utm_source=chatgpt.com)][4])
3. **演示错误场景**：不要只演示“理想流程”，要把 Job 导致的卡顿、死循环、数据库锁竞争模拟出来，并展示如何定位与解决（比如调整 async、增加 job acquisition 并发、查看 job priority）。([[Camunda](https://camunda.com/blog/2019/10/job-executor-what-is-going-on-in-my-process-engine/?utm_source=chatgpt.com)][7])
4. **强调事务语义**：一定要反复强调：`async` 是事务边界 —— 在该点之前的变更已持久化；之后的继续执行由 job 驱动（很容易误解）。用实际 commit/rollback 举例说明。([[Camunda](https://camunda.com/blog/2014/07/advanced-asynchronous-continuations/?utm_source=chatgpt.com)][5])
5. **带上运维角度**：给运维/平台工程师一页“健康监控清单”：未完成 job 数、job acquisition 延迟、queue 深度、线程堆栈、重要 DB 表行数/索引。([[Camunda](https://camunda.com/blog/2019/10/job-executor-what-is-going-on-in-my-process-engine/?utm_source=chatgpt.com)][7])

---

# 五、练习题 / 小组作业（可在会后分小组完成）

1. 在本地部署 Camunda，建一个流程：Parallel Gateway 分出 N 个 branch，每个 branch 有 async service task，观察 `ACT_RU_JOB` 行为与并发执行。
2. 制造一个抛异常的 Delegate，观察 retry，写脚本将特定 job 的 retries 改为 1 并重新触发。
3. 模拟大量短任务与少量长任务混合，比较不同 `asyncBefore/After` 策略在吞吐和延迟上的差异。

---

# 六、推荐阅读（我挑了最重要的 5 个参考资料）

* [Camunda](https://docs.camunda.org/manual/latest/?utm_source=chatgpt.com) 7 Manual（Process Engine 概念与 Job Executor）. ([[Camunda](https://docs.camunda.org/manual/latest/user-guide/process-engine/the-job-executor/?utm_source=chatgpt.com)][1])
* The Job Executor — 深入 Job 创建 / 获取 / 执行 三阶段。([Camunda][2])
* Advanced Asynchronous Continuations（官方博客，解释事务边界与异步意图）。([[Camunda](https://camunda.com/blog/2014/07/advanced-asynchronous-continuations/?utm_source=chatgpt.com)][5])
* Camunda blog — “What is going on in my Process Engine?”（Job Executor 故障排查案例与方法）。([[Camunda](https://camunda.com/blog/2019/10/job-executor-what-is-going-on-in-my-process-engine/?utm_source=chatgpt.com)][7])
* Camunda Javadoc / PVM 原子操作类（查看 `PvmAtomicOperation*`、ExecutionImpl 实现类以了解内部 API）。([[Camunda](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.3/org/camunda/bpm/engine/impl/pvm/runtime/ExecutionImpl.html?utm_source=chatgpt.com)][3])

---

# 七、可直接放进幻灯片的「一页总结」（结尾页）

* PVM 是 Camunda 的执行骨架（Execution 树 + AtomOperation）。理解它可以定位流程执行、并发和事务问题。([[Camunda](https://docs.camunda.org/manual/latest/?utm_source=chatgpt.com)][1])
* `asyncBefore/asyncAfter` = **事务边界**（带来可恢复性与并发，但也带来 job 调度复杂性）。([[Camunda](https://camunda.com/blog/2014/07/advanced-asynchronous-continuations/?utm_source=chatgpt.com)][5])
* JobExecutor（创建/获取/执行）是异步工作的重要枢纽，监控 Job 池与 acquisition 延迟是运维第一步。([[Camunda](https://docs.camunda.org/manual/latest/user-guide/process-engine/the-job-executor/?utm_source=chatgpt.com)][2])

---

如果你愿意，我可以：

* 1. 把上面内容直接 **生成一套 PPT（Markdown -> PPTX）**（包含示意图占位和 demo 代码片段），或
* 2. 为 Demo 准备一个最小可运行的 Spring Boot 示例工程（含 `pom.xml`、model BPMN、JavaDelegate），或
* 3. 把“原子操作时序图”画成一张可直接放幻灯片的 SVG/PNG。

你选一个（回复 1 / 2 / 3），我立刻把对应的产物生成给你（PPT / 示例工程 / 时序图）。

[1]: https://docs.camunda.org/manual/latest/?utm_source=chatgpt.com "Camunda 7 documentation | docs.camunda.org"
[2]: https://docs.camunda.org/manual/latest/user-guide/process-engine/the-job-executor/?utm_source=chatgpt.com "The Job Executor | docs.camunda.org"
[3]: https://docs.camunda.org/javadoc/camunda-bpm-platform/7.3/org/camunda/bpm/engine/impl/pvm/runtime/ExecutionImpl.html?utm_source=chatgpt.com "ExecutionImpl (camunda BPM Javadocs 7.3.7-ee)"
[4]: https://docs.camunda.org/javadoc/camunda-bpm-platform/7.15-SNAPSHOT/org/camunda/bpm/engine/impl/pvm/runtime/operation/PvmAtomicOperationTransitionNotifyListenerTake.html?utm_source=chatgpt.com "PvmAtomicOperationTransitionN..."
[5]: https://camunda.com/blog/2014/07/advanced-asynchronous-continuations/?utm_source=chatgpt.com "Advanced Asynchronous Continuations in camunda BPM"
[6]: https://groups.google.com/g/camunda-bpm-users/c/j-kMGHZcXjw?utm_source=chatgpt.com "How to configure parallel execution in the job engine?"
[7]: https://camunda.com/blog/2019/10/job-executor-what-is-going-on-in-my-process-engine/?utm_source=chatgpt.com "The Job Executor: What Is Going on in My Process Engine?"

太好了 — 我把\*\*针对深入理解 Camunda PVM（Process Virtual Machine）\*\*最值得读的官方/博客/第三方资料整理成一份精简可执行的阅读清单（按优先级+读法建议），每条都写明为什么值得看和读后能学到什么。下面是建议顺序与关键摘取 —— 方便你在小组内直接分派阅读或做预习任务。

---

# 核心官方资料（必读，先看）

1. **Camunda 7 Manual（官方手册）** — 全面且权威的引擎概念与操作说明（流程执行、Job Executor、持久化表结构、部署/运维等）。
   为什么看：把 PVM 放到整体引擎架构里看最清楚，便于联结源码/博客的细节理解。([[Camunda](https://docs.camunda.org/manual/latest/?utm_source=chatgpt.com)][1])

2. **PVM / AtomicOperation Javadoc（核心类/接口）** — 阅读 `PvmAtomicOperation`、`AtomicOperationInvocation`、相关 `Pvm` runtime 类的 javadoc / 类树，可以直接看到引擎把“步骤”拆成哪些原子操作。
   为什么看：理解 PVM 的“执行推进”机制（哪些操作会触发 listener、何时创建/并发 execution 等）。对读源码和画时序图非常关键。([[Camunda](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.8/org/camunda/bpm/engine/impl/pvm/runtime/operation/PvmAtomicOperation.html?utm_source=chatgpt.com)][2])

3. **Camunda 源码（GitHub：camunda-bpm-platform）** — 引擎实现放在这里（`org.camunda.bpm.engine.impl.pvm.*`、`runtime/operation` 等包）。
   为什么看：要深入理解 PVM，最终还是读源码（AtomicOperation 的实现、ExecutionEntity 的持久化与变更代码）。可 clone 做本地断点调试。([[GitHub](https://github.com/camunda/camunda-bpm-platform?utm_source=chatgpt.com)][3])

---

# 官方博客 & 深度技术文章（必读/强烈推荐）

4. **The Job Executor: What Is Going on in My Process Engine?**（Camunda Blog） — 专门讲 Job 的创建 / 获取 / 执行 阶段、卡顿与诊断方法。
   为什么看：PVM 的异步行为极大程度上依赖 Job Executor 的行为，排查生产问题常用此文的方法。([[Camunda](https://camunda.com/blog/2019/10/job-executor-what-is-going-on-in-my-process-engine/?utm_source=chatgpt.com)][4])

5. **Scaling Camunda BPM in a Cluster / Job Executor improvements / Multi-instance posts**（Camunda Blog） — 关于 Job acquisition、优先级、多实例支持与扩展历史。
   为什么看：了解为什么引擎某些设计会影响并发、为什么需要 async boundary、如何调优 job acquisition。([[Camunda](https://camunda.com/blog/2015/09/scaling-camunda-bpm-in-cluster-job/?utm_source=chatgpt.com)][5])

---

# 官方/社区技术注释、白皮书与图示（实用）

6. **Execution tree / PVM execution tree 说明（PDF / 文章）** — 讲执行树结构与 `ACT_RU_EXECUTION` 的映射细节。
   为什么看：理解 execution 树与 activity instance 的对应关系，是定位并发/多实例/取消行为的关键。([[Camunda Forum](https://forum.camunda.io/uploads/short-url/a1NuWf1aAQLAwDVK1P3aTl3uljJ.pdf?utm_source=chatgpt.com)][6])

7. **Camunda Forum / Community Q\&A（forum.camunda.io）** — 生产故障排查实例、配置陷阱、版本差异讨论。
   为什么看：真实案例、运维调试经验往往比文档更直接。([[Camunda Forum](https://forum.camunda.io/?utm_source=chatgpt.com)][7])

---

# 第三方博客 / 书籍 / 教程（补充背景与实践）

8. **Bernd Rücker / Camunda 团队博客与文章**（作者个人博客 + Camunda blog） — 诸如“写好 worker / technical transactions”的实战帖子。
   为什么看：深入讲 transactional semantics、worker 设计（对 PVM 的使用模式很有帮助）。([[Bernd Ruecker's Blog](https://blog.bernd-ruecker.com/writing-good-workers-for-camunda-cloud-61d322cad862?utm_source=chatgpt.com)][8])

9. **书 — *Real-Life BPMN*（Jakob Freund & Bernd Rücker）**
   为什么看：不是 PVM 源码，但把 BPMN 语义/建模和引擎行为联系起来阅读，能更好理解 PVM 为什么要这样实现。推荐团队成员至少浏览书中关于子流程/多实例/事务边界的章节。([[亚马逊](https://www.amazon.com/Real-Life-BPMN-introductions-CMMN-DMN/dp/1541163443?utm_source=chatgpt.com)][9])

10. **实践教程（Baeldung、Medium、Dev.to 等）和开源示例工程**（Camunda examples / community repos）
    为什么看：快速上手、复现问题（例如在 spring-boot 嵌入式场景跑一个含 asyncBefore/asyncAfter 的流程并观察 DB）。([[Baeldung on Kotlin](https://www.baeldung.com/spring-boot-embedded-camunda?utm_source=chatgpt.com)][10])

---

# 视频 & 会议（补脑 + 速成）

11. **CamundaCon / Camunda 线上会议录像** — 常有“引擎内部”、“运维实战”话题的 talk（适合把复杂概念视觉化）。
    为什么看：演讲通常包含实战案例、Do/Don’t，极适合团队培训。([[Camunda](https://camunda.com/ccon-video/behind-the-scenes-of-camundacon-day-1-part-1/?utm_source=chatgpt.com)][11])

---

# 建议的学习路径（2–4 小时 / 人）

1. 快速预习（30–45min）：读 Camunda Manual 中 Execution / Job Executor 小节 + 看 Job Executor 博客。([[Camunda](https://docs.camunda.org/manual/latest/?utm_source=chatgpt.com)][1])
2. 源码连读（60–90min）：打开 `org.camunda.bpm.engine.impl.pvm.runtime.operation` 下的 `PvmAtomicOperation*` 实现，跟着 `AtomicOperationInvocation` 看调用链。([[Camunda](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.8/org/camunda/bpm/engine/impl/interceptor/AtomicOperationInvocation.html?utm_source=chatgpt.com)][12])
3. 实验演练（30–60min）：用 camunda-examples 或本地 spring-boot demo，建一个包含 `asyncBefore/asyncAfter` 的流程，观察 `ACT_RU_JOB` / `ACT_RU_EXECUTION` 的变化并模拟失败。([[GitHub](https://github.com/camunda/camunda-bpm-examples?utm_source=chatgpt.com)][13])
4. 深度讨论（30min）：团队分享遇到的疑问（比如 execution tree 在并发分支的变化、哪些 AtomicOperation 会创建 Job、Job 优先级/独占行为等），把 forum 和 blog 的案例补进来。([[Camunda Forum](https://forum.camunda.io/uploads/short-url/a1NuWf1aAQLAwDVK1P3aTl3uljJ.pdf?utm_source=chatgpt.com)][6])

---

# 我可以帮你做的事（选一项回复我就做）

* A. 把上面**阅读清单**做成一页可打印的参考卡（PDF）。
* B. 为小组准备**2×10–12 分钟的速成幻灯片**（重点：PVM 核心、AtomicOperations 时序图、JobExecutor 调试步骤）。
* C. 提取并生成一个 **最小可运行 demo**（Spring Boot + BPMN + JavaDelegate），含观察 DB 的步骤和 SQL。

你要哪一个？（回复 A / B / C）或者直接说“先给我一份 PDF”，我立刻把对应产物准备好。

[1]: https://docs.camunda.org/manual/latest/?utm_source=chatgpt.com "Camunda 7 documentation | docs.camunda.org"
[2]: https://docs.camunda.org/javadoc/camunda-bpm-platform/7.8/org/camunda/bpm/engine/impl/pvm/runtime/operation/PvmAtomicOperation.html?utm_source=chatgpt.com "PvmAtomicOperation (Camunda BPM Javadocs 7.8.14-ee)"
[3]: https://github.com/camunda/camunda-bpm-platform?utm_source=chatgpt.com "GitHub - camunda/camunda-bpm-platform: C7 CE enters ..."
[4]: https://camunda.com/blog/2019/10/job-executor-what-is-going-on-in-my-process-engine/?utm_source=chatgpt.com "The Job Executor: What Is Going on in My Process Engine?"
[5]: https://camunda.com/blog/2015/09/scaling-camunda-bpm-in-cluster-job/?utm_source=chatgpt.com "Scaling Camunda BPM in a Cluster: Job Executors and ..."
[6]: https://forum.camunda.io/uploads/short-url/a1NuWf1aAQLAwDVK1P3aTl3uljJ.pdf?utm_source=chatgpt.com "PVM-Execution-Tree.md at master"
[7]: https://forum.camunda.io/?utm_source=chatgpt.com "Camunda Forum - Community discussion on Camunda ..."
[8]: https://blog.bernd-ruecker.com/writing-good-workers-for-camunda-cloud-61d322cad862?utm_source=chatgpt.com "Writing Good Workers For Camunda Cloud | by Bernd Rücker"
[9]: https://www.amazon.com/Real-Life-BPMN-introductions-CMMN-DMN/dp/1541163443?utm_source=chatgpt.com "Real-Life BPMN: With introductions to CMMN and DMN"
[10]: https://www.baeldung.com/spring-boot-embedded-camunda?utm_source=chatgpt.com "Running Spring Boot Applications with the Embedded ..."
[11]: https://camunda.com/ccon-video/behind-the-scenes-of-camundacon-day-1-part-1/?utm_source=chatgpt.com "Behind the Scenes: Day 1 Pre-show"
[12]: https://docs.camunda.org/javadoc/camunda-bpm-platform/7.8/org/camunda/bpm/engine/impl/interceptor/AtomicOperationInvocation.html?utm_source=chatgpt.com "AtomicOperationInvocation (Camunda BPM Javadocs 7.8. ..."
[13]: https://github.com/camunda/camunda-bpm-examples?utm_source=chatgpt.com "A collection of usage examples for Camunda Platform ..."




