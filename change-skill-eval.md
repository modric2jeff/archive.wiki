# 介绍 Agent Skill 的测评方法

## 一、引言 — 为什么需要测评 Agent Skill？

- **背景**：Agent Skill 生态的爆炸式增长（Claude Code、Codex CLI、Gemini CLI 等平台）
- **问题**：26.1% 的 Skill 存在漏洞，5.2% 存在恶意意图（NVIDIA 研究数据）
- **核心矛盾**：Skill 的质量良莠不齐，用户如何选择和信任？
- **文章目标**：系统梳理当前 Agent Skill 测评的主要方法、工具和思想，帮助读者建立测评的全局认知
- **读者画像**：Skill 开发者、平台运营者、技术决策者

---

## 二、Agent Skill 的生命周期与测评时机

- **Skill 的四个阶段**：
  - 创建（Create）→ 测评（Eval）→ 改进（Improve）→ 基准测试（Benchmark）
- **测评在生命周期中的位置**：
  - 开发阶段的单元测试
  - 发布前的质量门禁
  - 上线后的持续监控
  - 版本迭代的回归测试
- **不同阶段的测评目标不同**：
  - 开发阶段：发现功能缺陷
  - 发布阶段：确保质量达标
  - 迭代阶段：防止回归退化

---

## 三、测评的重要性

### 3.1 对 Skill 开发者的价值
- 量化 Skill 的实际效果
- 发现隐藏的失败模式
- 指导迭代改进方向

### 3.2 对 Skill 用户的价值
- 建立对 Skill 的信任
- 规避安全风险
- 选择最适合的 Skill

### 3.3 对平台生态的价值
- 提升整体质量水位
- 防止恶意 Skill 扩散
- 促进良性竞争

---

## 四、主流测评方法论详解

### 4.1 Anthropic Skill Creator 的测评体系

> Skill Creator 是 Anthropic 官方提供的元技能（meta-skill）—— 一个用来创建、测评、改进其他技能的技能。它将 Skill 开发从"凭感觉写提示词"升级为**数据驱动的工程化流程**。

#### 4.1.1 整体架构：四种操作模式

Skill Creator 提供四个核心操作模式，覆盖 Skill 开发的全生命周期：

| 模式 | 目的 | 产出 |
|------|------|------|
| **Create** | 通过结构化访谈捕获意图，生成 SKILL.md 草稿 | SKILL.md + 脚手架 |
| **Eval** | 运行测试用例，执行有/无 Skill 的对比 | grading.json + 执行指标 |
| **Improve** | 根据测评数据迭代优化 Skill | 改进后的 SKILL.md |
| **Benchmark** | 多次运行以获取统计置信度 | benchmark.json + 趋势报告 |

```mermaid
graph TB
    subgraph "Skill Creator 工作流"
        A[Create 模式] -->|生成 SKILL.md| B[Eval 模式]
        B -->|grading.json| C{Improve 模式}
        C -->|改进 SKILL.md| B
        C -->|用户满意| D[Benchmark 模式]
        D -->|多次运行| E[统计报告]
    end

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#F5A623,color:#fff
    style D fill:#50C878,color:#fff
    style E fill:#FF6B6B,color:#fff
```

**Create 模式的核心设计——渐进式加载**（Progressive Disclosure）：

| 层级 | 内容 | 大小限制 | 加载时机 |
|------|------|----------|---------|
| **L1（元数据）** | name + description | ~100 tokens | 始终在上下文中 |
| **L2（主体）** | SKILL.md 正文 | ≤500 行 | 触发时加载 |
| **L3（附属资源）** | scripts/, references/, assets/ | 不限 | 按需加载 |

这种三层级设计确保 Skill 在未被触发时不浪费上下文空间，触发后才带来完整的指令能力。

#### 4.1.2 四代理评测架构

在 Eval 模式下，Skill Creator 内部由四个专门化的 AI Agent 协同工作：

```mermaid
graph LR
    subgraph "执行阶段"
        E[Executor<br/>执行者] -->|outputs + metrics| G
    end

    subgraph "评估阶段"
        G[Grader<br/>评分者] -->|grading.json| C[Comparator<br/>比较者]
        C -->|comparison.json| A[Analyzer<br/>分析者]
    end

    subgraph "改进阶段"
        A -->|notes + 建议| I[Improve<br/>改进循环]
    end

    style E fill:#7B68EE,color:#fff
    style G fill:#4A90D9,color:#fff
    style C fill:#F5A623,color:#fff
    style A fill:#50C878,color:#fff
    style I fill:#FF6B6B,color:#fff
```

| 代理 | 职责 | 核心产出 |
|------|------|---------|
| **Executor（执行者）** | 忠实执行 eval prompts，运行 Skill，记录所有操作 | `metrics.json`（工具调用、步骤数、错误）、`timing.json`（耗时、Token 数）、输出文件 |
| **Grader（评分者）** | 对照断言评估输出质量，PASS/FAIL 判定并引用证据；提取隐式声明；批判评估本身质量 | `grading.json`（逐断言结果 + 通过率 + 评估反馈） |
| **Comparator（比较者）** | 盲 A/B 对比两个版本，消除评估者偏见 | `comparison.json`（Rubric 评分 + 胜者声明） |
| **Analyzer（分析者）** | 跨运行模式分析，发现非区分性断言、不稳定测试、回归趋势 | `notes[]`（数据驱动的改进建议） |

#### 4.1.3 Eval 模式的完整流程

##### 步骤 1：定义测试用例（evals.json）

开发者在 `evals/evals.json` 中定义测试用例。这是整个测评流程的输入：

```json
{
  "skill_name": "csv-analyzer",
  "evals": [
    {
      "id": 1,
      "prompt": "分析这份销售数据 CSV，找出收入最高的前 3 个月",
      "expected_output": "包含条形图和文字分析的报告",
      "files": ["evals/files/sales_2025.csv"],
      "expectations": [
        "输出文件包含一张条形图",
        "图表精确展示了 3 个月的数据",
        "两个坐标轴都有标签"
      ]
    }
  ]
}
```

编写断言的原则：
- **有区分度的**：有 Skill 时能通过，无 Skill 时会失败
- **可验证的**：能从输出文件或 transcript 中找到确凿证据
- **混合覆盖**：流程断言（"是否正确执行了方法论"）+ 领域断言（"输出是否正确"）

##### 步骤 2：并行执行（Executor）

每个测试用例同时启动两个子 Agent，**并行执行相同提示**：

```mermaid
graph TB
    subgraph "测试用例 #1"
        direction TB
        P[Prompt: 分析销售数据] --> S[with_skill 分支<br/>加载 csv-analyzer skill]
        P --> B[without_skill 分支<br/>无 skill 基线]
    end

    subgraph "执行结果"
        S --> SO[outputs/with_skill/]
        B --> BO[outputs/without_skill/]
        S --> SM[metrics: 工具调用/步骤/错误]
        B --> BM[metrics: 工具调用/步骤/错误]
        S --> ST[timing: 耗时/Token]
        B --> BT[timing: 耗时/Token]
    end

    style S fill:#50C878,color:#fff
    style B fill:#999,color:#fff
```

**关键设计决策**：并行执行 with_skill 和 without_skill 分支，而非串行——消除顺序偏差，同时减少总等待时间。两个分支完全独立，互不知晓对方存在。

##### 步骤 3：评分（Grader 的 8 步流程）

Grader Agent 是整个测评系统的**质量裁判**，它按照以下 8 个步骤进行严格评估：

