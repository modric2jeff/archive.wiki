好 — 下面给你一个**轻量级、基于 Guava `EventBus` + `CompletableFuture` 的 `EventAwaiter`** 实现示例。满足你要的语义：主线程可以阻塞等待异步事件，异步完成后通过事件通知立即唤醒，支持超时和异常传播，并做了基本的资源清理以防泄漏。

> 说明：示例以 Java 8+ 写成，依赖 Guava 的 `EventBus`（也可以换成 `AsyncEventBus` 或 Spring 的 `ApplicationEventPublisher`）。如果需要“先到达的信号也能被 later await 获取（sticky）”或持久化/跨进程，后面我可以给扩展方案。

---

Maven 依赖（示例）：

```xml
<dependency>
  <groupId>com.google.guava</groupId>
  <artifactId>guava</artifactId>
  <version>32.1.2-jre</version>
</dependency>
```

核心实现代码（单文件可复制运行）：

```java
import com.google.common.eventbus.EventBus;
import com.google.common.eventbus.Subscribe;

import java.util.Queue;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

/**
 * 轻量 EventAwaiter：基于 Guava EventBus + CompletableFuture
 *
 * - 支持多个 waiter（同一个 eventId 上可以有多个等待者）
 * - 支持超时/取消/异常传播
 * - 完成后会清理等待队列以防内存泄漏
 */
public class EventAwaiter<T> {

    private final EventBus bus;
    // eventId -> queue of waiters
    private final ConcurrentHashMap<String, ConcurrentLinkedQueue<CompletableFuture<T>>> waiters = new ConcurrentHashMap<>();

    public EventAwaiter() {
        this.bus = new EventBus("EventAwaiterBus");
        this.bus.register(this);
    }

    /**
     * 发布成功事件
     */
    public void post(String eventId, T payload) {
        bus.post(new EventMessage<>(eventId, payload, null));
    }

    /**
     * 发布失败/异常事件
     */
    public void postError(String eventId, Throwable t) {
        bus.post(new EventMessage<>(eventId, null, t));
    }

    /**
     * 阻塞等待事件到达，超时则抛 TimeoutException
     */
    public T await(String eventId, long timeout, TimeUnit unit)
            throws InterruptedException, TimeoutException, ExecutionException {
        CompletableFuture<T> f = new CompletableFuture<>();

        // add waiter
        waiters.compute(eventId, (k, q) -> {
            if (q == null) q = new ConcurrentLinkedQueue<>();
            q.add(f);
            return q;
        });

        try {
            return f.get(timeout, unit);
        } finally {
            // 无论成功或超时或中断，都尝试从队列移除该 future，避免泄漏
            cleanupWaiter(eventId, f);
        }
    }

    /**
     * Guava EventBus 的订阅方法 —— 当事件发布时触发
     */
    @Subscribe
    @SuppressWarnings("unchecked")
    public void onEvent(EventMessage<T> ev) {
        String id = ev.eventId;
        // 删除并获取所有等待的 futures（一次性唤醒）
        Queue<CompletableFuture<T>> queue = waiters.remove(id);
        if (queue == null) return;

        // 将事件结果或异常传播给所有等待者
        CompletableFuture<T> cf;
        while ((cf = queue.poll()) != null) {
            if (ev.error != null) {
                cf.completeExceptionally(ev.error);
            } else {
                cf.complete(ev.payload);
            }
        }
    }

    private void cleanupWaiter(String eventId, CompletableFuture<T> f) {
        ConcurrentLinkedQueue<CompletableFuture<T>> q = waiters.get(eventId);
        if (q != null) {
            q.remove(f);
            if (q.isEmpty()) {
                // 若队列空了，尝试移除 map 中的 key
                waiters.remove(eventId, q);
            }
        }
    }

    /**
     * 简单事件消息载体
     */
    public static class EventMessage<P> {
        public final String eventId;
        public final P payload;
        public final Throwable error;

        public EventMessage(String eventId, P payload, Throwable error) {
            this.eventId = eventId;
            this.payload = payload;
            this.error = error;
        }
    }

    // ----------------- 简单演示 -----------------
    public static void main(String[] args) {
        EventAwaiter<String> awaiter = new EventAwaiter<>();

        ExecutorService exec = Executors.newCachedThreadPool();

        // 模拟异步任务：1s 后发布事件
        exec.submit(() -> {
            try {
                TimeUnit.SECONDS.sleep(1);
                awaiter.post("req-1", "hello from async");
                System.out.println("[async] posted event");
            } catch (InterruptedException e) {
                awaiter.postError("req-1", e);
            }
        });

        // 主线程阻塞等待结果（超时 5s）
        try {
            System.out.println("[main] waiting...");
            String r = awaiter.await("req-1", 5, TimeUnit.SECONDS);
            System.out.println("[main] got result: " + r);
        } catch (TimeoutException te) {
            System.err.println("[main] timeout");
        } catch (Exception e) {
            System.err.println("[main] error: " + e);
        } finally {
            exec.shutdownNow();
        }
    }
}
```

