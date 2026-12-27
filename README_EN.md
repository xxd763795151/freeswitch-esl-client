# freeswitch-esl-client (esl-client 1.x)

[简体中文](README.md) | **English**

[![Maven Central 1.x](https://img.shields.io/maven-central/v/io.github.xxd763795151/esl-client?filter=1.*&label=Maven%20Central%201.x)](https://central.sonatype.com/artifact/io.github.xxd763795151/esl-client)
[![Java](https://img.shields.io/badge/Java-8%2B-orange.svg)](https://www.oracle.com/java/)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![2.0.0 Recommended](https://img.shields.io/badge/New%20Projects-Use%202.0.0%20%E2%86%92-brightgreen.svg)](https://github.com/xxd763795151/esl-client)

**freeswitch-esl-client** is a Netty-based Java Event Socket Library (ESL) client for [FreeSWITCH](https://freeswitch.org/), supporting both **Inbound** and **Outbound** modes.

## Project Origin & Version Recommendation

> [!IMPORTANT]
> **For new projects, version `2.0.0` is strongly recommended**:  
> Version `2.0.0` is also published and maintained by the same maintainer at <https://github.com/xxd763795151/esl-client>.

- **Origin & Maintenance Scope**:  
  The upstream repository <https://github.com/esl-client/esl-client> (originally forked from the unmaintained `freeswitch-contrib/dvarnes/java/esl-client`) has been unmaintained for a long time. **This repository focuses on bug fixes and stability maintenance for the `1.x` line**, keeping the `org.freeswitch.esl.client` package and core API compatible for existing Java 8 projects.
- **Which Version Should I Use?**
  - **New projects**: Use **`2.0.0`** directly at <https://github.com/xxd763795151/esl-client>.
  - **Existing `1.x` / Java 8 projects**: Use **`1.0.2`** from this repository for low-friction bugfix upgrades.

## Requirements

- **JDK**: Java 8+
- **Core Dependencies**: Netty `4.1.65.Final`, Guava, SLF4J

## Installation

Artifacts are published to Maven Central under `io.github.xxd763795151:esl-client`. Version `1.0.1` is already available on Maven Central and `1.0.2` will be published shortly (you can configure `1.0.2` directly, or use `1.0.1` temporarily before `1.0.2` finishes syncing):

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

## Key 1.x Fixes & Highlights

- **`1.0.2`** (upcoming release)
  - Fixed indefinite command hangs after disconnect, exception handling gaps, and thread-pool leaks
  - Fixed concurrent command/reply mismatches, reconnect blocking, and outbound handshake/callback ordering issues
  - Added command reply timeouts (60s default), async capacity & backpressure controls (`EslClientConfig`), and runtime metrics (`EslClientStats`)
  - Standardized UTF-8 encoding/decoding and hardened `Content-Length: 0` / malformed frame handling
- **`1.0.1`** (published on Maven Central)
  - Added `Client.terminate()`, fixed memory leak and unhandled disconnect issues, and configured Maven Central publishing

## Quick Start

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
        // 1. Inbound client: actively connects to FreeSWITCH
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

        // 2. Outbound server: listens for incoming connections from FreeSWITCH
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

## Connection and callback lifecycle

An inbound `Client` can reconnect after `close()`, `terminate()`, or a lost
connection. Calling `connect()` on an active client terminates the old session
without sending `exit` or waiting for its callbacks. Pending requests fail and
the old session stays closed even if the new attempt fails. The timeout passed
to `connect()` covers retiring the old session, TCP setup and authentication.

Explicit `close()` sends `exit` and closes the socket locally even if the reply
fails. `terminate()` also cancels a connection attempt or an in-progress `close()`
without waiting for a reply. Concurrent calls to `connect()` and attempts to
connect during `close()` are rejected.

Each inbound connection owns its I/O group and, by default, a single
non-daemon callback thread. The outbound `SocketClient` owns its groups and
shares a default non-daemon callback thread across accepted connections.
Use `stopAsync().awaitTerminated()` to wait for service shutdown.

Inbound listeners receive events only from successful authentication until
closing begins. An event following the authentication reply can reach a
listener before `connect()` returns. Earlier events are discarded.

Event callbacks run in order per connection. On disconnect, accepted events
drain before `onDisconnected()` and the library shuts down its own executors.
Each authenticated inbound session issues one disconnect notification, including
when replaced. An attempt that never authenticated has no disconnect callback.
A new connection can run while the previous connection's callbacks finish.
Callbacks should return promptly because shutdown does not interrupt them.

Outbound connections require a `command/reply` with an explicit `+OK` in
`Reply-Text`. The handshake accepts plain and URL-encoded values, including
`+OK accepted` and `%2BOK%0A`. Events before the reply are discarded.

After a successful handshake, `onConnect()` runs on the callback executor.
It can issue synchronous commands such as `Execute.answer()` and receive
BGAPI results. Event callbacks wait for `onConnect()` to return normally,
so avoid waiting for an event callback inside it.

If the handshake fails or `onConnect()` throws, the library closes only that
connection and skips its queued events. The handler receives `onDisconnected()`
once, even if `onConnect()` never ran or initialized only part of the call.

To supply your own executor, call `setCallbackExecutor(executor)` before
`connect()` or before starting the outbound service. Use an executor that
runs callbacks on separate threads, including under load. Keep it available
until callbacks finish. The caller is responsible for shutting it down.

## Command ordering and asynchronous capacity

Each connection submits all writes through its Netty event loop in FIFO order.
A blocking ESL call on that connection's I/O thread throws `IllegalStateException`
before sending. Public asynchronous futures complete on separate success and
failure pools shared by inbound and outbound connections in this class loader.
`setCallbackExecutor()` controls event listeners independently.

The defaults below apply without configuration. To change them, call
`org.freeswitch.esl.client.EslClientConfig.configure` once, before the first
`Client.connect()` or `SocketClient.startAsync()`. All values must be positive,
and the per-connection limit cannot exceed the global limit. Configuration
after initialization throws `IllegalStateException`.

```java
EslClientConfig.configure(config -> {
    config.setFutureSuccessThreads(8);
    config.setFutureFailureThreads(4);
    config.setFutureThreadKeepAliveSeconds(60);
    config.setMaxPendingAsyncRequests(4096);
    config.setMaxPendingAsyncRequestsPerConnection(1024);
});
```

Capacity is reserved before sending. A full limit returns a future already
failed with `EslClientOverloadedException`. The command was never sent and
the connection stays open. Treat this as local backpressure in health checks.
Synchronous commands and internal handshakes remain available.

A request holds its slot while queued, waiting for a reply or background job,
and while the library completes the future, including inline continuations.
Cancellation before writing skips the command. After a write its reply slot
must be consumed or the connection closed. Cancelling an acknowledged job
releases the slot locally and does not stop the job on FreeSWITCH.

Workers start on demand and are non-daemon threads. They can delay JVM
exit until the idle timeout elapses. Each pool's queue can hold the global
request limit. Blocking all workers in a pool delays further completions.
For slow continuations, use an async stage with your own executor.

`EslClientConfig.stats()` reports global counts. `Client.getAsyncStats()`
and `Context.getAsyncStats()` report connection counts. Snapshots include
pending requests, rejections, the age of the oldest acknowledged job in
milliseconds, and shared pool activity and queue sizes. Capacity and queue
warnings start at 80% and are rate limited.

## ESL message encoding

Inbound and outbound connections use UTF-8 for commands, headers and message
bodies regardless of the JVM default charset. Invalid UTF-8 sequences in text
are replaced with U+FFFD. Header limits and `Content-Length` count bytes.

A reply with `Content-Length: 0` is delivered as soon as its headers end.
The length header remains available and an empty body yields an empty list.
A malformed, negative or overflowing length closes the affected connection
and fails pending commands with a protocol error.

## Command reply timeout

Inbound `Client` and outbound `SocketClient` use a **60 second** command
reply timeout by default. Call `setCommandTimeoutSeconds(120)` to change it
or `setCommandTimeoutSeconds(0)` to disable it. Negative values are invalid.
Each connection takes its setting when it is created.

The timer starts when a command is submitted. It covers API calls, subscriptions,
`sendmsg`, `exit`, and the initial BGAPI reply. After FreeSWITCH acknowledges a
BGAPI job, the job waits for its `BACKGROUND_JOB` event until completion or
disconnect. Inbound TCP connection and authentication still use the timeout
passed to `connect`.

ESL matches ordinary replies in order. A timeout or write failure closes that
connection and fails its pending requests so that a late reply cannot be
assigned to another command. Synchronous calls report the failure through
Guava's unchecked wrapper. Asynchronous calls complete exceptionally. The
library does not replay commands. A timed-out operation may have run on the
server, so check its outcome before retrying.

## Authors

Original authors of the upstream repository ([esl-client/esl-client](https://github.com/esl-client/esl-client)):

- [Dan Cunningham](mailto:dan.cunningham@readytalk.com)
- [Dave Rusek](mailto:dave.rusek@readytalk.com)
- [David Varnes](mailto:david.varnes@gmail.com) (original author)
- [Tobias Bieniek](https://github.com/Turbo87)

## License

**esl-client** is licensed under the [Apache License, version 2](LICENSE).
