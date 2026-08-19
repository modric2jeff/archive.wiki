<html>
<body>
<!--StartFragment--><html><head></head><body><p>可以。先把一个容易混淆的点说清楚：</p><p><strong>Camunda 7 的“历史记录级别”和“历史数据清理”是两套独立机制。</strong><br>你现在看到几千万历史数据，尤其 <code inline="">ACT_HI_DETAIL</code> 里的流程变量变化记录很多，单纯把清理窗口改成 22:00–04:00，只能解决“旧数据删除”的问题，<strong>不会减少新产生的历史数据量</strong>。真正要控制增长速度，还需要调整 History Level。Camunda 7 官方定义中，<code inline="">full</code> 会记录包括变量更新在内的完整历史，而 <code inline="">activity</code> 只保留流程实例和活动实例等核心历史，不记录这些 detail。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/ProcessEngineConfiguration.html?utm_source=chatgpt.com" title="ProcessEngineConfiguration (Camunda Platform Javadocs 7.24.12-ee)">Camunda 7 文档</a>)</p><h2>1. Camunda 7 默认是否开启历史清理？</h2><h3>结论</h3><p><strong>不能简单理解为“默认自动每天清理”。</strong></p><p>Camunda 7 引擎有 <code inline="">historyCleanupEnabled</code> 这个开关，但自动定期清理还依赖 <strong>History Cleanup Batch Window</strong>。如果没有配置清理时间窗口，通常不会自行形成一个每天执行的自动清理窗口；此时可以通过 History Service / REST API 手工触发清理。Camunda 官方 REST API 也明确提供了 <code inline="">/history/cleanup/configuration</code> 查询当前清理窗口，以及 <code inline="">/history/cleanup/jobs</code> 查询清理 Job。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24-SNAPSHOT/org/camunda/bpm/engine/impl/cfg/ProcessEngineConfigurationImpl.html?utm_source=chatgpt.com" title="ProcessEngineConfigurationImpl (Camunda Platform Javadocs 7.24.1-SNAPSHOT)">Camunda 7 文档</a>)</p><p>另外，<strong>有没有可清理的数据，还取决于 History Time To Live（TTL）</strong>。History Cleanup 会按照流程定义、Decision、Case、Batch Operation 等对象的 TTL 判断哪些历史数据可以删除。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/HistoryService.html?utm_source=chatgpt.com" title="HistoryService (Camunda Platform Javadocs 7.23.16-ee)">Camunda 7 文档</a>)</p><p>所以实际运行中要同时看这几个维度：</p>
配置 | 作用
-- | --
history | 决定产生多少历史数据
historyCleanupEnabled | 当前引擎节点是否参与历史清理
historyCleanupBatchWindowStartTime | 清理窗口开始时间
historyCleanupBatchWindowEndTime | 清理窗口结束时间
historyTimeToLive / 流程定义 TTL | 历史数据保留多久
historyCleanupStrategy | 按结束时间还是 removal time 清理

<hr><h1>2. 配置每天 22:00 ～ 次日 04:00 清理</h1><p>你这个需求非常适合 Camunda 的 Batch Window：</p><pre><code class="language-text">22:00
   ↓
   清理窗口
   ↓
04:00（次日）</code></pre><p>Camunda 对跨午夜窗口是支持的：**当 End Time 小于 Start Time 时，会解释为跨到第二天。**也就是说：</p><pre><code class="language-text">Start = 22:00
End   = 04:00</code></pre><p>就是每天 22:00 到第二天 04:00。(<a href="https://forum.camunda.io/t/cannot-find-referenced-job-executor-with-name-default-jobexecutor-is-null/24045?utm_source=chatgpt.com" title="Cannot find referenced job executor with name 'default': jobExecutor is null - Discussion &amp; Questions - Camunda Forum">Camunda Forum</a>)</p><h3>Spring Boot / application.yml</h3><p>如果你是 Spring Boot 集成 Camunda 7，可以这样配置：</p><pre><code class="language-yaml">camunda:
  bpm:
    generic-properties:
      properties:
        historyCleanupEnabled: true
        historyCleanupBatchWindowStartTime: "22:00"
        historyCleanupBatchWindowEndTime: "04:00"

        # 推荐：按照结束时间清理
        historyCleanupStrategy: endTimeBased

        # 历史保留时间，例如 30 天
        historyTimeToLive: P30D</code></pre><p>其中：</p><pre><code class="language-text">historyCleanupBatchWindowStartTime = 22:00
historyCleanupBatchWindowEndTime   = 04:00</code></pre><p>是关键。</p><p>Camunda 官方配置中对应的字段就是 <code inline="">historyCleanupBatchWindowStartTime</code> / <code inline="">historyCleanupBatchWindowEndTime</code>，并且还支持按星期单独配置窗口。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/impl/cfg/ProcessEngineConfigurationImpl.html?utm_source=chatgpt.com" title="ProcessEngineConfigurationImpl (Camunda Platform Javadocs 7.24.12-ee)">Camunda 7 文档</a>)</p><h3>camunda.cfg.xml</h3><p>如果你使用传统 XML：</p><pre><code class="language-xml">&lt;property name="historyCleanupEnabled" value="true"/&gt;
&lt;property name="historyCleanupBatchWindowStartTime" value="22:00"/&gt;
&lt;property name="historyCleanupBatchWindowEndTime" value="04:00"/&gt;
&lt;property name="historyCleanupStrategy" value="endTimeBased"/&gt;
&lt;property name="historyTimeToLive" value="P30D"/&gt;</code></pre><h3>如果你是 Camunda Run</h3><p>Camunda Run 本质上也是 Spring Boot 配置，写在 <code inline="">application.yml</code> / <code inline="">default.yml</code> 的对应 Camunda 配置下面即可；Spring Boot 场景通常使用 <code inline="">generic-properties.properties</code> 这一层。Camunda 社区实际使用的配置形式也是：</p><pre><code class="language-yaml">camunda:
  bpm:
    generic-properties:
      properties:
        historyCleanupBatchWindowStartTime: "22:00"
        historyCleanupBatchWindowEndTime: "04:00"</code></pre><p>(<a href="https://forum.camunda.io/t/where-to-configure-history-cleanup-in-camunda-run/30120?utm_source=chatgpt.com" title="Where to configure history cleanup in Camunda RUN - Discussion &amp; Questions - Camunda Forum">Camunda Forum</a>)</p><hr><h1>3. 我更推荐你用什么清理策略？</h1><p>这里有两个策略：</p><pre><code class="language-text">endTimeBased
