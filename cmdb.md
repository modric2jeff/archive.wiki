介绍
CMDB（Configuration Management Database）作为IT服务管理（ITSM）的重要组成部分，其核心作用在于记录和管理IT环境中的配置项（CI）及其相互关系。CMDB不仅仅是简单的数据库，更是企业IT资产的“单一真实来源”，对于运维决策、问题解决以及变更管理具有至关重要的作用

一、CMDB概念定义与核心价值
CMDB（配置管理数据库） 是企业IT基础设施的中央化管理数据库，用于存储和管理所有IT资产（硬件、软件、网络设备等）及其关系的配置项（Configuration Item, CI）。

其核心目标是通过建立精准的 IT资源统一视图，实现运维自动化与流程协同（如变更管理、故障定位）。

在现代IT治理框架中，CMDB被定位为 IT服务管理（ITSM）的核心引擎，直接关联服务支持（如事件响应）与服务交付（如资源配置）效率。


模型关系


https://blog.csdn.net/u012562943/article/details/108992930


下面是一份可直接放进内部评审材料或 Wiki 的调研文档草案，重点聚焦 veops/cmdb 的模型、属性库建模、动态属性、查询过滤链路和核心存储结构。该项目在官方文档中被定义为四层架构：Storage Layer、Data Layer、API、UI；其中 CIType 可理解为“数据模型”，CI 是 CIType 的实例，Storage Layer 负责持久化 CIType、CI 和它们之间的关系，MySQL 负责持久存储，Redis 负责缓存，Elasticsearch 是可选的 CI 实例检索引擎。([[维易科技](https://veops.cn/docs/en/docs/cmdb/cmdb_design/)][1])

# veops/cmdb 调研文档

## 1. 项目定位

veops/cmdb 的核心目标不是做“固定表结构的资产库”，而是做一个可配置、可扩展的运维 CMDB。官方文档强调它要满足四个条件：由运维人员按场景构建数据模型和模型关系、提供通用且灵活的数据与关系查询 API、支持用户订阅感兴趣的数据并进行图表展示、支持自动发现与细粒度权限控制。README 也明确写到它支持自定义模型与模型关系、资源自动发现、资源搜索、触发器和计算属性。([[维易科技](https://veops.cn/docs/en/docs/cmdb/cmdb_design/)][1])

## 2. 模型、CIType、CI 的建模方式

在 veops/cmdb 的概念里，Model/CIType 本质上是“实体模板”，用来定义某一类配置项的结构、属性和关系；CI 则是这个模板的具体实例。文档举例说明：物理机、虚拟机、应用、网卡、软件等都可以作为 CIType，而一台具体的物理机就是一个 CI。([[维易科技](https://veops.cn/docs/en/docs/cmdb/cmdb_concept)][2])

从业务语义上看，它的模型建模并不是“预先把所有列写死”，而是先定义 CIType，再挂接该类型的属性定义与关系定义，然后让实例在运行时按照模型元数据去落库、查询和展示。官方文档明确写到 data layer 里包含“model and instance data and the relationship between them”，并指出模型包含属性、不同取值以及唯一性、必填、校验等规则。([[维易科技](https://veops.cn/docs/en/docs/cmdb/cmdb_design/)][1])

## 3. 动态属性库的设计思路

它的“属性库”本质上是模型元数据的一部分：属性不是写在某张固定业务表里，而是作为 CIType 的可配置字段来管理。接口文档明确支持按模型属性名、属性别名、属性 id 做查询；新增/修改 CI 时，提交体里直接携带“模型的属性名”，而不是固定列名集合。新增接口还提供 `no_attribute_policy`，用于控制“提交了模型中不存在的属性”时是拒绝还是忽略，这说明属性集合是动态校验的，而不是编译期固定的。([[GitHub](https://raw.githubusercontent.com/veops/cmdb/master/docs/cmdb_api.md)][3])

这种设计的关键点是“元数据驱动”：

1. 先定义 CIType 与属性元数据。
2. 再把属性元数据映射为表单、校验规则、搜索索引和展示字段。
3. CI 的读写都围绕这些元数据进行。
4. 查询侧同时支持属性名、别名、id，说明同一字段在 UI、API、索引层可以有不同表达方式。([[维易科技](https://veops.cn/docs/en/docs/cmdb/cmdb_concept)][2])

README 还提到系统支持“attribute triggers”和“calculating attributes”，即属性触发器与计算属性；这意味着属性不仅是静态字段，也可以在变化时触发动作，或由系统根据其他属性计算得到。([[GitHub](https://github.com/veops/cmdb?utm_source=chatgpt.com)][4])

## 4. 核心存储数据结构

公开文档里没有完整展开 SQL DDL，但从架构、API 和功能文档可以稳定抽象出下面几类核心结构：

* **CIType 元数据**：保存模型定义、属性集合、关系定义、校验规则、显示配置。([[维易科技](https://veops.cn/docs/en/docs/cmdb/cmdb_concept)][2])
* **CI 实例数据**：保存某个 CIType 下的具体实例；查询返回里能看到 `_id`、`_type`、`ci_type`、`unique` 以及大量动态属性字段，说明实例记录里会同时带有“系统字段 + 动态属性值”。([[GitHub](https://raw.githubusercontent.com/veops/cmdb/master/docs/cmdb_api.md)][3])
* **CI 关系数据**：保存两个 CI 之间的关联边，用于关系查询、服务树、拓扑和层级视图。([[GitHub](https://raw.githubusercontent.com/veops/cmdb/master/docs/cmdb_api.md)][3])
* **缓存层**：Redis 缓存用户、属性、CIType、权限等，用于减少 MySQL 压力、提升 API 响应速度。([[维易科技](https://veops.cn/docs/en/docs/cmdb/cmdb_design/)][1])
* **检索层**：Elasticsearch 可作为 CI 实例搜索引擎；文档明确写到它是“可选项”，在 CI 数据量较大时推荐使用。([[维易科技](https://veops.cn/docs/en/docs/cmdb/cmdb_design/)][1])

如果用“逻辑模型”描述，可以理解为：

```text
CIType 1 --- N CI
CIType 1 --- N AttributeDefinition
CIType M --- N CIType  (RelationDefinition)
CI 1 --- N RelationEdge --- 1 CI
```

这里的 `AttributeDefinition` 是动态属性库，决定某个模型有哪些字段、字段类型、别名、校验和展示规则；`CI` 只保存实例值，不需要为每个业务场景改表结构。这个结论是由接口“按属性名/别名/id 查询”和“新增时可直接提交模型属性名”共同推导出来的。([[GitHub](https://raw.githubusercontent.com/veops/cmdb/master/docs/cmdb_api.md)][3])

## 5. 模型增删改查交互时序图

### 5.1 新增 CI

新增 CI 接口是 `POST /api/v0.1/ci`。请求必须包含 `ci_type`；如果提交了模型中不存在的属性，可以通过 `no_attribute_policy` 控制拒绝或忽略；如果 CI 已存在，则通过 `exist_policy` 控制是拒绝、替换还是要求唯一标识参与判重。([[GitHub](https://raw.githubusercontent.com/veops/cmdb/master/docs/cmdb_api.md)][3])

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户/前端
    participant A as CMDB API
    participant M as 模型元数据
    participant S as MySQL/Redis/ES

    U->>A: POST /api/v0.1/ci<br/>ci_type + 动态属性
    A->>M: 读取 CIType / Attribute 定义
    A->>A: 校验 no_attribute_policy / exist_policy
    A->>S: 写入 CI 实例
    A->>S: 写入/更新关系与缓存索引
    A-->>U: { ci_id }
```

### 5.2 修改 CI

修改可以走两条路：一种是 `PUT /api/v0.1/ci/{ci_id}`，另一种是重新走新增接口并用 `exist_policy=replace`。接口文档明确写到修改时同样支持 `ci_type` 与动态属性字段。([[GitHub](https://raw.githubusercontent.com/veops/cmdb/master/docs/cmdb_api.md)][3])

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户/前端
    participant A as CMDB API
    participant M as 模型元数据
    participant S as MySQL/Redis/ES

    U->>A: PUT /api/v0.1/ci/{ci_id}<br/>ci_type + 被修改属性
    A->>M: 读取 CIType / Attribute 定义
    A->>A: 校验字段合法性与唯一性
    A->>S: 更新 CI 实例
    A->>S: 刷新缓存与搜索索引
    A-->>U: { ci_id }
```

### 5.3 删除 CI

删除接口是 `DELETE /api/v0.1/ci/{ci_id}`，文档说明这是“根据 ci_id 删除 CI”的硬删除。([[GitHub](https://raw.githubusercontent.com/veops/cmdb/master/docs/cmdb_api.md)][3])

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户/前端
    participant A as CMDB API
    participant S as MySQL/Redis/ES

    U->>A: DELETE /api/v0.1/ci/{ci_id}
    A->>S: 删除 CI / 关联边 / 索引记录
    A-->>U: {"message":"ok"}
```

### 5.4 查询 CI

CI 查询接口是 `GET /api/v0.1/ci/s`。查询参数支持 `q`、`fl`、`facet`、`count`、`page`、`sort`、`ret_key`。返回结果里包含 `numfound`、`total`、`page`、`result`、`facet`、`counter`。示例响应中可以看到动态属性直接作为返回字段出现，而不是要再做二次展开。([[GitHub](https://raw.githubusercontent.com/veops/cmdb/master/docs/cmdb_api.md)][3])

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户/前端
    participant A as CMDB API
    participant P as 查询解析器
    participant I as 索引/存储层

    U->>A: GET /api/v0.1/ci/s?q=...
    A->>P: 解析 q / fl / facet / sort / ret_key
    P->>I: 按模型与属性索引检索
    I-->>P: 返回命中的 CI 列表与聚合
    P-->>A: 组装 numfound/total/result/facet/counter
    A-->>U: JSON 响应
```

## 6. 属性查询与过滤的执行过程

`q` 的语法是这个 CMDB 最关键的查询能力。文档明确支持：

* `_type` 指定 CI 模型，多个模型可以用分号分隔；
* `attribute:value` 按属性查询，属性可写成 `id`、`attr_name`、`attr_alias`；
* 多条件用逗号组合；
* `AND` 为默认关系；
* `OR` 用前缀 `-`；
* `NOT` 用前缀 `~`；
* `OR NOT` 用 `-~`；
* `IN` 用括号与分号；
* `RANGE` 用 `[_TO_]`；
* `COMPARISON` 支持 `> >= < <=`。([[GitHub](https://raw.githubusercontent.com/veops/cmdb/master/docs/cmdb_api.md)][3])

资源搜索文档进一步补充了过滤策略：支持模糊搜索、条件过滤、多模型搜索、多表组合与导出；但 JSON/password/link 属性不能参与模糊搜索，且只有索引属性可做模糊搜索，非索引属性走条件过滤。([[维易科技](https://veops.cn/docs/en/docs/cmdb/cmdb_search)][5])

把执行过程拆开，可以理解为：

1. **词法/语法拆解**：先把 `q` 拆成若干查询子句。([[GitHub](https://raw.githubusercontent.com/veops/cmdb/master/docs/cmdb_api.md)][3])
2. **字段归一化**：把 `attribute` 映射为属性 id、属性名或属性别名。([[GitHub](https://raw.githubusercontent.com/veops/cmdb/master/docs/cmdb_api.md)][3])
3. **模型约束**：`_type` 先缩小到目标 CIType 集合。([[GitHub](https://raw.githubusercontent.com/veops/cmdb/master/docs/cmdb_api.md)][3])
4. **索引检索**：对索引属性走快速检索；非索引属性走条件过滤。([[维易科技](https://veops.cn/docs/en/docs/cmdb/cmdb_search)][5])
5. **结果裁剪**：按 `fl` 选择返回字段，按 `facet` 做聚合，按 `sort` 排序，按 `page/count` 分页。([[GitHub](https://raw.githubusercontent.com/veops/cmdb/master/docs/cmdb_api.md)][3])

## 7. 关系查询与服务树

关系查询接口是 `GET /api/v0.1/ci_relations/s`，关键参数是 `root_id`、`level`、`reverse`，而 `q` 的语法与 CI 查询完全一致。也就是说，关系查询不是另起一套过滤语言，而是在“关系边遍历”之后复用同一套属性过滤器。([[GitHub](https://raw.githubusercontent.com/veops/cmdb/master/docs/cmdb_api.md)][3])

服务树文档说明：模型之间通过关联关系构建树状视图，左侧目录默认展示模型的唯一标识属性值，也可以自定义显示属性；服务树支持一对一、一对多、多对多关系，并且节点权限是向下覆盖的。([[维易科技](https://veops.cn/docs/en/docs/cmdb/cmdb_servicetree/?utm_source=chatgpt.com)][6])

这意味着关系层在逻辑上至少承担三种职责：

* **图结构存储**：保存 CI 之间的边。([[GitHub](https://raw.githubusercontent.com/veops/cmdb/master/docs/cmdb_api.md)][3])
* **层级投影**：把图投影为服务树或拓扑树。([[维易科技](https://veops.cn/docs/en/docs/cmdb/cmdb_servicetree/?utm_source=chatgpt.com)][6])
* **权限裁剪**：树节点权限与模型实例权限叠加生效。([[维易科技](https://veops.cn/docs/en/docs/cmdb/cmdb_servicetree/?utm_source=chatgpt.com)][6])

## 8. 自动发现与动态属性的配合

自动发现文档对动态属性设计给出了非常直接的侧面证据：自定义插件需要返回 `attributes()`，显式声明属性字段名、类型和描述；`run()` 返回采集到的字典列表，字典 key 就是属性名。这说明属性定义和属性值分离，且属性类型是运行时声明的。([[维易科技](https://veops.cn/docs/en/docs/cmdb/cmdb_discovery/?utm_source=chatgpt.com)][7])

更重要的是，关系自动发现支持“当采集属性与关联模型属性匹配时，自动建立关系”；如果采集值是列表，还会对列表中的多个值建立多条关系。这说明属性库不仅用于展示和查询，还直接参与实例关联与关系生成。([[维易科技](https://veops.cn/docs/en/docs/cmdb/cmdb_discovery/?utm_source=chatgpt.com)][7])

## 9. 可以怎么概括它的设计

如果只用一句话概括，veops/cmdb 的动态属性方案是：**用 CIType 作为模型元数据中心，把属性定义、校验、展示、搜索索引、自动发现和关系构建都挂在元数据上，实例层只保存运行时值与关系边**。这个方案的优点是高灵活度和强通用性；代价则是需要把查询解析、索引维护、权限裁剪和缓存一致性做得非常完整。([[维易科技](https://veops.cn/docs/en/docs/cmdb/cmdb_design/)][1])

如果接下来要继续深化，我建议下一步直接把这份内容整理成一版“架构图 + 表结构草图 + 接口时序图”的 Word 文档，便于内部评审和方案对比。

[1]: https://veops.cn/docs/en/docs/cmdb/cmdb_design/ "Design concept | 维易文档中心"
[2]: https://veops.cn/docs/en/docs/cmdb/cmdb_concept "Basic concepts | 维易文档中心"
[3]: https://raw.githubusercontent.com/veops/cmdb/master/docs/cmdb_api.md "raw.githubusercontent.com"
[4]: https://github.com/veops/cmdb?utm_source=chatgpt.com "veops/cmdb: CMDB: configuration and management of IT ..."
[5]: https://veops.cn/docs/en/docs/cmdb/cmdb_search "Resource Search | 维易文档中心"
[6]: https://veops.cn/docs/en/docs/cmdb/cmdb_servicetree/?utm_source=chatgpt.com "Service Tree | 维易文档中心"
[7]: https://veops.cn/docs/en/docs/cmdb/cmdb_discovery/?utm_source=chatgpt.com "Auto-Discovery | 维易文档中心"