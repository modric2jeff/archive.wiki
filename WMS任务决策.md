<html>
<body>
<!--StartFragment--><html><head></head><body><p>这个场景已经比前面讨论的“通用策略引擎”更明确了。你们实际上是在做一个 <strong>WMS Inbound Directed Putaway / Process Routing / Task Assignment 策略平台</strong>。</p><p>我调研了 SAP EWM、Oracle WMS Cloud、Infor WMS、Blue Yonder、Softeon 等产品后，一个非常明显的共性是：</p><blockquote><p><strong>成熟 WMS 很少把“入库规则、库位决策、路线决策、人员分配”全部塞进一个规则引擎。通常是“策略分层 + 任务调度 + 路由执行”几个机制组合。</strong></p></blockquote><p>其中 <strong>Oracle、Infor 和 SAP 的建模方式非常值得借鉴</strong>。(<a href="https://docs.oracle.com/en/cloud/saas/warehouse-management/26c/owmim/set-up-putaway-rules.html?utm_source=chatgpt.com" title="Set Up Putaway Rules">Oracle Docs</a>)</p><hr><h1>一、先把你们这个需求重新定义一下</h1><p>例如收到一托货：</p><pre><code class="language-text">物料：A001
物料类型：电子元件
货主：客户A
数量：20箱
批次：20260910
是否危险品：否
保质期：2027-03-01
入库门：DOOR-01
当前状态：待质检</code></pre><p>用户希望配置：</p><pre><code class="language-text">如果：
    物料类型 = 电子元件
    AND 货主 = 客户A
    AND 需要质检 = 是

那么：
    入库流程 = 收货 → QC → 暂存区 → 上架
    目标库区 = E-AREA
    作业组 = QC_TEAM
    设备 = Forklift</code></pre><p>另一个规则：</p><pre><code class="language-text">如果：
    物料危险品 = 是

那么：
    路线 = 收货 → 危化品暂存区 → 危化品库区
    作业组 = HAZMAT_TEAM
    优先级 = 90</code></pre><p>注意这里已经包含了 <strong>4 个不同问题</strong>：</p><pre><code class="language-text">① 这批货应该走什么流程？
② 最终应该进入哪个库区/库位？
③ 中间需要经过哪些站点？
④ 哪个作业组/人员/设备来执行？</code></pre><p><strong>建议不要把四件事设计成一个 Action。</strong></p><hr><h1>二、我建议你们采用“策略编排 + 决策表”的机制</h1><p>我最推荐的整体模型是：</p><pre><code class="language-text">                Inbound Receipt
                       │
                       ▼
              ┌──────────────────┐
              │ Context Builder   │
              │ 构造策略输入上下文 │
              └────────┬─────────┘
                       │
                       ▼
              ┌──────────────────┐
              │ Strategy Engine  │
              │ 规则匹配/优先级    │
              └────────┬─────────┘
                       │
          ┌────────────┼─────────────┐
          ▼            ▼             ▼
     Process Route  Putaway      Work Assignment
       Decision     Decision        Decision
          │            │             │
          ▼            ▼             ▼
      流程模板       库区/库位      作业组/技能/设备
          │            │             │
          └────────────┼─────────────┘
                       ▼
                Task Generation
                       │
                       ▼
                Task Dispatch
                       │
                       ▼
                   WMS执行</code></pre><p>这其实与成熟 WMS 的设计非常接近。</p><p>Infor 明确把 <strong>Putaway Strategy、Task Dispatch Strategy、Auto Move Strategy</strong> 分开；它甚至允许给用户绑定 Task Dispatch Strategy，再根据用户和设备决定任务优先级。(<a href="https://docs.infor.com/wms/2026.x/en-us/useradminlib/sceconfigug/xie1612893699806.html?utm_source=chatgpt.com" title="What is a strategy?">docs.infor.com</a>)</p><p>SAP EWM 也把 <strong>Putaway Strategy</strong> 与 <strong>Process-Oriented / Layout-Oriented Storage Control</strong> 分开，用前者确定存储位置，用后者描述复杂的中间流程和实际仓库路径。(<a href="https://help.sap.com/docs/PRODUCT_ID/25cf88dfa94c49e4a440f3f1d752b8a1/ec6c51c9-f787-4bc6-b2d0-1b8b8492aef9.html?utm_source=chatgpt.com" title="Storage Control | SAP Help Portal">SAP 帮助门户</a>)</p><hr><h1>三、现有主流 WMS 是怎么做的</h1><h2>1. SAP EWM：非常值得作为你们的参考模型</h2><p>SAP EWM 是我认为与你们需求在架构思想上最接近的。</p><h3>第一层：Putaway Strategy</h3><p>负责：</p><blockquote><p>货应该放哪里？</p></blockquote><p>SAP EWM 在收货后通过 Putaway Strategy 和产品相关参数确定合适的 Storage Bin。(<a href="https://help.sap.com/docs/SAP_SUPPLY_CHAIN_MANAGEMENT/7a6fc3d598d140b0988065937035fff6/0bc8cb53ad377114e10000000a174cb4.html?utm_source=chatgpt.com" title="Putaway and Stock Removal Strategies | SAP Help Portal">SAP 帮助门户</a>)</p><hr><h3>第二层：Process-Oriented Storage Control</h3><p>负责：</p><blockquote><p>货应该经过哪些业务步骤？</p></blockquote><p>例如：</p><pre><code class="language-text">Unload
  ↓
Count
  ↓
Quality Inspection
  ↓
Value Added Service
  ↓
Putaway</code></pre><p>SAP 官方文档明确把 unloading、counting、deconsolidation、quality、VAS 等作为复杂 putaway process 的步骤。(<a href="https://help.sap.com/docs/PRODUCT_ID/25cf88dfa94c49e4a440f3f1d752b8a1/ec6c51c9-f787-4bc6-b2d0-1b8b8492aef9.html?utm_source=chatgpt.com" title="Storage Control | SAP Help Portal">SAP 帮助门户</a>)</p><hr><h3>第三层：Layout-Oriented Storage Control</h3><p>负责：</p><blockquote><p>物理仓库里实际怎么走？</p></blockquote><p>例如：</p><pre><code class="language-text">收货区
 ↓
识别点
 ↓
中间缓存区
 ↓
高位货架</code></pre><p>如果物理布局要求必须经过某个 identification point，系统可以调整原来的流程。(<a href="https://learning.sap.com/courses/basic-customizing-in-sap-s-4hana-ewm/understanding-layout-oriented-storage-control?utm_source=chatgpt.com" title="Understanding Layout-Oriented Storage Control">learning.sap.com</a>)</p><p>这和你们说的“配送路线”非常接近。</p><hr><h3>SAP 的关键启发</h3><p>不要设计成：</p><pre><code class="language-text">Rule
  → destination = Zone A</code></pre><p>而应该允许：</p><pre><code class="language-text">Rule
  → Process = HIGH_VALUE_INBOUND</code></pre><p>然后：</p><pre><code class="language-text">Process HIGH_VALUE_INBOUND