removalTimeBased</code></pre><p>官方定义：</p><ul><li><p><code inline="">endTimeBased</code>：根据历史实例的结束时间判断</p></li><li><p><code inline="">removalTimeBased</code>：根据 <code inline="">removal_time_</code> 判断何时删除。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/ProcessEngineConfiguration.html?utm_source=chatgpt.com" title="ProcessEngineConfiguration (Camunda Platform Javadocs 7.24.12-ee)">Camunda 7 文档</a>)</p></li></ul><p>对于你这种“业务系统历史数据定期删除”的场景，我更建议先使用：</p><pre><code class="language-yaml">historyCleanupStrategy: endTimeBased</code></pre><p>它比较直观。</p><p>如果你的系统以后需要更精细地管理 removal time，例如不同流程定义不同 TTL、希望把 removal time 的计算和清理体系统一起来，再考虑 <code inline="">removalTimeBased</code>。</p><hr><h1>4. 如何检查清理配置是否真正生效？</h1><p>这个问题非常重要。<strong>不要只看 application.yml 配置文件有没有写。</strong></p><p>建议从三个层面验证。</p><h2>第一层：REST API 看配置</h2><p>Camunda 提供：</p><pre><code class="language-http">GET /history/cleanup/configuration</code></pre><p>官方 API 返回类似：</p><pre><code class="language-json">{
  "batchWindowStartTime": "2026-08-19T22:00:00.000+0800",
  "batchWindowEndTime": "2026-08-20T04:00:00.000+0800",
  "enabled": "true"
}</code></pre><p>这个 API 是判断配置是否进入 Engine 的最直接办法。(<a href="https://docs.camunda.org/rest/camunda-bpm-platform/7.24-SNAPSHOT/?utm_source=chatgpt.com" title="Camunda Automation Platform 7.24.1-SNAPSHOT REST API">Camunda 7 文档</a>)</p><p>你至少应该看到：</p><pre><code class="language-text">enabled = true
start   = 22:00
end     = 04:00</code></pre><hr><h2>第二层：检查 Cleanup Job</h2><p>查询：</p><pre><code class="language-http">GET /history/cleanup/jobs</code></pre><p>这是现在推荐使用的 API；旧的：</p><pre><code class="language-http">GET /history/cleanup/job</code></pre><p>已经被标记为 deprecated。(<a href="https://docs.camunda.org/rest/camunda-bpm-platform/7.24-SNAPSHOT/?utm_source=chatgpt.com" title="Camunda Automation Platform 7.24.1-SNAPSHOT REST API">Camunda 7 文档</a>)</p><p>重点观察：</p><pre><code class="language-text">id
dueDate
retries
suspended
exceptionMessage</code></pre><p>例如：</p><pre><code class="language-text">dueDate = 2026-08-19 22:00:00
retries = 3
suspended = false</code></pre><p>说明已经生成了清理任务。</p><hr><h2>第三层：数据库观察历史数据变化</h2><p>例如你的数据库是 PostgreSQL，可以先看：</p><pre><code class="language-sql">SELECT COUNT(*)
FROM ACT_HI_DETAIL;</code></pre><p>再看：</p><pre><code class="language-sql">SELECT COUNT(*)
FROM ACT_HI_PROCINST;</code></pre><p>以及：</p><pre><code class="language-sql">SELECT COUNT(*)
FROM ACT_HI_ACTINST;</code></pre><p>连续观察几天。</p><p>更重要的是看：</p><pre><code class="language-sql">SELECT
    DATE(END_TIME_) AS dt,
    COUNT(*) AS cnt
FROM ACT_HI_PROCINST
WHERE END_TIME_ IS NOT NULL
GROUP BY DATE(END_TIME_)
ORDER BY dt DESC;</code></pre><p>以及：</p><pre><code class="language-sql">SELECT
    DATE(TIME_) AS dt,
    COUNT(*) AS cnt
FROM ACT_HI_DETAIL
GROUP BY DATE(TIME_)
ORDER BY dt DESC;</code></pre><p>这样你很容易判断：</p><blockquote><p>每天产生多少历史数据<br>每天清掉多少历史数据</p></blockquote><hr><h1>5. 你现在真正应该重点处理的，其实是 <code inline="">ACT_HI_DETAIL</code></h1><p>你说：</p><blockquote><p>特别是流程变量变化历史没有实际使用场景</p></blockquote><p>这个判断从架构角度看<strong>非常值得处理</strong>。</p><p>Camunda 7 的 History Level：</p><pre><code class="language-text">NONE
ACTIVITY
AUDIT
FULL</code></pre><p>官方定义里：</p><h3><code inline="">FULL</code></h3><p>记录完整历史，包括变量更新：</p><pre><code class="language-text">variable updates</code></pre><p>所以大量 <code inline="">ACT_HI_DETAIL</code>，非常典型地与 Full History 有关。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/ProcessEngineConfiguration.html?utm_source=chatgpt.com" title="ProcessEngineConfiguration (Camunda Platform Javadocs 7.24.12-ee)">Camunda 7 文档</a>)</p><h3><code inline="">ACTIVITY</code></h3><p>只记录：</p><pre><code class="language-text">Process Instance
Activity Instance</code></pre><p>不会记录那些详细的历史 Detail。官方明确说明 Activity Level 不记录 entity details。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/ProcessEngineConfiguration.html?utm_source=chatgpt.com" title="ProcessEngineConfiguration (Camunda Platform Javadocs 7.24.12-ee)">Camunda 7 文档</a>)</p><p>因此：</p><blockquote><p><strong>如果你们根本没有业务场景需要查询“某一个流程变量从 A → B → C 的全部变更历史”，那么长期使用 <code inline="">history=full</code> 往往是不划算的。</strong></p></blockquote><hr><h1>6. 推荐你重点评估：<code inline="">FULL → ACTIVITY</code></h1><p>例如现在：</p><pre><code class="language-yaml">camunda:
  bpm:
    history: full</code></pre><p>可以考虑调整成：</p><pre><code class="language-yaml">camunda:
  bpm:
    history: activity</code></pre><p>或者：</p><pre><code class="language-xml">&lt;property name="history" value="activity"/&gt;</code></pre><p>这样历史事件量通常会明显下降。Camunda 官方定义的 <code inline="">activity</code> 就是只保留流程实例及活动实例历史，而 <code inline="">full</code> 才包括变量更新。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/ProcessEngineConfiguration.html?utm_source=chatgpt.com" title="ProcessEngineConfiguration (Camunda Platform Javadocs 7.24.12-ee)">Camunda 7 文档</a>)</p><p>不过，这里有一个<strong>非常重要的风险点</strong>：</p><h3>改 History Level 不是“无损降级”</h3><p>如果你们现在线上已经依赖：</p><pre><code class="language-java">historyService.createHistoricVariableInstanceQuery()</code></pre><p>或者依赖：</p><pre><code class="language-java">historyService.createHistoricDetailQuery()</code></pre><p>来进行审计、报表、问题排查，那么从 <code inline="">full</code> 降成 <code inline="">activity</code> 会直接影响这些查询能够看到的数据。</p><p>所以正确做法应该是：</p><pre><code class="language-text">先找使用场景
      ↓
确认没有依赖 ACT_HI_DETAIL
      ↓
测试环境切换 activity
      ↓
验证业务
      ↓
生产切换</code></pre><hr><h1>7. 还有一个非常容易忽略的问题：清理 TTL</h1><p>例如你配置：</p><pre><code class="language-yaml">historyTimeToLive: P30D</code></pre><p>代表历史数据保留 30 天。</p><p>那么大致就是：</p><pre><code class="language-text">今天产生的已结束流程
        ↓
保留 30 天
        ↓
进入可清理范围
        ↓