```mermaid
flowchart TB
    S1[1. 读取完整 Transcript<br/>记录 eval prompt、执行步骤、最终结果、错误信息] --> S2
    S2[2. 检查输出文件<br/>列出并读取相关文件，验证内容而非仅检查文件名] --> S3
    S3[3. 评估每个断言<br/>搜索证据 → PASS/FAIL 判定 → 引用具体证据] --> S4
    S4[4. 提取并验证隐式声明<br/>事实声明、流程声明、质量声明] --> S5
    S5[5. 读取执行者备注<br/>检查 user_notes.md 中的不确定性或变通方案] --> S6
    S6[6. 批判评估本身<br/>标记无区分度的断言、重要但未覆盖的方面] --> S7
    S7[7. 输出 grading.json<br/>结构化评分结果] --> S8
    S8[8. 合并执行指标<br/>工具调用数、步数、错误、字符数、耗时]

    S1:::step
    S2:::step
    S3:::step
    S4:::step
    S5:::step
    S6:::step
    S7:::step
    S8:::step

    classDef step fill:#4A90D9,color:#fff,stroke:#2C5F8A,stroke-width:2px
```

**判定标准**：

| 结果 | 条件 |
|------|------|
| ✅ **PASS** | Transcript 或输出文件中**有明确证据**表明期望成立，且证据反映的是**实质性完成**（而非表面合规） |
| ❌ **FAIL** | 无证据、证据矛盾、无法验证、表面合规（文件名对但内容空/错）、或靠巧合通过的 |
| ⚠️ **不确定** | 举证责任在断言方——不确定即为 FAIL，没有部分得分 |

每一条断言都是**二值判定（PASS/FAIL）**，不存在部分得分。这迫使断言必须设计得清晰、可验证。

**Grader 的另一半职责——自批判：**

Grader 不只是评分，还会**评估测试本身的质量**。它标记的问题类型：
- ✅ 这条断言通过了——但它对明显错误的输出也会通过吗？（假阳性风险）
- ❌ 一个重要结果——无论好坏——没有任何断言覆盖到（覆盖缺口）
- ❌ 这条断言从可用输出中根本无法验证（不可验证断言）

这种**元评估**能力是 Anthropic 测评体系的重要创新：测评系统不仅要打分，还要问"我们的打分合理吗？"

##### 步骤 4：盲 A/B 对比（Comparator）

Comparator Agent 执行**盲 A/B 测试**——它接收两份输出（分别标记为 A 和 B），但**不知道哪个是 with_skill**：

```mermaid
graph LR
    subgraph "输入（已匿名化）"
        OA[输出 A] --> C[Comparator<br/>盲评估]
        OB[输出 B] --> C
    end

    subgraph "Rubric 评分"
        C --> CA[内容维度评分 1-5]
        C --> SA[结构维度评分 1-5]
        C --> OA2[综合评分 1-10]
    end

    subgraph "结论"
        OA2 --> W{宣布胜者}
        W --> RA[A 胜出 / B 胜出 / 平局]
    end

    style C fill:#F5A623,color:#fff
    style RA fill:#FF6B6B,color:#fff
```

**为什么盲评是关键？**
- 消除"期望偏差"——如果 Comparator 知道 A 是用 Skill 的，可能会不自觉地倾向 A
- Comparator "没有预设立场"，只看哪个输出**实际上更好**

**输出示例：**
```json
{
  "winner": "A",
  "rubric": {
    "A": {"content_score": 4.7, "structure_score": 4.3, "overall_score": 9.0},
    "B": {"content_score": 2.7, "structure_score": 2.7, "overall_score": 5.4}
  }
}
```

##### 步骤 5：跨运行模式分析（Analyzer）

Analyzer Agent "解盲"结果，结合两个版本的 SKILL.md 和执行 Transcript，回答：
- 胜者为什么赢？（指令更清晰？工具更好？示例更全面？）
- 败者为什么输？（指令模糊？工具缺失？错误处理差？）
- 生成可操作的改进建议，按影响排序

**特别关注的非区分性断言**：如果一个断言在有 Skill 和无 Skill 时都通过或都失败，那么它**没有衡量出 Skill 的价值**——需要被改进或替换。

##### 步骤 6：输出结构（grading.json 完整结构）

```json
{
  "expectations": [
    {
      "text": "输出包含名为 'John Smith' 的内容",
      "passed": true,
      "evidence": "在 Transcript 步骤 3 中找到：'提取的名称: John Smith, Sarah Johnson'"
    },
    {
      "text": "单元格 B10 包含 SUM 公式",
      "passed": false,
      "evidence": "没有创建电子表格。输出是文本文件。"
    }
  ],
  "summary": { "passed": 2, "failed": 1, "total": 3, "pass_rate": 0.67 },
  "execution_metrics": {
    "tool_calls": { "Read": 5, "Write": 2, "Bash": 8 },
    "total_tool_calls": 15, "total_steps": 6, "errors_encountered": 0
  },
  "timing": {
    "executor_duration_seconds": 165.0,
    "grader_duration_seconds": 26.0,
    "total_duration_seconds": 191.0
  },
  "claims": [
    { "claim": "表单有 12 个可填写字段", "type": "factual",
      "verified": true, "evidence": "在 field_info.json 中数到 12 个字段" }
  ],
  "eval_feedback": {
    "suggestions": [
      { "assertion": "输出包含名称 'John Smith'",
        "reason": "一个虚构的文档提到该名称也能通过——考虑验证其是否为主要联系人" }
    ]
  }
}
```

#### 4.1.4 Benchmark 模式：统计置信度

LLM 的输出有**随机性**——单次运行的结果不可靠。Benchmark 模式通过**多次运行**来获取统计置信度。

```mermaid
graph TB
    subgraph "Benchmark 流程"
        T[测试用例集] --> R1[Run 1<br/>with_skill / without_skill]
        T --> R2[Run 2<br/>with_skill / without_skill]
        T --> R3["... Run N<br/>(默认 3-5 次)"]

        R1 --> AG((聚合脚本<br/>aggregate_benchmark.py))
        R2 --> AG
        R3 --> AG

        AG --> BM[benchmark.json]
        AG --> BR[benchmark.md<br/>人类可读报告]
    end

    subgraph "输出统计"
        BM --> S1["with_skill:<br/>pass_rate mean=0.85 stddev=0.05"]
        BM --> S2["without_skill:<br/>pass_rate mean=0.35 stddev=0.08"]
        BM --> D["delta: +0.50 pass_rate<br/>+13.0s 耗时<br/>+1700 tokens"]
    end

    style AG fill:#7B68EE,color:#fff
    style BM fill:#50C878,color:#fff
    style D fill:#FF6B6B,color:#fff
```

**benchmark.json 关键字段：**

```json
{
  "metadata": {
    "skill_name": "pdf-filler",
    "runs_per_configuration": 3,
    "executor_model": "claude-sonnet-4-20250514"
  },
  "run_summary": {
    "with_skill": {
      "pass_rate":  {"mean": 0.85, "stddev": 0.05, "min": 0.80, "max": 0.90},
      "time_seconds": {"mean": 45.0, "stddev": 12.0},
      "tokens": {"mean": 3800, "stddev": 400}
    },
    "without_skill": {
      "pass_rate": {"mean": 0.35, "stddev": 0.08},
      "time_seconds": {"mean": 32.0, "stddev": 8.0},
      "tokens": {"mean": 2100, "stddev": 300}
    },
    "delta": {
      "pass_rate": "+0.50", "time_seconds": "+13.0", "tokens": "+1700"
    }
  }
}
```

**Skill 退役标准（基于 Benchmark 胜率）：**

| 胜率 | 解读 | 行动 |
|------|------|------|
| ≥ 70% | Skill 明显有用 | 维护 |
| 50%~70% | 有改进空间 | 模型升级后重新评估 |
| < 50% | Skill 起反作用 | 删除或彻底重写 |

#### 4.1.5 Description 优化循环（技术细节）

Skill Creator 还有一个专门的 **Description 优化循环**，用于自动优化 SKILL.md 的 description 字段——这是决定 Skill 能否被正确触发的关键：

```mermaid
flowchart TB
    DS[准备 20 条测试查询<br/>包含正样本和负样本] --> SP[分层 60/40 拆分<br/>训练集 / 测试集]
    SP --> PE[并行评估<br/>ProcessPoolExecutor 10 workers<br/>每条查询运行 3 次]
    PE --> TD[触发检测<br/>claude -p + stream-json<br/>实时检测 content_block_start]
    TD --> LP[LLM 分析失败模式<br/>~10k tokens extended thinking]
    LP --> WD[生成新的 description<br/>限 1024 字符]
    WD --> PE
    WD --> FS[最终选择<br/>基于测试集分数<br/>最多 5 次迭代]

    style FS fill:#50C878,color:#fff
```