Step 10：Receiving
Step 20：Security Check
Step 30：QC
Step 40：High Value Staging
Step 50：Putaway</code></pre><p>这样规则和具体流程才能真正解耦。</p><hr><h1>四、Oracle WMS Cloud：与你们需求最像的一个产品</h1><p>Oracle 的文档里实际上可以看到几乎完整的一套设计。</p><h2>① Putaway Rules：负责“根据属性决定策略类型”</h2><p>Oracle 支持在收货时，根据多个 Item Attribute 计算最终的 Putaway Type。</p><p>例如：</p><pre><code class="language-text">Item Velocity = A
AND
Item Cost &gt; 1000
→
PUTAWAY_A</code></pre><p>而且规则具有 Priority，多个条件可以组合。(<a href="https://docs.oracle.com/en/cloud/saas/warehouse-management/26c/owmim/set-up-putaway-rules.html?utm_source=chatgpt.com" title="Set Up Putaway Rules">Oracle Docs</a>)</p><p>这非常像你们需要的：</p><pre><code class="language-text">物料 + 库区 + 货主 + 属性
       ↓
配送策略</code></pre><hr><h2>② Putaway Priority：负责“具体找哪个位置”</h2><p>Oracle 的 Putaway Priority 又是下一层。</p><p>它考虑：</p><pre><code class="language-text">Putaway Type
Location Type
Location Size Type
Replenishment Zone
Putaway Method
FEFO
Search Mode</code></pre><p>甚至可以按：</p><pre><code class="language-text">Location Sequence
Radial Search
Most Empty
Least Empty</code></pre><p>来寻找位置。(<a href="https://docs.oracle.com/en/cloud/saas/warehouse-management/26b/owmol/putaway-priorities.html?utm_source=chatgpt.com" title="Putaway Priorities">Oracle Docs</a>)</p><p>所以 Oracle 实际是：</p><pre><code class="language-text">Rule
 ↓
Putaway Type
 ↓
Putaway Priority
 ↓
Candidate Locations
 ↓
Best Location</code></pre><p>我很建议你们参考这个模式。</p><hr><h1>五、Oracle 还有一个非常值得借鉴的功能：Route Instruction Rules</h1><p>这个恰好对应你说的：</p><blockquote><p>“选择特定的配送路线。”</p></blockquote><p>Oracle WMS Cloud 有专门的 <strong>Route Instruction Configuration</strong>。</p><p>收货后的 LPN 进入输送设备/MHE 时：</p><pre><code class="language-text">LPN Induct
    ↓
Route Rule
    ↓
判断 Putaway Characteristics
    ↓
确定 Divert Lane
    ↓
发送给 MHE</code></pre><p>Oracle 的官方文档明确说明，Inbound LPN 可以根据 putaway characteristics 判断后续应该 divert 到哪个 lane。(<a href="https://docs.oracle.com/en/cloud/saas/warehouse-management/26b/owmol/set-up-route-instruction-rules.html?utm_source=chatgpt.com" title="Set Up Route Instruction Rules">Oracle Docs</a>)</p><p>所以如果你说的“配送路线”是：</p><pre><code class="language-text">收货 → 输送线 → 分拣线 → 库区</code></pre><p>那么<strong>不要把它理解成普通的 Rule Engine Action，而应该把 Route 当成一等对象。</strong></p><p>例如：</p><pre><code class="language-text">RouteId = INBOUND_ELECTRONICS_01

Node:
  RECEIVING

Node:
  SECURITY

Node:
  QC

Node:
  STAGING_E

Node:
  PUTAWAY</code></pre><p>规则只是：</p><pre><code class="language-text">条件
  ↓
RouteId</code></pre><hr><h1>六、Infor WMS：对“规则→策略→人员”的参考价值很高</h1><p>Infor 的设计甚至更接近你们“选负责人”的需求。</p><p>Infor 把 Strategy 定义成：</p><blockquote><p>一组按顺序执行的规则，用于决定 Putaway、Allocation、Task Dispatch 等行为。</p></blockquote><p>并且：</p><pre><code class="language-text">Putaway Strategy
Task Dispatch Strategy
Auto Move Strategy</code></pre><p>是不同策略。(<a href="https://docs.infor.com/wms/2026.x/en-us/useradminlib/sceconfigug/xie1612893699806.html?utm_source=chatgpt.com" title="What is a strategy?">docs.infor.com</a>)</p><hr><h2>Task Dispatch Strategy</h2><p>Infor 的 Task Dispatch Strategy 负责：</p><blockquote><p>什么任务应该给哪个 RF 用户，以及任务优先级是什么。</p></blockquote><p>用户本身还可以绑定：</p><pre><code class="language-text">Task Strategy
Equipment Profile
User Group
Default Labor Owner</code></pre><p>并且可以控制用户在哪些 Area 执行哪些任务。(<a href="https://docs.infor.com/wms/2026.10/en-us/wmsolh/taskdispatch_list.html?utm_source=chatgpt.com" title="Task Dispatch">docs.infor.com</a>)</p><p>这给你们一个非常重要的启发：</p><blockquote><p><strong>不要让“负责人”直接等同于某一个 userId。</strong></p></blockquote><p>最好规则输出：</p><pre><code class="language-text">Work Group
Required Skill
Equipment Type
Task Priority</code></pre><p>再由 Task Dispatch Engine 计算：</p><pre><code class="language-text">真正的执行人</code></pre><p>例如：</p><pre><code class="language-text">规则命中：

requiredSkill = HAZMAT
workGroup = INBOUND
equipment = FORKLIFT
priority = 90</code></pre><p>然后：</p><pre><code class="language-text">Task Dispatcher
      ↓
当前值班人员
      ↓
具备 HAZMAT Skill
      ↓
具备 Forklift Qualification
      ↓
当前在对应 Zone
      ↓
工作负载最低
      ↓