22:00 ~ 04:00 被清理</code></pre><p>也就是说：</p><p><strong>“清理时间窗口” ≠ “数据保留时间”。</strong></p><p>这两个配置经常被混为一谈。</p><p>Camunda 的 History Cleanup API 会根据 process / decision / case 等对应的 History Time To Live 来确定哪些历史数据可以删除。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/HistoryService.html?utm_source=chatgpt.com" title="HistoryService (Camunda Platform Javadocs 7.23.16-ee)">Camunda 7 文档</a>)</p><hr><h1>8. 还有一个关键点：新部署流程的 TTL</h1><p>如果你们已经是 Camunda 7.20+，建议特别检查：</p><pre><code class="language-text">ACT_RE_PROCDEF.HISTORY_TTL_</code></pre><p>例如：</p><pre><code class="language-sql">SELECT
    KEY_,
    VERSION_,
    HISTORY_TTL_
FROM ACT_RE_PROCDEF
ORDER BY VERSION_ DESC;</code></pre><p>重点看是不是大量：</p><pre><code class="language-text">HISTORY_TTL_ = NULL</code></pre><p>或者是不是被统一设置成一个很大的值。</p><p>因为 Cleanup 必须有明确的 TTL 才能知道哪些数据应该被删除。Camunda 也提供 <code inline="">historyTimeToLive</code> 作为默认配置，并提供 <code inline="">enforceHistoryTimeToLive</code> 来强制要求资源拥有 TTL。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.21/org/camunda/bpm/engine/impl/cfg/ProcessEngineConfigurationImpl.html?utm_source=chatgpt.com" title="ProcessEngineConfigurationImpl (Camunda Platform Javadocs 7.21.13-ee)">Camunda 7 文档</a>)</p><p>在生产环境，我比较建议明确设置一个合理值，比如：</p><pre><code class="language-text">7 天
30 天
90 天
180 天</code></pre><p>不要简单地“永久保存全部历史”。</p><hr><h1>9. 对你这个系统，我建议的最终配置</h1><p>假设你们没有审计要求，不需要完整变量变更历史，我会优先考虑这样的方案：</p><pre><code class="language-yaml">camunda:
  bpm:
    # 大幅减少历史事件产生量
    history: activity

    generic-properties:
      properties:
        # 开启自动 History Cleanup
        historyCleanupEnabled: true

        # 每天 22:00 ~ 次日 04:00
        historyCleanupBatchWindowStartTime: "22:00"
        historyCleanupBatchWindowEndTime: "04:00"

        # 根据流程结束时间清理
        historyCleanupStrategy: endTimeBased

        # 历史保留 30 天
        historyTimeToLive: P30D</code></pre><p>这是我认为比较适合“<strong>大量流程实例 + 历史数据增长很快 + 不需要变量变更审计</strong>”的组合。</p><hr><h1>10. 但我不建议你直接在生产环境把 <code inline="">FULL</code> 改成 <code inline="">ACTIVITY</code></h1><p>最好先做一次数据分析。</p><p>尤其先查：</p><pre><code class="language-sql">SELECT COUNT(*) FROM ACT_HI_DETAIL;</code></pre><p>然后按类型统计：</p><pre><code class="language-sql">SELECT
    TYPE_,
    COUNT(*) AS CNT
FROM ACT_HI_DETAIL
GROUP BY TYPE_
ORDER BY CNT DESC;</code></pre><p>再按 <code inline="">NAME_</code> 看哪些变量最夸张：</p><pre><code class="language-sql">SELECT
    NAME_,
    COUNT(*) AS CNT
FROM ACT_HI_DETAIL
WHERE NAME_ IS NOT NULL
GROUP BY NAME_
ORDER BY CNT DESC;</code></pre><p>以及：</p><pre><code class="language-sql">SELECT
    PROC_DEF_KEY_,
    COUNT(*) AS CNT
FROM ACT_HI_DETAIL
GROUP BY PROC_DEF_KEY_
ORDER BY CNT DESC;</code></pre><p>这三个查询通常很快就能回答：</p><blockquote><p>到底是谁在制造这几千万历史记录。</p></blockquote><p>尤其是 <code inline="">NAME_</code> 维度，很可能会发现类似：</p><pre><code class="language-text">status             8,000,000
retryCount         5,000,000
currentStep        4,000,000
xxx                3,000,000
...</code></pre><p>这种变量可能在一个流程执行过程中被反复更新。</p><hr><h2>11. 一个更彻底的优化思路</h2><p>如果数据量已经达到“几千万”，我建议不要只做“清理”。</p><p>应该分成三个层次：</p><pre><code class="language-text">第一层：减少产生
    FULL → ACTIVITY

第二层：限制保留
    TTL = 7/30/90 天

第三层：限制清理时间
    每天 22:00 → 04:00</code></pre><p>这样才是从源头控制：</p><pre><code class="language-text">                 不控制
                   ↓
流程执行 → 大量历史产生 → 数据库不断膨胀
                         ↓
                    夜间删除</code></pre><p>变成：</p><pre><code class="language-text">流程执行
   ↓
只产生必要历史
   ↓
保留 30 天
   ↓
22:00~04:00 批量清理
   ↓
数据库稳定在可控规模</code></pre><p><strong>这个效果通常会比单纯调整 Cleanup Window 好得多。</strong></p><hr><h3>最后给你一个很实际的检查顺序</h3><p>你现在可以先在生产库执行这几条：</p><pre><code class="language-sql">-- 1. 看流程历史量
SELECT COUNT(*) FROM ACT_HI_PROCINST;

-- 2. 看 Detail 历史量
SELECT COUNT(*) FROM ACT_HI_DETAIL;

-- 3. 看 Detail 类型
SELECT TYPE_, COUNT(*)
FROM ACT_HI_DETAIL
GROUP BY TYPE_
ORDER BY COUNT(*) DESC;

-- 4. 看最疯狂的变量
SELECT NAME_, COUNT(*)
FROM ACT_HI_DETAIL
WHERE NAME_ IS NOT NULL
GROUP BY NAME_
ORDER BY COUNT(*) DESC;

-- 5. 看流程定义 TTL
SELECT KEY_, VERSION_, HISTORY_TTL_
FROM ACT_RE_PROCDEF
ORDER BY VERSION_ DESC;</code></pre><p>然后再调用：</p><pre><code class="language-http">GET /history/cleanup/configuration
GET /history/cleanup/jobs</code></pre><p>这两组数据基本就能判断出：</p><p><strong>① 有没有开启 Cleanup<br>② Cleanup 为什么没执行<br>③ 有没有 TTL<br>④ 哪类历史数据占空间最多<br>⑤ 是否值得从 <code inline="">FULL</code> 降到 <code inline="">ACTIVITY</code></strong></p><p>相关配置和 API 在 Camunda 7.22–7.24 官方文档中都有明确对应。(<a href="https://docs.camunda.org/rest/camunda-bpm-platform/7.24-SNAPSHOT/?utm_source=chatgpt.com" title="Camunda Automation Platform 7.24.1-SNAPSHOT REST API">Camunda 7 文档</a>)</p><p>如果你告诉我你们具体是 <strong>Camunda 7.x 的哪个版本 + Spring Boot / Tomcat / Camunda Run + MySQL / Oracle / PostgreSQL</strong>，我可以进一步给你一套<strong>针对你们版本可直接落地的 <code inline="">application.yml</code>/XML 配置，以及一组“检查历史表占用量 + Cleanup Job + TTL + ACT_HI_DETAIL 增长率”的 SQL</strong>。</p></body></html><!--EndFragment-->
</body>
</html>可以。先把一个容易混淆的点说清楚：

