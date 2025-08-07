<html>
<body>
<!--StartFragment--><html><head></head><body><p>以下从<strong>定义</strong>、<strong>执行语义</strong>和<strong>适用场景</strong>三个维度来对比 Terminate Event 和 Error End Event。</p>
<hr>
<h2>1. 定义与图形符号</h2>

事件类型 | BPMN 图形 | 描述
-- | -- | --
Terminate Event |   | 普通结束事件圆圈内含一个实心方块。表示立即终止整个流程实例（或子流程）的所有执行。
Error End Event |   | 结束事件圆圈内含一个闪电状图案。触发一个 Error，并将其抛回到最近的捕获错误边界事件或Error Boundary Event。


<hr>
<h2>3. 推荐使用场景</h2>
<h3>A. Terminate Event</h3>
<ul>
<li>
<p><strong>彻底中止流程实例</strong><br>
当业务场景需要<strong>无条件</strong>、<strong>立即</strong>地停止整个流程，不再保留任何后续活动时使用。</p>
<ul>
<li>
<p>例如：用户手动取消订单，需要终止所有后续审批、通知等任务。</p>
</li>
</ul>
</li>
<li>
<p><strong>子流程内部“快速退出”</strong><br>
在多分支并行的嵌套子流程里，当某一分支达到关键条件时，需要立即停止其余所有分支并结束子流程。</p>
<ul>
<li>
<p>例如：并行计算中某一分支发现致命错误，直接跳出整个子流程。</p>
</li>
</ul>
</li>
</ul>
<h3>B. Error End Event</h3>
<ul>
<li>
<p><strong>异常“抛出—捕获”模式</strong><br>
当流程执行中出现可<strong>预见的业务异常</strong>，需要将异常信息传递给上层处理，而不是直接终止整个实例。</p>
<ul>
<li>
<p>例如：调用外部支付接口返回“余额不足”时，抛出 <code inline="">InsufficientFundsError</code>，由主流程捕获后走退款或人工审核分支。</p>
</li>
</ul>
</li>
<li>
<p><strong>分层错误处理</strong><br>
在子流程或 Service Task 周围配置 Error Boundary Event，使得局部错误能够被局部处理，不影响流程的其他部分。</p>
<ul>
<li>
<p>例如：子流程中某步骤失败，进入“重试流程”或“补偿子流程”，而不是让整个流程结束。</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>4. 实践建议</h2>
<ol>
<li>
<p><strong>明确失败意图</strong></p>
<ul>
<li>
<p><strong>Terminate</strong>：代表“<strong>我要终止，一切都停了</strong>”</p>
</li>
<li>
<p><strong>Error</strong>：代表“<strong>这里有个业务异常，需要专门处理</strong>”</p>
</li>
</ul>
</li>
<li>
<p><strong>流程可维护性</strong></p>
<ul>
<li>
<p>不要滥用 Terminate，否则未来难以插入补偿或人工干预步骤。</p>
</li>
<li>
<p>Error End Event 配合边界事件/子流程，能够形成更清晰的“异常处理”流程。</p>
</li>
</ul>
</li>
<li>
<p><strong>监控与告警</strong></p>
<ul>
<li>
<p>Terminate Event 在 Cockpit 中会以“已终止”实例统计；</p>
</li>
<li>
<p>Error End Event 会以“抛出错误”实例统计，可设置针对特定 Error Code 的告警或 SLA。</p>
</li>
</ul>
</li>
</ol>
<hr>
<p><strong>总结</strong>：</p>
<ul>
<li>
<p>当你需要“一键中断”，并且<strong>不打算再做任何补偿或处理</strong>时，用 <strong>Terminate End Event</strong>；</p>
</li>
<li>
<p>当你需要在“异常情况下切换到专门处理流程”，并可能<strong>继续执行后续分支</strong>时，用 <strong>Error End Event＋Error Handling</strong>。</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>