张三</code></pre><p>这个架构要比：</p><pre><code class="language-text">Rule → assignee = ZhangSan</code></pre><p>健壮得多。</p><hr><h1>七、Blue Yonder / Softeon 的模式也值得借鉴</h1><p>Blue Yonder 强调 <strong>Directed Putaway</strong>，系统根据物料的尺寸、重量、周转率等因素给出具体的 putaway location，并同时结合 directed work 和 labor optimization。(<a href="https://info.blueyonder.com/warehouse-management/what-is-a-warehouse-management-system?utm_source=chatgpt.com" title="What is a warehouse management system? - Blue Yonder FAQ: AI-Driven Supply Chain, Planning &amp; Fulfillment Answers">Blue Yonder</a>)</p><p>Softeon 则公开强调其 directed putaway 使用：</p><blockquote><p>hierarchical set of putaway rules</p></blockquote><p>并允许按照 zone、SKU velocity、hazmat、重量等条件进行层级规则判断，并支持 fallback zone。(<a href="https://www.softeon.com/blog/zone-management-distribution-center-wms/?utm_source=chatgpt.com" title="Zone Management in the Distribution Center + WMS | Softeon">Softeon</a>)</p><p>例如：</p><pre><code class="language-text">A 类高周转
 → Fast Zone

Fast Zone 满
 → Medium Zone

Medium Zone 满
 → Reserve Zone</code></pre><p>这也是你们应该重点支持的机制。</p><hr><h1>八、因此，我不推荐你们把它做成一个“万能规则引擎”</h1><p>这是我对你们这个项目最重要的建议。</p><p>不要：</p><pre><code class="language-text">Rule
Condition
Action</code></pre><p>然后 Action 什么都可以：</p><pre><code class="language-text">Action = JavaScript
Action = HTTP
Action = SQL
Action = Assignment
Action = Route
Action = Putaway
Action = ...</code></pre><p>这样半年后非常容易变成一个不可维护的“企业级 if/else 平台”。</p><p>建议做成：</p><h1>“WMS Strategy Engine”</h1><p>下面有明确的策略类型：</p><pre><code class="language-text">Inbound Strategy
├── Process Strategy
├── Putaway Strategy
├── Route Strategy
├── Task Assignment Strategy
└── Exception Strategy</code></pre><hr><h1>九、最推荐的规则模型</h1><p>我建议规则本质采用：</p><blockquote><p><strong>Decision Table + Priority + Sequential Strategy + Fallback</strong></p></blockquote><p>而不是 Drools 的自由规则编程作为用户配置界面。</p><p>比如做一个：</p><h2>入库配送策略</h2>
优先级 | 物料分类 | 危险品 | 质检 | 库区 | 条件 | 输出路线 | 作业组
-- | -- | -- | -- | -- | -- | -- | --
100 | 化学品 | 是 | 是 | 危化品区 | — | HAZMAT_QC | HAZMAT
90 | 电子产品 | 否 | 是 | E01 | 价值>10K | HIGH_VALUE | QC_TEAM
80 | 电子产品 | 否 | 否 | E01 | 周转=A | FAST_INBOUND | PUTAWAY_A
50 | 普通物料 | 否 | 否 | R01 | — | NORMAL | PUTAWAY_B
0 | * | * | * | * | — | DEFAULT | DEFAULT

<p>DMN 的优势是它天然就是：</p><pre><code class="language-text">Input
+
Condition
→
Decision</code></pre><p>并且规则表可以被业务人员直接理解；Drools 又可以承担更加复杂的规则推理。(<a href="https://kie.apache.org/docs/10.1.x/drools/drools/DMN/index.html?utm_source=chatgpt.com" title="Decision Model and Notation (DMN) :: Drools Documentation">Apache KIE</a>)</p><hr><h1>十六、我的实际推荐：不要直接暴露 Drools</h1><p>如果你们的 WMS 是一个商业化产品，我更建议：</p><pre><code class="language-text">                    WMS Strategy Platform
                           │
              ┌────────────┴─────────────┐
              │                          │
       Business Rule UI             Strategy API
              │                          │
              ▼                          ▼
       Decision Table / DSL      Strategy Runtime
              │                          │
              └────────────┬─────────────┘
                           ▼
                       Rule Engine
                    (Drools/DMN/etc.)</code></pre><p>也就是说：</p><blockquote><p><strong>Drools 是 Runtime 实现，不应该成为用户看到的产品模型。</strong></p></blockquote><p>用户看到的是：</p><pre><code class="language-text">策略
规则
条件
动作
优先级
生效时间
版本
启用/停用
测试
模拟</code></pre><p>而不是：</p><pre><code class="language-text">DRL
KnowledgeBase
Agenda
Fact
Salience</code></pre><p>这是产品化 WMS 和单纯把 Drools 嵌进去之间最大的区别。</p><hr><h1>十七、还应该设计“规则模拟器”</h1><p>我认为这个功能对 WMS 策略平台甚至比规则编辑器更重要。</p><p>例如：</p><pre><code class="language-text">策略测试

物料：MAT-001
货主：OWNER-A
数量：100
重量：800kg
危险品：否
是否质检：是
入库门：DOOR-02</code></pre><p>点击：</p><p><strong>测试策略</strong></p><p>输出：</p><pre><code class="language-text">命中规则：INBOUND-023
优先级：90

Process：
  NORMAL_QC

Route：
  DOOR02 → QC01 → STG01 → E01

Putaway：
  Strategy = ELECTRONIC_FAST

Target Zone：
  E01

Work Group：
  QC_TEAM

Required Skill：
  QC

Equipment：
  Forklift

解释：
  [物料分类=电子产品]
  AND
  [质检=true]
  AND
  [货值&gt;10000]</code></pre><p>这个就是所谓的：</p><blockquote><p><strong>Explainable Decision</strong></p></blockquote><p>WMS 现场出现异常时非常重要：</p><p>“为什么这托货被送到这里？”</p><p>系统应该能回答：</p><pre><code class="language-text">因为命中了哪条策略
用了哪些输入
输出是什么</code></pre><hr><h1>十八、最终我会推荐这样的产品架构</h1><pre><code class="language-text">                         ┌─────────────────────┐
                         │ Strategy Management │
                         │ 规则/策略配置中心     │
                         └──────────┬──────────┘
                                    │
                        Decision Table / DSL
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │   Policy Runtime    │
                         │                    │
                         │ Priority            │
                         │ Matching            │
                         │ Strategy Chain      │
                         │ Versioning          │
                         │ Explainability      │
                         └──────────┬──────────┘
                                    │
              ┌─────────────────────┼──────────────────────┐
              ▼                     ▼                      ▼
      Process Decision      Putaway Decision       Assignment Decision
              │                     │                      │
              ▼                     ▼                      ▼
        Process Template      Putaway Strategy       Work Group
              │                     │                  Skill
              ▼                     ▼                  Equipment
         Route Resolver       Location Resolver          │
              │                     │                     ▼
              ▼                     ▼               Task Dispatcher
         MHE/WCS Route          Target Bin                │
                                                         ▼
                                                       Worker</code></pre><p>这个结构基本可以覆盖你所描述的：</p><blockquote><p><strong>“根据物料、库区等条件，灵活配置货物入库应该走哪条路线，以及由哪个负责人/作业组负责。”</strong></p></blockquote><hr><h1>十九、如果现在让我给你们做技术决策</h1><p>我的结论会非常明确：</p><h3><strong>不要用 OPA 做这个核心能力。</strong></h3><p>OPA 很适合：</p><pre><code class="language-text">“这个操作是否被允许？”