**Camunda 7 的“历史记录级别”和“历史数据清理”是两套独立机制。**
你现在看到几千万历史数据，尤其 `ACT_HI_DETAIL` 里的流程变量变化记录很多，单纯把清理窗口改成 22:00–04:00，只能解决“旧数据删除”的问题，**不会减少新产生的历史数据量**。真正要控制增长速度，还需要调整 History Level。Camunda 7 官方定义中，`full` 会记录包括变量更新在内的完整历史，而 `activity` 只保留流程实例和活动实例等核心历史，不记录这些 detail。([[Camunda 7 文档](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/ProcessEngineConfiguration.html?utm_source=chatgpt.com)][1])

## 1. Camunda 7 默认是否开启历史清理？

### 结论

**不能简单理解为“默认自动每天清理”。**

Camunda 7 引擎有 `historyCleanupEnabled` 这个开关，但自动定期清理还依赖 **History Cleanup Batch Window**。如果没有配置清理时间窗口，通常不会自行形成一个每天执行的自动清理窗口；此时可以通过 History Service / REST API 手工触发清理。Camunda 官方 REST API 也明确提供了 `/history/cleanup/configuration` 查询当前清理窗口，以及 `/history/cleanup/jobs` 查询清理 Job。([[Camunda 7 文档](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24-SNAPSHOT/org/camunda/bpm/engine/impl/cfg/ProcessEngineConfigurationImpl.html?utm_source=chatgpt.com)][2])

另外，**有没有可清理的数据，还取决于 History Time To Live（TTL）**。History Cleanup 会按照流程定义、Decision、Case、Batch Operation 等对象的 TTL 判断哪些历史数据可以删除。([[Camunda 7 文档](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/HistoryService.html?utm_source=chatgpt.com)][3])

所以实际运行中要同时看这几个维度：

| 配置                                   | 作用                      |
| ------------------------------------ | ----------------------- |
| `history`                            | 决定产生多少历史数据              |
| `historyCleanupEnabled`              | 当前引擎节点是否参与历史清理          |
| `historyCleanupBatchWindowStartTime` | 清理窗口开始时间                |
| `historyCleanupBatchWindowEndTime`   | 清理窗口结束时间                |
| `historyTimeToLive` / 流程定义 TTL       | 历史数据保留多久                |
| `historyCleanupStrategy`             | 按结束时间还是 removal time 清理 |

---

# 2. 配置每天 22:00 ～ 次日 04:00 清理

你这个需求非常适合 Camunda 的 Batch Window：

```text
22:00
   ↓
   清理窗口
   ↓
04:00（次日）
```

Camunda 对跨午夜窗口是支持的：**当 End Time 小于 Start Time 时，会解释为跨到第二天。**也就是说：

```text
Start = 22:00
End   = 04:00
```