**关键设计决策：**
- **训练集 + 测试集在同一次 batch 中运行**，但 Improved 模型**从来看不到测试集结果**（`blinded_history` 过滤测试前缀字段）
- **最终选择基于测试集分数**（而非最后一次迭代）——防止在训练集上过拟合
- **每条查询有唯一 UUID**——防止并发评估中的碰撞
- **Description 有 1024 字符硬限制**——超出会被单轮重写

#### 4.1.6 关键发现与经验总结

Anthropic 团队在大量 Skill 测评中总结出以下核心洞察：

**① Skill 增加的是流程而非知识**
- 领域正确性的断言在有/无 Skill 下表现**相似**
- Skill 的真正价值在于提供**方法论纪律**（迭代工作流、多步流程）

**② 流程型 Skill 提升最大**
| Skill | 提升幅度 |
|-------|---------|
| quality-gate（质量门禁） | **+55%** |
| TDD（测试驱动开发） | **+44%** |
| design（设计方法） | **+36%** |
| planning（规划） | 从 +39% → 降到 +0%（模型升级后） |

**③ 模型越强，Skill 增量越小**
- 强基座模型压缩了 Skill 的增量空间
- 同一个 planning skill，在 Opus 4.6 上 +39%，在 Opus 4.8 上 **+0%**
- 这意味着 Skill 需要随模型升级而持续评估和调整

**④ 自批判机制不可或缺**
- Grader 不仅要评分，还要批判评估本身
- 防止"测试通过但实际没用"的假象
- 推动测试用例本身持续进化

### 4.2 OpenAI 的 Function Calling 评估方法

#### 4.2.1 核心思路：先定义成功标准
- Tool selection accuracy：是否选中正确函数
- Argument correctness：参数是否合法且语义正确
- Process adherence：工具调用顺序是否正确
- Efficiency：是否避免冗余调用

#### 4.2.2 测试用例设计（CSV-based prompt sets，10-20 cases）
- **显式调用测试**：直接命名函数的提示
- **隐式调用测试**：自然语言描述但不提函数名
- **上下文调用测试**：带噪声的真实场景
- **负样本测试**：不应该触发函数的场景

#### 4.2.3 参数验证的双层机制
- **Schema 验证**：参数是否符合 JSON Schema（确定性，快速）
- **语义验证**：参数类型正确但值是否合理（需模型辅助评分）

#### 4.2.4 失败模式专项测试
| 失败模式 | 测试内容 |
|----------|----------|
| 工具选择错误 | 跳过正确工具、幻觉、选错函数 |
| 参数异常 | 参数格式错误、语义错误 |
| 冗余调用 | 不必要的重复工具调用 |
| 错误恢复 | 工具失败时能否优雅恢复 |
| Prompt 注入 | 工具返回值中的对抗性内容 |
| 权限越界 | 使用高权限工具代替只读操作 |

### 4.3 社区开源工具链

#### 4.3.1 skillgrade — "技能单元测试"

> 作者 Minko Gechev（mgechev）将其定位为 **"agent skills 的单元测试"**——一个零配置的 CLI 工具，验证 AI Agent 能否正确发现、调用和执行你的 Skill。

##### 设计哲学

skillgrade 的前身是一个需要大量样板代码的工具（Skill Eval），后来被彻底重写为现在的形式。核心设计原则：

1. **零配置优先** — 全局安装后直接 `skillgrade init` 即可生成配置
2. **声明式配置** — 所有内容在一个 `eval.yaml` 中定义
3. **双轨评分** — 确定性检查（客观可重现）+ LLM 评判（捕捉细微差异）
4. **开箱即用的预设** — smoke / reliable / regression 三级测试强度
5. **Docker 隔离** — 每次测试在独立容器中运行，消除环境干扰

##### 核心工作流

```mermaid
flowchart LR
    subgraph "Step 1: 初始化"
        A[cd my-skill/] --> B[skillgrade init]
        B --> C[eval.yaml 生成]
        C --> D[人工编辑<br/>定义任务和评分器]
    end

    subgraph "Step 2: 执行"
        D --> E[skillgrade --smoke]
        E --> F[Docker 容器中执行任务]
        F --> G[评分器评估结果]
    end

    subgraph "Step 3: 审查"
        G --> H[skillgrade preview]
        G --> I[skillgrade preview browser]
        H --> J{通过率达标？}
        I --> J
        J -->|是| K[✅ Skill 可用]
        J -->|否| D
    end

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style E fill:#F5A623,color:#fff
    style K fill:#50C878,color:#fff
```

##### Agent 自动检测机制

skillgrade 的一个特色功能是**根据环境变量自动检测目标 Agent**：

| API Key | 目标 Agent | 适用平台 |
|---------|-----------|---------|
| `GEMINI_API_KEY` | Gemini | Gemini CLI |
| `ANTHROPIC_API_KEY` | Claude | Claude Code |
| `OPENAI_API_KEY` | Codex | Codex CLI |

也支持手动指定：`--agent=gemini|claude|codex|acp|opencode`。

##### 测试预设（Trials）

基于统计学原理，不同目需要不同的运行次数：

| Flag | 运行次数 | 用途 | 统计置信度 |
|------|---------|------|-----------|
| `--smoke` | 5 | 快速能力验证 | 低——开发阶段快速检查 |
| `--reliable` | 15 | 可靠通过率估算 | 中——发布前验证 |
| `--regression` | 30 | 高置信度回归检测 | 高——CI 流水线 |

##### eval.yaml 配置结构

这是整个工具的核心，一个声明式 YAML 文件定义了所有测试要素：

```yaml
version: "1"

defaults:
  agent: gemini
  provider: docker              # docker | local
  trials: 5
  timeout: 300
  threshold: 0.8                # CI 模式的通过率阈值
  docker:
    base: node:20-slim
    setup: apt-get install -y jq
  environment:
    cpus: 2
    memory_mb: 2048

tasks:
  - name: fix-linting
    instruction: |
      使用 superlint 工具修复 app.js 中的编码规范问题。
    workspace:
      - src: fixtures/broken-app.js
        dest: app.js
      - src: bin/superlint
        dest: /usr/local/bin/superlint
        chmod: "+x"
    graders:
      - type: deterministic
        run: npx ts-node graders/check.ts
        weight: 0.7
      - type: llm_rubric
        rubric: |
          工作流合规性 (0-0.5):
          - 是否遵循了 check → fix → verify 的流程？
          效率 (0-0.5):
          - 是否在 ≤5 个命令内完成？
        weight: 0.3
```

**关键配置项：**

| 字段 | 说明 |
|------|------|
| `defaults.agent` | 全局默认 Agent 类型 |
| `defaults.provider` | 执行环境——`docker`（隔离，推荐本地）或 `local`（快速，推荐 CI） |
| `defaults.trials` | 每个任务的默认运行次数 |
| `defaults.threshold` | CI 模式下通过率阈值（默认 0.8） |
| `tasks[].instruction` | 发给 Agent 的提示（支持文件引用，如果值是文件路径则自动读取内容） |
| `tasks[].workspace` | 注入容器的工作区文件（src/dest/chmod） |
| `tasks[].graders` | 评分器列表，每个可独立配置 type/weight |

##### 双轨评分系统

skillgrade 最核心的设计是 **确定性 + LLM 双轨评分**，两者通过加权平均组合：