---

### 设计说明 & 注意点

1. **支持多等待者**：同一个 `eventId` 上允许多个调用 `await` 的线程，收到事件时全部唤醒（如果你只想唤醒一个，可以改为只 `poll()` 并完成一个 future）。
2. **超时与清理**：`await` 使用 `CompletableFuture.get(timeout, unit)`，在 `finally` 中把 future 从队列移除，防止长期未到达的超时 future 留在内存。
3. **异常传播**：如果异步任务出错，调用 `postError(...)`，等待端会收到 `ExecutionException`（`get` 的包装），可以拿到实际异常。
4. **信号先到问题**：当前实现**不支持**“先发生的信号被 later await 读到（sticky）”。如果需要 sticky 行为，可以在 `onEvent` 中将结果缓存到一个短期 TTL 的 map，后续 `await` 先检查缓存再决定是否阻塞。
5. **EventBus 的线程模型**：`EventBus.post()` 默认为同步在发布线程调用 subscriber（即 `onEvent` 在发布者线程跑）。如果你想非阻塞/异步分发，可使用 `AsyncEventBus` 并传入 `Executor`。
6. **避免阻塞关键线程**：你明确要“阻塞主线程”时要小心不要阻塞应用重要线程池（Tomcat/NIO boss/worker 等）。若在 web 环境中阻塞 HTTP 容器线程，可能会导致资源耗尽 — 我还是建议把请求切换到专用线程池或使用 async HTTP 返回（前文提到的 DeferredResult/CompletableFuture 返回等）。
7. **可扩展性**：如果需要跨进程/集群通知（例如多个服务实例之间），可以把 `post` 替换为发布到 Kafka/Redis 之类的消息中间件，订阅者在本地调用 `EventAwaiter.post(...)` 来完成本地等待者。

---

如果你愿意我可以：

* 把上面的实现打包成一个更完善的内网库，添加 sticky 模式、TTL 缓存、指标（等待者数、超时数）、以及选用 `AsyncEventBus` 的版本；或者
* 给出基于 Spring `ApplicationEventPublisher` 的同样实现（更适合 Spring Boot 项目）。

你想先要哪个扩展？



好——下面给你 **基于 LMAX Disruptor** 的实现方案与完整示例代码。思路上我给出 **推荐的实用方法（也就是把 Disruptor 当作高性能事件总线，消费端把 waiting 的 `CompletableFuture` 完成，等待线程用 `future.get(timeout)` 阻塞）**，并附带一些可选的更底层做法与注意事项。

优点：利用 Disruptor 的低延迟/低 GC/高吞吐能力做事件分发；唤醒逻辑仍用 `CompletableFuture`，直观、易清理；适合单 JVM 内高并发场景。
缺点：与 Guava 的方案相比，引用了更“底层”的框架，学习与调参成本略高。

---

# 关键思路

1. 用 Disruptor 的 `RingBuffer<Event>` 作为事件通道，生产者 `publish` 事件（包含 `eventId`、payload、error）。
2. 注册一个 `EventHandler`（消费者），当处理到某个事件时，从 `waiters` 映射中取出对应的 `CompletableFuture` 队列并 `complete` 或 `completeExceptionally`。
3. 等待者（调用方）在 `await(eventId, timeout)` 时把一个 `CompletableFuture` 放入 `waiters`，然后调用 `get(timeout)` 阻塞等待；无论成功/超时/异常都在 finally 清理注册，防止内存泄漏。

