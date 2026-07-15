https://github.com/mgechev/skillgrade
https://www.philschmid.de/testing-skills
https://developers.openai.com/blog/eval-skills
https://github.com/libukai/awesome-agent-skills/blob/main/docs/Claude-Skills-%E5%AE%8C%E5%85%A8%E6%9E%84%E5%BB%BA%E6%8C%87%E5%8D%97.md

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

#### 4.1.1 四代理架构
| 代理 | 职责 |
|------|------|
| **Executor** | 执行 Skill，运行 eval prompts |
| **Grader** | 评估输出质量，验证期望结果 |
| **Comparator** | 盲 A/B 对比（有/无 Skill） |
| **Analyzer** | 分析结果，提出改进建议 |

#### 4.1.2 Grader 的 8 步评分流程
1. 读取完整 Transcript
2. 检查输出文件
3. 评估每个断言（PASS/FAIL，需引用证据）
4. 提取并验证隐式声明
5. 读取执行者备注
6. 批判评估本身的质量
7. 输出结构化 grading.json
8. 记录执行指标（token 消耗、调用次数、耗时）

#### 4.1.3 盲 A/B 测试方法
- 同一任务分别用"有 Skill"和"无 Skill"执行
- Grader 盲评（不知道哪个是有 Skill 的）
- 计算 delta（差值）来衡量 Skill 的实际增量价值
- 案例：Crucible 测试显示 Opus 4.8 上 +23%（93% vs 70%）

#### 4.1.4 关键发现
- **Skill 增加的是流程而非知识**：领域正确性的断言在有/无 Skill 下表现相似
- **流程型 Skill 提升最大**：quality-gate (+55%)、TDD (+44%)、design (+36%)
- **模型越强，Skill 增量越小**：planning 从 Opus 4.6 的 +39% 降到 Opus 4.8 的 +0%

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

#### 4.3.1 skilltest（npm）— "pytest for agent skills"
- **Lint**：SKILL.md 静态分析（frontmatter、结构、安全启发式）
- **Trigger**：测试触发精准度/召回率，在混合列表中检测模型是否能正确选中 Skill
- **Eval**：完整执行 Skill，用 grader 模型评分
- **Check**：组合 Lint + Trigger + Eval，配置质量阈值（如 min F1 ≥ 0.8）
- **Improve**：重写 SKILL.md，在冻结测试集上验证，只有可测量提升才应用

#### 4.3.2 skillgrade — "技能单元测试"
- 支持多种 Grader（确定性命令行检查 + LLM Rubric 评分）
- 加权评分机制
- CI 流水线集成
- 测试 AI 是否能正确发现和调用 Skill

#### 4.3.3 agent-skills-eval — 对比评估框架
- 每轮 eval 执行两次（有 Skill / 无 Skill 基线）
- Judge 模型对两份输出盲评
- 量化 Skill 的边际价值

#### 4.3.4 functional-skill-creator — 函数式测试方法
- 将 Skill 步骤拆解为纯函数，SKILL.md 只负责编排
- 每个函数有独立的单元测试和 E2E 测试
- 迭代循环：Run → Check Trace → Export Test Case → Fix → Run Tests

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

| 维度 | Anthropic 派 | OpenAI 派 | 社区派 | 安全派 |
|------|-------------|-----------|--------|--------|
| **核心关注** | Skill 的增量价值 | 工具调用的正确性 | 工程化测试流程 | 安全性 |
| **评测手段** | 盲 A/B 对比 + Grader | 确定性断言 + 模型辅助 | 多模式组合（lint/trigger/eval） | 静态分析 + LLM |
| **输出形式** | grading.json 结构化报告 | 确定性 pass/fail | 综合评分 + CI 集成 | 风险评分 0-100 |
| **适用阶段** | 发布前验证 | 开发中测试 | 全生命周期 | 发布前安全审查 |
| **对 Skill 开发者要求** | 编写好的断言和测试用例 | 精确定义函数签名 | 配置测试参数 | 无需额外工作 |

### 7.2 不同场景的最佳实践

- **开发阶段**：OpenAI 式的确定性测试（快、准、可重现）→ 用 skilltest lint/trigger
- **发布前验证**：Anthropic 式的盲 A/B 对比 → 量化增量价值
- **持续集成**：community 工具链 → skillgrade / agent-skills-eval 集成 CI
- **安全审计**：SkillSpector → 发布前的安全门禁
- **长期迭代**：Grader 自批判机制 → 持续优化断言质量

### 7.3 推荐组合策略

```
开发阶段 → skilltest lint + trigger
迭代测试 → OpenAI 式断言测试 + skillgrade
发布验证 → Anthropic 式 A/B 对比 + Grader
安全扫描 → SkillSpector
持续监控 → CI 集成 + 回归测试
```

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
6. [skilltest - pytest for agent skills](https://www.npmjs.com/package/skilltest)
7. [skillgrade - Unit tests for agent skills](https://github.com/mgechev/skillgrade)
8. [agent-skills-eval - Comparative evaluation framework](https://github.com/darkrishabh/agent-skills-eval)
9. [Anthropic Grader Agent Specification](https://github.com/anthropics/claude-plugins-official/blob/104d39be/plugins/skill-creator/skills/skill-creator/agents/grader.md)
10. [Crucible - Blind A/B Testing Framework](https://github.com/raddue/crucible/blob/main/docs/evals.md)
11. [OWASP Agentic Skills Top 10](https://owasp.org/www-project-agentic-skills-top-10/)
12. [functional-skill-creator - Function-based Skill Testing](https://github.com/Shopee-Eng/functional-skill-creator)
