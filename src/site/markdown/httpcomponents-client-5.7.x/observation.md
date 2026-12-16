<!--
    Licensed to the Apache Software Foundation (ASF) under one
    or more contributor license agreements.  See the NOTICE file
    distributed with this work for additional information
    regarding copyright ownership.  The ASF licenses this file
    to you under the Apache License, Version 2.0 (the
    "License"); you may not use this file except in compliance
    with the License.  You may obtain a copy of the License at

      http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing,
    software distributed under the License is distributed on an
    "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
    KIND, either express or implied.  See the License for the
    specific language governing permissions and limitations
    under the License.
-->

# Observability (Micrometer / OpenTelemetry)

Since **5.6**, HttpClient ships an **optional** module, `httpclient5-observation`, that plugs straight into
**Micrometer** (metrics + observations) and can bridge to **OpenTelemetry** (traces). The goal is simple:
give you **drop-in visibility** of latency, throughput, I/O, connection-pool health, DNS, and TLS—without
rewriting application code or coupling the core client to any monitoring stack.

What you get out of the box:

- Request latency **timers** and response **counters** for classic and async clients
- Request/response **I/O byte** counters (opt-in URI tagging to control cardinality)
- Connection pool **gauges** (leased / available / pending) for classic and async managers
- **DNS** resolution timers/counters (resolve + canonical lookups)
- **TLS** handshake timers/counters (ok / error / cancel outcomes)
- Micrometer **Observation** interceptors that you can bridge to OpenTelemetry for end-to-end traces

How it fits:

- **Opt-in by design.** Nothing changes unless you add Micrometer to the classpath and call the provided
  `enable(...)` helpers. The observation module is separate; core HttpClient has no hard dependency.
- **Classic, Async, and Caching** are all supported. For caching builders, interceptors are inserted **after**
  the caching stage so metrics reflect the effective exchange.
- **Explicit instrumentation.** `enable(...)` installs request metrics and observations.
  With `CONN_POOL` enabled, it also binds gauges to an attached pooling connection manager.
  DNS and TLS metrics require separate wrappers. You keep full control via two small configs:
    - `ObservingOptions` – choose metric groups (BASIC, IO, CONN_POOL, TLS, DNS), tag level (`LOW` for minimal,
      `EXTENDED` for richer tags), per-URI sampling, and a tag customizer hook.
    - `MetricConfig` – set the metric name prefix (`http.client` by default), SLO bucket(s), percentiles, optional
      per-URI I/O tagging, and common tags to stamp on every meter.
- **Safe by default.** Per-URI I/O tagging is **off** to avoid high cardinality. Turn it on only where you know
  it’s useful (e.g., controlled path templates).
- **Thread-safe & lightweight.** The helpers are stateless. Interceptors register meters lazily, and pool gauges
  bind once to the connection manager (no reflection).
- **Your registry, your rules.** Use any Micrometer registry (Prometheus, OTLP, Cloud vendor). If you also enable
  `ObservationRegistry` with Micrometer Tracing, you can export **spans** via `micrometer-tracing-bridge-otel`.

Typical flow:

1. Add `httpclient5-observation` and whichever Micrometer bits you actually use (all Micrometer deps can stay `optional`).
2. If you need pool gauges, attach a pooling connection manager to the builder.
3. Call `HttpClientObservationSupport.enable(...)` before you build the client
   (classic/async/caching variants provided). Include `CONN_POOL` to bind pool gauges.
4. (Optional) Wrap your DNS resolver with `MeteredDnsResolver` and your TLS strategy with `MeteredTlsStrategy`
   if you want those timing/outcome meters as well.
5. (Optional) Bridge the `ObservationRegistry` to OpenTelemetry to get client spans alongside metrics.

`enable(...)` does not wrap or replace the connection manager.
Pool gauges report the current pool state, not lease wait times or lease counts.
Since 5.7, explicit connection manager wrappers provide those lease metrics.
See [connection pool metrics](../httpcomponents-client-5.7.x/observation.md) for classic and async usage, including a generic library builder callback.

Practical notes:

