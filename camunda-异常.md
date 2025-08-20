在 Camunda 里 **Incident（事故/故障）** 机制就是用来捕获 **Service Task、External Task、Job 执行失败**的情况。
你要做的事情是：**监听 Incident 事件 → 获取上下文信息 → 发送邮件通知负责人**。

---

## 🔹可行方案

### 1. 使用 **Process Engine Plugin** + `IncidentHandler`

Camunda 内部通过 `IncidentHandler` 处理 incident。你可以实现一个自定义 `IncidentHandler`，在其中调用邮件发送逻辑：

```java
public class MailIncidentHandler implements IncidentHandler {

    private final IncidentHandler wrapped; // 保留原始的 handler

    public MailIncidentHandler(IncidentHandler wrapped) {
        this.wrapped = wrapped;
    }

    @Override
    public String getIncidentHandlerType() {
        return wrapped.getIncidentHandlerType();
    }

    @Override
    public Incident handleIncident(IncidentContext context, String message) {
        Incident incident = wrapped.handleIncident(context, message);

        // 获取流程上下文
        String processDefinitionId = context.getProcessDefinitionId();
        String executionId = context.getExecutionId();
        String activityId = context.getActivityId();

        // TODO: 查询负责人（可以通过 BPMN 扩展属性 camunda:assignee 或 配置表）
        String responsibleUser = "owner@example.com";

        // 发送邮件通知
        sendMail(responsibleUser, 
            "Camunda Incident: " + message,
            "流程定义=" + processDefinitionId + 
            "\n执行ID=" + executionId + 
            "\n节点=" + activityId);

        return incident;
    }

    @Override
    public void resolveIncident(IncidentContext context) {
        wrapped.resolveIncident(context);
    }

    @Override
    public void deleteIncident(IncidentContext context) {
        wrapped.deleteIncident(context);
    }

    private void sendMail(String to, String subject, String body) {
        // 使用 JavaMail / Spring Mail 发送邮件
    }
}
```

然后在 Spring Boot 配置 `ProcessEnginePlugin` 注册：

```java
@Configuration
public class IncidentPluginConfig implements ProcessEnginePlugin {

    @Override
    public void preInit(ProcessEngineConfigurationImpl config) {
        Map<String, IncidentHandler> handlers = config.getIncidentHandlers();
        for (String type : handlers.keySet()) {
            handlers.put(type, new MailIncidentHandler(handlers.get(type)));
        }
    }
}
```

这样，**所有 incident 都会走你封装的 handler**，并触发邮件通知。

---

### 2. 使用 **ExecutionListener / TaskListener** 监听失败并手动创建通知

如果你只想在某个 ServiceTask 失败时发邮件，可以：

* 在该 ServiceTask 配置 **boundary error event** / **boundary signal event**，失败时进入通知子流程。
* 但这种方式不会捕获 **Camunda Job Incident**，更适合业务异常。

---

### 3. 使用 **Camunda Cockpit + 邮件插件**

如果不想改代码，可以通过 Camunda Cockpit 插件机制，直接在 Cockpit UI 里挂钩 incident 事件，然后触发邮件通知。
但这需要 Enterprise 才好用，社区版 Cockpit 的扩展点有限。

---

## 🔹推荐方案

* 如果要 **全局统一监控** → 走 **IncidentHandler + Engine Plugin**（推荐 ✅）。
* 如果只关心某些任务 → 用 **BPMN Boundary Event** 捕获异常，进入通知子流程。

---

要不要我给你一个 **Spring Boot + Camunda 7 的完整可运行示例**（带邮件发送配置），这样你可以直接在本地跑起来测试 incident 邮件通知？

这个问题非常关键 👍，因为 **Service Task** 常常调用外部系统/Java 逻辑，异常类型复杂，不同类型需要不同的业务处理。Camunda 本身是 **BPMN + 异常边界事件模型**，加上 Java Delegate 的异常处理能力，推荐做法有几种。

---

## 推荐思路（分层设计）

### 1. **在 Java Delegate 里分类异常 → 转换为 BPMN Error**