---

# Maven 依赖

```xml
<dependency>
  <groupId>com.lmax</groupId>
  <artifactId>disruptor</artifactId>
  <version>3.4.4</version>
</dependency>
```

---

# 完整示例实现（单文件可复制运行）

```java
import com.lmax.disruptor.*;
import com.lmax.disruptor.dsl.Disruptor;
import com.lmax.disruptor.dsl.ProducerType;

import java.util.Queue;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

/**
 * DisruptorEventAwaiter - 基于 LMAX Disruptor 的轻量等待器
 *
 * - 同一个 eventId 支持多个等待者（唤醒时默认唤醒全部等待者）
 * - 支持超时、异常传播、资源清理
 */
public class DisruptorEventAwaiter<T> {

    // Ring event
    public static class Event<T> {
        public String eventId;
        public T payload;
        public Throwable error;

        public void set(String eventId, T payload, Throwable error) {
            this.eventId = eventId;
            this.payload = payload;
            this.error = error;
        }

        public void clear() {
            this.eventId = null;
            this.payload = null;
            this.error = null;
        }
    }

    private final Disruptor<Event<T>> disruptor;
    private final RingBuffer<Event<T>> ringBuffer;

    // eventId -> queue of waiters
    private final ConcurrentHashMap<String, ConcurrentLinkedQueue<CompletableFuture<T>>> waiters = new ConcurrentHashMap<>();

    public DisruptorEventAwaiter(int bufferSize, ThreadFactory threadFactory, WaitStrategy waitStrategy) {
        EventFactory<Event<T>> factory = Event::new;
        this.disruptor = new Disruptor<>(
                factory,
                bufferSize,
                threadFactory,
                ProducerType.MULTI,
                waitStrategy
        );

        // 单消费者处理器：将事件分发给等待者
        EventHandler<Event<T>> handler = (ev, seq, endOfBatch) -> {
            String id = ev.eventId;
            if (id != null) {
                Queue<CompletableFuture<T>> q = waiters.remove(id);
                if (q != null) {
                    CompletableFuture<T> cf;
                    while ((cf = q.poll()) != null) {
                        if (ev.error != null) {
                            cf.completeExceptionally(ev.error);
                        } else {
                            cf.complete(ev.payload);
                        }
                    }
                }
            }
            ev.clear(); // help GC
        };

        disruptor.handleEventsWith(handler);
        this.ringBuffer = disruptor.start();
    }

    public static <T> DisruptorEventAwaiter<T> createDefault() {
        int bufferSize = 1024 * 8; // 必须是 2 的幂
        ThreadFactory tf = r -> {
            Thread t = new Thread(r, "disruptor-event-awaiter");
            t.setDaemon(true);
            return t;
        };
        WaitStrategy ws = new BlockingWaitStrategy(); // or new TimeoutBlockingWaitStrategy(1, TimeUnit.MILLISECONDS)
        return new DisruptorEventAwaiter<>(bufferSize, tf, ws);
    }

    /**
     * 发布成功事件
     */
    public void post(String eventId, T payload) {
        long seq = ringBuffer.next();
        try {
            Event<T> ev = ringBuffer.get(seq);
            ev.set(eventId, payload, null);
        } finally {
            ringBuffer.publish(seq);
        }
    }

    /**
     * 发布失败事件
     */
    public void postError(String eventId, Throwable t) {
        long seq = ringBuffer.next();
        try {
            Event<T> ev = ringBuffer.get(seq);
            ev.set(eventId, null, t);
        } finally {
            ringBuffer.publish(seq);
        }
    }

    /**
     * 阻塞等待事件到达，超时则抛 TimeoutException
     */
    public T await(String eventId, long timeout, TimeUnit unit)
            throws InterruptedException, TimeoutException, ExecutionException {
        CompletableFuture<T> f = new CompletableFuture<>();

        // add waiter
        waiters.compute(eventId, (k, q) -> {
            if (q == null) q = new ConcurrentLinkedQueue<>();
            q.add(f);
            return q;
        });

        try {
            return f.get(timeout, unit);
        } finally {
            // 无论成功或超时或中断，都尝试从队列移除该 future，避免泄漏
            cleanupWaiter(eventId, f);
        }
    }

    private void cleanupWaiter(String eventId, CompletableFuture<T> f) {
        ConcurrentLinkedQueue<CompletableFuture<T>> q = waiters.get(eventId);
        if (q != null) {
            q.remove(f);
            if (q.isEmpty()) {
                waiters.remove(eventId, q);
            }
        }
    }

    public void shutdown() {
        disruptor.shutdown();
    }

    // ----------------- demo -----------------
    public static void main(String[] args) {
        DisruptorEventAwaiter<String> awaiter = DisruptorEventAwaiter.createDefault();

        ExecutorService exec = Executors.newCachedThreadPool();

        // 模拟异步发布：1s 后发布事件
        exec.submit(() -> {
            try {
                TimeUnit.SECONDS.sleep(1);
                awaiter.post("req-1", "hello from disruptor async");
                System.out.println("[async] posted event");
            } catch (InterruptedException e) {
                awaiter.postError("req-1", e);
            }
        });

        // 主线程阻塞等待结果（超时 5s）
        try {
            System.out.println("[main] waiting...");
            String r = awaiter.await("req-1", 5, TimeUnit.SECONDS);
            System.out.println("[main] got result: " + r);
        } catch (TimeoutException te) {
            System.err.println("[main] timeout");
        } catch (Exception e) {
            System.err.println("[main] error: " + e);
        } finally {
            exec.shutdownNow();
            awaiter.shutdown();
        }
    }
}
```

