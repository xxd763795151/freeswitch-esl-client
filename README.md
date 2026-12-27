# freeswitch-esl-client (esl-client 1.x)

**简体中文** | [English](README_EN.md)

[![Maven Central 1.x](https://img.shields.io/maven-central/v/io.github.xxd763795151/esl-client?filter=1.*&label=Maven%20Central%201.x)](https://central.sonatype.com/artifact/io.github.xxd763795151/esl-client)
[![Java](https://img.shields.io/badge/Java-8%2B-orange.svg)](https://www.oracle.com/java/)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![2.0.0 Recommended](https://img.shields.io/badge/New%20Projects-Use%202.0.0%20%E2%86%92-brightgreen.svg)](https://github.com/xxd763795151/esl-client)

**freeswitch-esl-client** 是一个基于 Java 与 Netty 的 [FreeSWITCH](https://freeswitch.org/) Event Socket Library（ESL）客户端库，同时支持 **Inbound（主动连接模式）** 与 **Outbound（服务端监听模式）**。

## 项目来源与版本选择建议

> [!IMPORTANT]
> **新接入项目建议直接使用 `2.0.0` 版本**：  
> 全新架构的 `2.0.0` 版本同样由本仓库维护者发布并持续迭代，仓库地址：<https://github.com/xxd763795151/esl-client>。

- **项目来源与维护定位**：  
  原上游仓库 <https://github.com/esl-client/esl-client>（最早衍生自已停止维护的 `freeswitch-contrib/dvarnes/java/esl-client`）已长久未维护。**当前仓库主要面向存量 `1.x` / Java 8 项目进行各类 Bug 修复与稳定性维护**，保留原有 `org.freeswitch.esl.client` 包名与核心 API 风格，便于老项目低成本平滑升级。
- **如何选择版本**：
  - **新项目 / 新接入**：建议直接使用 **`2.0.0`**（仓库：<https://github.com/xxd763795151/esl-client>）。
  - **存量老项目（Java 8 或已使用 `org.freeswitch.esl.client` 旧 API）**：建议使用本仓库的 **`1.0.2`** 维护版。

## 环境要求

- **JDK**：Java 8 及以上
- **核心依赖**：Netty `4.1.65.Final`、Guava、SLF4J

## 引入依赖

本仓库制品已发布至 Maven 中央仓库（`io.github.xxd763795151:esl-client`）。`1.0.1` 版本已上线中央仓库，`1.0.2` 版本稍后发布；以下依赖示例直接使用 `1.0.2`（在 `1.0.2` 同步完成前，如需立即可用可暂用 `1.0.1`）：

### Maven

```xml
<dependency>
    <groupId>io.github.xxd763795151</groupId>
    <artifactId>esl-client</artifactId>
    <version>1.0.2</version>
</dependency>
```

### Gradle

```groovy
implementation 'io.github.xxd763795151:esl-client:1.0.2'
```

## 1.x 主要修复与演进

- **`1.0.2`**（待发布）
  - 修复断线后命令永久等待、异常处理缺陷与线程池泄漏问题
  - 修复并发场景下的 ESL 命令响应错配、重连阻塞及 Outbound 握手与回调时序问题
  - 新增命令响应超时控制（默认 60 秒）、异步命令队列背压/容量保护（`EslClientConfig`）与运行态监控统计（`EslClientStats`）
  - 统一使用 UTF-8 编解码并完善 `Content-Length: 0` 及异常长度帧处理
- **`1.0.1`**（已发布至 Maven 中央仓库）
  - `Client` 新增 `terminate()` 支持强制终止连接，修复内存泄漏与断线未处理问题，完善 Maven 中央仓库发布配置

## 快速上手

```java
import org.freeswitch.esl.client.inbound.Client;
import org.freeswitch.esl.client.inbound.IEslEventListener;
import org.freeswitch.esl.client.internal.Context;
import org.freeswitch.esl.client.internal.IModEslApi.EventFormat;
import org.freeswitch.esl.client.outbound.IClientHandler;
import org.freeswitch.esl.client.outbound.SocketClient;
import org.freeswitch.esl.client.transport.event.EslEvent;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.net.InetSocketAddress;

public class FreeSwitchEventExample {

    private static final Logger logger = LoggerFactory.getLogger(FreeSwitchEventExample.class);

    public static void main(String[] args) throws Exception {
        // 1. Inbound 客户端模式：主动连接 FreeSWITCH
        Client inboundClient = new Client();
        inboundClient.addEventListener(new IEslEventListener() {
            @Override
            public void onEslEvent(Context ctx, EslEvent event) {
                logger.info("Inbound event: {}", event.getEventName());
            }

            @Override
            public void onDisconnected() {
                logger.info("Inbound client disconnected");
            }
        });
        inboundClient.connect(new InetSocketAddress("localhost", 8021), "ClueCon", 10);
        inboundClient.setEventSubscriptions(EventFormat.PLAIN, "all");

        // 2. Outbound 服务端模式：等待 FreeSWITCH 主动连入
        SocketClient outboundServer = new SocketClient(
                new InetSocketAddress("0.0.0.0", 8084),
                () -> new IClientHandler() {
                    @Override
                    public void onConnect(Context ctx, EslEvent event) {
                        logger.info("Outbound connected: {}", event.getEventHeaders());
                    }

                    @Override
                    public void onEslEvent(Context ctx, EslEvent event) {
                        logger.info("Outbound event: {}", event.getEventName());
                    }

                    @Override
                    public void onDisconnected() {
                        logger.info("Outbound connection closed");
                    }
                }
        );
        outboundServer.startAsync().awaitRunning();
    }
}
```

## 连接与回调生命周期

- **Inbound 重连与关闭**：
  - `Client` 在 `close()`、`terminate()` 或连接意外断开后均支持重新连接。
  - 在已连接状态下直接调用 `connect()` 会立即终止旧会话，不再发送 `exit`，也不等待旧会话回调结束；旧会话未完成的请求将失败，且即使新连接尝试失败，旧会话仍保持关闭状态。传入 `connect()` 的超时时间覆盖旧会话清理、TCP 建连与认证全过程。
  - 显式调用 `close()` 会发送 `exit` 并在本地关闭 Socket（即便服务端回复失败也会关闭）。`terminate()` 还可以直接取消正在进行的建连或 `close()` 流程，且不等待回复。并发调用 `connect()` 或在 `close()` 期间调用 `connect()` 将被拒绝。
- **线程模型与停机**：
  - 每个 Inbound 连接独占其 I/O 线程组，默认使用单个非守护回调线程；Outbound `SocketClient` 拥有自身 I/O 线程组，并在各接入连接之间共享默认非守护回调线程。关闭 Outbound 服务请使用 `stopAsync().awaitTerminated()` 等待停机完成。
- **事件顺序与断线通知**：
  - Inbound 监听器仅接收认证成功之后至开始关闭之前的事件（认证响应之后紧随到达的事件可能在 `connect()` 返回前就已投递），更早的事件会被丢弃。
  - 每个连接上的事件回调严格按到达顺序执行。断线时，已接收事件会先排空，随后触发 `onDisconnected()`，库内部再关闭自有执行器。每次认证成功的 Inbound 会话（包括被新连接替换的会话）都会且仅会收到一次断线通知；从未通过认证的连接尝试不会触发断线回调。新连接可以在旧连接回调收尾的同时运行；由于关闭过程不会中断回调线程，请保持回调逻辑尽快返回。
- **Outbound 握手与回调**：
  - Outbound 连接要求收到 `Reply-Text` 显式包含 `+OK` 的 `command/reply`（同时兼容原始与 URL 编码格式，如 `+OK accepted` 和 `%2BOK%0A`），握手完成前收到的事件会被丢弃。
  - 握手成功后，会在回调执行器上运行 `onConnect()`，其中可以执行同步命令（如 `Execute.answer()`）并接收 BGAPI 结果。普通事件回调会等待 `onConnect()` 正常返回后再执行，因此切勿在 `onConnect()` 内部阻塞等待后续事件回调。
  - 如果握手失败或 `onConnect()` 抛出异常，库仅关闭当前连接并跳过其排队事件，处理器仍会收到一次 `onDisconnected()`（即使 `onConnect()` 未执行或仅完成部分初始化）。
- **自定义回调执行器**：
  - 可在 `connect()` 或启动 Outbound 服务前调用 `setCallbackExecutor(executor)` 指定自定义线程池。请确保该执行器在高负载下也在独立线程上执行回调、在所有回调结束前保持可用，并由调用方自行负责其关闭。

## 命令顺序与异步容量控制

每个连接的所有写操作都通过其 Netty EventLoop 按 FIFO 顺序提交。禁止在该连接的 I/O 线程上发起阻塞式 ESL 调用，否则在发送前会直接抛出 `IllegalStateException`。公开异步接口返回的 `CompletableFuture` 会在同一类加载器下由 Inbound 与 Outbound 共享的独立成功/失败线程池中完成，`setCallbackExecutor()` 仅控制事件监听器线程，两者相互独立。

未做配置时将采用以下默认值。如需调整，请在首次调用 `Client.connect()` 或 `SocketClient.startAsync()` 之前调用一次 `org.freeswitch.esl.client.EslClientConfig.configure`。所有参数必须为正数，且单连接上限不能超过全局上限；初始化完成后再次配置将抛出 `IllegalStateException`：

```java
EslClientConfig.configure(config -> {
    config.setFutureSuccessThreads(8);
    config.setFutureFailureThreads(4);
    config.setFutureThreadKeepAliveSeconds(60);
    config.setMaxPendingAsyncRequests(4096);
    config.setMaxPendingAsyncRequestsPerConnection(1024);
});
```

- **背压与容量保护**：在命令发送前预占容量槽位；达到上限时会直接返回一个以 `EslClientOverloadedException` 失败的 Future，此时命令并未发送且连接保持打开，可在健康检查中将其视为本地背压信号。同步命令与内部握手不受此异步限流影响。
- **槽位生命周期**：请求在排队、等待响应或后台任务（BGAPI）以及完成 Future（含同步延续回调）期间持续占用槽位。写入前取消会直接跳过发送；写入后必须等待对应响应消费完毕或连接关闭才会释放。取消已被 FreeSWITCH 确认的 BGAPI 任务仅在本地释放槽位，不会中止 FreeSWITCH 服务端正在执行的任务。
- **工作线程特性**：异步完成线程池按需启动且为非守护线程，可能在空闲超时前延迟 JVM 退出。各线程池队列容量等于全局异步请求上限；阻塞池内全部工作线程会延迟后续完成回调，耗时延续处理请使用带有自定义执行器的异步阶段（如 `thenApplyAsync`）。
- **运行态指标**：可通过 `EslClientConfig.stats()` 查看全局计数，通过 `Client.getAsyncStats()` 与 `Context.getAsyncStats()` 查看单连接统计快照（包含待处理请求数、拒绝次数、最老已确认任务耗时毫秒数、共享线程池活跃度及队列大小）。容量与队列使用率达到 80% 时会输出限频告警日志。

## ESL 消息编码

- Inbound 与 Outbound 连接均固定使用 **UTF-8** 编解码命令、消息头与消息体，不受 JVM 默认字符集影响；非法 UTF-8 字节序列将替换为 `U+FFFD`。消息头限制与 `Content-Length` 均按字节计算。
- `Content-Length: 0` 的响应会在消息头结束时立即交付，保留长度头并返回空消息体列表。格式错误、负数或溢出的长度头会导致关闭受影响的连接，并以协议错误使待处理命令失败。

## 命令响应超时

- Inbound `Client` 与 Outbound `SocketClient` 默认采用 **60 秒** 的命令响应超时。可在连接创建前调用 `setCommandTimeoutSeconds(120)` 修改超时，或调用 `setCommandTimeoutSeconds(0)` 关闭超时（不允许负数）。
- 计时自命令提交时开始，覆盖普通 API 调用、事件订阅、`sendmsg`、`exit` 以及 BGAPI 的初始确认响应。FreeSWITCH 确认 BGAPI 任务后，该任务会继续等待 `BACKGROUND_JOB` 事件直至完成或断线。Inbound TCP 建连与认证依然使用 `connect()` 传入的超时时间。
- ESL 协议按顺序匹配普通命令响应：一旦发生超时或写失败，库会关闭该连接并使该连接上所有待处理请求失败，防止延迟到达的响应错配到其他命令。同步调用会通过 Guava 的非受检包装抛出异常，异步调用则以异常完成。本库不会自动重试命令，超时操作可能已在服务端执行，重试前请先核实服务端状态。

## Authors

以下为原上游仓库（[esl-client/esl-client](https://github.com/esl-client/esl-client)）的原始作者：

- [Dan Cunningham](mailto:dan.cunningham@readytalk.com)
- [Dave Rusek](mailto:dave.rusek@readytalk.com)
- [David Varnes](mailto:david.varnes@gmail.com) (original author)
- [Tobias Bieniek](https://github.com/Turbo87)

## License

**esl-client** is licensed under the [Apache License, version 2](LICENSE).