* 在你的 Service Task Delegate 里，用 `try/catch` 捕获各种业务异常。
* 根据异常类型，决定抛出对应的 **BpmnError**（带 code）。
* BPMN 模型里，在 Service Task 上画 **Error Boundary Event**，根据 errorCode 区分不同分支。

示例代码：

```java
@Override
public void execute(DelegateExecution execution) {
    try {
        externalService.call();
    } catch (ValidationException e) {
        throw new BpmnError("VALIDATION_ERROR", e.getMessage());
    } catch (TimeoutException e) {
        throw new BpmnError("TIMEOUT_ERROR", e.getMessage());
    } catch (Exception e) {
        // 未知异常，交给通用错误处理
        throw new BpmnError("SYSTEM_ERROR", "Unexpected error");
    }
}
```

BPMN 上：

* 绑定 `VALIDATION_ERROR` → 走“人工补录”路径
* 绑定 `TIMEOUT_ERROR` → 走“重试/等待”路径
* 绑定 `SYSTEM_ERROR` → 走“记录日志并结束”路径

✅ **优点**：业务逻辑清晰、模型可视化，不同异常分支可配置不同补救措施。
⚠️ **注意**：要用 `BpmnError` 而不是随便抛 `RuntimeException`，否则会被引擎当成技术错误处理。

---

### 2. **用 Camunda Incident（技术错误）处理不可预期异常**

* 如果异常没有转成 `BpmnError`，引擎会创建 **Incident**。
* Incident 可人工在 Cockpit 中处理，或者用 Job Retry 机制自动重试。
* 适合系统级别不可恢复的异常（例如数据库挂了）。

---

### 3. **错误分类封装（推荐最佳实践）**

建议写一个 **统一的异常基类 + 工具类**，专门负责把 Java 异常 → 转换成 BpmnError。
例如：

```java
public class BpmnErrorMapper {
    public static void mapAndThrow(Exception e) {
        if (e instanceof ValidationException) {
            throw new BpmnError("VALIDATION_ERROR", e.getMessage());
        } else if (e instanceof TimeoutException) {
            throw new BpmnError("TIMEOUT_ERROR", e.getMessage());
        } else {
            throw new BpmnError("SYSTEM_ERROR", "Unexpected error: " + e.getMessage());
        }
    }
}
```

在 Delegate 中：

```java
try {
   service.doWork();
} catch (Exception e) {
   BpmnErrorMapper.mapAndThrow(e);
}
```

这样模型和异常分类是分离的，可维护性更好。

---

### 4. **高级：使用 Error End Event + 子流程**

如果一个 Service Task 内可能出现多种错误，但你希望它们共享处理逻辑，可以：

* 把 Service Task 包在一个 **嵌套子流程 (SubProcess)** 里；
* 在子流程上挂 **Error Boundary Events**，对应不同异常类型，流向不同处理。

这样流程更整洁，错误逻辑聚合到子流程边界，而不是在每个 Service Task 上都挂一堆 Boundary Event。

---

### 5. **业务推荐分界**

* **可预期的业务错误**（如校验失败、外部接口返回业务错误码） → 转成 **BpmnError**，走 BPMN Error Event。
* **临时性错误**（如网络超时、外部系统503） → 可以用 **重试策略**（Job Retry）+ **Timeout Error 事件**。
* **系统级异常**（NPE、DB不可用） → 直接 Incident，人工或自动监控处理。

---

✅ **总结推荐方案**：

1. Java Delegate 里捕获业务异常 → 转成 BpmnError（用 errorCode 区分）。
2. BPMN 模型里用 Error Boundary Event 或子流程边界来分流不同异常处理逻辑。
3. 其他不可控异常走 Incident，由 Camunda Retry/运维处理。
4. 可考虑封装统一的 **Exception → BpmnError Mapper**，简化 Delegate 代码。

---

要不要我给你画一个 **带 Service Task + 多个 Error Boundary Event** 的最小 BPMN 示例（XML 片段），配合上面的 `BpmnError` 抛出代码，你就能跑一个 demo 看效果？