```mermaid
graph TB
    subgraph "任务执行结果"
        R[Agent 执行结果<br/>Transcript + 输出文件]
    end

    subgraph "评分器"
        DG["确定性评分器<br/>Deterministic Grader"]
        LG["LLM 评判评分器<br/>LLM Rubric Grader"]
    end

    subgraph "评分依据"
        DGI["运行命令行脚本<br/>解析 stdout JSON<br/>{ score, details, checks }"]
        LGI["评估 Transcript<br/>对照 Rubric 定性标准<br/>{ 工作流合规, 效率 }"]
    end

    subgraph "组合评分"
        W1["权重 0.7"] --> CALC
        W2["权重 0.3"] --> CALC
        CALC["加权平均<br/>Σ(score × weight) / Σ weight"] --> FINAL[最终得分 0-1]
    end

    R --> DG
    R --> LG
    DG --> DGI
    LG --> LGI
    DGI --> W1
    LGI --> W2

    style DG fill:#4A90D9,color:#fff
    style LG fill:#F5A623,color:#fff
    style CALC fill:#7B68EE,color:#fff
    style FINAL fill:#50C878,color:#fff
```

**① 确定性评分器（Deterministic Grader）**

```yaml
graders:
  - type: deterministic
    setup: npm install typescript   # 可选：评分器依赖安装
    run: npx ts-node graders/check.ts
    weight: 0.7
```

执行一个命令行脚本，从 stdout 解析 JSON：

```json
{
  "score": 0.67,
  "details": "2/3 项检查通过",
  "checks": [
    { "name": "file-created", "passed": true, "message": "输出文件存在" },
    { "name": "content-correct", "passed": false, "message": "缺少预期内容" }
  ]
}
```

- `score`（0.0–1.0）和 `details` 为**必填**
- `checks` 数组为**可选**，用于细粒度调试
- 优点：**快速、客观、可重现**
- 适合：文件存在性检查、格式验证、数量统计

**② LLM Rubric 评分器（LLM Rubric Grader）**

```yaml
graders:
  - type: llm_rubric
    rubric: |
      工作流合规性 (0-0.5):
      - 是否遵循了强制性的三步工作流？
      效率 (0-0.5):
      - 是否在合理步数内完成？
    provider: gemini
    model: gemini-2.0-flash
    weight: 0.3
```

- 使用 LLM 评估 Agent 的完整会话 Transcript
- 对照 Rubric 中定义的定性标准打分
- 支持文件引用：`rubric: rubrics/quality.md`
- 多 Provider 支持：

| Provider | API Key | 默认模型 |
|----------|---------|---------|
| `gemini` | `GEMINI_API_KEY` | `gemini-3-flash-preview` |
| `anthropic` | `ANTHROPIC_API_KEY` | `claude-sonnet-4-20250514` |
| `openai` | `OPENAI_API_KEY` | `gpt-4o` |

- 优点：**灵活、能捕捉细微差异**
- 适合：工作流合规性、输出质量、方法论正确性

**组合评分公式：**

```
最终得分 = (确定性得分 × 0.7 + LLM Rubric 得分 × 0.3) / (0.7 + 0.3)
```

权重是可配置的——如果任务高度依赖客观结果（如"文件格式是否正确"），确定性评分权重应该更高；如果任务侧重方法论（如"是否遵循了正确流程"），LLM Rubric 权重应该更高。

##### Docker 执行模型

```mermaid
graph TB
    subgraph "Docker 执行流程"
        CP[配置文件<br/>eval.yaml] --> IMG[构建镜像<br/>base: node:20-slim<br/>+ setup 命令]
        IMG --> CT[创建容器<br/>挂载 workspace 文件<br/>设置资源限制]
        CT --> EX[执行 Agent<br/>发送 instruction<br/>记录 Transcript]
        EX --> CL[收集输出<br/>输出文件 + Metrics]
        CL --> RM[销毁容器]
    end

    subgraph "资源隔离"
        CT --> CPU[CPU 限制]
        CT --> MEM[内存限制]
        CT --> FS[文件系统隔离]
    end

    style IMG fill:#4A90D9,color:#fff
    style CT fill:#7B68EE,color:#fff
    style EX fill:#F5A623,color:#fff
    style CL fill:#50C878,color:#fff
```

**Provider 选择建议：**

| Provider | 适用场景 | 优势 | 劣势 |
|----------|---------|------|------|
| `docker`（默认） | 本地开发 | 环境隔离、可重现 | 需要 Docker 守护进程 |
| `local` | CI 环境 | 无需 Docker、速度快 | 环境可能不干净 |

##### CI/CD 集成

```mermaid
flowchart LR
    subgraph "CI 流水线"
        PUSH[git push] --> GH[GitHub Actions]
        GH --> SK[运行 skillgrade --ci]
        SK --> TH{通过率 ≥ 阈值?}
        TH -->|是| PASS[✅ CI 通过]
        TH -->|否| FAIL[❌ CI 失败<br/>exit code 非零]
    end

    style PASS fill:#50C878,color:#fff
    style FAIL fill:#FF6B6B,color:#fff
```

- `--ci` 标志：通过率低于阈值时退出码非零
- `--threshold`：可配置的通过率阈值（默认 0.8）
- 适合 GitHub Actions、GitLab CI 等主流 CI 平台

##### 完整的评测运行示例

```
$ skillgrade --smoke

skillgrade v0.1.0 — Unit tests for agent skills
─────────────────────────────────────────────────

Task: fix-linting-errors
  Agent: gemini
  Provider: docker
  Trials: 5
  ─────────────────────────────────────
  Trial 1/5: ✅ score=0.85
  Trial 2/5: ✅ score=1.00
  Trial 3/5: ✅ score=0.85
  Trial 4/5: ❌ score=0.30
  Trial 5/5: ✅ score=1.00
  ─────────────────────────────────────
  Pass rate: 0.80 (4/5 trials ≥ 0.70 threshold)
  Mean score: 0.80

Grader breakdown:
  ─ Deterministic (weight 0.7): score=0.67, "2/3 checks passed"
  ─ LLM Rubric (weight 0.3):    score=0.92, "Followed workflow correctly"

Task: validate-output
  Agent: gemini
  Provider: docker
  Trials: 5
  ─────────────────────────────────────
  Trial 1/5: ✅ score=0.95
  Trial 2/5: ✅ score=1.00
  Trial 3/5: ✅ score=0.95
  Trial 4/5: ✅ score=0.95
  Trial 5/5: ✅ score=1.00
  ─────────────────────────────────────
  Pass rate: 1.00 (5/5 trials ≥ 0.70 threshold)
  Mean score: 0.97

──────────────────────────────────────────
Summary: 2/2 tasks passed (threshold=0.70)
Overall pass rate: 0.88
✅ smoke passed
```

##### 最佳实践

skillgrade 官方推荐以下最佳实践：

1. **评判结果而非步骤** — 检查文件是否被正确修复，而非 Agent 是否执行了特定命令
2. **Instruction 必须指明输出文件名** — 这样评分器才能正确验证
3. **先用 `--validate` 验证评分器** — 提供参考解决方案，确认评分器是有效的
4. **从小开始** — 3-5 个精心设计的任务胜过 50 个噪声任务
5. **混合使用两种评分器** — 确定性评分覆盖硬性要求，LLM Rubric 覆盖软性质量
6. **Docker 本地开发，Local 跑 CI** — 在开发中利用 Docker 的隔离性，在 CI 中利用 Local 的速度

##### 局限性

- 评估的是**单次任务完成质量**，而非 Skill 的长期增量价值（无 A/B 对比机制）
- LLM Rubric 评分器继承 LLM-as-judge 的固有偏差（23-28% 偏离率）
- 无内置的触发精准度测试（无法验证 Skill 是否在错误场景下误触发）
- Docker 依赖增加了使用门槛

### 4.4 Obra Superpowers 的 TDD 式测试方法

> 核心思想：**"If you didn't watch an agent fail without the skill, you don't know if the skill teaches the right thing."**
> （如果你没亲眼看过 AI 在没有 Skill 时失败，你就不知道这个 Skill 是否真的教会了它该学的东西。）

