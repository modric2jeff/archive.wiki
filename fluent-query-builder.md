这个场景本质上是：

> 多个条件分别独立查询得到 `List<ID>` 或 `Set<ID>`，然后持续做交集（AND）运算，并支持：

* 条件动态启用/禁用
* 空结果短路
* 链式调用
* 易扩展

这种场景最适合：

* `Stream + Optional`
* `Guava Sets.intersection`
* `Vavr`
* 或者自定义 Fluent Pipeline

其中工程里最实用的，一般是：

> `Set` + `Guava` + Fluent Builder

因为交集操作本身天然适合 `Set`。

下面给你一个比较优雅、工程化、可扩展的实现。

---

# 一、推荐方案：Fluent Intersection Pipeline

## Maven

```xml
<dependency>
    <groupId>com.google.guava</groupId>
    <artifactId>guava</artifactId>
    <version>33.2.1-jre</version>
</dependency>
```

---

# 二、核心实现

## 1. 查询步骤定义

每个步骤：

* 是否启用
* 执行查询
* 返回 ID 集合

```java
import java.util.Set;
import java.util.function.Supplier;

public class QueryStep<T> {

    private final boolean enabled;
    private final Supplier<Set<T>> supplier;
    private final String name;

    public QueryStep(String name, boolean enabled, Supplier<Set<T>> supplier) {
        this.name = name;
        this.enabled = enabled;
        this.supplier = supplier;
    }

    public boolean enabled() {
        return enabled;
    }

    public Set<T> query() {
        return supplier.get();
    }

    public String name() {
        return name;
    }
}
```

---

# 三、链式交集执行器

## 核心逻辑

```java
import com.google.common.collect.Sets;

import java.util.ArrayList;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class IntersectionPipeline<T> {

    private final List<QueryStep<T>> steps = new ArrayList<>();

    public IntersectionPipeline<T> addStep(
            String name,
            boolean enabled,
            java.util.function.Supplier<Set<T>> supplier
    ) {
        steps.add(new QueryStep<>(name, enabled, supplier));
        return this;
    }

    public Set<T> execute() {

        Set<T> result = null;

        for (QueryStep<T> step : steps) {

            if (!step.enabled()) {
                continue;
            }

            Set<T> current = step.query();

            // 当前条件为空 -> 直接短路
            if (current == null || current.isEmpty()) {
                return Set.of();
            }

            // 第一个条件
            if (result == null) {
                result = new LinkedHashSet<>(current);
                continue;
            }

            // 求交集
            result = Sets.intersection(result, current).immutableCopy();

            // 交集为空 -> 短路
            if (result.isEmpty()) {
                return Set.of();
            }
        }

        return result == null ? Set.of() : result;
    }
}
```

---

# 四、使用方式（非常简洁）

```java
Set<Long> result = new IntersectionPipeline<Long>()

        .addStep(
                "状态过滤",
                true,
                () -> userRepository.queryUserIdsByStatus("ACTIVE")
        )

        .addStep(
                "城市过滤",
                true,
                () -> userRepository.queryUserIdsByCity("BJ")
        )

        .addStep(
                "年龄过滤",
                false,
                () -> userRepository.queryUserIdsByAge(30)
        )

        .execute();
```

---

# 五、执行过程

假设：

```java
状态过滤 -> [1,2,3,4]
城市过滤 -> [2,3]
年龄过滤 -> disabled
```

执行：

```text
[1,2,3,4]
∩ [2,3]
= [2,3]
```

---

如果：

```java
城市过滤 -> []
```

则：

```text
交集 = []
直接返回
不再执行后续条件
```

---

# 六、为什么推荐“每个条件单独查 + 求交集”

这个方案特别适合：

## 1. 条件来自不同数据源

例如：

* MySQL
* Elasticsearch
* Redis
* 权限系统
* 标签系统

最终统一做交集。

---

## 2. 条件本身复杂

例如：

```text
用户标签
组织树
动态属性
ES全文检索
权限过滤
```

很难拼成一个 SQL。

---

## 3. 可扩展性极强

新增条件：

```java
.addStep(...)
```

即可。

不需要修改主流程。

---

# 七、进一步优化（真正工程里会做）

---

## 优化1：优先执行“小结果集”

交集场景：

```text
100w ∩ 3
```

效率极高。

所以：

> 应该优先执行结果最小的查询。

可以给 step 增加：

```java
int priority()
```

或者：

```java
estimatedCount()
```

然后排序。

---

## 优化2：惰性查询（当前已经支持）

这里：

```java
Supplier<Set<T>>
```

天然是 lazy 的。

只有真正执行到才查库。

短路后不会执行后续查询。

这是非常关键的优化。

---

# 八、如果数据量巨大（百万级）

不要直接：

```java
Set<Long>
```

而是：

## 方案1：RoaringBitmap

特别适合：

```text
Long ID 交集
```

性能极强。

Java成熟库：

```xml
org.roaringbitmap:RoaringBitmap
```

交集：

```java
bitmap1.and(bitmap2)
```

速度远超 HashSet。

---

## 方案2：BitSet

适合：

```text
连续ID
```

---

# 九、如果希望更函数式（Vavr）

还能写成：

```java
Option<Set<Long>>
```

链式 reduce。

但实际企业开发里：

> Guava + Fluent Builder
> 可读性最好。

---

# 十、最终推荐的工程实践

真正推荐：

```text
条件查询
    ↓
返回 ID Set
    ↓
统一交集 Pipeline
    ↓
得到最终 ID 集合
    ↓
最后一次性批量查询对象
```

即：

```text
先过滤 ID
最后再查实体
```

这是大型系统非常经典的模式。

尤其适合：

* CMDB
* 权限系统
* 标签系统
* 动态属性系统
* 用户圈选系统
* 商品筛选系统
* Elasticsearch 混合过滤
* 多维检索系统

你现在这个需求，本质上已经非常接近：

> “搜索条件执行计划（Query Execution Plan）”

了。
