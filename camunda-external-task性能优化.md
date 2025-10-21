<html>
<body>
<!--StartFragment--><html><head></head><body><p>非常好 👍，那就能更精确地分析。<br>
Camunda 7.23 + <code inline="">ExternalTaskClient</code>（Java SDK）这种组合在高并发场景下，<strong>complete 接口变慢</strong>主要是由两个方向共同影响：</p>
<ul>
<li>
<p>Worker SDK 的<strong>同步阻塞模型</strong>；</p>
</li>
<li>
<p>Engine 在处理 complete 时的<strong>数据库事务与锁</strong>。</p>
</li>
</ul>
<p>我们来分层看最有效的方案。</p>
<hr>
<h2>🧩 一、Worker层性能优化（首要）</h2>
<p><code inline="">ExternalTaskClient</code> 默认是<strong>阻塞式</strong>调用 complete() 的，这在并发场景下是瓶颈关键。</p>
<h3>✅ 1. 启用异步 Complete 模式</h3>
<p>默认实现使用 <code inline="">RestTemplate</code>（同步 HTTP），可以换成异步调用。</p>
<p>有两种方式：</p>
<h4>方案 A：自定义 <code inline="">HttpClientProvider</code></h4>
<p>在构建 client 时注入自定义 HTTP 客户端：</p>
<pre><code class="language-java">ExternalTaskClient client = ExternalTaskClient.create()
  .baseUrl("http://localhost:8080/engine-rest")
  .asyncResponseTimeout(10000)
  .maxTasks(10)
  .lockDuration(60000)
  .httpClientProvider(() -&gt; HttpClients.custom()
      .setMaxConnTotal(200)
      .setMaxConnPerRoute(100)
      .build())
  .build();
</code></pre>
<p>👉 这样至少能解决<strong>连接复用与阻塞等待</strong>问题。</p>
<h4>方案 B：异步上报 complete()</h4>
<p>如果你对性能要求更高，可以在 worker 执行逻辑中用独立线程异步 complete：</p>
<pre><code class="language-java">CompletableFuture.runAsync(() -&gt; {
    externalTaskService.complete(externalTask, variables);
});
</code></pre>
<p>或者通过 Reactor / Spring WebClient：</p>
<pre><code class="language-java">webClient.post()
    .uri("/engine-rest/external-task/{id}/complete", id)
    .bodyValue(payload)
    .retrieve()
    .toBodilessEntity()
    .subscribe();
</code></pre>
<p>👉 这样 worker 可以立即处理下一个任务，不受 HTTP 返回时间影响。</p>
<hr>
<h2>🧮 二、Engine层事务和数据库优化</h2>
<h3>✅ 1. 异步流转（最重要）</h3>
<p>在你的 BPMN 模型中，在外部任务节点后加上：</p>
<pre><code class="language-xml">&lt;bpmn:serviceTask id="TaskA" camunda:type="external" camunda:topic="myTopic"
                  camunda:asyncAfter="true" /&gt;
</code></pre>
<p>这样 Camunda 在 complete 时不会<strong>在同一事务中继续执行下一个节点</strong>，<br>
可以显著降低单次 <code inline="">/complete</code> 的事务耗时。</p>
<blockquote>
<p>通常这种方式能把 2~3s 的提交延迟降到 &lt;300ms。</p>
</blockquote>
<hr>
<h3>✅ 2. 减少历史记录写入</h3>
<p>如果历史级别是 <code inline="">full</code>，每个 complete 都会写多张表 (<code inline="">ACT_HI_ACTINST</code>, <code inline="">ACT_HI_DETAIL</code> 等)。<br>
可以降为：</p>
<pre><code class="language-properties">camunda.bpm.history-level=audit
</code></pre>
<p>或仅保留：</p>
<pre><code class="language-properties">camunda.bpm.history-level=activity
</code></pre>
<p>对性能提升很明显。</p>
<hr>
<h3>✅ 3. 数据库层优化</h3>
<ul>
<li>
<p>增加 <code inline="">ACT_HI_ACTINST.PROC_INST_ID_</code>, <code inline="">ACT_RU_EXECUTION.PROC_INST_ID_</code> 等索引；</p>
</li>
<li>
<p>使用独立数据库连接池（HikariCP poolSize ≥ 30）；</p>
</li>
<li>
<p>若部署单节点，可打开 <code inline="">spring.datasource.hikari.isolateInternalQueries=true</code>。</p>
</li>
</ul>
<hr>
<h2>⚙️ 三、Camunda 配置层优化</h2>