“这个库存操作是否符合安全策略？”
“这个用户是否允许操作这个库区？”</code></pre><p>但你现在需要的是：</p><pre><code class="language-text">“这个货应该走哪条入库流程？”
“应该进哪个库区？”
“应该经过哪些节点？”
“应该生成什么任务？”
“什么人员/设备最适合执行？”</code></pre><p>这是 <strong>WMS Business Decision / Strategy Engine</strong>，不是典型 Policy Engine。</p><h3>第一推荐</h3><p><strong>DMN / Decision Table + 自研 WMS Strategy Layer</strong></p><p>特别适合商业 WMS 产品。</p><h3>第二推荐</h3><p><strong>Drools + DMN</strong></p><p>如果你们 Java 技术栈已经比较成熟，而且后面预计会出现：</p><pre><code class="language-text">复杂规则依赖
动态事实
规则链
复杂资格判断
CEP</code></pre><p>那么 Drools 更合适。Drools 本身既支持 native rules，也支持 DMN decision tables。(<a href="https://kie.apache.org/docs/10.1.x/drools/drools/DMN/index.html?utm_source=chatgpt.com" title="Decision Model and Notation (DMN) :: Drools Documentation">Apache KIE</a>)</p><h3>第三推荐</h3><p><strong>Camunda DMN</strong></p><p>如果你们的“配送路线”最终会与：</p><pre><code class="language-text">BPMN
Inbound Workflow
QC
VAS
异常处理
人工审批</code></pre><p>深度结合，那么 Camunda DMN 会有吸引力，因为它可以把 DMN 决策嵌入 BPMN 流程中。(<a href="https://camunda.com/platform/decision-engine/?utm_source=chatgpt.com" title="DMN Decision Engine | Collaboratively Automate Business Decisions | Camunda">Camunda</a>)</p><hr><h2>最值得借鉴的三个产品设计</h2><p>如果让我从这次调研里给你们提炼成三个“产品设计原则”，就是：</p><p><strong>SAP EWM：</strong><br>把 <strong>“业务流程怎么走”</strong> 和 <strong>“物理库位怎么走”</strong> 分开。(<a href="https://help.sap.com/docs/PRODUCT_ID/25cf88dfa94c49e4a440f3f1d752b8a1/ec6c51c9-f787-4bc6-b2d0-1b8b8492aef9.html?utm_source=chatgpt.com" title="Storage Control | SAP Help Portal">SAP 帮助门户</a>)</p><p><strong>Oracle WMS：</strong><br>把 <strong>“规则决定 Putaway Type”</strong> 和 <strong>“算法寻找具体 Location”</strong> 分开，同时把 MHE Route Instruction 独立出来。(<a href="https://docs.oracle.com/en/cloud/saas/warehouse-management/26c/owmim/set-up-putaway-rules.html?utm_source=chatgpt.com" title="Set Up Putaway Rules">Oracle Docs</a>)</p><p><strong>Infor WMS：</strong><br>把 <strong>“Putaway Strategy”</strong> 和 <strong>“Task Dispatch Strategy”</strong> 分开，让“负责人”最终由任务调度机制决定。(<a href="https://docs.infor.com/wms/2026.x/en-us/useradminlib/sceconfigug/xie1612893699806.html?utm_source=chatgpt.com" title="What is a strategy?">docs.infor.com</a>)</p><p><strong>如果按这个方向继续往下设计，你们真正要做的可能不是一个“规则引擎”，而是一套 WMS Strategy Engine：<code inline="">Rule → Strategy → Process/Route → Task → Resource</code>。这比单纯选 Drools 还是 OPA 更关键。</strong></p><p>下一步如果进入产品设计阶段，我建议直接把这套东西落成一份 <strong>《WMS 配送策略引擎详细设计》</strong>，包括 <strong>领域模型、数据库表结构、规则 DSL、决策表 UI、规则优先级/冲突解决、版本与灰度、模拟测试、API、Java 架构以及 10～20 个典型入库案例</strong>。</p></body></html><!--EndFragment-->
</body>
</html>这个场景已经比前面讨论的“通用策略引擎”更明确了。你们实际上是在做一个 **WMS Inbound Directed Putaway / Process Routing / Task Assignment 策略平台**。

我调研了 SAP EWM、Oracle WMS Cloud、Infor WMS、Blue Yonder、Softeon 等产品后，一个非常明显的共性是：

> **成熟 WMS 很少把“入库规则、库位决策、路线决策、人员分配”全部塞进一个规则引擎。通常是“策略分层 + 任务调度 + 路由执行”几个机制组合。**

