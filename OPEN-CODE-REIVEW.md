# **Alibaba Open Code Review：核心机制、Review 思路与内部运行流程**

项目地址：[alibaba/open-code-review](https://github.com/alibaba/open-code-review?utm_source=chatgpt.com)

**Open Code Review（以下简称 OCR）本质上是一个采用「确定性工程（Deterministic Engineering）+ LLM Agent」混合架构的 AI Code Review 系统。**

它并不是简单地把 Git Diff 发给大模型，让模型找 Bug，而是将 Code Review 拆成一系列具有明确职责的工程阶段：

1. **确定 Review 范围**：通过 Git Diff、文件过滤和规则匹配，明确哪些文件需要审查。
2. **组织 Review 上下文**：通过语义分组，将相关文件组织成独立的 Review 单元。
3. **执行智能分析**：使用具备工具调用能力的 Agent，分析代码变更、读取上下文、搜索代码，并发现潜在缺陷。
4. **控制分析质量**：通过多轮 Review、评论定位、独立反思过滤等机制，减少遗漏和误报。
5. **输出结构化结果**：生成精确到代码行的 Review Comment，并支持 JSON、CLI、PR 等输出方式。

其最重要的设计思想是：

> 不要把所有事情都交给 LLM 自由发挥。应该用确定性工程控制输入、范围、规则和结果质量，把 LLM 的能力集中在需要理解、推理和动态决策的环节。

这也是 OCR 与简单的「Diff + Prompt + LLM」方案最核心的区别。

下面分为五个部分讲解：架构设计、Code Review 思路、推荐流程、内部运行机制，以及一次 Review 的完整生命周期。

## **一、核心架构：确定性工程 + Agent**

### **1. 整体架构**

OCR 的核心设计可以分成两大部分。

## **Deterministic Engineering**

确定性工程层

负责控制 Review 的输入、范围、上下文组织和结果质量。

- Git Diff 解析
- 文件过滤与选择
- 文件语义分组
- Review Rule 匹配
- Comment 行号定位
- Review 结果反思与过滤

## **LLM Agent**

智能分析层

负责需要语义理解和动态决策的任务。

- 理解代码变更的业务意图
- 分析潜在 Bug
- 读取文件和搜索代码
- 分析跨文件依赖
- 多轮 Review
- 生成结构化评论

**最终产物**

**结构化 Review Findings**

包含问题描述、影响分析、代码位置等信息，可进一步转换为 PR Inline Comments。

这两部分并不是简单的前后关系，而是互相配合：

| 工作内容          | 负责方           | 原因          |
| ------------- | ------------- | ----------- |
| 哪些文件需要 Review | 工程逻辑          | 必须保证范围稳定    |
| 哪些规则适用于文件     | 工程逻辑          | 避免模型随意选择标准  |
| 文件如何分组        | 工程逻辑 + LLM    | 语义关联需要模型判断  |
| 是否存在 Bug      | LLM Agent     | 需要代码语义推理    |
| 是否需要读取其他文件    | LLM Agent     | 需要动态决策      |
| 评论定位到哪一行      | 工程逻辑 + LLM    | 精确匹配优先，模型辅助 |
| 评论是否可信        | 独立 LLM Filter | 减少幻觉和误报     |

### **2. 为什么要采用混合架构？**

传统 AI Code Review 存在三个主要问题。

**问题一：Review 范围不稳定**

如果把整个仓库交给 LLM，让它自己决定看什么文件，可能出现：

- 忽略某些重要变更。
- 大量读取无关文件。
- 不同次 Review 选择不同的文件。

OCR 使用确定性文件筛选机制解决这个问题。

**问题二：上下文组织不合理**

如果把一个包含几十个文件的 PR 一次性放进上下文：

- Token 消耗很大。
- 文件之间的关联容易混乱。
- 模型容易忽略细节。

OCR 使用语义分组，把相关文件组织到一个 Review Group 中，独立执行。

**问题三：评论可信度不足**

LLM 可能会产生：

- 实际不存在的问题。
- 无法复现的问题。
- 与代码变更无关的问题。
- 无法准确定位的评论。

OCR 使用独立的 Comment 定位和 Reflection/Filter 机制进行二次处理。

因此，OCR 的思路是：**工程保证边界，Agent 负责推理，独立校验保证结果质量。**

## **二、OCR 推荐的 Code Review 思路**

OCR 不只是关注代码有没有语法错误，而是希望发现**代码变更可能引入的真实缺陷，以及这些缺陷对系统运行产生的影响**。

### **1. 以 Diff 为入口，而不是以整个仓库为入口**

OCR 支持三种主要 Review 模式：

| 模式        | 命令                                    | Review 范围                     |
| --------- | ------------------------------------- | ----------------------------- |
| Workspace | `ocr review`                          | Staged + Unstaged + Untracked |
| Commit    | `ocr review --commit SHA`             | 指定 Commit 相对于 Parent 的变化      |
| Range     | `ocr review --from main --to feature` | 两个分支 Merge Base 到目标分支的变化      |

还有一个不同的能力是 `ocr scan`，用于全文件扫描，而不是只看 Git Diff。

为什么强调 Diff？

因为 Code Review 的核心目标不是评价代码整体写得好不好，而是：

- 本次变更是否引入了新的问题？
- 修改是否破坏了已有功能？
- 是否影响了调用方或下游系统？
- 是否引入了并发、安全、性能等方面的风险？

因此，OCR 把变更作为分析的起点，同时允许 Agent 读取完整文件和其他代码作为上下文。

### **2. 不只看修改行，还要分析上下文**

这是 OCR 非常重要的设计。

假设有如下修改：

```
// 原代码
public User getUser(Long id) {
    return userRepository.findById(id);
}

// 修改后
public User getUser(Long id) {
    return userRepository.findById(id).get();
}
```

只看 Diff，可能认为只是去掉了一层包装。

但真正的 Review 应该考虑：

1. `findById()` 是否可能返回空？
2. `.get()` 是否可能抛出异常？
3. 上层 Controller 是否处理了异常？
4. 原来的调用方是否依赖原有返回语义？
5. 这次变更是否导致某些请求出现 500？

因此，OCR 采用的是：

**Diff 定位问题范围，Codebase Context 支撑完整推理。**

Agent 可以通过工具读取完整文件、搜索符号、查看其他变更文件等方式获取额外信息。

但这里有一个约束：其他文件可以作为理解问题的上下文，最终评论必须针对当前 Review Group 中允许评论的变更代码，不能因为上下文中的某个历史问题就随意产生评论。

### **3. 以业务影响为核心，而不是以代码风格为核心**

OCR 的 Review 思路强调真正的 Defect。

可以将主要检查维度理解为：

| 检查维度               | 典型问题                     |
| ------------------ | ------------------------ |
| Correctness        | 逻辑错误、条件判断错误、边界值问题        |
| Null Safety        | 空指针、Optional 使用不当        |
| Exception Handling | 异常遗漏、异常吞噬、错误传播           |
| Concurrency        | 竞态条件、线程安全问题              |
| Security           | SQL Injection、XSS、敏感信息泄漏 |
| Performance        | 不必要的循环、重复查询、资源泄漏         |
| Compatibility      | API 兼容性、接口契约破坏           |
| Business Logic     | 状态流转错误、业务规则不一致           |

需要注意：这张表是对 OCR Review 关注点的归纳，不代表每个维度都必然对所有文件执行相同检查。实际检查标准由文件类型对应的规则决定。

### **4. Rule-Driven Review：规则驱动，而不是完全依赖 Prompt**

OCR 有一套多层 Review Rules 体系。

其基本思路是：

- 通用规则负责基础代码质量要求。
- 语言规则负责语言相关的常见问题。
- 项目规则负责具体业务和工程约束。
- 文件级规则进一步针对特定文件进行定制。

最终，根据文件特征匹配规则，将适用规则合并到对应 Review Group 的 Prompt 中。

这意味着：

同一个 Agent，在审查 Java Controller、SQL Mapper、TypeScript Service 时，可以获得不同的检查要求。

这比单纯告诉 LLM「请认真检查代码中的 Bug」更加稳定。

### **5. 通过多轮 Review 提高问题发现率**

OCR 不会简单认为模型调用一次就能完成所有审查。

它将 Review 分为多个 Round：

| Effort | Review Round | 适用场景   |
| ------ | ------------ | ------ |
| low    | 1            | 小规模变更  |
| medium | 2            | 默认选择   |
| high   | 3            | 更复杂的变更 |

第一轮主要发现明显问题。

第二轮会将第一轮确认的问题传入 `confirmed_comments`，并重新执行主 Review 任务，避免重复报告，进一步寻找遗漏。

一个值得注意的设计：

**第二轮开始不再携带第一轮的 Plan。**

官方解释是，Plan 容易形成覆盖上限（Coverage Ceiling）：模型按照原计划完成明显问题后，可能倾向于认为任务已经完成。去掉 Plan，可以让后续轮次重新审视代码，提升问题召回率。

## **三、OCR 推荐的 Code Review 主要流程**

从使用者角度，建议把 OCR 的工作流程理解为以下几个阶段。

### **1. 整体流程图**

\#chatgpt-mermaid-\_r_9j\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_9j\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_9j\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_9j\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_9j\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_9j\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_9j\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_9j\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_9j\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_9j\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_9j\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_9j\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_9j\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_9j\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_9j\_ p{margin:0;}#chatgpt-mermaid-\_r_9j\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_9j\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_9j\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_9j\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_9j\_ .label text,#chatgpt-mermaid-\_r_9j\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_9j\_ .node rect,#chatgpt-mermaid-\_r_9j\_ .node circle,#chatgpt-mermaid-\_r_9j\_ .node ellipse,#chatgpt-mermaid-\_r_9j\_ .node polygon,#chatgpt-mermaid-\_r_9j\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_9j\_ .rough-node .label text,#chatgpt-mermaid-\_r_9j\_ .node .label text,#chatgpt-mermaid-\_r_9j\_ .image-shape .label,#chatgpt-mermaid-\_r_9j\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_9j\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_9j\_ .rough-node .label,#chatgpt-mermaid-\_r_9j\_ .node .label,#chatgpt-mermaid-\_r_9j\_ .image-shape .label,#chatgpt-mermaid-\_r_9j\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_9j\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_9j\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_9j\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_9j\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_9j\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_9j\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_9j\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_9j\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_9j\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_9j\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_9j\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_9j\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_9j\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_9j\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_9j\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_9j\_ .icon-shape,#chatgpt-mermaid-\_r_9j\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_9j\_ .icon-shape p,#chatgpt-mermaid-\_r_9j\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_9j\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_9j\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_9j\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_9j\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_9j\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_9j\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_9j\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_9j\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_9j\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_9j\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_9j\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_9j\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_9j\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_9j\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_9j\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_9j\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_9j\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_9j\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_9j\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_9j\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_9j\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_9j\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_9j\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_9j\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_9j\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_9j\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_9j\_ .node rect,#chatgpt-mermaid-\_r_9j\_ .node circle,#chatgpt-mermaid-\_r_9j\_ .node ellipse,#chatgpt-mermaid-\_r_9j\_ .node polygon,#chatgpt-mermaid-\_r_9j\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_9j\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_9j\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_9j\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_9j\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_9j\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}开发者提交代码 / 创建 PR收集业务背景确定 Review TargetGit Diff 解析文件筛选 SelectionReview Rule 匹配文件语义分组 GroupingReview Group 1Review Group 2Review Group NAgent Review工具调用 / 上下文检索代码缺陷分析生成 Code Comment多轮 ReviewComment 定位独立 Review Filter结构化 JSON / TextPR Inline Comments

这张图描述的是逻辑流程。实际实现中，分组后的各个 SubAgent 是并发执行的；Comment 定位也不是全部等到 Agent 结束后才开始，而是可以在 Review 主循环执行期间并行处理。

### **2. 各阶段具体做什么？**

**阶段一：Gather Business Context**

在 Review 之前，先分析业务背景。

例如：

本次 PR 是增加订单取消功能，需要检查：

- 订单状态流转是否合法。
- 库存是否正确释放。
- 支付是否需要退款。
- 重复取消是否幂等。
- 相关消息是否会重复发送。

OCR 支持通过 `--background` 传递这些业务信息。

```
ocr review \
  --background "增加订单取消功能，需要关注状态流转、库存释放、退款和幂等性"
```

业务背景能够帮助模型理解代码修改的真实意图，减少脱离业务的误判。

**阶段二：Diff Parsing**

获取实际变更内容。

对于分支比较：

```
ocr review --from main --to feature
```

内部使用 Git Merge Base 计算实际需要 Review 的提交范围。

对于未提交代码：

```
ocr review
```

会同时处理 Staged、Unstaged 和 Untracked 文件。

**阶段三：File Selection**

筛选需要 Review 的文件。

主要排除：

- Binary 文件。
- Secret 文件，例如 `.env`、`id_rsa`。
- 用户配置的排除路径。
- 不支持的文件类型。
- 默认排除路径，例如依赖目录、构建产物和部分测试文件。
- 已删除文件。
- 超出 Token 限制的文件。

这里有一个值得借鉴的细节：OCR 提供 `--preview`，可以在不调用 LLM 的情况下查看文件选择结果。

```
ocr review --preview
```

这有利于在正式执行 Review 前验证覆盖范围。

**阶段四：Rule Resolution**

为每个文件匹配相应的 Review Rules。

例如：

```
src/controller/OrderController.java
    -> Java Rules
    -> Controller Rules
    -> Project Rules

src/mapper/OrderMapper.xml
    -> XML Rules
    -> SQL Rules
    -> Project Rules
```

最终规则被注入对应 Group 的 Review Prompt。

**阶段五：Semantic Grouping**

将相关文件组成一个 Review Group。

例如：

```
OrderController.java
OrderService.java
OrderRepository.java
OrderMapper.xml
```

这些文件存在明显的业务调用关系，可以放在一个 Group 中共同分析。

而与订单功能无关的用户模块，则可以进入另一个 Group。

这样做的意义是：

- 同一业务逻辑的文件可以共享上下文。
- 不同业务模块可以独立审查。
- 避免单次 Prompt 过大。
- 支持多个 Agent 并发运行。

**阶段六：Agent Review**

每个 Group 分配一个独立的 SubAgent。

Agent 根据规则分析代码，并根据需要调用工具获取上下文。

例如：

```
发现 OrderService 调用了 userRepository
    ↓
读取 OrderService 完整代码
    ↓
搜索 userRepository 的实现
    ↓
检查返回值和异常处理
    ↓
发现可能存在的 NullPointerException
    ↓
提交 code_comment
```

**阶段七：Comment Processing**

Agent 生成的 Comment 不会直接作为最终结果。

系统还要完成：

- 精确代码行定位。
- 必要时通过 LLM 重新定位。
- 独立 Review Filter。
- 最终行号复核。
- JSON / Text 渲染。

**阶段八：Output**

输出 Review Findings，可以进一步通过 GitHub Actions 发布到 PR。

官方提供了 GitHub Actions 集成示例，支持 PR 触发、人工指令触发、Inline Comment 发布和执行产物上传。

## **四、一次 Code Review 内部究竟是如何运转的？**

这一部分是理解 OCR 架构最重要的内容。

从代码实现来看，核心涉及以下几个模块：

| 模块                            | 核心职责                        |
| ----------------------------- | --------------------------- |
| `internal/agent/`             | Review 总体编排、任务分发            |
| `internal/agent/grouping.go`  | 文件语义分组                      |
| `internal/agent/selection.go` | 文件筛选                        |
| `internal/diff/`              | Git Diff 和行号解析              |
| `internal/llmloop/`           | Agent Tool Calling 循环、上下文压缩 |
| `internal/tool/`              | Agent 工具注册和执行               |
| `internal/config/rules/`      | Review Rule 解析              |
| `internal/session/`           | Review Session 持久化          |

核心入口主要是：

- `Agent.Run`：负责整体 Review Pipeline。
- `Agent.dispatchSubtasks`：负责 Group 级别的任务分发。

下面把一次 Review 拆开来看。

### **4.1 Bootstrap：初始化 Review 环境**

用户执行：

```
ocr review --from main --to feature
```

首先进行环境初始化：

1. 解析 LLM Endpoint。
2. 加载模型配置。
3. 加载 Review Prompt Templates。
4. 加载 Review Rules。
5. 初始化 Tool Registry。
6. 初始化 Review Session。

这里有一个重要特点：

OCR 并不是把 Review Prompt 写死在某一个 Go 函数中，而是通过模板体系组织不同阶段的 Prompt。

官方定义了六类核心任务模板：

| Prompt                    | 作用             |
| ------------------------- | -------------- |
| `GROUPING_TASK`           | 文件语义分组         |
| `PLAN_TASK`               | 生成 Review 检查计划 |
| `MAIN_TASK`               | 实际执行代码审查       |
| `MEMORY_COMPRESSION_TASK` | 压缩历史对话         |
| `REVIEW_FILTER_TASK`      | 过滤错误评论         |
| `RE_LOCATION_TASK`        | 重新定位代码评论       |

这使不同任务可以有不同的 Prompt 策略。

### **4.2 Diff Provider：生成标准化变更数据**

Diff Provider 负责从 Git 获取变更。

其输出并不是简单的 Diff 文本，而是结构化的 `model.Diff` 数据。

每个 Diff 包含：

- Old Path / New Path。
- Old Hunk / New Hunk。
- 新增行数和删除行数。
- 是否为 Binary。
- 文件重命名信息。

其中，Diff 上下文默认保留 3 行。

这一步的意义在于：

**把不同 Git 操作统一转换成后续 Agent 可以处理的标准数据结构。**

### **4.3 Selection：六道文件筛选关卡**

文件筛选由 `selection.go` 中的 `whyExcluded` 等逻辑负责。

六道主要关卡如下：

\#chatgpt-mermaid-\_r_av\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_av\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_av\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_av\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_av\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_av\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_av\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_av\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_av\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_av\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_av\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_av\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_av\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_av\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_av\_ p{margin:0;}#chatgpt-mermaid-\_r_av\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_av\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_av\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_av\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_av\_ .label text,#chatgpt-mermaid-\_r_av\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_av\_ .node rect,#chatgpt-mermaid-\_r_av\_ .node circle,#chatgpt-mermaid-\_r_av\_ .node ellipse,#chatgpt-mermaid-\_r_av\_ .node polygon,#chatgpt-mermaid-\_r_av\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_av\_ .rough-node .label text,#chatgpt-mermaid-\_r_av\_ .node .label text,#chatgpt-mermaid-\_r_av\_ .image-shape .label,#chatgpt-mermaid-\_r_av\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_av\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_av\_ .rough-node .label,#chatgpt-mermaid-\_r_av\_ .node .label,#chatgpt-mermaid-\_r_av\_ .image-shape .label,#chatgpt-mermaid-\_r_av\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_av\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_av\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_av\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_av\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_av\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_av\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_av\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_av\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_av\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_av\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_av\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_av\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_av\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_av\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_av\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_av\_ .icon-shape,#chatgpt-mermaid-\_r_av\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_av\_ .icon-shape p,#chatgpt-mermaid-\_r_av\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_av\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_av\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_av\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_av\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_av\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_av\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_av\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_av\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_av\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_av\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_av\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_av\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_av\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_av\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_av\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_av\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_av\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_av\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_av\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_av\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_av\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_av\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_av\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_av\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_av\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_av\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_av\_ .node rect,#chatgpt-mermaid-\_r_av\_ .node circle,#chatgpt-mermaid-\_r_av\_ .node ellipse,#chatgpt-mermaid-\_r_av\_ .node polygon,#chatgpt-mermaid-\_r_av\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_av\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_av\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_av\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_av\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_av\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Git Diff FilesBinary?ExcludeSecret Path?User Exclude?User Include Match?KeepSupported Extension?Default Exclude Path?Deleted or Too Large?Reviewable FilesYesNoYesNoYesNoYesNoNoYesYesNoYesNo

这里有几个非常值得注意的实现细节：

1. Secret 文件保护优先级很高，不能通过 Include 规则绕过。
2. 用户配置的 Exclude 优先于 Include。
3. Include 命中后，可以绕过后面的文件扩展名和默认路径过滤。
4. 文件删除和过大文件是在六道过滤关卡之后额外处理的，并不属于 `whyExcluded` 的六个判断条件。

另外，单个 Diff 如果超过 `max_tokens` 的 80%，也会被提前排除。

这一设计可以避免无意义地将超大文件交给 LLM，降低 Token 消耗和执行失败概率。

### **4.4 Grouping：文件分组是 OCR 的关键设计**

这一环节非常重要。

假设一个 PR 修改了 12 个文件：

```
OrderController.java
OrderService.java
OrderRepository.java
OrderMapper.xml
OrderDTO.java

UserController.java
UserService.java
UserRepository.java

PaymentService.java
PaymentGateway.java

application.yml
application-dev.yml
```

如果简单地将 12 个文件平均拆成 3 组，可能出现：

- OrderController 和 OrderService 被拆开。
- PaymentService 和 PaymentGateway 被拆开。
- 同一业务逻辑无法共享上下文。

OCR 的分组策略不是简单按照数量切割，而是优先识别文件之间的语义关联。

例如：

\#chatgpt-mermaid-\_r_ba\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_ba\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_ba\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_ba\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_ba\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_ba\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_ba\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_ba\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_ba\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_ba\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_ba\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_ba\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_ba\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_ba\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_ba\_ p{margin:0;}#chatgpt-mermaid-\_r_ba\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_ba\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_ba\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_ba\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_ba\_ .label text,#chatgpt-mermaid-\_r_ba\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_ba\_ .node rect,#chatgpt-mermaid-\_r_ba\_ .node circle,#chatgpt-mermaid-\_r_ba\_ .node ellipse,#chatgpt-mermaid-\_r_ba\_ .node polygon,#chatgpt-mermaid-\_r_ba\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_ba\_ .rough-node .label text,#chatgpt-mermaid-\_r_ba\_ .node .label text,#chatgpt-mermaid-\_r_ba\_ .image-shape .label,#chatgpt-mermaid-\_r_ba\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_ba\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_ba\_ .rough-node .label,#chatgpt-mermaid-\_r_ba\_ .node .label,#chatgpt-mermaid-\_r_ba\_ .image-shape .label,#chatgpt-mermaid-\_r_ba\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_ba\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_ba\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_ba\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_ba\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_ba\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_ba\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_ba\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_ba\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_ba\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_ba\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_ba\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_ba\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_ba\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_ba\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_ba\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_ba\_ .icon-shape,#chatgpt-mermaid-\_r_ba\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_ba\_ .icon-shape p,#chatgpt-mermaid-\_r_ba\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_ba\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_ba\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_ba\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_ba\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_ba\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_ba\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_ba\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_ba\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_ba\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_ba\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_ba\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_ba\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_ba\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_ba\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_ba\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_ba\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_ba\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_ba\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_ba\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_ba\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_ba\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_ba\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_ba\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_ba\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_ba\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_ba\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_ba\_ .node rect,#chatgpt-mermaid-\_r_ba\_ .node circle,#chatgpt-mermaid-\_r_ba\_ .node ellipse,#chatgpt-mermaid-\_r_ba\_ .node polygon,#chatgpt-mermaid-\_r_ba\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_ba\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_ba\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_ba\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_ba\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_ba\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}12 Changed FilesAnalyze File Paths and DiffContentClear Relationships?Local Semantic GroupingGROUPING_TASKsubmit_review_groupsValidate Group ProposalsGroup 1: OrderGroup 2: UserGroup 3: PaymentGroup 4: ConfigYesNo

具体实现上：

- 单个文件直接成为一个 Group。
- 对两个或三个文件，优先尝试本地分组。
- 通常在变更规模小于 200 行时更倾向于合并关联文件。
- 四个及以上文件也会先尝试识别明显的本地关联。
- 如果分组存在歧义，再通过一次 `GROUPING_TASK` 请求 LLM。
- 每个 Group 最多 10 个文件，并且还要满足估算的 Prompt Token 预算。
- 每个文件只能属于一个 Group。

需要强调：Grouping 阶段的 LLM 主要负责判断文件之间的关系，并不在这里完成代码缺陷审查。

### **4.5 SubAgent Dispatch：并行分发 Review 任务**

分组完成之后，OCR 会为每个 Group 创建一个独立的 SubAgent。

默认并发数为 8，可以通过 `--concurrency` 配置。

\#chatgpt-mermaid-\_r_bh\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_bh\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_bh\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_bh\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_bh\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_bh\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_bh\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_bh\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_bh\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_bh\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_bh\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_bh\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_bh\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_bh\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_bh\_ p{margin:0;}#chatgpt-mermaid-\_r_bh\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_bh\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_bh\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_bh\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_bh\_ .label text,#chatgpt-mermaid-\_r_bh\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_bh\_ .node rect,#chatgpt-mermaid-\_r_bh\_ .node circle,#chatgpt-mermaid-\_r_bh\_ .node ellipse,#chatgpt-mermaid-\_r_bh\_ .node polygon,#chatgpt-mermaid-\_r_bh\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_bh\_ .rough-node .label text,#chatgpt-mermaid-\_r_bh\_ .node .label text,#chatgpt-mermaid-\_r_bh\_ .image-shape .label,#chatgpt-mermaid-\_r_bh\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_bh\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_bh\_ .rough-node .label,#chatgpt-mermaid-\_r_bh\_ .node .label,#chatgpt-mermaid-\_r_bh\_ .image-shape .label,#chatgpt-mermaid-\_r_bh\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_bh\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_bh\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_bh\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_bh\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_bh\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_bh\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_bh\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_bh\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_bh\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_bh\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_bh\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_bh\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_bh\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_bh\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_bh\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_bh\_ .icon-shape,#chatgpt-mermaid-\_r_bh\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_bh\_ .icon-shape p,#chatgpt-mermaid-\_r_bh\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_bh\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_bh\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_bh\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_bh\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_bh\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_bh\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_bh\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_bh\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_bh\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_bh\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_bh\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_bh\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_bh\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_bh\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_bh\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_bh\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_bh\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_bh\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_bh\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_bh\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_bh\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_bh\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_bh\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_bh\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_bh\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_bh\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_bh\_ .node rect,#chatgpt-mermaid-\_r_bh\_ .node circle,#chatgpt-mermaid-\_r_bh\_ .node ellipse,#chatgpt-mermaid-\_r_bh\_ .node polygon,#chatgpt-mermaid-\_r_bh\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_bh\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_bh\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_bh\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_bh\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_bh\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Agent.RundispatchSubtasksReview Group 1Review Group 2Review Group 3Review Group NSubAgent 1SubAgent 2SubAgent 3SubAgent NIndependent LLM ContextIndependent LLM ContextIndependent LLM ContextIndependent LLM ContextCollect Findings

这里有三个重要的架构特征：

**第一，Context 隔离。**

每个 Group 都有独立的 LLM Message Buffer。

不同 Group 不会直接共享对话历史，因此不会因为一个模块的上下文过多而污染另一个模块。

**第二，任务并发。**

各个 Group 在独立 Goroutine 中执行，受并发上限控制。

这既提高了 Review 吞吐量，也避免了单个大任务长时间占用模型上下文。

**第三，失败隔离。**

某个 Group 执行失败，不会直接导致其他 Group 全部失败。失败任务记录 Warning，其余任务继续执行。

这是一种典型的 Map-Reduce 思路：

- Map：将变更文件映射成 Review Groups。
- Parallel Processing：每个 Group 独立审查。
- Reduce：收集并汇总各个 Group 的 Review Comments。

### **4.6 Plan Phase：先规划，再执行（可选）**

每个 SubAgent 可以有两个阶段：

```
Plan Phase → Main Review Phase
```

Plan Phase 是可选的，默认关闭，需要使用：

```
ocr review --plan
```

开启后，Agent 会先根据当前 Group 的代码变更和规则，形成一个 Review Checklist。

例如：

```
Review Plan:
1. 检查订单状态流转是否正确
2. 检查取消订单是否释放库存
3. 检查退款逻辑是否幂等
4. 检查异常处理是否完整
5. 检查是否存在并发状态更新问题
```

然后进入 Main Review Phase，按照任务要求进行分析。

为什么 Plan 是可选的？

因为规划本身也会消耗 Token，而且对于简单的变更，直接进入 Main Review 可能更加高效。

另外，OCR 的后续 Review Round 会去掉 Plan，避免模型被原有 Checklist 限制。

### **4.7 Main Review Loop：Agent 真正工作的地方**

这是整个 OCR 最核心的模块之一。

对应代码主要位于：

`internal/llmloop/`

它不是简单调用一次 LLM，而是一个持续运行的 Tool Calling Loop。

其基本逻辑如下：

\#chatgpt-mermaid-\_r_c6\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_c6\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_c6\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_c6\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_c6\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_c6\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_c6\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_c6\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_c6\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_c6\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_c6\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_c6\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_c6\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_c6\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_c6\_ p{margin:0;}#chatgpt-mermaid-\_r_c6\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_c6\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_c6\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_c6\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_c6\_ .label text,#chatgpt-mermaid-\_r_c6\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_c6\_ .node rect,#chatgpt-mermaid-\_r_c6\_ .node circle,#chatgpt-mermaid-\_r_c6\_ .node ellipse,#chatgpt-mermaid-\_r_c6\_ .node polygon,#chatgpt-mermaid-\_r_c6\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_c6\_ .rough-node .label text,#chatgpt-mermaid-\_r_c6\_ .node .label text,#chatgpt-mermaid-\_r_c6\_ .image-shape .label,#chatgpt-mermaid-\_r_c6\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_c6\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_c6\_ .rough-node .label,#chatgpt-mermaid-\_r_c6\_ .node .label,#chatgpt-mermaid-\_r_c6\_ .image-shape .label,#chatgpt-mermaid-\_r_c6\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_c6\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_c6\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_c6\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_c6\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_c6\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_c6\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_c6\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_c6\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_c6\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_c6\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_c6\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_c6\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_c6\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_c6\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_c6\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_c6\_ .icon-shape,#chatgpt-mermaid-\_r_c6\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_c6\_ .icon-shape p,#chatgpt-mermaid-\_r_c6\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_c6\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_c6\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_c6\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_c6\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_c6\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_c6\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_c6\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_c6\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_c6\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_c6\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_c6\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_c6\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_c6\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_c6\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_c6\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_c6\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_c6\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_c6\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_c6\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_c6\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_c6\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_c6\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_c6\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_c6\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_c6\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_c6\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_c6\_ .node rect,#chatgpt-mermaid-\_r_c6\_ .node circle,#chatgpt-mermaid-\_r_c6\_ .node ellipse,#chatgpt-mermaid-\_r_c6\_ .node polygon,#chatgpt-mermaid-\_r_c6\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_c6\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_c6\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_c6\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_c6\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_c6\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Build MAIN_TASK PromptLLM CompleteHas Tool Calls?Nudge Model to Use ToolsExecute Tool CallsCollect Tool Resultstask_done Called?Exit Main LoopUpdate Message HistoryNeed Context Compression?Compress Old MessagesReturn Collected CommentsNoYesYesNoYesNo

这个 Loop 有几个核心机制。

**机制 A：LLM 不只是输出文本，而是通过工具完成 Review。**

Agent 可以在分析过程中动态决定是否需要进一步获取信息。

例如：

```
LLM:
我发现这里调用了 updateOrderStatus()

Tool:
读取 updateOrderStatus 的实现

LLM:
该方法内部没有校验当前订单状态

Tool:
搜索 updateOrderStatus 的其他调用位置

LLM:
发现该方法同时被取消订单和支付回调调用

Tool:
读取状态枚举和状态转换逻辑

LLM:
确认存在非法状态转换的可能性

Tool:
code_comment(...)
```

这才是 Agent 与普通 Prompt 调用的区别：

**模型负责决定下一步做什么，工具负责提供真实的代码证据，Loop 负责持续执行直到任务完成。**

**机制 B：工具调用具有明确的结束条件。**

Main Loop 默认最多执行 100 次工具请求（`MAX_TOOL_REQUEST_TIMES`）。

此外还有其他退出条件：

- Agent 调用 `task_done`。
- 连续 3 轮没有产生有效工具结果。
- 达到工具调用上限。
- Context 被取消。
- 上下文压缩失败，无法继续满足 Token 限制。

这避免 Agent 无限循环。

**机制 C：工具执行结果进入 Message History。**

每轮执行之后：

```
Assistant Tool Call
       ↓
Tool Execution
       ↓
Tool Result
       ↓
Append to Message History
       ↓
Next LLM Request
```

因此，模型可以利用之前的工具执行结果，逐渐形成对代码的完整理解。

### **4.8 Toolset：Agent 究竟能做什么？**

OCR 的 Toolset 不是一个完全开放的通用工具集，而是为 Code Review 专门设计的工具体系。

其核心能力可以归纳为以下几类：

| 工具类别    | 主要目的                     |
| ------- | ------------------------ |
| Diff 阅读 | 查看当前变更内容                 |
| 文件读取    | 读取完整文件和代码上下文             |
| 代码搜索    | 搜索函数、类、变量和调用关系           |
| 变更信息    | 查看其他变更文件的信息              |
| 任务规划    | 生成检查计划                   |
| 评论提交    | 通过 `code_comment` 输出问题   |
| 任务结束    | 通过 `task_done` 结束 Review |

此外，OCR 支持通过 MCP 调用外部工具服务器，扩展 Agent 能力。

这里的核心设计思路是：

**不需要给 Agent 无限的工具权限，只需要给它完成 Code Review 所需的、经过设计的工具。**

相比通用 Agent，这种方式能够让执行过程更稳定、可预测，也更容易控制 Token 消耗。

### **4.9 Context Compression：如何避免上下文爆炸？**

这是 OCR 一个值得深入学习的工程机制。

假设 Agent 连续执行了几十次工具调用：

```
System Prompt
Initial User Prompt
LLM Response 1
Tool Result 1
LLM Response 2
Tool Result 2
...
LLM Response 30
Tool Result 30
```

如果全部历史都保留，Context 会越来越大。

OCR 使用三段式上下文管理：

## **Three-Zone Context Management**

**Frozen Zone**

永久保留

前两条消息：System Prompt + Initial User Prompt。

**Compress Zone**

历史压缩

较早的完整交互轮次，交给 `MEMORY_COMPRESSION_TASK` 进行摘要。

**Active Zone**

完整保留

最近的 K 个完整交互轮次，保留详细工具调用和结果。

其工作机制如下：

| Context 使用率 | 处理方式                |
| ----------- | ------------------- |
| 60%         | 后台异步启动压缩，不阻塞当前 Loop |
| 80%         | 如果尚未压缩完成，则同步压缩后再继续  |
| 超过可用限制且压缩失败 | 停止执行，不直接丢弃原始历史      |

注意：官方架构文档中的默认 `MAX_TOKENS` 为 200,000，这里讨论的是 Prompt 上下文预算，不等同于模型的输出 Token 限制。

压缩过程大致如下：

```
完整历史消息
      ↓
保留 Frozen Zone
      ↓
划分 Compress Zone + Active Zone
      ↓
将 Compress Zone 交给 LLM 摘要
      ↓
生成 Previous Review Summary
      ↓
替换历史消息中的旧交互
      ↓
保留最近完整交互轮次
      ↓
继续 Main Review Loop
```

这里有一个重要的工程原则：

**压缩历史，而不是简单截断历史。**

因为直接删除旧消息，可能导致模型丢失之前已经发现的问题、读取过的重要代码以及关键推理结果。

### **4.10 Multi-round Review：为什么需要多轮？**

一个 Group 的 Main Review 不一定只执行一次。

默认配置：

```
low    = 1 round
medium = 2 rounds
high   = 3 rounds
```

可以将多轮机制理解为：

\#chatgpt-mermaid-\_r_d5\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_d5\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_d5\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_d5\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_d5\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_d5\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_d5\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_d5\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_d5\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_d5\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_d5\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_d5\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_d5\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_d5\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_d5\_ p{margin:0;}#chatgpt-mermaid-\_r_d5\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_d5\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_d5\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_d5\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_d5\_ .label text,#chatgpt-mermaid-\_r_d5\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_d5\_ .node rect,#chatgpt-mermaid-\_r_d5\_ .node circle,#chatgpt-mermaid-\_r_d5\_ .node ellipse,#chatgpt-mermaid-\_r_d5\_ .node polygon,#chatgpt-mermaid-\_r_d5\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_d5\_ .rough-node .label text,#chatgpt-mermaid-\_r_d5\_ .node .label text,#chatgpt-mermaid-\_r_d5\_ .image-shape .label,#chatgpt-mermaid-\_r_d5\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_d5\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_d5\_ .rough-node .label,#chatgpt-mermaid-\_r_d5\_ .node .label,#chatgpt-mermaid-\_r_d5\_ .image-shape .label,#chatgpt-mermaid-\_r_d5\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_d5\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_d5\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_d5\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_d5\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_d5\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_d5\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_d5\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_d5\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_d5\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_d5\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_d5\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_d5\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_d5\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_d5\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_d5\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_d5\_ .icon-shape,#chatgpt-mermaid-\_r_d5\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_d5\_ .icon-shape p,#chatgpt-mermaid-\_r_d5\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_d5\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_d5\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_d5\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_d5\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_d5\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_d5\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_d5\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_d5\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_d5\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_d5\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_d5\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_d5\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_d5\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_d5\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_d5\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_d5\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_d5\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_d5\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_d5\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_d5\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_d5\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_d5\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_d5\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_d5\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_d5\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_d5\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_d5\_ .node rect,#chatgpt-mermaid-\_r_d5\_ .node circle,#chatgpt-mermaid-\_r_d5\_ .node ellipse,#chatgpt-mermaid-\_r_d5\_ .node polygon,#chatgpt-mermaid-\_r_d5\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_d5\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_d5\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_d5\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_d5\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_d5\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Review Round 1Confirmed CommentsReview Round 2New Findings?Merge New FindingsRound Budget Available?Next Review RoundFinishYesYesNoNo

第二轮有两个关键特点：

1. 把已经确认的评论传入 `confirmed_comments`，避免重复。
2. 不再携带第一轮的 Plan，让模型重新审视代码，寻找新的问题。

当没有新增问题、评论数量达到上限，或者总 Token Budget 耗尽时，就会提前停止。

这实际上是在平衡两个指标：

- Precision：找到的问题是否真实。
- Recall：是否尽可能发现真实问题。

OCR 并不是单纯追求评论数量，而是希望提高真实缺陷的覆盖率。

### **4.11 Comment Processing：评论生成后还要做什么？**

这是 OCR 与普通 LLM Code Review 方案另一个明显的区别。

Agent 通过 `code_comment` 产生的只是 Raw Comment，并不是最终评论。

假设模型输出：

```
{
  "file": "OrderService.java",
  "existing_code": "return repository.findById(id).get();",
  "content": "这里可能发生 NoSuchElementException"
}
```

注意，模型给出的 `existing_code` 并不一定能够直接对应 Git Diff 的精确行号。

因此 OCR 有一套独立的评论处理流程。

\#chatgpt-mermaid-\_r_dh\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_dh\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_dh\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_dh\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_dh\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_dh\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_dh\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_dh\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_dh\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_dh\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_dh\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_dh\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_dh\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_dh\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_dh\_ p{margin:0;}#chatgpt-mermaid-\_r_dh\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_dh\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_dh\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_dh\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_dh\_ .label text,#chatgpt-mermaid-\_r_dh\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_dh\_ .node rect,#chatgpt-mermaid-\_r_dh\_ .node circle,#chatgpt-mermaid-\_r_dh\_ .node ellipse,#chatgpt-mermaid-\_r_dh\_ .node polygon,#chatgpt-mermaid-\_r_dh\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_dh\_ .rough-node .label text,#chatgpt-mermaid-\_r_dh\_ .node .label text,#chatgpt-mermaid-\_r_dh\_ .image-shape .label,#chatgpt-mermaid-\_r_dh\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_dh\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_dh\_ .rough-node .label,#chatgpt-mermaid-\_r_dh\_ .node .label,#chatgpt-mermaid-\_r_dh\_ .image-shape .label,#chatgpt-mermaid-\_r_dh\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_dh\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_dh\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_dh\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_dh\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_dh\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_dh\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_dh\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_dh\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_dh\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_dh\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_dh\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_dh\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_dh\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_dh\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_dh\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_dh\_ .icon-shape,#chatgpt-mermaid-\_r_dh\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_dh\_ .icon-shape p,#chatgpt-mermaid-\_r_dh\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_dh\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_dh\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_dh\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_dh\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_dh\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_dh\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_dh\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_dh\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_dh\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_dh\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_dh\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_dh\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_dh\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_dh\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_dh\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_dh\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_dh\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_dh\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_dh\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_dh\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_dh\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_dh\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_dh\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_dh\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_dh\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_dh\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_dh\_ .node rect,#chatgpt-mermaid-\_r_dh\_ .node circle,#chatgpt-mermaid-\_r_dh\_ .node ellipse,#chatgpt-mermaid-\_r_dh\_ .node polygon,#chatgpt-mermaid-\_r_dh\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_dh\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_dh\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_dh\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_dh\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_dh\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Raw code_commentComment Worker PoolLine ResolutionExact Match?Set start_line / end_lineRE_LOCATION_TASKRe-anchor Existing CodeRetry Line ResolutionCollect CommentsREVIEW_FILTER_TASKRemove Provably IncorrectCommentsSecond Line ResolutionRender JSON / TextYesNo

主要包含四个机制。

**第一：Line Resolution**

使用滑动窗口匹配算法，将 `existing_code` 与 Diff 内容进行匹配，计算准确的 `start_line` 和 `end_line`。

**第二：Re-location**

如果匹配失败，而且 Diff 具有一定复杂度，则调用 `RE_LOCATION_TASK`，让模型重新定位代码片段。

**第三：Review Filter**

主 Review 完成后，使用 `REVIEW_FILTER_TASK` 对评论进行独立审查。

它会重新检查：

- 这个问题是否真的存在？
- 是否能够从 Diff 中得到证据？
- 是否属于实际缺陷？
- 是否是模型误判或虚构？

只有可以证明不正确的评论才会被过滤，而不是简单地要求 Filter 再生成一遍 Review。

**第四：Second Line Resolution**

Agent 返回后，顶层命令还会重新执行一次行号解析，以处理跨文件代码片段或经过重新定位的评论。

如果始终无法定位，行号会保持为 0，表示这是一个尚未锚定的评论，需要人工定位。

这里特别值得关注的是：

**Comment Worker Pool 使用固定大小的 Goroutine 池处理评论后处理任务，不会让主 Agent Loop 因为行号定位而完全阻塞。**

## **五、一次完整 Review 的内部时序**

前面分别介绍了各个模块，现在把它们组合起来，观察一次 PR Review 从启动到结束的完整生命周期。

假设：

- 一个 PR 修改了 20 个文件。
- 文件涉及订单、支付、用户三个业务模块。
- 使用默认 `medium` effort。
- 默认并发数为 8。
- 使用 Native Review 模式。

### **1. 完整时序图**

Session StoreReview FilterComment WorkerTool RegistryLLM ProviderGroupingRule EngineAgent OrchestratorGit Diff ProviderOCR CLISession StoreReview FilterComment WorkerTool RegistryLLM ProviderGroupingRule EngineAgent OrchestratorGit Diff ProviderOCR CLI#chatgpt-mermaid-\_r_dr\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_dr\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_dr\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_dr\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_dr\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_dr\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_dr\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_dr\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_dr\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_dr\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_dr\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_dr\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_dr\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_dr\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_dr\_ p{margin:0;}#chatgpt-mermaid-\_r_dr\_ .actor{stroke:rgb(83, 154, 248);fill:rgb(222, 234, 251);stroke-width:1;}#chatgpt-mermaid-\_r_dr\_ rect.actor.outer-path[data-look="neo"]{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_dr\_ rect.note[data-look="neo"]{stroke:rgb(107, 198, 127);fill:rgb(243, 243, 243);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_dr\_ text.actor>tspan{fill:rgb(13, 13, 13);stroke:none;}#chatgpt-mermaid-\_r_dr\_ .actor-line{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_dr\_ .innerArc{stroke-width:1.5;stroke-dasharray:none;}#chatgpt-mermaid-\_r_dr\_ .messageLine0{stroke-width:1.5;stroke-dasharray:none;stroke:rgb(97, 97, 97);}#chatgpt-mermaid-\_r_dr\_ .messageLine1{stroke-width:1.5;stroke-dasharray:2,2;stroke:rgb(97, 97, 97);}#chatgpt-mermaid-\_r_dr\_ [id$="-arrowhead"] path{fill:rgb(97, 97, 97);stroke:rgb(97, 97, 97);}#chatgpt-mermaid-\_r_dr\_ .sequenceNumber{fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_dr\_ [id$="-sequencenumber"]{fill:rgb(97, 97, 97);}#chatgpt-mermaid-\_r_dr\_ [id$="-crosshead"] path{fill:rgb(97, 97, 97);stroke:rgb(97, 97, 97);}#chatgpt-mermaid-\_r_dr\_ .messageText{fill:rgb(13, 13, 13);stroke:none;}#chatgpt-mermaid-\_r_dr\_ .labelBox{stroke:rgba(0, 0, 0, 0.1);fill:rgb(252, 252, 252);filter:none;}#chatgpt-mermaid-\_r_dr\_ .labelText,#chatgpt-mermaid-\_r_dr\_ .labelText>tspan{fill:rgb(13, 13, 13);stroke:none;}#chatgpt-mermaid-\_r_dr\_ .loopText,#chatgpt-mermaid-\_r_dr\_ .loopText>tspan{fill:rgb(13, 13, 13);stroke:none;}#chatgpt-mermaid-\_r_dr\_ .sectionTitle,#chatgpt-mermaid-\_r_dr\_ .sectionTitle>tspan{fill:rgb(13, 13, 13);stroke:none;}#chatgpt-mermaid-\_r_dr\_ .loopLine{stroke-width:2px;stroke-dasharray:2,2;stroke:rgba(0, 0, 0, 0.1);fill:rgba(0, 0, 0, 0.1);}#chatgpt-mermaid-\_r_dr\_ .note{stroke:rgb(107, 198, 127);fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_dr\_ .noteText,#chatgpt-mermaid-\_r_dr\_ .noteText>tspan{fill:rgb(13, 13, 13);stroke:none;font-weight:normal;}#chatgpt-mermaid-\_r_dr\_ .activation0{fill:rgb(243, 243, 243);stroke:hsl(0, 0%, 85.2941176471%);}#chatgpt-mermaid-\_r_dr\_ .activation1{fill:rgb(243, 243, 243);stroke:hsl(0, 0%, 85.2941176471%);}#chatgpt-mermaid-\_r_dr\_ .activation2{fill:rgb(243, 243, 243);stroke:hsl(0, 0%, 85.2941176471%);}#chatgpt-mermaid-\_r_dr\_ .actorPopupMenu{position:absolute;}#chatgpt-mermaid-\_r_dr\_ .actorPopupMenuPanel{position:absolute;fill:rgb(222, 234, 251);box-shadow:0px 8px 16px 0px rgba(0,0,0,0.2);filter:drop-shadow(3px 5px 2px rgb(0 0 0 / 0.4));}#chatgpt-mermaid-\_r_dr\_ .actor-man circle,#chatgpt-mermaid-\_r_dr\_ line{fill:rgb(222, 234, 251);stroke-width:2px;}#chatgpt-mermaid-\_r_dr\_ g rect.rect{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_dr\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_dr\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_dr\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_dr\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_dr\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_dr\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_dr\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_dr\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_dr\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_dr\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_dr\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_dr\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_dr\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_dr\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_dr\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_dr\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_dr\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_dr\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}par[Order Group][Payment Group][User Group]Medium effort: up to 2 Review RoundsDeveloperocr review1Create Review Session2Load Git Diff3Structured Diffs4Agent.Run5Select Files & Resolve Rules6Reviewable Files + Rules7Semantic Grouping8GROUPING_TASK (if needed)9Review Groups10Validated Groups11MAIN_TASK12Read / Search / Inspect13Tool Results14code_comment15Located Comments16MAIN_TASK17Read / Search / Inspect18Tool Results19code_comment20Located Comments21MAIN_TASK22Read / Search / Inspect23Tool Results24code_comment25Located Comments26Collected Comments + Diff27REVIEW_FILTER_TASK28Filtered Comments29Valid Findings30Persist Review Events31Review Results32JSON / Text Findings33Developer

这是对内部执行关系的抽象表达。实际实现中，Session 事件是持续追加写入的，Comment Worker 也会在主循环运行时处理评论，而不是等到所有 Agent 全部结束才启动。

### **2. 一次 Review 中各模块的职责边界**

| 阶段      | 主要模块           | 输入                    | 输出                        |
| ------- | -------------- | --------------------- | ------------------------- |
| 初始化     | CLI / Config   | 用户参数                  | Review 配置                 |
| Diff 解析 | Diff Provider  | Git References        | Diff 数据                   |
| 文件选择    | Selection      | Diff 文件               | Reviewable Files          |
| 规则匹配    | Rule Engine    | 文件信息                  | Rules                     |
| 文件分组    | Grouping       | 文件及变更信息               | Review Groups             |
| 任务分发    | Agent          | Review Groups         | SubAgents                 |
| 智能分析    | LLM Loop       | Prompt + Diff + Rules | Findings                  |
| 工具执行    | Tool Registry  | Tool Calls            | Tool Results              |
| 评论定位    | Comment Worker | Raw Comments + Diff   | Line-level Comments       |
| 结果过滤    | Review Filter  | Comments + Diff       | Valid Findings            |
| 输出      | CLI / Writer   | Final Findings        | JSON / Text / PR Comments |

### **3. Review 结果如何持久化？**

OCR 不依赖数据库保存 Review 历史。

它使用 JSONL 文件持久化 Review Session：

```
~/.opencodereview/
    sessions/
        <encoded-repo-path>/
            <session-id>.jsonl
```

每一行是一个事件，例如：

- Prompt Sent
- LLM Response
- Tool Call
- Tool Result
- Comment Emitted
- Review Event

这带来几个好处：

1. 可以记录 Review 的完整执行过程。
2. 可以追踪 Agent 为什么调用某个工具。
3. 可以分析模型的执行行为。
4. 支持恢复中断的 Review Session。
5. 可以通过 `ocr viewer` 查看 Session 执行过程。

它的 Web Viewer 直接读取这些 JSONL 文件，不需要额外数据库。

另外，OCR 还支持 Telemetry，可以观测 Review 整体耗时、Diff 解析、Group 执行以及工具调用等阶段。

## **六、OCR 的两种运行模式**

除了上述 Native Review，OCR 还有一个值得关注的 Delegation Mode。

两种模式的区别是：**究竟由谁来执行真正的代码分析？**

**Native Mode**

完整原生流程

OCR 自己调用配置好的 LLM Provider

```

OCR CLI
  ↓
File Selection
  ↓
Rule Resolution
  ↓
Grouping
  ↓
OCR Agent
  ↓
LLM Provider
  ↓
Comments + Filter
    
```

特点：

- OCR 自己控制 Agent Loop。
- OCR 自己管理工具调用。
- OCR 自己管理多轮 Review。
- OCR 自己完成评论定位和过滤。

**Delegation Mode**

委托宿主 Agent

使用已有 Coding Agent 的模型能力

```

OCR CLI
  ↓
File Selection
  ↓
Rule Resolution
  ↓
Review Groups / Rules
  ↓
Host Coding Agent
  ↓
Code Analysis
  ↓
Findings
    
```

特点：

- OCR 提供确定性工程能力。
- 宿主 Agent 负责真正的代码分析。
- 不需要单独配置 OCR 的 LLM Endpoint。
- Agent 自己的分析、定位和报告由宿主工作流承担。

Delegation Mode 并不是 OCR 完整 Native Pipeline 的另一种模型配置方式。

它实际上是将 OCR 的文件选择、规则解析和审查约束能力，与其他 Coding Agent 的推理能力组合起来。

## **七、如果要借鉴 OCR，最值得学习的是什么？**

我认为，OCR 最值得借鉴的不是它使用了多少 Prompt，也不是用了多少个 Agent，而是它把 Code Review 设计成了一个有明确边界、有质量控制、有可观测性的工程系统。

可以归纳为六个设计原则。

### **1. Review Scope 必须确定**

不要让 LLM 自己决定哪些文件值得审查。

先通过 Git Diff 和文件过滤明确 Review Scope，再将确定的输入交给模型。

这保证了 Review 覆盖率的基础。

### **2. Context 应该按照业务关联组织**

不要简单按照文件数量切分任务。

应该优先保证 Controller、Service、Repository 等具有业务依赖关系的文件处于同一个 Review 上下文。

这是提升跨文件问题发现能力的重要手段。

### **3. Rules 应该工程化管理**

不要依赖一个巨大的通用 Prompt。

应该将规则分层管理，并根据文件类型、路径、语言等属性匹配规则。

这样既能降低上下文噪声，也能让 Review 标准更容易维护。

### **4. Agent 必须具备真实代码探索能力**

只看 Diff 很容易产生误判。

Agent 应该能够：

- 读取完整文件。
- 搜索函数和符号。
- 查询调用关系。
- 检查其他变更文件。
- 根据证据决定是否继续探索。

但必须限制工具权限和执行次数，避免无限探索。

### **5. Findings 必须经过独立质量校验**

不能把模型生成的评论直接发布到 PR。

至少要考虑：

- 代码位置是否准确。
- 问题是否真实存在。
- 是否属于本次变更引入的问题。
- 是否有足够的代码证据。
- 是否存在误报。

其中，定位与内容可信度是两个独立的问题，需要分别处理。

### **6. 整个 Review 过程必须可观测、可恢复**

Review 不应该只是一个黑盒 API 调用。

应该保留：

- Review Session。
- LLM Request / Response。
- Tool Call / Result。
- Findings。
- 执行耗时。
- Token 消耗。
- 失败原因。

这样才能真正用于团队级 CI/CD，而不仅仅是开发者本地使用。

## **八、最终总结：OCR 的核心设计模型**

如果让我用一张图概括 OCR 的整个设计，我会这样表达：

\#chatgpt-mermaid-\_r_ej\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_ej\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_ej\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_ej\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_ej\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_ej\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_ej\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_ej\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_ej\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_ej\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_ej\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_ej\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_ej\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_ej\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_ej\_ p{margin:0;}#chatgpt-mermaid-\_r_ej\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_ej\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_ej\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_ej\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_ej\_ .label text,#chatgpt-mermaid-\_r_ej\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_ej\_ .node rect,#chatgpt-mermaid-\_r_ej\_ .node circle,#chatgpt-mermaid-\_r_ej\_ .node ellipse,#chatgpt-mermaid-\_r_ej\_ .node polygon,#chatgpt-mermaid-\_r_ej\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_ej\_ .rough-node .label text,#chatgpt-mermaid-\_r_ej\_ .node .label text,#chatgpt-mermaid-\_r_ej\_ .image-shape .label,#chatgpt-mermaid-\_r_ej\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_ej\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_ej\_ .rough-node .label,#chatgpt-mermaid-\_r_ej\_ .node .label,#chatgpt-mermaid-\_r_ej\_ .image-shape .label,#chatgpt-mermaid-\_r_ej\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_ej\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_ej\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_ej\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_ej\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_ej\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_ej\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_ej\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_ej\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_ej\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_ej\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_ej\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_ej\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_ej\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_ej\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_ej\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_ej\_ .icon-shape,#chatgpt-mermaid-\_r_ej\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_ej\_ .icon-shape p,#chatgpt-mermaid-\_r_ej\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_ej\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_ej\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_ej\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_ej\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_ej\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_ej\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_ej\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_ej\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_ej\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_ej\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_ej\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_ej\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_ej\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_ej\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_ej\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_ej\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_ej\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_ej\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_ej\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_ej\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_ej\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_ej\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_ej\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_ej\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_ej\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_ej\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_ej\_ .node rect,#chatgpt-mermaid-\_r_ej\_ .node circle,#chatgpt-mermaid-\_r_ej\_ .node ellipse,#chatgpt-mermaid-\_r_ej\_ .node polygon,#chatgpt-mermaid-\_r_ej\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_ej\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_ej\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_ej\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_ej\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_ej\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}质量控制层Agent 智能分析层确定性工程层Comment Line ResolutionRe-locationIndependent Review FilterFinal FindingsSubAgent DispatchPlan (Optional)ReAct / Tool Calling LoopContext RetrievalMulti-round ReviewGit DiffFile SelectionRule ResolutionSemantic GroupingJSON / CLI / PR CommentsSession Persistence / Viewer

用一句话概括：

**OCR = Deterministic Pipeline + Rule-Guided Agent + Context Engineering + Independent Reflection。**

它不是一个简单的 AI Reviewer，而是一个围绕 LLM 构建的、可控制执行过程的代码审查引擎。

### **推荐阅读源码的顺序**

如果后续准备深入理解实现，建议按以下顺序阅读，而不是直接从 Prompt 开始：

| 顺序 | 源码位置                              | 重点理解                   |
| -- | --------------------------------- | ---------------------- |
| 1  | `internal/agent/agent.go`         | 整体编排、SubAgent 分发       |
| 2  | `internal/diff/git.go`            | Git Diff 如何转换成结构化数据    |
| 3  | `internal/agent/selection.go`     | 文件筛选逻辑                 |
| 4  | `internal/agent/grouping.go`      | 文件语义分组                 |
| 5  | `internal/llmloop/loop.go`        | Agent Tool Calling 主循环 |
| 6  | `internal/llmloop/compression.go` | Context 压缩             |
| 7  | `internal/tool/`                  | Agent 可用工具及执行逻辑        |
| 8  | `internal/config/rules/`          | Rule Resolution        |
| 9  | `internal/diff/`                  | Comment 定位             |
| 10 | `internal/session/`               | Session 持久化            |

官方架构文档：[Architecture](https://github.com/alibaba/open-code-review/blob/main/pages/src/content/docs/en/architecture.md?utm_source=chatgpt.com)

其他值得阅读的资料：

- [README：核心设计理念](https://github.com/alibaba/open-code-review/blob/main/README.md?utm_source=chatgpt.com)
- [Review Skill：推荐使用流程](https://github.com/alibaba/open-code-review/blob/main/skills/open-code-review/SKILL.md?utm_source=chatgpt.com)
- [Delegation Skill：委托模式](https://github.com/alibaba/open-code-review/blob/main/skills/open-code-review-delegate/SKILL.md?utm_source=chatgpt.com)
- [GitHub Actions：PR 自动 Review](https://github.com/alibaba/open-code-review/tree/main/examples/github_actions?utm_source=chatgpt.com)

**我的最终判断：** 如果要建设一个企业级 AI Code Review 平台，最值得借鉴的是 OCR 的分层思想：先用工程手段保证审查范围和上下文，再用 Agent 进行深度推理，最后通过独立校验保证评论质量。尤其是 Semantic Grouping、受约束的 Tool Calling Loop、Multi-round Review 和独立 Comment Filter，这四个机制共同构成了它区别于普通 AI Code Review 实现的核心竞争力。