- **Naming:** all meters are prefixed by `MetricConfig.prefix` (default `http.client`). Examples:
  `http.client.request` (timer), `http.client.response` (counter), `http.client.inflight{kind=classic|async}` (gauge),
  `http.client.pool.*` (gauges), `http.client.dns.*`, `http.client.tls.*`.
- **Tagging:** minimal set is `method` and `status`. `EXTENDED` adds `protocol` and `target`; DNS/TLS add `host`/`sni`.
  You can append `commonTags` globally and mutate per-request tags with a `TagCustomizer`.
- **Overhead:** the fast path short-circuits when `spanSampling` says “skip” (no timer/counter work). Publishing
  percentiles and fine-grained SLOs costs more—configure only what you need.
- **Compatibility:** works with existing client code; you instrument the **builder**, not call sites. Suitable for
  libraries: you can expose an instrumented `CloseableHttpClient`/`CloseableHttpAsyncClient` to callers without
  leaking Micrometer types into their APIs.



Nothing is enabled unless you add Micrometer and call the opt-in helpers.

> **Status:** Introduced in 5.6 (`@since 5.6`). Artifacts are optional; core modules do not depend on Micrometer/OTel.

---

## Dependency

**Maven**

```xml
<!-- Required: the optional observability module itself -->
<dependency>
  <groupId>org.apache.httpcomponents.client5</groupId>
  <artifactId>httpclient5-observation</artifactId>
  <version>${httpclient5.version}</version>
</dependency>

<!-- Optional: add only if you actually use Micrometer metrics / observations / Prometheus / tracing -->

<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-core</artifactId>
  <version>${micrometer.version}</version>
  <optional>true</optional>
</dependency>

<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-observation</artifactId>
  <version>${micrometer.version}</version>
  <optional>true</optional>
</dependency>

<!-- Choose one or more registries you use (e.g., Prometheus) -->
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>
  <version>${micrometer.version}</version>
  <optional>true</optional>
</dependency>

<!-- Optional Micrometer→OpenTelemetry bridge for tracing spans -->
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-tracing-bridge-otel</artifactId>
  <version>${micrometer.tracing.version}</version>
  <optional>true</optional>
</dependency>
```

# Connection pool metrics

The optional `httpclient5-observation` module provides Micrometer metrics for connection pools.
The connection manager wrappers in this guide require HttpClient 5.7 or later.
Use the same version for `httpclient5` and `httpclient5-observation`.

A lease is a request to obtain a connection.
A gauge reports a current value, such as the number of pending leases.
Lease timers measure the wait for a connection, not the duration of an HTTP request.

With `ObservingOptions.MetricSet.CONN_POOL` enabled, the API provides two separate forms of measurement:

| Metrics | How to enable them |
|---------|--------------------|
| `<prefix>.pool.leased`, `<prefix>.pool.available`, `<prefix>.pool.pending` gauges | Attach a pooling connection manager to the builder, then call `HttpClientObservationSupport.enable(...)`. |
| `<prefix>.pool.lease` timer and `<prefix>.pool.leases` counter | Wrap the manager with `meteredConnectionManager(...)` or `meteredAsyncConnectionManager(...)`, then attach the returned manager to the builder. |

`<prefix>` comes from `MetricConfig.prefix` and defaults to `http.client`.
The lease timer and counter have a `result` tag.
`ObservingOptions.TagLevel.EXTENDED` also adds a `target` tag with the target hostname.
Lease meters appear after lease outcomes occur, rather than when you configure the builder.

`enable(...)` does not create, wrap, or replace a connection manager.
It binds gauges to the manager that is attached when you call it.
If no manager is attached, it does not bind pool gauges.
The default manager that `build()` creates later does not receive pool instrumentation.

## Classic client

Create and configure the pool, wrap it once, and attach the returned manager before you call `enable(...)`.
Use the same registry, observation options, and metric configuration for both calls.
The following example enables request metrics, pool gauges, and lease metrics without tracing.