其中 **Oracle、Infor 和 SAP 的建模方式非常值得借鉴**。([[Oracle Docs](https://docs.oracle.com/en/cloud/saas/warehouse-management/26c/owmim/set-up-putaway-rules.html?utm_source=chatgpt.com)][1])

---

# 一、先把你们这个需求重新定义一下

例如收到一托货：

```text
物料：A001
物料类型：电子元件
货主：客户A
数量：20箱
批次：20260910
是否危险品：否
保质期：2027-03-01
入库门：DOOR-01
当前状态：待质检
```

用户希望配置：

```text
如果：
    物料类型 = 电子元件
    AND 货主 = 客户A
    AND 需要质检 = 是

那么：
    入库流程 = 收货 → QC → 暂存区 → 上架
    目标库区 = E-AREA
    作业组 = QC_TEAM
    设备 = Forklift
```

另一个规则：

```text
如果：
    物料危险品 = 是

那么：
    路线 = 收货 → 危化品暂存区 → 危化品库区
    作业组 = HAZMAT_TEAM
    优先级 = 90
```

注意这里已经包含了 **4 个不同问题**：

```text
① 这批货应该走什么流程？
② 最终应该进入哪个库区/库位？
③ 中间需要经过哪些站点？
④ 哪个作业组/人员/设备来执行？
```

**建议不要把四件事设计成一个 Action。**

---

# 二、我建议你们采用“策略编排 + 决策表”的机制

我最推荐的整体模型是：

```text
                Inbound Receipt
                       │
                       ▼
              ┌──────────────────┐
              │ Context Builder   │
              │ 构造策略输入上下文 │
              └────────┬─────────┘
                       │
                       ▼
              ┌──────────────────┐
              │ Strategy Engine  │
              │ 规则匹配/优先级    │
              └────────┬─────────┘
                       │
          ┌────────────┼─────────────┐
          ▼            ▼             ▼
     Process Route  Putaway      Work Assignment
       Decision     Decision        Decision
          │            │             │
          ▼            ▼             ▼
      流程模板       库区/库位      作业组/技能/设备
          │            │             │
          └────────────┼─────────────┘
                       ▼
                Task Generation
                       │
                       ▼
                Task Dispatch
                       │
                       ▼
                   WMS执行
```

这其实与成熟 WMS 的设计非常接近。

Infor 明确把 **Putaway Strategy、Task Dispatch Strategy、Auto Move Strategy** 分开；它甚至允许给用户绑定 Task Dispatch Strategy，再根据用户和设备决定任务优先级。([[docs.infor.com](https://docs.infor.com/wms/2026.x/en-us/useradminlib/sceconfigug/xie1612893699806.html?utm_source=chatgpt.com)][2])

SAP EWM 也把 **Putaway Strategy** 与 **Process-Oriented / Layout-Oriented Storage Control** 分开，用前者确定存储位置，用后者描述复杂的中间流程和实际仓库路径。([[SAP 帮助门户](https://help.sap.com/docs/PRODUCT_ID/25cf88dfa94c49e4a440f3f1d752b8a1/ec6c51c9-f787-4bc6-b2d0-1b8b8492aef9.html?utm_source=chatgpt.com)][3])

---

# 三、现有主流 WMS 是怎么做的

## 1. SAP EWM：非常值得作为你们的参考模型

SAP EWM 是我认为与你们需求在架构思想上最接近的。

### 第一层：Putaway Strategy

负责：

> 货应该放哪里？

SAP EWM 在收货后通过 Putaway Strategy 和产品相关参数确定合适的 Storage Bin。([[SAP 帮助门户](https://help.sap.com/docs/SAP_SUPPLY_CHAIN_MANAGEMENT/7a6fc3d598d140b0988065937035fff6/0bc8cb53ad377114e10000000a174cb4.html?utm_source=chatgpt.com)][4])

---

### 第二层：Process-Oriented Storage Control

负责：

> 货应该经过哪些业务步骤？

例如：

```text
Unload
  ↓
Count
  ↓
Quality Inspection
  ↓
Value Added Service
  ↓
Putaway
```

SAP 官方文档明确把 unloading、counting、deconsolidation、quality、VAS 等作为复杂 putaway process 的步骤。([[SAP 帮助门户](https://help.sap.com/docs/PRODUCT_ID/25cf88dfa94c49e4a440f3f1d752b8a1/ec6c51c9-f787-4bc6-b2d0-1b8b8492aef9.html?utm_source=chatgpt.com)][3])

---

### 第三层：Layout-Oriented Storage Control

负责：

> 物理仓库里实际怎么走？

例如：

```text
收货区
 ↓
识别点
 ↓
中间缓存区
 ↓
高位货架
```

如果物理布局要求必须经过某个 identification point，系统可以调整原来的流程。([[learning.sap.com](https://learning.sap.com/courses/basic-customizing-in-sap-s-4hana-ewm/understanding-layout-oriented-storage-control?utm_source=chatgpt.com)][5])

这和你们说的“配送路线”非常接近。

---

### SAP 的关键启发

不要设计成：

```text
Rule
  → destination = Zone A
```

而应该允许：

```text
Rule
  → Process = HIGH_VALUE_INBOUND
```

然后：

```text
Process HIGH_VALUE_INBOUND

Step 10：Receiving
Step 20：Security Check
Step 30：QC
Step 40：High Value Staging
Step 50：Putaway
```

这样规则和具体流程才能真正解耦。

---

# 四、Oracle WMS Cloud：与你们需求最像的一个产品

Oracle 的文档里实际上可以看到几乎完整的一套设计。

## ① Putaway Rules：负责“根据属性决定策略类型”

Oracle 支持在收货时，根据多个 Item Attribute 计算最终的 Putaway Type。

例如：

```text
Item Velocity = A
AND
Item Cost > 1000
→
PUTAWAY_A
```

而且规则具有 Priority，多个条件可以组合。([[Oracle Docs](https://docs.oracle.com/en/cloud/saas/warehouse-management/26c/owmim/set-up-putaway-rules.html?utm_source=chatgpt.com)][1])

这非常像你们需要的：

```text
物料 + 库区 + 货主 + 属性
       ↓
配送策略
```

---

## ② Putaway Priority：负责“具体找哪个位置”

Oracle 的 Putaway Priority 又是下一层。

它考虑：

```text
Putaway Type
Location Type
Location Size Type
Replenishment Zone
Putaway Method
FEFO
Search Mode
```

甚至可以按：

```text
Location Sequence
Radial Search
Most Empty
Least Empty
```

来寻找位置。([[Oracle Docs](https://docs.oracle.com/en/cloud/saas/warehouse-management/26b/owmol/putaway-priorities.html?utm_source=chatgpt.com)][6])

所以 Oracle 实际是：

```text
Rule
 ↓
Putaway Type
 ↓
Putaway Priority
 ↓
Candidate Locations
 ↓
Best Location
```

我很建议你们参考这个模式。

---

# 五、Oracle 还有一个非常值得借鉴的功能：Route Instruction Rules

这个恰好对应你说的：

> “选择特定的配送路线。”

Oracle WMS Cloud 有专门的 **Route Instruction Configuration**。

收货后的 LPN 进入输送设备/MHE 时：

```text
LPN Induct
    ↓
Route Rule
    ↓
判断 Putaway Characteristics
    ↓
确定 Divert Lane
    ↓
发送给 MHE
```

Oracle 的官方文档明确说明，Inbound LPN 可以根据 putaway characteristics 判断后续应该 divert 到哪个 lane。([[Oracle Docs](https://docs.oracle.com/en/cloud/saas/warehouse-management/26b/owmol/set-up-route-instruction-rules.html?utm_source=chatgpt.com)][7])

所以如果你说的“配送路线”是：

```text
收货 → 输送线 → 分拣线 → 库区
```

那么**不要把它理解成普通的 Rule Engine Action，而应该把 Route 当成一等对象。**

例如：

```text
RouteId = INBOUND_ELECTRONICS_01

Node:
  RECEIVING

Node:
  SECURITY

Node:
  QC

Node:
  STAGING_E

Node:
  PUTAWAY
```

规则只是：

```text
条件
  ↓
RouteId
```

---

# 六、Infor WMS：对“规则→策略→人员”的参考价值很高

Infor 的设计甚至更接近你们“选负责人”的需求。

Infor 把 Strategy 定义成：

> 一组按顺序执行的规则，用于决定 Putaway、Allocation、Task Dispatch 等行为。

并且：

```text
Putaway Strategy
Task Dispatch Strategy
Auto Move Strategy
```

是不同策略。([[docs.infor.com](https://docs.infor.com/wms/2026.x/en-us/useradminlib/sceconfigug/xie1612893699806.html?utm_source=chatgpt.com)][2])

---

## Task Dispatch Strategy

Infor 的 Task Dispatch Strategy 负责：

> 什么任务应该给哪个 RF 用户，以及任务优先级是什么。

用户本身还可以绑定：

```text
Task Strategy
Equipment Profile
User Group
Default Labor Owner
```

并且可以控制用户在哪些 Area 执行哪些任务。([[docs.infor.com](https://docs.infor.com/wms/2026.10/en-us/wmsolh/taskdispatch_list.html?utm_source=chatgpt.com)][8])

这给你们一个非常重要的启发：

> **不要让“负责人”直接等同于某一个 userId。**

最好规则输出：

```text
Work Group
Required Skill
Equipment Type
Task Priority
```

再由 Task Dispatch Engine 计算：

```text
真正的执行人
```

例如：

```text
规则命中：

requiredSkill = HAZMAT
workGroup = INBOUND
equipment = FORKLIFT
priority = 90
```

然后：

```text
Task Dispatcher
      ↓
当前值班人员
      ↓
具备 HAZMAT Skill
      ↓
具备 Forklift Qualification
      ↓
当前在对应 Zone
      ↓
工作负载最低
      ↓
张三
```

这个架构要比：

```text
Rule → assignee = ZhangSan
```

健壮得多。

---

# 七、[Blue Yonder](https://info.blueyonder.com/warehouse-management/what-is-a-warehouse-management-system?utm_source=chatgpt.com) / Softeon 的模式也值得借鉴

Blue Yonder 强调 **Directed Putaway**，系统根据物料的尺寸、重量、周转率等因素给出具体的 putaway location，并同时结合 directed work 和 labor optimization。([Blue Yonder][9])

[Softeon](https://www.softeon.com/blog/zone-management-distribution-center-wms/?utm_source=chatgpt.com) 则公开强调其 directed putaway 使用：

> hierarchical set of putaway rules

并允许按照 zone、SKU velocity、hazmat、重量等条件进行层级规则判断，并支持 fallback zone。([Softeon][10])

例如：

```text
A 类高周转
 → Fast Zone

Fast Zone 满
 → Medium Zone

Medium Zone 满
 → Reserve Zone
```

这也是你们应该重点支持的机制。

---

# 八、因此，我不推荐你们把它做成一个“万能规则引擎”

这是我对你们这个项目最重要的建议。

不要：

```text
Rule
Condition
Action
```

然后 Action 什么都可以：

```text
Action = JavaScript
Action = HTTP
Action = SQL
Action = Assignment
Action = Route
Action = Putaway
Action = ...
```

这样半年后非常容易变成一个不可维护的“企业级 if/else 平台”。

建议做成：

# “WMS Strategy Engine”

下面有明确的策略类型：

```text
Inbound Strategy
├── Process Strategy
├── Putaway Strategy
├── Route Strategy
├── Task Assignment Strategy
└── Exception Strategy
```

---

# 九、最推荐的规则模型

我建议规则本质采用：

> **Decision Table + Priority + Sequential Strategy + Fallback**

而不是 Drools 的自由规则编程作为用户配置界面。

比如做一个：

## 入库配送策略

| 优先级 | 物料分类 | 危险品 | 质检 | 库区   | 条件     | 输出路线         | 作业组       |
| --: | ---- | --- | -- | ---- | ------ | ------------ | --------- |
| 100 | 化学品  | 是   | 是  | 危化品区 | —      | HAZMAT_QC    | HAZMAT    |
|  90 | 电子产品 | 否   | 是  | E01  | 价值>10K | HIGH_VALUE   | QC_TEAM   |
|  80 | 电子产品 | 否   | 否  | E01  | 周转=A   | FAST_INBOUND | PUTAWAY_A |
|  50 | 普通物料 | 否   | 否  | R01  | —      | NORMAL       | PUTAWAY_B |
|   0 | *    | *   | *  | *    | —      | DEFAULT      | DEFAULT   |

用户看到的是：

```text
如果：
[物料分类] [等于] [电子产品]

并且
[是否质检] [等于] [是]

并且
[货物价值] [大于] [10000]

那么：
[配送路线] = HIGH_VALUE
[目标库区] = E01
[作业组] = QC_TEAM
[优先级] = 90
```

这对业务人员非常容易理解。

DMN 的 Decision Table 本来就是为这种“输入条件 → 输出决策”的场景设计的；Drools 和 Camunda 都支持基于 DMN 的决策表，DMN 还提供 Unique、First、Priority、Collect 等 hit policy 来定义多规则命中时如何处理。([[Apache KIE](https://kie.apache.org/docs/10.1.x/drools/drools/DMN/index.html?utm_source=chatgpt.com)][11])

---

# 十、我建议支持两种规则模式

这是比较关键的产品设计。

## 模式 A：单决策

一条规则命中后就结束：

```text
Rule 100
   ↓
Route = HAZMAT
```

适合：

```text
危险品 → 危化品路线
高价值 → 高值库区
冷链 → 冷藏库
```

---

## 模式 B：策略链

允许连续产生多个结果：

```text
Rule 1
 ↓
Process = QC_REQUIRED

Rule 2
 ↓
Target Zone = E01

Rule 3
 ↓
Required Skill = QC

Rule 4
 ↓
Equipment = FORKLIFT
```

最终合并：

```json
{
  "process": "QC_REQUIRED",
  "route": "NORMAL_INBOUND_QC",
  "targetZone": "E01",
  "workGroup": "QC_TEAM",
  "requiredSkill": ["QC"],
  "equipmentType": "FORKLIFT"
}
```

这样比“Rule 一命中就结束”灵活得多。

---

# 十一、特别建议增加“规则阶段”

这是 WMS 场景和普通规则引擎最大的不同之一。

我建议：

```text
Stage 1：Inbound Classification
            ↓
Stage 2：Process Determination
            ↓
Stage 3：Putaway Strategy
            ↓
Stage 4：Route Determination
            ↓
Stage 5：Task Assignment
            ↓
Stage 6：Dispatch
```

例如：

### Stage 1

```text
物料 = 危险品
```

得到：

```text
materialClass = HAZMAT
```

### Stage 2

```text
HAZMAT
→
Process = HAZMAT_RECEIVING
```

### Stage 3

```text
HAZMAT_RECEIVING
→
PutawayStrategy = HAZMAT_PUTAWAY
```

### Stage 4

```text
HAZMAT_PUTAWAY
→
Route = DOOR01 → QC → HAZMAT_STAGING → HAZMAT_ZONE
```

### Stage 5

```text
Task:
requiredSkill = HAZMAT
equipment = Forklift
```

### Stage 6

```text
Dispatcher
→
找到当前可执行该任务的人
```

这个分层会比单纯的“条件 → Action”强很多。

---

# 十二、库位决策不要完全由规则引擎负责

这是另一个很重要的架构边界。

规则引擎应该负责：

```text
“应该进入哪个库区/库位策略”
```

而不是：

```text
“数据库里哪个具体 Bin 最优”
```

推荐：

```text
Rule Engine
    ↓
Putaway Strategy = FAST_PUTAWAY
    ↓
Candidate Resolver
    ↓
过滤：
- 库区
- 库位类型
- 容量
- 重量
- 批次
- 温度
- SKU限制
    ↓
Ranking / Optimization
    ↓
Bin A-01-03
```

Oracle、SAP 都是类似的分层：策略先决定 putaway 逻辑，再结合 location capacity、sequence、zone 等条件找具体位置。([[Oracle Docs](https://docs.oracle.com/en/cloud/saas/warehouse-management/26b/owmol/putaway-priorities.html?utm_source=chatgpt.com)][6])

---

# 十三、“负责人”也建议不要由规则直接决定

同理：

不要设计成：

```text
if zone = A
then user = ZhangSan
```

而应该：

```text
Rule
 ↓
Work Group = INBOUND_A
Required Skill = PUTAWAY
Equipment = FORKLIFT
Area = A
Priority = 80
```

然后：

```text
Task Dispatcher
       ↓
符合区域？
       ↓
有技能？
       ↓
设备匹配？
       ↓
当前在线？
       ↓
负载？
       ↓
距离？
       ↓
张三
```

这样才是真正的 WMS tasking architecture。

Infor 的 Task Dispatch Strategy + User Profile + Equipment Profile 就是一个很好的参考。([[docs.infor.com](https://docs.infor.com/wms/2026.10/en-us/wmsolh/taskdispatch_list.html?utm_source=chatgpt.com)][8])

---

# 十四、如果涉及输送线/自动化设备，Route 应该独立出来

这里要特别区分：

### 业务路线

```text
Receiving
→ QC
→ Staging
→ Putaway
```

这是 **Process Route**。

### 物理路线

```text
CV01
→ Diverter 03
→ Conveyor C07
→ Lift L02
→ Rack R01
```

这是 **Physical Route / MHE Route**。

### 最好架构成：

```text
Business Rule
     ↓
Process Route
     ↓
MHE Route Resolver
     ↓
WCS / PLC / RCS
```

Oracle 的 Route Instruction Rule 正是把 WMS 的 putaway 决策与 MHE divert lane 联系起来，而不是让规则直接控制所有输送设备。([[Oracle Docs](https://docs.oracle.com/en/cloud/saas/warehouse-management/25d/owmol/online-help.pdf?utm_source=chatgpt.com)][12])

---

# 十五、那到底用 OPA、Drools 还是其他机制？

针对你现在这个 WMS 场景，我会这样排：

| 技术                                      |   推荐度 | 适合程度                  |
| --------------------------------------- | ----: | --------------------- |
| **DMN / Decision Table**                | ★★★★★ | 最适合业务人员配置             |
| **Drools + DMN**                        | ★★★★★ | Java WMS、复杂规则         |
| **Camunda DMN**                         | ★★★★☆ | 如果已有 BPM/流程平台         |
| **自研 Strategy Engine + Expression DSL** | ★★★★★ | 如果这是你们核心产品能力          |
| **OPA**                                 | ★★☆☆☆ | 不建议作为核心入库规则引擎         |
| **Cedar**                               | ★☆☆☆☆ | 主要是授权，不适合 WMS Putaway |
| **OpenFGA**                             | ★☆☆☆☆ | 主要解决权限关系              |

DMN 的优势是它天然就是：

```text
Input
+
Condition
→
Decision
```

并且规则表可以被业务人员直接理解；Drools 又可以承担更加复杂的规则推理。([[Apache KIE](https://kie.apache.org/docs/10.1.x/drools/drools/DMN/index.html?utm_source=chatgpt.com)][11])

---

# 十六、我的实际推荐：不要直接暴露 Drools

如果你们的 WMS 是一个商业化产品，我更建议：

```text
                    WMS Strategy Platform
                           │
              ┌────────────┴─────────────┐
              │                          │
       Business Rule UI             Strategy API
              │                          │
              ▼                          ▼
       Decision Table / DSL      Strategy Runtime
              │                          │
              └────────────┬─────────────┘
                           ▼
                       Rule Engine
                    (Drools/DMN/etc.)
```

也就是说：

> **Drools 是 Runtime 实现，不应该成为用户看到的产品模型。**

用户看到的是：

```text
策略
规则
条件
动作
优先级
生效时间
版本
启用/停用
测试
模拟
```

而不是：

```text
DRL
KnowledgeBase
Agenda
Fact
Salience
```

这是产品化 WMS 和单纯把 Drools 嵌进去之间最大的区别。

---

# 十七、还应该设计“规则模拟器”

我认为这个功能对 WMS 策略平台甚至比规则编辑器更重要。

例如：

```text
策略测试

物料：MAT-001
货主：OWNER-A
数量：100
重量：800kg
危险品：否
是否质检：是
入库门：DOOR-02
```

点击：

**测试策略**

输出：

```text
命中规则：INBOUND-023
优先级：90

Process：
  NORMAL_QC

Route：
  DOOR02 → QC01 → STG01 → E01

Putaway：
  Strategy = ELECTRONIC_FAST

Target Zone：
  E01

Work Group：
  QC_TEAM

Required Skill：
  QC

Equipment：
  Forklift

解释：
  [物料分类=电子产品]
  AND
  [质检=true]
  AND
  [货值>10000]
```

这个就是所谓的：

> **Explainable Decision**

WMS 现场出现异常时非常重要：

“为什么这托货被送到这里？”

系统应该能回答：

```text
因为命中了哪条策略
用了哪些输入
输出是什么
```

---

# 十八、最终我会推荐这样的产品架构

```text
                         ┌─────────────────────┐
                         │ Strategy Management │
                         │ 规则/策略配置中心     │
                         └──────────┬──────────┘
                                    │
                        Decision Table / DSL
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │   Policy Runtime    │
                         │                    │
                         │ Priority            │
                         │ Matching            │
                         │ Strategy Chain      │
                         │ Versioning          │
                         │ Explainability      │
                         └──────────┬──────────┘
                                    │
              ┌─────────────────────┼──────────────────────┐
              ▼                     ▼                      ▼
      Process Decision      Putaway Decision       Assignment Decision
              │                     │                      │
              ▼                     ▼                      ▼
        Process Template      Putaway Strategy       Work Group
              │                     │                  Skill
              ▼                     ▼                  Equipment
         Route Resolver       Location Resolver          │
              │                     │                     ▼
              ▼                     ▼               Task Dispatcher
         MHE/WCS Route          Target Bin                │
                                                         ▼
                                                       Worker
```

这个结构基本可以覆盖你所描述的：

> **“根据物料、库区等条件，灵活配置货物入库应该走哪条路线，以及由哪个负责人/作业组负责。”**

---

# 十九、如果现在让我给你们做技术决策

我的结论会非常明确：

### **不要用 OPA 做这个核心能力。**

OPA 很适合：

```text
“这个操作是否被允许？”
“这个库存操作是否符合安全策略？”
“这个用户是否允许操作这个库区？”
```

但你现在需要的是：

```text
“这个货应该走哪条入库流程？”
“应该进哪个库区？”
“应该经过哪些节点？”
“应该生成什么任务？”
“什么人员/设备最适合执行？”
```

这是 **WMS Business Decision / Strategy Engine**，不是典型 Policy Engine。

### 第一推荐

**DMN / Decision Table + 自研 WMS Strategy Layer**

特别适合商业 WMS 产品。

### 第二推荐

**Drools + DMN**

如果你们 Java 技术栈已经比较成熟，而且后面预计会出现：

```text
复杂规则依赖
动态事实
规则链
复杂资格判断
CEP
```

那么 Drools 更合适。Drools 本身既支持 native rules，也支持 DMN decision tables。([[Apache KIE](https://kie.apache.org/docs/10.1.x/drools/drools/DMN/index.html?utm_source=chatgpt.com)][11])

### 第三推荐

**Camunda DMN**

如果你们的“配送路线”最终会与：

```text
BPMN
Inbound Workflow
QC
VAS
异常处理
人工审批
```

深度结合，那么 [Camunda](https://camunda.com/platform/decision-engine/?utm_source=chatgpt.com) DMN 会有吸引力，因为它可以把 DMN 决策嵌入 BPMN 流程中。([Camunda][13])

---

## 最值得借鉴的三个产品设计

如果让我从这次调研里给你们提炼成三个“产品设计原则”，就是：

**SAP EWM：**
把 **“业务流程怎么走”** 和 **“物理库位怎么走”** 分开。([[SAP 帮助门户](https://help.sap.com/docs/PRODUCT_ID/25cf88dfa94c49e4a440f3f1d752b8a1/ec6c51c9-f787-4bc6-b2d0-1b8b8492aef9.html?utm_source=chatgpt.com)][3])

**Oracle WMS：**
把 **“规则决定 Putaway Type”** 和 **“算法寻找具体 Location”** 分开，同时把 MHE Route Instruction 独立出来。([[Oracle Docs](https://docs.oracle.com/en/cloud/saas/warehouse-management/26c/owmim/set-up-putaway-rules.html?utm_source=chatgpt.com)][1])

**Infor WMS：**
把 **“Putaway Strategy”** 和 **“Task Dispatch Strategy”** 分开，让“负责人”最终由任务调度机制决定。([[docs.infor.com](https://docs.infor.com/wms/2026.x/en-us/useradminlib/sceconfigug/xie1612893699806.html?utm_source=chatgpt.com)][2])

**如果按这个方向继续往下设计，你们真正要做的可能不是一个“规则引擎”，而是一套 WMS Strategy Engine：`Rule → Strategy → Process/Route → Task → Resource`。这比单纯选 Drools 还是 OPA 更关键。**

下一步如果进入产品设计阶段，我建议直接把这套东西落成一份 **《WMS 配送策略引擎详细设计》**，包括 **领域模型、数据库表结构、规则 DSL、决策表 UI、规则优先级/冲突解决、版本与灰度、模拟测试、API、Java 架构以及 10～20 个典型入库案例**。

[1]: https://docs.oracle.com/en/cloud/saas/warehouse-management/26c/owmim/set-up-putaway-rules.html?utm_source=chatgpt.com "Set Up Putaway Rules"
[2]: https://docs.infor.com/wms/2026.x/en-us/useradminlib/sceconfigug/xie1612893699806.html?utm_source=chatgpt.com "What is a strategy?"
[3]: https://help.sap.com/docs/PRODUCT_ID/25cf88dfa94c49e4a440f3f1d752b8a1/ec6c51c9-f787-4bc6-b2d0-1b8b8492aef9.html?utm_source=chatgpt.com "Storage Control | SAP Help Portal"
[4]: https://help.sap.com/docs/SAP_SUPPLY_CHAIN_MANAGEMENT/7a6fc3d598d140b0988065937035fff6/0bc8cb53ad377114e10000000a174cb4.html?utm_source=chatgpt.com "Putaway and Stock Removal Strategies | SAP Help Portal"
[5]: https://learning.sap.com/courses/basic-customizing-in-sap-s-4hana-ewm/understanding-layout-oriented-storage-control?utm_source=chatgpt.com "Understanding Layout-Oriented Storage Control"
[6]: https://docs.oracle.com/en/cloud/saas/warehouse-management/26b/owmol/putaway-priorities.html?utm_source=chatgpt.com "Putaway Priorities"
[7]: https://docs.oracle.com/en/cloud/saas/warehouse-management/26b/owmol/set-up-route-instruction-rules.html?utm_source=chatgpt.com "Set Up Route Instruction Rules"
[8]: https://docs.infor.com/wms/2026.10/en-us/wmsolh/taskdispatch_list.html?utm_source=chatgpt.com "Task Dispatch"
[9]: https://info.blueyonder.com/warehouse-management/what-is-a-warehouse-management-system?utm_source=chatgpt.com "What is a warehouse management system? - Blue Yonder FAQ: AI-Driven Supply Chain, Planning & Fulfillment Answers"
[10]: https://www.softeon.com/blog/zone-management-distribution-center-wms/?utm_source=chatgpt.com "Zone Management in the Distribution Center + WMS | Softeon"
[11]: https://kie.apache.org/docs/10.1.x/drools/drools/DMN/index.html?utm_source=chatgpt.com "Decision Model and Notation (DMN) :: Drools Documentation"
[12]: https://docs.oracle.com/en/cloud/saas/warehouse-management/25d/owmol/online-help.pdf?utm_source=chatgpt.com "Oracle Warehouse Management Cloud Online Help"
[13]: https://camunda.com/platform/decision-engine/?utm_source=chatgpt.com "DMN Decision Engine | Collaboratively Automate Business Decisions | Camunda"