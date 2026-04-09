这份死锁日志记录了一个典型的 **两个事务竞争同一行记录（ID: 38379）**，且其中一个事务由于 SQL 编写方式问题导致了**大范围锁表（25788个行锁）**，最终诱发死锁的案例。

以下是详细的分析和解决方案：

---

### 1. 死锁核心要素

* **发生时间**：2026-04-09 19:33:01
* **涉及表**：`smart_factory_zs.bobackend$businessobject$businessobject`
* **竞争资源**：主键索引（PRIMARY）上 ID 为 `38379`（十六进制 `95eb`）的记录。
* **结果**：事务 (2) 被回滚，事务 (1) 提交成功。

---

### 2. 事务详细分析

#### **事务 (1)：简单的精准更新**
* **SQL**: `update ... set ... where id=38379`
* **行为**：这是一个非常标准且高效的更新。它试图获取 ID=38379 这行记录的 **排他锁（X Lock）**。
* **状态**：`WAITING FOR THIS LOCK TO BE GRANTED`。它在等待事务 (2) 释放该行的锁。

#### **事务 (2)：复杂的子查询更新（死锁元凶）**
* **SQL**:
    ```sql
    update bobackend$businessobject$businessobject set ... 
    where (id) in (
        select id from (
            select ormbusines_.id as id 
            from bobackend$businessobject$businessobject ormbusines_ 
            left outer join bobackend$basecontainer4spec_businessobject_3f7b ...
            left outer join bobackend$basecontainer4instance_businessobject_c0b6 ...
            where ormbusines_.id=38379
        ) as ht_ids
    )
    ```
* **核心问题**：
    1.  **持有锁数量巨大**：日志显示 `25788 row lock(s)`。这意味着虽然它的 `WHERE` 条件里最终指向 ID=38379，但在执行过程中，它扫描并锁定了表中两万多行数据。
    2.  **持有且等待**：它已经持有 ID=38379 的 X 锁（`HOLDS THE LOCK(S)`），但随后又在同一行上请求锁并进入等待（`WAITING FOR THIS LOCK TO BE GRANTED`）。
* **为什么会自己等自己？**
    在 MySQL 中，如果一个事务持有了某行锁，而另一个事务（事务1）也在排队等待这行锁，那么当事务 (2) 再次尝试以不同的执行计划阶段访问该行时，它可能会被排在事务 (1) 后面，形成：**事务2持有锁 -> 事务1等待事务2 -> 事务2后续操作等待事务1** 的环路。

---

### 3. 根本原因分析

1.  **SQL 性能极差**：事务 (2) 使用了 `IN (SELECT ... FROM ... LEFT JOIN ...)`。在许多 MySQL 版本中，更新语句中的子查询会导致优化器无法有效利用索引，或者引发复杂的临时表操作，从而导致 **全表扫描** 或 **大范围索引扫描**。这就是为什么它产生了 25788 个行锁的原因。
2.  **锁定顺序冲突**：
    * 事务 (2) 开始执行，通过复杂的关联查询扫描了大量行，并锁住了 ID=38379。
    * 事务 (1) 尝试更新 ID=38379，被事务 (2) 阻塞，进入等待队列。
    * 事务 (2) 继续执行其复杂的 SQL，在某个执行阶段（可能是子查询结果与外层 UPDATE 关联时）再次请求 ID=38379 的锁。由于事务 (1) 已经在队列中，为了保证公平性，事务 (2) 的第二次请求被排在事务 (1) 后面。
    * **死锁形成**。

---

### 4. 解决方案

#### **方案一：优化 SQL 结构（最推荐）**
事务 (2) 的 SQL 过于复杂，实际上它最终只更新 ID=38379。这种 `UPDATE ... IN (SELECT)` 是性能杀手。建议先在程序代码中查出 ID，再进行更新。

如果必须在 SQL 中完成，请改写为 **JOIN 更新** 语法，这样优化器能更好地工作：
```sql
UPDATE bobackend$businessobject$businessobject t1
JOIN (
    -- 这里是原先子查询的逻辑
    SELECT ormbusines_.id 
    FROM bobackend$businessobject$businessobject ormbusines_
    LEFT JOIN ...
    WHERE ormbusines_.id = 38379
) t2 ON t1.id = t2.id
SET t1.path = ..., t1.lastmodifieddate = ...;
```

#### **方案二：检查索引**
确认 `bobackend$basecontainer4spec_businessobject_3f7b` 和 `bobackend$basecontainer4instance_businessobject_c0b6` 表的关联字段（`s_businessobject_id` 等）是否有索引。
事务 (2) 产生 2.5 万个行锁，说明关联查询部分存在严重的 **全表扫描**。

#### **方案三：拆分长事务**
事务 (2) 活跃了 13 秒（`ACTIVE 13 sec`），而事务 (1) 只有 3 秒。
长事务是死锁的温床。应尽量缩短事务执行时间，避免在事务中执行复杂的计算或大批量数据处理。

---

### 总结
**直接诱因**：事务 (2) 的 SQL 写法触发了大范围扫描，且在锁定 ID=38379 后又与其自身触发了某种锁竞争机制。
**修改建议**：将事务 (2) 的 `UPDATE ... WHERE ID IN (SELECT...)` 重构成基于 ID 的直接更新，或者优化为 `JOIN` 更新，确保其能精准命中主键索引而不再扫描 2.5 万行数据。