---

# 可选更底层方式（不推荐，说明一下）

* **直接用 `SequenceBarrier.await(sequence)` 阻塞等待特定 ring buffer 序号**：理论上可以让调用线程自己等待某个序号变可见，但这需要你知道要等待的序号（生产者返回 seq），并且会把调用线程直接绑定到 Disruptor 的序号语义上，使用复杂且不容易管理超时/取消。通常用于消费者线程本身阻塞式处理 ring buffer，而不适用于“任意线程等待任意 eventId 的通用等待器”。
* 因此我们更建议把 Disruptor 做为分发器，处理器完成 `CompletableFuture`，等待逻辑还是用 `CompletableFuture.get(timeout)` 更清晰可控。

---

# 调优与注意点

1. **bufferSize**：必须为 2 的幂；根据 QPS/延迟选取大小。
2. **WaitStrategy**：

   * `BlockingWaitStrategy`：CPU 友好、延迟中等（适合大部分场景）。
   * `YieldingWaitStrategy` / `BusySpinWaitStrategy`：更低延迟但更耗 CPU，适合超低延迟场景。
   * 也可以试 `TimeoutBlockingWaitStrategy` 带超时唤醒策略。
3. **多实例/集群**：Disruptor 仅在单 JVM 内非常高效。如果需要跨进程/跨实例通知，仍需借助 Kafka/Redis 等中间件，把消息写到总线上，各实例再发布到本地 Disruptor。
4. **异常与 backpressure**：当生产速度远超处理速度，会填满 ring buffer；生产者会阻塞或抛异常（取决于你的发布代码是否处理）。通常确保消费者处理足够快或扩容消费者。
5. **资源清理**：`await` 超时时必须移除 future（示例已实现）。另外若使用 sticky（先到后等）需要额外缓存机制。
6. **不要在重要线程上长时间阻塞**：即便是阻塞等待实现，也要避免阻塞 Tomcat 的有限工作线程池 —— 最好把阻塞放到专用线程池。

---

# 总结建议

* 如果你需要**极高并发与低延迟**的事件分发，且是在**单 JVM**内部，使用 Disruptor + `CompletableFuture` 完成等待/唤醒是一种优秀方案（示例即为此思路）。
* 如果你只是想要一个轻量的事件总线并希望快速开发，Guava `EventBus` + `CompletableFuture` 的实现更简单，上次我给的实现可能足够。
* 如果需要 sticky / 跨实例 / 持久化，请说明场景，我可以给出扩展方案（例如结合 Redis stream / Kafka + 本地 Disruptor）。

需要的话我可以：

* 把上面代码打包成一个更完善的类库（含 sticky、TTL 缓存、指标统计、可配置 WaitStrategy），或者
* 给出**跨实例**（Kafka -> 本地 Disruptor -> await）的实现模版。你想继续哪个？