配置项 | 推荐值 | 说明
-- | -- | --
asyncResponseTimeout | 10–15s | Worker long polling 时使用
maxTasks | 根据 worker 核数调整（通常 = CPU×2） | 控制 fetch 并发量
lockDuration | 60–120s | 避免频繁 fetch
requestTimeout | 5s | 限制 HTTP 阻塞



<html>
<body>
<!--StartFragment--><html><head></head><body><p>这个问题非常典型 👍，涉及 <strong>Camunda External Task 模式下的 HTTP 完成接口性能瓶颈</strong>。我们可以系统地分析并优化。<br>
在深入优化前，我先确认一下你的背景：你熟悉 Spring Boot、Camunda 7（非 8），并且现在的 worker 是自己实现的 Java ExternalTaskClient，对吧？</p>
<hr>
<h3>一、首先要理解问题根源</h3>
<p>当 External Task Worker 调用：</p>
<pre><code class="language-http">POST /engine-rest/external-task/{id}/complete
</code></pre>
<p>时，Camunda 在内部会执行：</p>
<ol>
<li>
<p><strong>数据库写操作</strong>：更新 <code inline="">ACT_RU_TASK</code>, <code inline="">ACT_RU_EXECUTION</code>, <code inline="">ACT_HI_*</code> 等表；</p>
</li>
<li>
<p><strong>触发 PVM 引擎继续流转</strong>（即下一个流程节点激活）；</p>
</li>
<li>
<p><strong>如果历史级别较高</strong>（例如 full），还会写入大量历史记录；</p>
</li>
<li>
<p><strong>返回 HTTP 响应前事务提交</strong>。</p>
</li>
</ol>
<p>所以 <code inline="">complete()</code> 的延迟大多是事务提交、锁竞争或数据库 IO 引起的，而不是 HTTP 本身。</p>
<hr>
<h3>二、常见瓶颈来源</h3>

层面 | 典型问题 | 说明
-- | -- | --
数据库层 | 大量更新/插入历史表 (ACT_HI_*) 慢 | Full history 级别会导致瓶颈
事务锁 | 同一流程实例上执行并发任务 | Camunda 的执行树锁会串行化同实例内任务提交
HTTP I/O | Worker 多线程上报但使用阻塞HTTP客户端 | 同步请求导致 TPS 限制
Camunda Engine配置 | 默认线程池不足、事务同步执行 | 尤其是 Spring Boot 内嵌Tomcat下的同步Servlet
外部任务批量提交缺失 | 每个 task 独立请求 | 没有批量 complete 机制


<hr>
<p>我建议你先提供两项具体信息，我可以帮你针对性给出优化组合方案：</p>
<ol>
<li>
<p>你的 <strong>Camunda 版本号</strong>？（例如 7.18 / 7.21 / 7.23）</p>
</li>
<li>
<p>你的 worker 实现方式？（使用 <code inline="">ExternalTaskClient</code> 还是自定义 HTTP 实现？）</p>
</li>
</ol>
<hr>
<p>我们可以从这两点入手，选出最合适的优化路径。<br>
你能先告诉我这两个信息吗？</p></body></html><!--EndFragment-->
</body>
</html>








<hr>
<p>要不要我帮你给出一个「Camunda 7.23 + ExternalTaskClient 异步上报 + asyncAfter 模型」的完整示例配置（BPMN + Java Worker）？<br>
那样你可以直接验证 TPS 能提升多少。</p></body></html><!--EndFragment-->
</body>
</html>