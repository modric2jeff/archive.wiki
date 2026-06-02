对于包含 **10~30个微服务** 的系统，我不建议直接让 AI「画图」，而是先让 AI **结构化梳理架构信息**，再生成 Mermaid、PlantUML 或 draw.io 可导入格式。

下面是一套经过实践验证的提示词模板。

---

# 模板1：系统架构分析（推荐第一步）

先让 AI 整理架构信息。

```text
你是资深软件架构师。

请根据以下系统描述，分析系统架构，并输出：

1. 服务清单
2. 服务职责
3. 服务之间的调用关系
4. RPC调用链
5. 消息队列生产者和消费者关系
6. 数据库归属关系
7. 外部系统依赖关系
8. 按业务域进行分组

要求：

- 使用DDD思想划分业务域
- 标识同步调用和异步调用
- 标识核心服务和边缘服务
- 标识基础设施服务
- 输出Mermaid绘图所需的结构化信息

系统描述：

【在这里粘贴系统介绍】
```

---

# 模板2：生成 C4 Container Diagram

适合系统架构图。

```text
你是软件架构师。

请根据以下微服务列表生成C4 Container Diagram。

要求：

- 使用C4模型
- 服务按业务域分组
- RPC调用使用实线
- MQ调用使用虚线
- 数据库单独展示
- Redis单独展示
- 第三方系统单独展示
- 避免连线交叉
- 输出Mermaid格式

系统信息：

【粘贴服务信息】
```

---

# 模板3：生成 Mermaid Architecture Diagram

Mermaid 新版 Architecture Diagram 特别适合微服务。

```text
请使用 Mermaid architecture-beta 语法生成架构图。

要求：

业务域：

- 用户中心
- 订单中心
- 商品中心
- 库存中心
- 支付中心

基础设施：

- Redis
- MySQL
- Kafka
- Elasticsearch

规则：

- 每个业务域使用group
- 每个服务使用service
- RPC调用使用单向箭头
- MQ使用Kafka作为中转节点
- 数据库归属明确
- 图层从上到下排列

输出完整Mermaid代码。
```

---

# 模板4：超大型系统架构图（20+服务）

实际项目最常用。

```text
你是首席架构师。

当前系统包含多个微服务。

请不要直接输出一张大图。

而是按照C4模型拆分输出：

第一层：
System Context Diagram

第二层：
Container Diagram

第三层：
核心业务域组件图

第四层：
关键业务时序图

要求：

每张图控制在15个节点以内。

如果节点超过15个：

- 自动抽象聚合
- 使用业务域表示
- 不展示实现细节

输出：

# Context
Mermaid代码

# Container
Mermaid代码

# Order Domain Component
Mermaid代码

# Create Order Sequence
Mermaid代码
```

---

# 模板5：自动生成分层架构图（最推荐）

这是我目前给 AI 画复杂架构图时最常用的模板。

```text
你是一名企业级架构师。

请根据输入系统生成一份标准企业架构图。

图中分为：

Layer1 用户入口层

- Web
- APP
- OpenAPI

Layer2 网关层

- API Gateway

Layer3 应用服务层

- User Service
- Order Service
- Product Service
- Inventory Service
- Payment Service

Layer4 中间件层

- Redis
- Kafka
- Elasticsearch

Layer5 数据层

- MySQL
- PostgreSQL

要求：

1. 按层次布局
2. 同层节点水平排列
3. 服务按业务域着色
4. RPC使用实线
5. MQ使用虚线
6. 数据流方向统一
7. 输出Mermaid格式
8. 控制宽度适合A4横向展示

系统描述：

【粘贴系统说明】
```

---

# 模板6：针对现有Java微服务项目反向生成架构图

如果你的项目已经有代码仓库，可以直接让 AI 分析。

```text
你是资深Java架构师。

根据以下Maven项目结构分析系统架构。

输出：

1. 服务清单
2. 服务职责
3. RPC依赖图
4. MQ依赖图
5. 数据库关系图
6. C4 Container Diagram
7. Mermaid架构图

项目结构：

service-user
service-order
service-product
service-payment
service-stock
service-message

依赖关系：

service-order
  -> service-user
  -> service-product
  -> service-stock

service-payment
  -> service-order

MQ：

service-order
  -> kafka.order.created

service-stock
  <- kafka.order.created

service-payment
  <- kafka.order.created
```

---

# 实战经验：10~50个服务怎么画

很多团队犯的错误：

```text
User
 ↓
Gateway
 ↓
20个Service
 ↓
Redis
 ↓
Kafka
 ↓
MySQL
```

最后变成：

```text
蜘蛛网
```

完全不可读。

推荐采用：

```text
用户域
 ├─ User
 ├─ Auth
 └─ Organization

订单域
 ├─ Order
 ├─ Payment
 └─ Settlement

商品域
 ├─ Product
 ├─ Inventory
 └─ Pricing

基础设施域
 ├─ Kafka
 ├─ Redis
 └─ ES
```

然后：

* 第一张图：业务域级别（10个节点以内）
* 第二张图：域内服务级别（10~15节点）
* 第三张图：关键时序图

这是大型互联网系统和企业级系统最常见、最易维护的画法。

如果你的系统规模在 **15~30个微服务**，我更推荐直接采用：

**ChatGPT → C4模型 → Mermaid → draw.io导入**

这种方式后续维护成本最低，而且架构图可以纳入 Git 管理，与代码一起演进。


参考资料
https://icepanel.io/blog/2025-01-30-how-to-create-common-architecture-diagrams-with-the-c4-model
https://github.com/Cocoon-AI/architecture-diagram-generator/tree/main
https://github.com/coleam00/excalidraw-diagram-skill
https://github.com/yizhiyanhua-ai/fireworks-tech-graph

https://icepanel.io/blog/2025-01-30-how-to-create-common-architecture-diagrams-with-the-c4-model