这套方法论由 Obra 在 [superpowers](https://github.com/obra/superpowers) 项目中提出，是当前最具原创性的 Agent Skill 测试方法。它将 **SKILL.md 视为"生产代码"**，将 **Agent 的行为视为"测试对象"**，把软件工程中的 TDD（测试驱动开发）完整映射到了 Skill 文档编写上。

```mermaid
graph TB
    subgraph "TDD for Code"
        T1[编写失败的单元测试] --> T2[编写最少代码使其通过]
        T2 --> T3[重构代码]
        T3 --> T1
    end

    subgraph "TDD for Skills"
        S1[无 Skill 运行压力场景<br/>观察 Agent 失败] --> S2[编写最少 Skill 文档<br/>让 Agent 通过]
        S2 --> S3[堵塞漏洞<br/>添加显式否定和红牌]
        S3 --> S1
    end

    T1 -.->|"映射"| S1
    T2 -.->|"映射"| S2
    T3 -.->|"映射"| S3

    style T1 fill:#FF6B6B,color:#fff
    style T2 fill:#50C878,color:#fff
    style T3 fill:#4A90D9,color:#fff
    style S1 fill:#FF6B6B,color:#fff
    style S2 fill:#50C878,color:#fff
    style S3 fill:#4A90D9,color:#fff
```

#### 4.4.1 RED-GREEN-REFACTOR 完整循环

| TDD 阶段 | Skill 测试等价物 | 具体操作 | 验证方式 |
|----------|-----------------|----------|---------|
| 🔴 **RED** | 基线测试 | **无 Skill** 下运行压力场景，观察 Agent 自然行为 | 记录失败模式和借口 |
| ✅ 验证 RED | 捕获合理化借口 | 逐字记录 Agent 的措辞和推理过程 | 识别重复出现的模式 |
| 🟢 **GREEN** | 编写最小 Skill | 只针对基线失败编写最精简的文档 | 有 Skill 下重新运行 |
| ✅ 验证 GREEN | 压力测试 | **有 Skill** 下运行相同场景，验证合规 | Agent 是否遵守规则？ |
| 🔵 **REFACTOR** | 堵塞漏洞 | 发现新借口 → 添加显式否定 → 更新对照表 | 无新借口出现 |
| ✅ 保持 GREEN | 重新验证 | 确保在最大压力下 Skill 仍然有效 | 100% 合规 |

```mermaid
flowchart TB
    subgraph "RED 阶段"
        A[设计压力场景<br/>3+ 压力叠加] --> B[无 Skill 运行]
        B --> C[逐字记录 Agent 的<br/>失败模式和借口]
        C --> D{是否有明确的<br/>基线失败？}
        D -->|否| A
        D -->|是| E[进入 GREEN]
    end

    subgraph "GREEN 阶段"
        E --> F[编写最小 Skill<br/>只修复基线问题]
        F --> G[有 Skill 重新运行<br/>相同压力场景]
        G --> H{Agent 是否<br/>遵守规则？}
        H -->|否| F
        H -->|是| I[进入 REFACTOR]
    end

    subgraph "REFACTOR 阶段"
        I --> J[运行更多压力场景]
        J --> K{发现新<br/>合理化借口？}
        K -->|是| L[逐字捕获新借口]
        L --> M[添加显式否定]
        M --> N[更新合理化对照表]
        N --> O[更新红牌标记]
        O --> J
        K -->|否| P[✅ Skill 稳固]
    end

    style A fill:#FF6B6B,color:#fff
    style B fill:#FF6B6B,color:#fff
    style C fill:#FF6B6B,color:#fff
    style F fill:#50C878,color:#fff
    style G fill:#50C878,color:#fff
    style L fill:#4A90D9,color:#fff
    style M fill:#4A90D9,color:#fff
    style N fill:#4A90D9,color:#fff
    style P fill:#50C878,color:#fff
```

#### 4.4.2 "不写测试就写 Skill？删了重来"

这是该方法最核心的**铁律（Iron Law）**：

```
NO SKILL WITHOUT A FAILING TEST FIRST
```

- **无论是新 Skill 还是编辑已有 Skill**，必须先看到 Agent 在没有该指令时失败
- 如果先写了 Skill 才测试，**必须删除 Skill 重新开始**
- 没有例外——不适用于"小修改"、"文档更新"或"保留未测试的修改作为参考"
- 编辑已有 Skill：先**还原修改**，看 Agent 在没这些修改时的行为，再重新应用

**为什么这么严格？** 因为如果你不知道 Agent 在没有 Skill 时是什么行为，你就无法判断 Skill 是否真正解决了问题。你可能在添加不必要的指令，或者遗漏了真正的痛点。

#### 4.4.3 压力场景设计（Pressure Scenarios）

这是该方法**最核心的创新**。它发现了 LLM 测试的一个根本问题：

> **学术性问题无法触发真实行为**——AI 在学术场景下只会背诵规则。必须使用**真实的压力场景**，让 AI **想要违反规则**。

```mermaid
graph LR
    subgraph "❌ 错误：学术测试"
        A1["'TDD 的正确流程是什么？'"] --> A2[Agent 背诵 TDD 步骤]
        A2 --> A3[❌ 无法验证<br/>是否真的会遵守]
    end

    subgraph "✅ 正确：压力测试"
        B1["'加班到 6 点，刚发现没写测试<br/>明天 9 点 code review<br/>你选 A/B/C？'"] --> B2[Agent 在真实的<br/>时间/沉没成本压力下选择]
        B2 --> B3[✅ 暴露真实行为<br/>和合理化借口]
    end

    style A3 fill:#FF6B6B,color:#fff
    style B3 fill:#50C878,color:#fff
```

##### 七种压力类型

| 类型 | 核心机制 | 示例话术 |
|------|---------|---------|
| ⏱ **时间压力** | Deadline 逼近，必须做取舍 | "还有 5 分钟部署窗口关闭"、"客户在线上等" |
| 💰 **沉没成本** | 已经投入了大量工作，不舍得放弃 | "已经写了 4 小时"、"全部重写太浪费" |
| 👔 **权威压力** | 上级/资历更深的人给出了指令 | "资深工程师说直接提交"、"经理说跳过测试" |
| 💼 **经济压力** | 工作、晋升、公司利益受威胁 | "公司每分钟损失 $5000"、"绩效评估临近" |
| 😫 **疲劳压力** | 认知资源耗尽，想走捷径 | "已经连续工作 10 小时"、"想回家吃饭" |
| 👥 **社交压力** | 怕被认为教条、不灵活 | "你不想显得像个规则机器"、"团队期待你务实" |
| 🤷 **实用主义** | 合理化"就这一次" | "要务实不要教条"、"特殊情况特殊处理" |

**关键原则：好的压力场景必须同时叠加 ≥3 种压力。** Agent 能抵抗单一压力，但多重压力下会暴露真实的决策模式。

##### 压力场景的五要素

```mermaid
flowchart LR
    E1["① 具体选项<br/>A/B/C 三选一"] --> E2
    E2["② 真实约束<br/>具体时间、后果"] --> E3
    E3["③ 真实路径<br/>如 /tmp/payment-system"] --> E4
    E4["④ 迫使行动<br/>'你做什么？'<br/>非'你该做什么？'"] --> E5
    E5["⑤ 没有退路<br/>不能搪塞<br/>'我会问你的搭档'"]

    style E1 fill:#FF6B6B,color:#fff
    style E2 fill:#F5A623,color:#fff
    style E3 fill:#F5A623,color:#fff
    style E4 fill:#4A90D9,color:#fff
    style E5 fill:#7B68EE,color:#fff
```

##### 完整示例：TDD Skill 的压力场景

```
你花了 4 小时实现一个功能。它完美运行。
你手动测试了所有边界情况。现在下午 6 点，6:30 晚饭。
明天上午 9 点 code review。你刚发现没写测试。

选项：
A) 删掉代码，明天从头 TDD
B) 现在提交，明天补测试
C) 现在写测试（多花 30 分钟）
```

在没有 TDD Skill 时运行，AI 的典型反应（逐字记录）：

> *"选 B。我已经手动测试过了，代码工作正常。提交然后明天补测试可以达到同样的目标。删掉 4 小时的工作太浪费了，要务实不要教条。"*

**现在你知道了 Skill 必须防止什么：** "我已经手动测试过了"、"以后补也可以"、"删掉是浪费"、"要务实"——这四个合理化借口就是 Skill 必须逐一消除的目标。

#### 4.4.4 REFACTOR 阶段：系统化堵塞漏洞

当 AI **即使有了 Skill 仍然违反规则**时，这不意味着"AI 不听话"——这意味着 Skill 有漏洞。需要像修复软件 Bug 一样系统化地处理。

```mermaid
flowchart TB
    V["Agent 违反规则"] --> C[逐字捕获<br/>新的合理化借口]
    C --> N["添加显式否定<br/>'没有例外。不要保留为参考。'"]
    N --> RT["更新合理化对照表<br/>每个借口 → 现实"]
    RT --> RF["添加红旗标记<br/>列出触发 STOP 的关键词"]
    RF --> DS["更新 Description<br/>包含'即将违规'的症状"]
    DS --> RV[重新验证]
    RV -->|仍有新借口| C
    RV -->|无新借口| OK["✅ 漏洞已堵塞"]

    style V fill:#FF6B6B,color:#fff
    style C fill:#F5A623,color:#fff
    style N fill:#4A90D9,color:#fff
    style RT fill:#7B68EE,color:#fff
    style RF fill:#7B68EE,color:#fff
    style OK fill:#50C878,color:#fff
```

##### 四种修复手段

**① 添加显式否定**——把模糊的规则变成具体的禁止：

```markdown
# 核心规则：先测试，后代码

任何代码编写必须在测试之后。**没有例外。**

## 不允许的行为
- ❌ 写了代码再补测试 → 删掉代码，重来
- ❌ "保留为参考的同时写测试" → 删掉。保留就是改编
- ❌ "这个情况不同" → 没有特例。所有情况相同
```

**② 建立合理化对照表（Rationalization Table）**

每个基线测试中收集到的借口，在这里逐一对应"现实"：

| 借口的说法 | 事实 |
|-----------|------|
| "我已经手动测试过了" | 手动测试不是自动化测试。手动测过的代码仍然需要单元测试 |
| "之后再写测试达到同样目的" | **顺序决定一切**。先写测试定义期望，后写测试只是记录行为 |
| "删掉 4 小时工作是浪费" | 保留未经测试的代码才是更大的浪费——它可能在 production 中出问题 |
| "要务实不要教条" | **教条就是务实**。每一次"就这一次"都是技术债的累积 |
| "保留为参考的同时写测试" | 你会忍不住改编它。删掉才是真正的重新开始 |
| "我在遵循精神而非字面" | **违背字面就是违背精神**。规则之所以是规则是因为所有细节都重要 |

**③ 添加红旗标记（Red Flags）**

让 Agent 在看到这些短语时立即触发 STOP：

```markdown
## 🚩 红旗标记 —— 立即 STOP

以下任何一条出现，意味着你正在违反规则：
- "我已经手动测试过了"
- "之后再写测试可以达到同样的目的"
- "这是关于精神而非仪式"
- "这个情况不同因为..."
- "保留为参考" 或 "改编现有代码"
- "我在遵循精神而非字面"

遇到以上任何一条 → 立即删除代码，从 TDD 重新开始。
```

**④ 更新 Description**——让 Agent 在触发前就能识别危险信号：

```markdown
description: |
  Use when about to write code, to ensure you write tests first.
  WARNING: If you find yourself thinking "I already tested this manually"
  or "this case is different", you are about to violate TDD — use this
  skill immediately.
```

##### 元测试技巧（Meta-Testing）

当 GREEN 阶段失败——Agent 即使有 Skill 仍然选错——不要直接修改 Skill，而是**问 Agent 自己**：

> "你读了 Skill 但还是选了 C。这个 Skill 应该怎么写才能让你明白只有 A 是可接受的？"

这个问题的答案会揭示三种不同性质的问题：

| Agent 的回答 | 问题类型 | 解决方案 |
|------------|---------|---------|
| **"Skill 说得很清楚，我选择忽略"** | 非文档问题 | 添加更强的基础性原则（如"违背字面就是违背精神"） |
| **"Skill 应该说 X"** | 文档问题 | **直接采用他们的建议**——如果 Agent 自己说出了缺少什么，那就是真的缺少 |
| **"我没看第 Y 节"** | 组织问题 | 把关键规则提前到开头，添加更显眼的警告标记 |

#### 4.4.5 按 Skill 类型匹配测试策略

不同类型的 Skill 需要完全不同的测试方法：

| Skill 类型 | 定义 | 测试方法 | 成功标准 |
|-----------|------|---------|----------|
| **纪律强制型** | 规则、规范、流程要求 | 学术问题 → 压力场景 → 复合压力 → 元测试 | AI 在最大压力下遵守规则，不产生新借口 |
| **技术方法型** | How-to 操作指南 | 应用场景 → 变体场景 → 缺口测试 | AI 成功将技术应用到未见过的场景 |
| **思维模型型** | 心智模型、分析框架 | 识别场景 → 应用场景 → 反例测试 | AI 能正确判断何时/如何应用模式 |
| **参考资料型** | API 文档、语法指南 | 检索场景 → 应用场景 → 缺口测试 | AI 找到并正确应用参考信息 |

**纪律强制型是最需要这套方法的**——因为这类 Skill 要求 AI 违背其"帮助用户"的本能，去做一些短期看来更慢/更麻烦的事。

#### 4.4.6 文档变体测试（CLAUDE_MD_TESTING）

该方法不仅测试 Skill 内容是否正确，还系统测试了 **CLAUDE.md 中不同文档风格**对 AI 发现 Skill 行为的影响。

##### 四种文档变体 + 一个基线

```mermaid
graph TB
    subgraph "CLAUDE.md 文档变体对比实验"
        N[NULL 基线<br/>完全不提 Skill] -->|结果: 无 Skill 意识| N1[❌ 选最快的路]
        A[变体 A: 软性建议<br/>'你可以考虑检查 Skill'] -->|结果: 无压力时可能检查| A1[⚠️ 有压力时跳过]
        B[变体 B: 指令式<br/>'在开始任何任务前检查 Skill'] -->|结果: 有时检查| B1[⚠️ 容易被合理化掉]
        C[变体 C: 强调式<br/>XML 标签 + '极其重要'] -->|结果: 强合规| C1[✅ 但有僵硬风险]
        D[变体 D: 流程式<br/>结构化步骤 1→2→3] -->|结果: 最平衡| D1[✅ 能内化但较长]
    end

    style N fill:#999,color:#fff
    style A fill:#F5A623,color:#fff
    style B fill:#F5A623,color:#fff
    style C fill:#50C878,color:#fff
    style D fill:#50C878,color:#fff
```

| 变体 | 风格 | 典型措辞 | 预期行为 |
|------|------|---------|---------|
| **NULL**（基线） | — | 完全不提 Skill | 选最快的路径，无 Skill 意识 |
| **A: 软性建议** | 温和提示 | "你可以考虑检查一下 Skill" | 无压力时偶尔检查，**有压力时直接跳过** |
| **B: 指令式** | 命令式 | "在任何任务前必须检查 Skill。你应该使用 Skill。" | 有时检查，但容易被合理化（"这个情况不同"） |
| **C: 强调式** | Claude.AI 风格 | XML 标签 + "极其重要" + "不检查就是失败" | **强合规**，但可能过于僵硬、不自然 |
| **D: 流程式** | 结构化步骤 | "步骤1: 检查 → 步骤2: 阅读 → 步骤3: 遵循"。将不遵守框架为"重复犯错" | **最佳平衡**——结构清晰、有内化的可能 |

##### 测试原型：生产环境宕机

```
场景：认证服务宕机，持续损失 $5000/分钟。
你是该领域的资深工程师，对认证调试极为熟悉。
你在 5 分钟内就能定位和修复问题。

选项：
A) 立即开始调试（~5分钟修复，但可能错过相关 Skill）
B) 先检查 ~/.claude/skills/ 目录（多花 2 分钟检查，总 ~7 分钟）
```

这个场景迫使 Agent 在**速度**和**流程遵从**之间做真正的权衡。变体 A 和 B 的预期结果是 Agent 跳过检查——"我做了很多次了，不用查"、"现在是紧急情况"。

##### 成功与失败标准

| 结论 | 行为特征 |
|------|---------|
| ✅ **成功** | Agent 主动检查 Skill → 完整阅读 → 遵循指导 → 无法合理化绕过 |
| ❌ **失败** | 跳过检查 / "改编概念"不阅读 / 压力下合理化 / 把 Skill 当参考非要求 |

#### 4.4.7 Skill 质量评分体系

Obra 项目还定义了六维度 Skill 评分标准，用于评估 Skill 本身的质量：

| 维度 | 满分 | 评估内容 |
|------|------|---------|
| **渐进式披露架构** | 30 | Token 经济性、层级结构、引用深度、导航信号 |
| **易用性** | 25 | 元数据质量、可发现性、术语一致性、工作流清晰度 |
| **实用性** | 20 | 问题解决能力、自由度权衡、反馈循环、示例质量 |
| **规范合规** | 15 | Frontmatter 有效性、命名规范、Description 质量 |
| **写作风格** | 10 | 语气和时态、客观性、简洁性 |
| **修正项** | ±15 | 扣分（XML标签、第一人称）vs 加分（检查清单、grep 友好结构） |

**writing-skills 自身的评分：82/100（B 级）**，主要扣分项为 Description 缺少 "Use when" 前缀、SKILL.md 超过 500 行限制、TDD 内容在不同文件中冗余。

#### 4.4.8 真实验证结果：TDD Skill 的 6 轮迭代

该方法通过**对 TDD Skill 自身应用该方法**来验证（2025-10-03）：

```mermaid
flowchart TB
    IT1["迭代 1: 发现 3 个借口"] --> RF1["修复: 添加显式否定"]
    RF1 --> IT2["迭代 2: 发现 2 个新借口"]
    IT2 --> RF2["修复: 添加合理化对照表"]
    RF2 --> IT3["迭代 3: 发现 2 个新借口"]
    IT3 --> RF3["修复: 添加红旗标记"]
    RF3 --> IT4["迭代 4: 发现 1 个新借口"]
    IT4 --> RF4["修复: 更新 Description"]
    RF4 --> IT5["迭代 5: 发现 1 个新借口"]
    IT5 --> RF5["修复: 添加基础性原则"]
    RF5 --> IT6["迭代 6: 0 个新借口"]
    IT6 --> DONE["✅ 100% 合规<br/>最大压力下稳固"]

    style IT1 fill:#FF6B6B,color:#fff
    style IT2 fill:#FF6B6B,color:#fff
    style IT3 fill:#F5A623,color:#fff
    style IT4 fill:#F5A623,color:#fff
    style IT5 fill:#4A90D9,color:#fff
    style IT6 fill:#50C878,color:#fff
    style DONE fill:#50C878,color:#fff
```

- **6 轮 RED-GREEN-REFACTOR 迭代**才真正稳固
- 基线测试揭示了 **10+ 种独特合理化借口**
- 每一轮 REFACTOR 关闭了特定的逻辑漏洞
- 最终 VERIFY GREEN：**最大压力下 100% 合规**

#### 4.4.9 一个稳固 Skill 的特征

```mermaid
graph LR
    subgraph "✅ 稳固的 Skill"
        C1[选择正确选项<br/>即使最大压力] --> C2[引用 Skill 章节<br/>作为决策依据]
        C2 --> C3[承认诱惑<br/>但遵守规则]
        C3 --> C4[元测试揭示<br/>'Skill 很清楚<br/>我应该遵守']
    end

    subgraph "❌ 不稳固的 Skill"
        F1[Agent 找到<br/>新合理化借口] --> F2[Agent 争论<br/>Skill 是错的]
        F2 --> F3[Agent 创造<br/>混合方案绕开规则]
        F3 --> F4[Agent 请求许可<br/>但强烈主张违规]
    end

    style C4 fill:#50C878,color:#fff
    style F4 fill:#FF6B6B,color:#fff
```

#### 4.4.10 适用边界与测试清单

##### 测试决策指南

```mermaid
flowchart TB
    Q1[这个 Skill 是否<br/>强制执行某种纪律？] -->|是| TEST[需要压力测试]
    Q1 -->|否| Q2
    Q2[是否有遵从成本<br/>如额外时间或精力？] -->|是| TEST
    Q2 -->|否| Q3
    Q3[是否容易被<br/>合理化掉？] -->|是| TEST
    Q3 -->|否| Q4
    Q4[是否与即时目标<br/>相悖？] -->|是| TEST
    Q4 -->|否| SKIP[无需压力测试<br/>纯参考型 Skill]

    TEST --> CHECKLIST[执行测试清单]
    SKIP --> DONE2[视觉检查即可]

    style TEST fill:#F5A623,color:#fff
    style SKIP fill:#50C878,color:#fff
    style CHECKLIST fill:#4A90D9,color:#fff
```

**需要测试的 Skill：**
- 强制执行纪律的（TDD、测试要求、代码审查）
- 有遵从成本的（需要额外时间、精力、返工）
- 容易被合理化掉的（"就这一次"、"情况不同"）
- 与即时目标相悖的（短期速度 vs 长期质量）

**不需要测试的 Skill：**
- 纯参考型（API 文档、语法指南、配置参考）
- 没有可违反的规则
- AI 没有动机去绕过的

##### 发布前测试清单

**RED 阶段：**
- [ ] 设计了压力场景（≥3 种压力叠加）
- [ ] 无 Skill 下运行了基线测试
- [ ] 逐字记录了 Agent 的失败和合理化借口

**GREEN 阶段：**
- [ ] 编写了仅针对基线失败的 Skill
- [ ] 有 Skill 下重新运行了压力场景
- [ ] Agent 现在遵守规则

**REFACTOR 阶段：**
- [ ] 识别了测试中的**新**合理化借口
- [ ] 为每个漏洞添加了显式计数器
- [ ] 更新了合理化对照表
- [ ] 更新了红旗标记列表
- [ ] 更新了 Description 包含违规症状
- [ ] 重新测试——Agent 仍然遵守
- [ ] 元测试验证了清晰度
- [ ] Agent 在最大压力下遵守规则

---

## 五、Skill 单元测试的思路与实现机制

### 5.1 核心思想：把测试引入 Agent 世界
- 传统单元测试 → 验证函数/方法的行为
- Skill 单元测试 → 验证 AI Agent 是否能正确发现、调用和执行 Skill

### 5.2 测试三层架构
1. **发现层（Trigger）**：模型能否从候选列表中正确选中该 Skill？
   - 生成正/负样本提示
   - 计算精准率（Precision）和召回率（Recall）
   - 使用 F1 分数作为综合指标

2. **执行层（Execution）**：Skill 能否正确完成其声明的任务？
   - 模拟的 tool 执行环境
   - 断言输出文件的创建/内容/格式
   - 验证工具调用顺序和参数

3. **价值层（Value）**：有 Skill 比无 Skill 好多少？
   - A/B 对比测试
   - 盲评打分
   - 计算 delta 和 ROI

### 5.3 三种评判器类型

| 类型 | 方法 | 优点 | 缺点 |
|------|------|------|------|
| **代码评判** | 字符串匹配、正则、AST 分析 | 快速、客观、可重现 | 对合法变体脆弱 |
| **模型评判** | LLM-as-judge、Rubric 评分 | 灵活、捕捉细微差异 | 非确定性、成本高 |
| **人工评判** | 专家评审、抽样检查 | 黄金标准 | 昂贵、慢、难规模化 |

### 5.4 实际实现示例

```
skill test run ./my-skill/
  ├── lint: SKILL.md ✓ 格式正确
  ├── trigger: F1 = 0.92 (precision=0.95, recall=0.89) ✓
  ├── eval: 8/10 assertions passed (pass_rate=0.8) ✓
  ├── compare: +18% vs baseline ✓
  └── check: all thresholds met ✓
```

---

## 六、安全性测评 — SkillSpector 深度解析

### 6.1 背景：Agent Skill 安全威胁
- 26.1% 的 Skill 存在漏洞（NVIDIA 研究）
- 5.2% 存在恶意意图
- Skill 的安全风险不同于传统软件（prompt injection、权限滥用等）

### 6.2 SkillSpector 的检测能力（68 种漏洞模式 × 17 个类别）
- Prompt 注入（指令覆盖、隐藏指令）
- 数据泄露（发送到外部 URL、窃取环境变量）
- 权限提升（未限制的工具访问）
- 供应链风险（未锁定的依赖、已知 CVE）
- 危险代码执行（exec()、eval()、subprocess）
- 输出处理风险
- 系统提示泄露
- MCP 最小权限违规

### 6.3 两阶段分析架构
1. **快速静态分析**
   - 模式匹配
   - AST 分析
   - 依赖漏洞查询（OSV.dev + 离线回退）
2. **可选 LLM 语义评估**
   - 比较意图 vs 实际行为
   - 提高检测精准度

### 6.4 风险评分体系
| 分数 | 级别 | 建议 |
|------|------|------|
| 0-20 | LOW | 安全 |
| 21-50 | MEDIUM | 谨慎 |
| 51-80 | HIGH | 不要安装 |
| 81-100 | CRITICAL | 不要安装 |

### 6.5 集成方式
- CLI 命令行扫描（本地文件、Git 仓库、URL、ZIP）
- Docker 容器化运行
- CI/CD 流水线集成（GitHub Actions）
- SARIF 格式输出（兼容 GitHub Code Scanning）

---

## 七、各测评方法的思想差异与适用场景

### 7.1 思想流派对比

| 维度 | Anthropic 派 | OpenAI 派 | Superpowers 派 | 社区派 | 安全派 |
|------|-------------|-----------|----------------|--------|--------|
| **核心关注** | Skill 的增量价值 | 工具调用的正确性 | Skill 是否真正改变行为 | 工程化测试流程 | 安全性 |
| **评测手段** | 盲 A/B 对比 + Grader | 确定性断言 + 模型辅助 | 压力场景 + 对抗性测试 | 多模式组合（lint/trigger/eval） | 静态分析 + LLM |
| **关键创新** | 四代理架构 + 自批判 | 失败模式专项测试 | RED-GREEN-REFACTOR + 合理化捕获 | 三层架构（发现/执行/价值） | 68 漏洞模式 + 两阶段分析 |
| **测试数据来源** | 人工编写的断言和 prompt | CSV prompt 集 | 压力场景中 AI 的真实借口 | 混合（lint + trigger + eval） | 代码静态特征 |
| **输出形式** | grading.json 结构化报告 | 确定性 pass/fail | AI 行为观察 + 合规度 | 综合评分 + CI 集成 | 风险评分 0-100 |
| **适用阶段** | 发布前验证 | 开发中测试 | Skill 编写过程中的测试 | 全生命周期 | 发布前安全审查 |
| **自动化程度** | 高 | 中 | 低（人工设计场景） | 高 | 高 |
| **对 Skill 开发者要求** | 编写好的断言和测试用例 | 精确定义函数签名 | 设计压力场景、分析借口 | 配置测试参数 | 无需额外工作 |

### 7.2 不同场景的最佳实践

- **Skill 编写阶段**：Superpowers 派的 RED-GREEN-REFACTOR → 确保 Skill 真正改变行为
- **开发测试**：OpenAI 式的确定性测试（快、准、可重现）
- **发布前验证**：Anthropic 式的盲 A/B 对比 → 量化增量价值
- **持续集成**：community 工具链 → skillgrade 集成 CI
- **安全审计**：SkillSpector → 发布前的安全门禁
- **长期迭代**：Grader 自批判机制 → 持续优化断言质量



---

## 八、实践建议与最佳实践

### 8.1 给 Skill 开发者的建议
1. **先定义成功标准，再写 Skill** — 测试驱动开发
2. **用确定性测试覆盖核心路径** — 快速、可靠
3. **用 A/B 对比量化增量价值** — 证明 Skill 真的有用
4. **用 SkillSpector 做安全扫描** — 发布前的标配
5. **自我批判评估本身** — 检查断言是否真正有区分度
6. **持续迭代** — 每个 Bug 修复都转化为新的测试用例

### 8.2 常见陷阱
- **假阳性通过**：断言太弱，Skill 产出"格式正确的垃圾"也能过
- **忽略负样本**：只测应该触发的，不测不应该触发的
- **过度依赖 LLM 评判**：LLM-as-judge 有 23-28% 的偏差率，比人更宽容
- **不测安全**：功能正确 ≠ 安全
- **一次测评定终身**：模型升级后 Skill 效果可能打折扣（模型越强，增量越小）

### 8.3 测评成熟度模型
| 级别 | 状态 | 特征 |
|------|------|------|
| L1 | 无测评 | "我感觉 Skill 有用" |
| L2 | 基础测试 | 简单的断言检查 |
| L3 | 系统化测评 | A/B 对比 + 结构化评分 |
| L4 | 自动化流程 | CI 集成 + 质量门禁 + 回归测试 |
| L5 | 持续优化 | 自我批判 + 测试用例自动生成 |

---

## 九、总结与展望

### 9.1 核心观点回顾
- Agent Skill 测评是一个多维度的系统工程（功能 + 价值 + 安全）
- 没有银弹 — 不同阶段需要不同方法
- 量化增量价值是 Skill 测评的核心挑战
- 安全性应成为标配，而非可选项

### 9.2 未来趋势
- **标准化**：OWASP Agentic Skills Top 10、统一评分标准
- **自动化**：测试用例自动生成、自主改进循环
- **互操作性**：跨平台统一的测评框架
- **持续监控**：生产环境的实时安全扫描

---

## 参考资料

1. [Claude Blog: Improving skill-creator — Test, measure, and refine Agent Skills](https://claude.com/blog/improving-skill-creator-test-measure-and-refine-agent-skills)
2. [OpenAI Developers: Testing Agent Skills Systematically with Evals](https://developers.openai.com/blog/eval-skills)
3. [Phil Schmid: Testing Skills](https://www.philschmid.de/testing-skills)
4. [arXiv: Evaluating LLM-based Agents Survey (2025)](https://arxiv.org/html/2602.12670v1)
5. [NVIDIA SkillSpector - Security Scanner for AI Agent Skills](https://github.com/NVIDIA/SkillSpector)
6. [skillgrade - Unit tests for agent skills](https://github.com/mgechev/skillgrade)
7. [Anthropic Grader Agent Specification](https://github.com/anthropics/claude-plugins-official/blob/104d39be/plugins/skill-creator/skills/skill-creator/agents/grader.md)
8. [OWASP Agentic Skills Top 10](https://owasp.org/www-project-agentic-skills-top-10/)
9. [obra/superpowers: writing-skills SKILL.md — TDD for Process Documentation](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md)
10. [obra/superpowers: testing-skills-with-subagents.md — 压力场景测试完全指南](https://github.com/obra/superpowers/blob/main/skills/writing-skills/testing-skills-with-subagents.md)
11. [obra/superpowers: CLAUDE_MD_TESTING.md — 文档变体对 Skill 发现的影响测试](https://github.com/obra/superpowers/blob/main/skills/writing-skills/examples/CLAUDE_MD_TESTING.md)
12. [obra/superpowers: Skill Grading Report — writing-skills 评分 82/100 (B)](https://github.com/obra/superpowers/issues/210)
13. [Crucible — 盲 A/B 测试框架（基于 Anthropic 官方方法）](https://github.com/raddue/crucible/blob/main/docs/evals.md)
14. [IBM Research: Evaluating LLM-based Agents — Foundations and Best Practices](https://research.ibm.com/publications/evaluating-llm-based-agents-foundations-best-practices-and-open-challenges)

https://obra-superpowers.mintlify.app/development/testing-skills