```java
import java.util.EnumSet;

import io.micrometer.core.instrument.simple.SimpleMeterRegistry;
import org.apache.hc.client5.http.impl.classic.HttpClients;
import org.apache.hc.client5.http.impl.io.PoolingHttpClientConnectionManagerBuilder;
import org.apache.hc.client5.http.observation.HttpClientObservationSupport;
import org.apache.hc.client5.http.observation.MetricConfig;
import org.apache.hc.client5.http.observation.ObservingOptions;

final var meters = new SimpleMeterRegistry();
final var options = ObservingOptions.builder()
        .metrics(EnumSet.of(
                ObservingOptions.MetricSet.BASIC,
                ObservingOptions.MetricSet.CONN_POOL))
        .build();
final var metricConfig = MetricConfig.DEFAULT;
final var pool = PoolingHttpClientConnectionManagerBuilder.create().build();
final var meteredManager = HttpClientObservationSupport.meteredConnectionManager(
        pool, meters, options, metricConfig);
final var builder = HttpClients.custom().setConnectionManager(meteredManager);

HttpClientObservationSupport.enable(
        builder, null, meters, options, metricConfig);
final var client = builder.build();
```

Keep the client and registry for the lifetime of the application component that owns them.
Close the client when that component stops, then close the registry if no other component uses it.
By default, the client closes its connection manager, and the wrapper forwards that close to the pool.

For an async client, use `PoolingAsyncClientConnectionManagerBuilder`, `meteredAsyncConnectionManager(...)`, and `HttpAsyncClients.custom()` in the same order.
Start the async client before you execute requests.
The same explicit wrapping and configuration order apply to caching client builders.

## Library builder callbacks

A library can expose a callback for configuring its HttpClient builder without exposing its connection manager.
In that callback, you can supply your own metered manager through `setConnectionManager(...)`.
You do not need to change HttpClient or the library to record lease metrics.

The following generic callback accepts an async builder and returns the same builder after configuration.
It uses the `meters`, `options`, and `metricConfig` from the classic example.
Use this callback instead of creating the classic client.

```java
import java.util.function.UnaryOperator;

import org.apache.hc.client5.http.impl.async.HttpAsyncClientBuilder;
import org.apache.hc.client5.http.impl.nio.PoolingAsyncClientConnectionManagerBuilder;

final UnaryOperator<HttpAsyncClientBuilder> configureHttpClient =
        clientBuilder -> {
            final var pool = PoolingAsyncClientConnectionManagerBuilder.create()
                    .build();
            final var meteredManager =
                    HttpClientObservationSupport.meteredAsyncConnectionManager(
                            pool, meters, options, metricConfig);
            clientBuilder.setConnectionManager(meteredManager);
            HttpClientObservationSupport.enable(
                    clientBuilder, null, meters, options, metricConfig);
            return clientBuilder;
        };
```

Register equivalent configuration through the library's callback API.
`UnaryOperator` describes the callback's input and output here, not a required callback type for the library.
If the library attaches a manager before it invokes the callback, this configuration replaces that manager.

Before you build the new pool, configure its required pool limits and connection timeouts.
Apply any required TLS strategy and DNS resolver to this pool.
Settings on the original manager do not transfer to the replacement.
Library callbacks that configure the original manager do not configure this replacement.
Keep other client configuration, such as authentication, in the same callback.

Do not build or start the HttpClient inside the callback.
Let the library build, start, and close its client according to its lifecycle contract.
If the library changes the connection manager after the callback, use a configuration hook that retains your metered manager.

## Configuration and ownership

Wrap a manager only once.
The helpers do not detect an existing metered wrapper, so wrapping again records each lease more than once.
If `CONN_POOL` is disabled, the helpers return the original manager without lease instrumentation.

Use a pooling manager for pool gauges.
The wrappers implement `ConnPoolControl` even when their underlying manager does not support pooling.
With a non-pooling manager, their pool statistics are zero and do not describe an actual pool.

Do not replace the manager after you call `enable(...)`.
The gauges remain bound to the manager that was attached at that time.
If you need only gauges, attach the unwrapped pool before `enable(...)` and omit the wrapper.

Wrapping does not change the builder's `setConnectionManagerShared(...)` setting.
If you share a manager across clients, set `setConnectionManagerShared(true)` and close the manager after all clients stop.
If several pools share a registry, give each pool a distinct metric prefix or common tags.
These identifiers keep each pool's gauges separate.