就是每天 22:00 到第二天 04:00。([[Camunda Forum](https://forum.camunda.io/t/cannot-find-referenced-job-executor-with-name-default-jobexecutor-is-null/24045?utm_source=chatgpt.com)][4])

### Spring Boot / application.yml

如果你是 Spring Boot 集成 Camunda 7，可以这样配置：

```yaml
camunda:
  bpm:
    generic-properties:
      properties:
        historyCleanupEnabled: true
        historyCleanupBatchWindowStartTime: "22:00"
        historyCleanupBatchWindowEndTime: "04:00"

        # 推荐：按照结束时间清理
        historyCleanupStrategy: endTimeBased

        # 历史保留时间，例如 30 天
        historyTimeToLive: P30D
```

其中：

```text
historyCleanupBatchWindowStartTime = 22:00
historyCleanupBatchWindowEndTime   = 04:00
```

是关键。

Camunda 官方配置中对应的字段就是 `historyCleanupBatchWindowStartTime` / `historyCleanupBatchWindowEndTime`，并且还支持按星期单独配置窗口。([[Camunda 7 文档](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/impl/cfg/ProcessEngineConfigurationImpl.html?utm_source=chatgpt.com)][5])

### camunda.cfg.xml

如果你使用传统 XML：

```xml
<property name="historyCleanupEnabled" value="true"/>
<property name="historyCleanupBatchWindowStartTime" value="22:00"/>
<property name="historyCleanupBatchWindowEndTime" value="04:00"/>
<property name="historyCleanupStrategy" value="endTimeBased"/>
<property name="historyTimeToLive" value="P30D"/>
```

### 如果你是 Camunda Run

Camunda Run 本质上也是 Spring Boot 配置，写在 `application.yml` / `default.yml` 的对应 Camunda 配置下面即可；Spring Boot 场景通常使用 `generic-properties.properties` 这一层。Camunda 社区实际使用的配置形式也是：

```yaml
camunda:
  bpm:
    generic-properties:
      properties:
        historyCleanupBatchWindowStartTime: "22:00"
        historyCleanupBatchWindowEndTime: "04:00"
```

([[Camunda Forum](https://forum.camunda.io/t/where-to-configure-history-cleanup-in-camunda-run/30120?utm_source=chatgpt.com)][6])

---

# 3. 我更推荐你用什么清理策略？

这里有两个策略：

```text
endTimeBased
removalTimeBased
```

官方定义：

* `endTimeBased`：根据历史实例的结束时间判断
* `removalTimeBased`：根据 `removal_time_` 判断何时删除。([[Camunda 7 文档](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/ProcessEngineConfiguration.html?utm_source=chatgpt.com)][1])

对于你这种“业务系统历史数据定期删除”的场景，我更建议先使用：

```yaml
historyCleanupStrategy: endTimeBased
```

它比较直观。

如果你的系统以后需要更精细地管理 removal time，例如不同流程定义不同 TTL、希望把 removal time 的计算和清理体系统一起来，再考虑 `removalTimeBased`。

---

# 4. 如何检查清理配置是否真正生效？

这个问题非常重要。**不要只看 application.yml 配置文件有没有写。**

建议从三个层面验证。

## 第一层：REST API 看配置

Camunda 提供：

```http
GET /history/cleanup/configuration
```

官方 API 返回类似：

```json
{
  "batchWindowStartTime": "2026-08-19T22:00:00.000+0800",
  "batchWindowEndTime": "2026-08-20T04:00:00.000+0800",
  "enabled": "true"
}
```

这个 API 是判断配置是否进入 Engine 的最直接办法。([[Camunda 7 文档](https://docs.camunda.org/rest/camunda-bpm-platform/7.24-SNAPSHOT/?utm_source=chatgpt.com)][7])

你至少应该看到：

```text
enabled = true
start   = 22:00
end     = 04:00
```

---

## 第二层：检查 Cleanup Job

查询：

```http
GET /history/cleanup/jobs
```

这是现在推荐使用的 API；旧的：

```http
GET /history/cleanup/job
```

已经被标记为 deprecated。([[Camunda 7 文档](https://docs.camunda.org/rest/camunda-bpm-platform/7.24-SNAPSHOT/?utm_source=chatgpt.com)][7])

重点观察：

```text
id
dueDate
retries
suspended
exceptionMessage
```

例如：

```text
dueDate = 2026-08-19 22:00:00
retries = 3
suspended = false
```

说明已经生成了清理任务。

---

## 第三层：数据库观察历史数据变化

例如你的数据库是 PostgreSQL，可以先看：

```sql
SELECT COUNT(*)
FROM ACT_HI_DETAIL;
```

再看：

```sql
SELECT COUNT(*)
FROM ACT_HI_PROCINST;
```

以及：

```sql
SELECT COUNT(*)
FROM ACT_HI_ACTINST;
```

连续观察几天。

更重要的是看：

```sql
SELECT
    DATE(END_TIME_) AS dt,
    COUNT(*) AS cnt
FROM ACT_HI_PROCINST
WHERE END_TIME_ IS NOT NULL
GROUP BY DATE(END_TIME_)
ORDER BY dt DESC;
```

以及：

```sql
SELECT
    DATE(TIME_) AS dt,
    COUNT(*) AS cnt
FROM ACT_HI_DETAIL
GROUP BY DATE(TIME_)
ORDER BY dt DESC;
```

这样你很容易判断：

> 每天产生多少历史数据
> 每天清掉多少历史数据

---

# 5. 你现在真正应该重点处理的，其实是 `ACT_HI_DETAIL`

你说：

> 特别是流程变量变化历史没有实际使用场景

这个判断从架构角度看**非常值得处理**。

Camunda 7 的 History Level：

```text
NONE
ACTIVITY
AUDIT
FULL
```

官方定义里：

### `FULL`

记录完整历史，包括变量更新：

```text
variable updates
```

所以大量 `ACT_HI_DETAIL`，非常典型地与 Full History 有关。([[Camunda 7 文档](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/ProcessEngineConfiguration.html?utm_source=chatgpt.com)][1])

### `ACTIVITY`

只记录：

```text
Process Instance
Activity Instance
```

不会记录那些详细的历史 Detail。官方明确说明 Activity Level 不记录 entity details。([[Camunda 7 文档](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/ProcessEngineConfiguration.html?utm_source=chatgpt.com)][1])

因此：

> **如果你们根本没有业务场景需要查询“某一个流程变量从 A → B → C 的全部变更历史”，那么长期使用 `history=full` 往往是不划算的。**

---

# 6. 推荐你重点评估：`FULL → ACTIVITY`

例如现在：

```yaml
camunda:
  bpm:
    history: full
```

可以考虑调整成：

```yaml
camunda:
  bpm:
    history: activity
```

或者：

```xml
<property name="history" value="activity"/>
```

这样历史事件量通常会明显下降。Camunda 官方定义的 `activity` 就是只保留流程实例及活动实例历史，而 `full` 才包括变量更新。([[Camunda 7 文档](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/ProcessEngineConfiguration.html?utm_source=chatgpt.com)][1])

不过，这里有一个**非常重要的风险点**：

### 改 History Level 不是“无损降级”

如果你们现在线上已经依赖：

```java
historyService.createHistoricVariableInstanceQuery()
```

或者依赖：

```java
historyService.createHistoricDetailQuery()
```

来进行审计、报表、问题排查，那么从 `full` 降成 `activity` 会直接影响这些查询能够看到的数据。

所以正确做法应该是：

```text
先找使用场景
      ↓
确认没有依赖 ACT_HI_DETAIL
      ↓
测试环境切换 activity
      ↓
验证业务
      ↓
生产切换
```

---

# 7. 还有一个非常容易忽略的问题：清理 TTL

例如你配置：

```yaml
historyTimeToLive: P30D
```

代表历史数据保留 30 天。

那么大致就是：

```text
今天产生的已结束流程
        ↓
保留 30 天
        ↓
进入可清理范围
        ↓
22:00 ~ 04:00 被清理
```

也就是说：

**“清理时间窗口” ≠ “数据保留时间”。**

这两个配置经常被混为一谈。

Camunda 的 History Cleanup API 会根据 process / decision / case 等对应的 History Time To Live 来确定哪些历史数据可以删除。([[Camunda 7 文档](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/HistoryService.html?utm_source=chatgpt.com)][3])

---

# 8. 还有一个关键点：新部署流程的 TTL

如果你们已经是 Camunda 7.20+，建议特别检查：

```text
ACT_RE_PROCDEF.HISTORY_TTL_
```

例如：

```sql
SELECT
    KEY_,
    VERSION_,
    HISTORY_TTL_
FROM ACT_RE_PROCDEF
ORDER BY VERSION_ DESC;
```

重点看是不是大量：

```text
HISTORY_TTL_ = NULL
```

或者是不是被统一设置成一个很大的值。

因为 Cleanup 必须有明确的 TTL 才能知道哪些数据应该被删除。Camunda 也提供 `historyTimeToLive` 作为默认配置，并提供 `enforceHistoryTimeToLive` 来强制要求资源拥有 TTL。([[Camunda 7 文档](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.21/org/camunda/bpm/engine/impl/cfg/ProcessEngineConfigurationImpl.html?utm_source=chatgpt.com)][8])

在生产环境，我比较建议明确设置一个合理值，比如：

```text
7 天
30 天
90 天
180 天
```

不要简单地“永久保存全部历史”。

---

# 9. 对你这个系统，我建议的最终配置

假设你们没有审计要求，不需要完整变量变更历史，我会优先考虑这样的方案：

```yaml
camunda:
  bpm:
    # 大幅减少历史事件产生量
    history: activity

    generic-properties:
      properties:
        # 开启自动 History Cleanup
        historyCleanupEnabled: true

        # 每天 22:00 ~ 次日 04:00
        historyCleanupBatchWindowStartTime: "22:00"
        historyCleanupBatchWindowEndTime: "04:00"

        # 根据流程结束时间清理
        historyCleanupStrategy: endTimeBased

        # 历史保留 30 天
        historyTimeToLive: P30D
```

这是我认为比较适合“**大量流程实例 + 历史数据增长很快 + 不需要变量变更审计**”的组合。

---

# 10. 但我不建议你直接在生产环境把 `FULL` 改成 `ACTIVITY`

最好先做一次数据分析。

尤其先查：

```sql
SELECT COUNT(*) FROM ACT_HI_DETAIL;
```

然后按类型统计：

```sql
SELECT
    TYPE_,
    COUNT(*) AS CNT
FROM ACT_HI_DETAIL
GROUP BY TYPE_
ORDER BY CNT DESC;
```

再按 `NAME_` 看哪些变量最夸张：

```sql
SELECT
    NAME_,
    COUNT(*) AS CNT
FROM ACT_HI_DETAIL
WHERE NAME_ IS NOT NULL
GROUP BY NAME_
ORDER BY CNT DESC;
```

以及：

```sql
SELECT
    PROC_DEF_KEY_,
    COUNT(*) AS CNT
FROM ACT_HI_DETAIL
GROUP BY PROC_DEF_KEY_
ORDER BY CNT DESC;
```

这三个查询通常很快就能回答：

> 到底是谁在制造这几千万历史记录。

尤其是 `NAME_` 维度，很可能会发现类似：

```text
status             8,000,000
retryCount         5,000,000
currentStep        4,000,000
xxx                3,000,000
...
```

这种变量可能在一个流程执行过程中被反复更新。

---

## 11. 一个更彻底的优化思路

如果数据量已经达到“几千万”，我建议不要只做“清理”。

应该分成三个层次：

```text
第一层：减少产生
    FULL → ACTIVITY

第二层：限制保留
    TTL = 7/30/90 天

第三层：限制清理时间
    每天 22:00 → 04:00
```

这样才是从源头控制：

```text
                 不控制
                   ↓
流程执行 → 大量历史产生 → 数据库不断膨胀
                         ↓
                    夜间删除
```

变成：

```text
流程执行
   ↓
只产生必要历史
   ↓
保留 30 天
   ↓
22:00~04:00 批量清理
   ↓
数据库稳定在可控规模
```

**这个效果通常会比单纯调整 Cleanup Window 好得多。**

---

### 最后给你一个很实际的检查顺序

你现在可以先在生产库执行这几条：

```sql
-- 1. 看流程历史量
SELECT COUNT(*) FROM ACT_HI_PROCINST;

-- 2. 看 Detail 历史量
SELECT COUNT(*) FROM ACT_HI_DETAIL;

-- 3. 看 Detail 类型
SELECT TYPE_, COUNT(*)
FROM ACT_HI_DETAIL
GROUP BY TYPE_
ORDER BY COUNT(*) DESC;

-- 4. 看最疯狂的变量
SELECT NAME_, COUNT(*)
FROM ACT_HI_DETAIL
WHERE NAME_ IS NOT NULL
GROUP BY NAME_
ORDER BY COUNT(*) DESC;

-- 5. 看流程定义 TTL
SELECT KEY_, VERSION_, HISTORY_TTL_
FROM ACT_RE_PROCDEF
ORDER BY VERSION_ DESC;
```

然后再调用：

```http
GET /history/cleanup/configuration
GET /history/cleanup/jobs
```

这两组数据基本就能判断出：

**① 有没有开启 Cleanup
② Cleanup 为什么没执行
③ 有没有 TTL
④ 哪类历史数据占空间最多
⑤ 是否值得从 `FULL` 降到 `ACTIVITY`**

相关配置和 API 在 Camunda 7.22–7.24 官方文档中都有明确对应。([[Camunda 7 文档](https://docs.camunda.org/rest/camunda-bpm-platform/7.24-SNAPSHOT/?utm_source=chatgpt.com)][7])

如果你告诉我你们具体是 **Camunda 7.x 的哪个版本 + Spring Boot / Tomcat / Camunda Run + MySQL / Oracle / PostgreSQL**，我可以进一步给你一套**针对你们版本可直接落地的 `application.yml`/XML 配置，以及一组“检查历史表占用量 + Cleanup Job + TTL + ACT_HI_DETAIL 增长率”的 SQL**。

[1]: https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/ProcessEngineConfiguration.html?utm_source=chatgpt.com "ProcessEngineConfiguration (Camunda Platform Javadocs 7.24.12-ee)"
[2]: https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24-SNAPSHOT/org/camunda/bpm/engine/impl/cfg/ProcessEngineConfigurationImpl.html?utm_source=chatgpt.com "ProcessEngineConfigurationImpl (Camunda Platform Javadocs 7.24.1-SNAPSHOT)"
[3]: https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/HistoryService.html?utm_source=chatgpt.com "HistoryService (Camunda Platform Javadocs 7.23.16-ee)"
[4]: https://forum.camunda.io/t/cannot-find-referenced-job-executor-with-name-default-jobexecutor-is-null/24045?utm_source=chatgpt.com "Cannot find referenced job executor with name 'default': jobExecutor is null - Discussion & Questions - Camunda Forum"
[5]: https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/impl/cfg/ProcessEngineConfigurationImpl.html?utm_source=chatgpt.com "ProcessEngineConfigurationImpl (Camunda Platform Javadocs 7.24.12-ee)"
[6]: https://forum.camunda.io/t/where-to-configure-history-cleanup-in-camunda-run/30120?utm_source=chatgpt.com "Where to configure history cleanup in Camunda RUN - Discussion & Questions - Camunda Forum"
[7]: https://docs.camunda.org/rest/camunda-bpm-platform/7.24-SNAPSHOT/?utm_source=chatgpt.com "Camunda Automation Platform 7.24.1-SNAPSHOT REST API"
[8]: https://docs.camunda.org/javadoc/camunda-bpm-platform/7.21/org/camunda/bpm/engine/impl/cfg/ProcessEngineConfigurationImpl.html?utm_source=chatgpt.com "ProcessEngineConfigurationImpl (Camunda Platform Javadocs 7.21.13-ee)"
<html>
<body>
<!--StartFragment--><html><head></head><body><p>可以明确回答：<strong>不能。Camunda 7.23 如果把 History Level 从 <code inline="">FULL</code> 降到 <code inline="">ACTIVITY</code>，就不能再通过 <code inline="">HistoricVariableInstance</code> 查询流程结束后的变量最终值。</strong></p><p>关键点在于：</p><ul><li><p><code inline="">HistoricVariableInstance</code> 本身就是“流程结束时变量的最后值”的历史对象；</p></li><li><p>Camunda 7.23 官方文档明确规定，它要求 <strong>History Level &gt;= <code inline="">AUDIT</code></strong>。也就是说，<code inline="">ACTIVITY</code> 不满足条件。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/history/HistoricVariableInstanceQuery.html?utm_source=chatgpt.com" title="HistoricVariableInstanceQuery (Camunda Platform Javadocs 7.23.15-ee)">Camunda Docs</a>)</p></li><li><p><code inline="">ACT_HI_DETAIL</code> 里的变量更新历史，则属于更细粒度的 Detail/Variable Update 历史，和 <code inline="">HistoricVariableInstance</code> 不是一回事。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/history/HistoricDetail.html?utm_source=chatgpt.com" title="HistoricDetail (Camunda Platform Javadocs 7.23.14-ee)">Camunda Docs</a>)</p></li></ul><p>所以你们的需求：</p><blockquote><p><strong>需要历史流程变量的最终值，但不需要变量中间变化过程</strong></p></blockquote><p>其实非常适合把 History Level 调整到：</p><h2><code inline="">AUDIT</code>，而不是 <code inline="">ACTIVITY</code></h2><p>这很可能正是你们要找的配置。</p><h3>三个级别可以这样理解</h3>
History Level | 流程/Activity历史 | 最终变量值 | 变量每次变化历史
-- | -- | -- | --
ACTIVITY | ✅ | ❌ | ❌
AUDIT | ✅ | ✅ | ❌
FULL | ✅ | ✅ | ✅

<p>Camunda 官方对 <code inline="">HistoricVariableInstance</code> 的定义就是“流程实例结束时变量的最后值”，并明确要求 History Level 至少是 <code inline="">AUDIT</code>。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/history/HistoricVariableInstance.html?utm_source=chatgpt.com" title="HistoricVariableInstance (Camunda Platform Javadocs 7.24.11-ee)">Camunda Docs</a>)</p><h3>所以你们应该优先考虑</h3><pre><code class="language-yaml">camunda:
  bpm:
    history: audit</code></pre><p>而不是：</p><pre><code class="language-yaml">camunda:
  bpm:
    history: activity</code></pre><p>这样你们仍然可以使用：</p><pre><code class="language-java">historyService
    .createHistoricVariableInstanceQuery()
    .processInstanceId(processInstanceId)
    .list();</code></pre><p>获取历史流程变量最终值。</p><hr><h2>这对你们的数据库优化非常关键</h2><p>你现在说：</p><blockquote><p>几千万数据，特别是流程变量变化历史没有实际使用场景。</p></blockquote><p>这意味着你们很可能根本没有必要使用：</p><pre><code class="language-text">FULL</code></pre><p>因为 <code inline="">FULL</code> 最大的问题之一，就是产生大量 Variable Update Detail。</p><p>而切换到：</p><pre><code class="language-text">FULL
  ↓
AUDIT</code></pre><p>更符合你们的业务诉求：</p><pre><code class="language-text">流程实例
   │
   ├── Activity 历史       ✅ 保留
   ├── 流程实例历史        ✅ 保留
   ├── 最终变量值          ✅ 保留
   └── 变量中间变化历史    ❌ 不再保留</code></pre><p>换句话说，你们其实可以做到：</p><blockquote><p><strong>“我要历史变量最终状态，但不要变量变更轨迹。”</strong></p></blockquote><p>Camunda 7 的 <code inline="">AUDIT</code> 正是更接近这个需求的 History Level。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/impl/history/HistoryLevelActivity.html?utm_source=chatgpt.com" title="HistoryLevelActivity (Camunda Platform Javadocs 7.23.14-ee)">Camunda Docs</a>)</p><hr><h2>还有一个细节要特别注意</h2><p>这里的“最终变量值”是针对 <strong>历史变量实例</strong> 而言的。</p><p>Camunda 的 <code inline="">HistoricVariableInstance</code> 描述的是：</p><blockquote><p>一个流程变量，在流程实例结束时的最后值。(<a href="https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/history/HistoricVariableInstance.html?utm_source=chatgpt.com" title="HistoricVariableInstance (Camunda Platform Javadocs 7.24.11-ee)">Camunda Docs</a>)</p></blockquote><p>因此你的查询场景应该是：</p><pre><code class="language-java">historyService
    .createHistoricVariableInstanceQuery()
    .processInstanceId(processInstanceId)
    .list();</code></pre><p>而不是：</p><pre><code class="language-java">historyService
    .createHistoricDetailQuery()
    ...</code></pre><p>后者查询的是变量更新等历史 Detail，正是你现在觉得数据量太大的那部分。Camunda 7.23 的 REST API 也把 Historic Detail 单独作为 <code inline="">/history/detail</code> 暴露，并且支持查询 variable update。(<a href="https://docs.camunda.org/rest/camunda-bpm-platform/7.23/?utm_source=chatgpt.com" title="Camunda Automation Platform 7.23.16 REST API">Camunda Docs</a>)</p><hr><h1>对你们当前环境，我建议的架构组合</h1><p>你们现在是：</p><pre><code class="language-text">Camunda 7.23
Spring Boot
PostgreSQL</code></pre><p>我会建议最终目标配置为：</p><pre><code class="language-yaml">camunda:
  bpm:
    history: audit

    generic-properties:
      properties:
        historyCleanupEnabled: true
        historyCleanupBatchWindowStartTime: "22:00"
        historyCleanupBatchWindowEndTime: "04:00"
        historyCleanupStrategy: endTimeBased</code></pre><p>然后再根据业务确定 TTL，例如：</p><pre><code class="language-yaml">historyTimeToLive: P30D</code></pre><p>整体效果：</p><pre><code class="language-text">                  Camunda 7.23
                       │
                       ▼
                 History = AUDIT
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
   Process History  Activity History  最终变量值
        ✅              ✅              ✅
                       │
                       ▼
              不记录变量中间变化
                       │
                       ▼
          每天 22:00 ~ 04:00 清理</code></pre><p>这比 <code inline="">ACTIVITY</code> 更适合你描述的需求。</p><hr><h2>但这里还有一个非常值得你们检查的问题</h2><p>即使把：</p><pre><code class="language-text">FULL → AUDIT</code></pre><p>之后，<strong>历史变量最终值本身还是会占数据库空间</strong>。</p><p>如果你们流程变量里存在大量：</p><pre><code class="language-text">大 JSON
Serializable Object
文件/Byte Array
大文本</code></pre><p>那么 <code inline="">AUDIT</code> 依然可能产生不少数据。</p><p>因此下一步我建议重点确认 PostgreSQL 里面这几个表到底各占多少：</p><pre><code class="language-text">ACT_HI_PROCINST
ACT_HI_ACTINST
ACT_HI_VARINST
ACT_HI_DETAIL
ACT_GE_BYTEARRAY</code></pre><p>特别是：</p><pre><code class="language-text">ACT_HI_DETAIL
ACT_HI_VARINST
ACT_GE_BYTEARRAY</code></pre><p>这三个。</p><p><strong>如果你把下面几个 SQL 的结果贴给我，我可以进一步帮你判断从 <code inline="">FULL → AUDIT</code> 后大概能减少哪一部分数据，以及 PostgreSQL 是否还存在 ByteArray/大变量导致的隐藏增长：</strong></p><pre><code class="language-sql">SELECT relname,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size,
       pg_total_relation_size(relid) AS bytes
FROM pg_catalog.pg_statio_user_tables
WHERE relname LIKE 'act_hi_%'
   OR relname = 'act_ge_bytearray'
ORDER BY bytes DESC;</code></pre><p>以及：</p><pre><code class="language-sql">SELECT TYPE_, COUNT(*)
FROM ACT_HI_DETAIL
GROUP BY TYPE_
ORDER BY COUNT(*) DESC;</code></pre><p>还有：</p><pre><code class="language-sql">SELECT NAME_, COUNT(*)
FROM ACT_HI_DETAIL
WHERE NAME_ IS NOT NULL
GROUP BY NAME_
ORDER BY COUNT(*) DESC
LIMIT 30;</code></pre><p>这三组结果基本就能把你们“几千万历史数据究竟是哪里来的”定位出来。</p></body></html><!--EndFragment-->
</body>
</html>可以明确回答：**不能。Camunda 7.23 如果把 History Level 从 `FULL` 降到 `ACTIVITY`，就不能再通过 `HistoricVariableInstance` 查询流程结束后的变量最终值。**

关键点在于：

* `HistoricVariableInstance` 本身就是“流程结束时变量的最后值”的历史对象；
* Camunda 7.23 官方文档明确规定，它要求 **History Level >= `AUDIT`**。也就是说，`ACTIVITY` 不满足条件。([[Camunda Docs](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/history/HistoricVariableInstanceQuery.html?utm_source=chatgpt.com)][1])
* `ACT_HI_DETAIL` 里的变量更新历史，则属于更细粒度的 Detail/Variable Update 历史，和 `HistoricVariableInstance` 不是一回事。([[Camunda Docs](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/history/HistoricDetail.html?utm_source=chatgpt.com)][2])

所以你们的需求：

> **需要历史流程变量的最终值，但不需要变量中间变化过程**

其实非常适合把 History Level 调整到：

## `AUDIT`，而不是 `ACTIVITY`

这很可能正是你们要找的配置。

### 三个级别可以这样理解

| History Level | 流程/Activity历史 | 最终变量值 | 变量每次变化历史 |
| ------------- | ------------- | ----- | -------- |
| `ACTIVITY`    | ✅             | ❌     | ❌        |
| `AUDIT`       | ✅             | ✅     | ❌        |
| `FULL`        | ✅             | ✅     | ✅        |

Camunda 官方对 `HistoricVariableInstance` 的定义就是“流程实例结束时变量的最后值”，并明确要求 History Level 至少是 `AUDIT`。([[Camunda Docs](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/history/HistoricVariableInstance.html?utm_source=chatgpt.com)][3])

### 所以你们应该优先考虑

```yaml
camunda:
  bpm:
    history: audit
```

而不是：

```yaml
camunda:
  bpm:
    history: activity
```

这样你们仍然可以使用：

```java
historyService
    .createHistoricVariableInstanceQuery()
    .processInstanceId(processInstanceId)
    .list();
```

获取历史流程变量最终值。

---

## 这对你们的数据库优化非常关键

你现在说：

> 几千万数据，特别是流程变量变化历史没有实际使用场景。

这意味着你们很可能根本没有必要使用：

```text
FULL
```

因为 `FULL` 最大的问题之一，就是产生大量 Variable Update Detail。

而切换到：

```text
FULL
  ↓
AUDIT
```

更符合你们的业务诉求：

```text
流程实例
   │
   ├── Activity 历史       ✅ 保留
   ├── 流程实例历史        ✅ 保留
   ├── 最终变量值          ✅ 保留
   └── 变量中间变化历史    ❌ 不再保留
```

换句话说，你们其实可以做到：

> **“我要历史变量最终状态，但不要变量变更轨迹。”**

Camunda 7 的 `AUDIT` 正是更接近这个需求的 History Level。([[Camunda Docs](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/impl/history/HistoryLevelActivity.html?utm_source=chatgpt.com)][4])

---

## 还有一个细节要特别注意

这里的“最终变量值”是针对 **历史变量实例** 而言的。

Camunda 的 `HistoricVariableInstance` 描述的是：

> 一个流程变量，在流程实例结束时的最后值。([[Camunda Docs](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/history/HistoricVariableInstance.html?utm_source=chatgpt.com)][3])

因此你的查询场景应该是：

```java
historyService
    .createHistoricVariableInstanceQuery()
    .processInstanceId(processInstanceId)
    .list();
```

而不是：

```java
historyService
    .createHistoricDetailQuery()
    ...
```

后者查询的是变量更新等历史 Detail，正是你现在觉得数据量太大的那部分。Camunda 7.23 的 REST API 也把 Historic Detail 单独作为 `/history/detail` 暴露，并且支持查询 variable update。([[Camunda Docs](https://docs.camunda.org/rest/camunda-bpm-platform/7.23/?utm_source=chatgpt.com)][5])

---

# 对你们当前环境，我建议的架构组合

你们现在是：

```text
Camunda 7.23
Spring Boot
PostgreSQL
```

我会建议最终目标配置为：

```yaml
camunda:
  bpm:
    history: audit

    generic-properties:
      properties:
        historyCleanupEnabled: true
        historyCleanupBatchWindowStartTime: "22:00"
        historyCleanupBatchWindowEndTime: "04:00"
        historyCleanupStrategy: endTimeBased
```

然后再根据业务确定 TTL，例如：

```yaml
historyTimeToLive: P30D
```

整体效果：

```text
                  Camunda 7.23
                       │
                       ▼
                 History = AUDIT
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
   Process History  Activity History  最终变量值
        ✅              ✅              ✅
                       │
                       ▼
              不记录变量中间变化
                       │
                       ▼
          每天 22:00 ~ 04:00 清理
```

这比 `ACTIVITY` 更适合你描述的需求。

---

## 但这里还有一个非常值得你们检查的问题

即使把：

```text
FULL → AUDIT
```

之后，**历史变量最终值本身还是会占数据库空间**。

如果你们流程变量里存在大量：

```text
大 JSON
Serializable Object
文件/Byte Array
大文本
```

那么 `AUDIT` 依然可能产生不少数据。

因此下一步我建议重点确认 PostgreSQL 里面这几个表到底各占多少：

```text
ACT_HI_PROCINST
ACT_HI_ACTINST
ACT_HI_VARINST
ACT_HI_DETAIL
ACT_GE_BYTEARRAY
```

特别是：

```text
ACT_HI_DETAIL
ACT_HI_VARINST
ACT_GE_BYTEARRAY
```

这三个。

**如果你把下面几个 SQL 的结果贴给我，我可以进一步帮你判断从 `FULL → AUDIT` 后大概能减少哪一部分数据，以及 PostgreSQL 是否还存在 ByteArray/大变量导致的隐藏增长：**

```sql
SELECT relname,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size,
       pg_total_relation_size(relid) AS bytes
FROM pg_catalog.pg_statio_user_tables
WHERE relname LIKE 'act_hi_%'
   OR relname = 'act_ge_bytearray'
ORDER BY bytes DESC;
```

以及：

```sql
SELECT TYPE_, COUNT(*)
FROM ACT_HI_DETAIL
GROUP BY TYPE_
ORDER BY COUNT(*) DESC;
```

还有：

```sql
SELECT NAME_, COUNT(*)
FROM ACT_HI_DETAIL
WHERE NAME_ IS NOT NULL
GROUP BY NAME_
ORDER BY COUNT(*) DESC
LIMIT 30;
```

这三组结果基本就能把你们“几千万历史数据究竟是哪里来的”定位出来。

[1]: https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/history/HistoricVariableInstanceQuery.html?utm_source=chatgpt.com "HistoricVariableInstanceQuery (Camunda Platform Javadocs 7.23.15-ee)"
[2]: https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/history/HistoricDetail.html?utm_source=chatgpt.com "HistoricDetail (Camunda Platform Javadocs 7.23.14-ee)"
[3]: https://docs.camunda.org/javadoc/camunda-bpm-platform/7.24/org/camunda/bpm/engine/history/HistoricVariableInstance.html?utm_source=chatgpt.com "HistoricVariableInstance (Camunda Platform Javadocs 7.24.11-ee)"
[4]: https://docs.camunda.org/javadoc/camunda-bpm-platform/7.23/org/camunda/bpm/engine/impl/history/HistoryLevelActivity.html?utm_source=chatgpt.com "HistoryLevelActivity (Camunda Platform Javadocs 7.23.14-ee)"
[5]: https://docs.camunda.org/rest/camunda-bpm-platform/7.23/?utm_source=chatgpt.com "Camunda Automation Platform 7.23.16 REST API"