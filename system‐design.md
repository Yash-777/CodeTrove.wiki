Below is a standalone Markdown file for `java/spring/system-design/microservices.md`. I can’t provide reliable navigation-file changes without the repository’s current navigation structure and `.agent.md` rules.

````md
# Microservices System Design with Java and Spring

## 1. Reference architecture

```text
Clients
   │
   ▼
CDN / WAF / external load balancer
   │
   ▼
API Gateway ───────────────► Identity provider
   │                           (OAuth2 / OIDC)
   ├──► Catalog Service ───► Catalog DB
   ├──► Order Service ─────► Order DB
   └──► Payment Service ───► Payment DB
             │
             ▼
         Kafka topics
             │
             ├──► Inventory Service ──► Inventory DB
             └──► Notification Service

Shared infrastructure:
- Service discovery or platform-native DNS
- Centralized configuration and secrets management
- Metrics, logs, traces, and alerting
- CI/CD and container orchestration
```

Each service owns a business capability and its data. A service should not modify another service’s database directly. Cross-service operations use APIs or events.

### Typical Spring stack

| Concern | Common choice |
|---|---|
| HTTP APIs | Spring Boot, Spring MVC or WebFlux |
| Gateway | Spring Cloud Gateway |
| Security | Spring Security, OAuth2 Resource Server |
| Service discovery | Eureka, or Kubernetes Services/DNS |
| Client-side load balancing | Spring Cloud LoadBalancer |
| Resilience | Resilience4j |
| Messaging | Spring for Apache Kafka |
| Persistence | Spring Data JPA/JDBC, database migrations |
| Configuration | Spring Cloud Config |
| Secrets | HashiCorp Vault, cloud secret manager |
| Observability | Micrometer, OpenTelemetry, Prometheus, tracing backend |
| Testing | JUnit, Testcontainers, WireMock, contract tests |

Choose components according to the deployment environment. For example, Kubernetes DNS may remove the need for Eureka.

---

## 2. Service boundaries and API design

Define boundaries around business capabilities, not technical layers. An `Order Service` should own order state and rules; it should not merely wrap a shared database table.

### HTTP API guidelines

- Use resource-oriented paths: `/api/v1/orders/{orderId}`.
- Use appropriate status codes: `201` for creation, `202` for accepted asynchronous work, `409` for conflicts.
- Validate requests at the boundary.
- Paginate large collections.
- Define timeouts and payload-size limits.
- Version APIs when introducing incompatible changes.
- Use an `Idempotency-Key` for operations that clients may retry, especially payment or order creation.
- Publish an OpenAPI specification and test backward compatibility.

An idempotency key must be stored with the operation’s outcome. Simply accepting the header does not make the operation idempotent.

---

## 3. API gateway, routing, and load balancing

An API gateway is the external entry point. It can perform:

- Path-based routing and path rewriting.
- Authentication and authorization checks.
- Rate limiting and request-size limits.
- CORS handling.
- TLS termination, depending on the deployment.
- Request correlation and observability.
- Canary or weighted routing.

Keep business rules in the owning service, not in gateway filters.

### Spring Cloud Gateway path routing

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: lb://ORDER-SERVICE
          predicates:
            - Path=/api/v1/orders/**
          filters:
            - StripPrefix=2
```

Here `lb://ORDER-SERVICE` asks Spring Cloud LoadBalancer to select a discovered instance. Verify `StripPrefix` against the controller’s actual paths; an incorrect rewrite commonly causes `404` responses.

### Load-balancing layers

- **External load balancer:** Distributes traffic across gateway instances.
- **Gateway/client-side load balancing:** Distributes calls across service instances.
- **Platform load balancing:** Kubernetes Services or a service mesh may perform this role.

Readiness probes should prevent traffic reaching instances that cannot serve requests. Liveness probes should detect instances that need restarting; they should not fail merely because a temporary dependency is unavailable.

---

## 4. Eureka client and server

Eureka is a service registry. Service instances register themselves, send heartbeats, and discover other services.

```text
Order Service ──register/heartbeat──► Eureka Server
Gateway ────────discover───────────► Eureka Server
Gateway ────────request────────────► Order Service instance
```

Example Eureka client configuration:

```yaml
spring:
  application:
    name: order-service

eureka:
  client:
    service-url:
      defaultZone: http://eureka:8761/eureka/
```

Run the registry redundantly in production. Discovery information can become temporarily stale, so callers still need timeouts and resilience controls. In Kubernetes, evaluate whether built-in service discovery is sufficient before introducing Eureka.

---

## 5. Synchronous and asynchronous communication

### Synchronous: HTTP or gRPC

Use when the caller needs a response immediately, such as fetching product details before rendering a page.

Advantages:

- Straightforward request/response semantics.
- Immediate success or failure signal.

Costs:

- The caller depends on the callee’s availability and latency.
- Long call chains amplify failures and consume threads or connections.

Design rules:

1. Set connection and response timeouts.
2. Bound concurrency.
3. Retry only when safe; use exponential backoff and jitter.
4. Propagate deadlines so downstream work does not outlive the original request.
5. Avoid deeply nested synchronous call chains.

### Asynchronous: Kafka or another broker

Use for events, background work, and workflows that can tolerate eventual consistency.

Advantages:

- Decouples producer and consumer availability.
- Supports independent scaling and replay.

Costs:

- Adds delivery, ordering, duplication, and operational complexity.
- Acknowledging an HTTP request does not mean downstream work has completed.

A useful API pattern is to return `202 Accepted` with an operation ID, then expose an endpoint for checking progress.

---

## 6. Timeouts, retries, circuit breakers, and bulkheads

Resilience mechanisms solve different problems:

| Mechanism | Purpose |
|---|---|
| Timeout | Stop waiting indefinitely |
| Retry | Recover from a transient failure |
| Circuit breaker | Avoid repeatedly calling a failing dependency |
| Bulkhead | Limit resources consumed by one dependency |
| Rate limiter | Protect a service from excessive request volume |
| Fallback | Provide a deliberately degraded response |

With Resilience4j, a circuit breaker transitions between **closed**, **open**, and **half-open**. Opening the circuit fails calls quickly; half-open permits limited trial calls.

```java
@CircuitBreaker(name = "inventory", fallbackMethod = "inventoryFallback")
@TimeLimiter(name = "inventory")
public CompletableFuture<Availability> availability(String sku) {
    return CompletableFuture.supplyAsync(() -> inventoryClient.get(sku));
}

private CompletableFuture<Availability> inventoryFallback(
        String sku, Throwable cause) {
    return CompletableFuture.completedFuture(Availability.UNKNOWN);
}
```

This is illustrative: use a configured, bounded executor rather than relying on an unbounded or shared executor for production blocking work.

**Important interactions:**

- Do not retry non-idempotent operations unless they have an idempotency mechanism.
- Keep retry counts low; retries can multiply load during an outage.
- Place a timeout around each remote call and consider an overall request deadline.
- Do not silently turn payment failures into successful fallbacks.
- Monitor breaker state, rejected calls, and fallback usage.

---

## 7. Rate limiting

Rate limiting protects services and enforces quotas.

Common algorithms:

- **Token bucket:** Permits bursts up to a configured capacity while refilling over time.
- **Leaky bucket:** Smooths requests to a steadier rate.
- **Fixed window:** Simple, but allows bursts at window boundaries.
- **Sliding window:** More accurate across boundaries, generally more expensive.

Choose a limit key deliberately: user ID, API key, tenant ID, or IP address. IP-only limits can unfairly affect users behind a shared proxy.

In a multi-instance gateway, counters generally need shared storage or a dedicated rate-limiting system. Return `429 Too Many Requests`; provide `Retry-After` when a meaningful retry time is known. Rate limiting at the gateway does not replace concurrency limits inside a service.

---

## 8. Kafka concepts and Spring integration

Kafka stores records in **topics**, which are divided into **partitions**. Within one partition, records have an ordered offset.

- Use a stable key, such as `orderId`, when events for one aggregate must be ordered.
- Instances in a consumer group share partitions.
- Different consumer groups can consume the same topic independently.
- Partition count limits maximum parallelism within one consumer group.
- Plan retention, replay, schema evolution, and dead-letter handling.

### Delivery semantics

Consumers must generally tolerate duplicates. An *at-least-once* processing design can redeliver a record after a crash. Kafka producer idempotence and Kafka transactions do not, by themselves, make a database update plus Kafka publish an atomic operation.

### Transactional outbox

To avoid committing a database change while losing its event:

1. In one database transaction, save the business change and an outbox row.
2. A publisher or change-data-capture process publishes the outbox row to Kafka.
3. Mark or track the row as published.
4. Make consumers idempotent.

```text
Order DB transaction:
  INSERT order
  INSERT outbox_event(order_id, event_id, payload)
  COMMIT

Outbox publisher:
  read event → publish to Kafka → record progress
```

The publisher may send an event more than once after a failure. Consumers should deduplicate using an event ID or make updates naturally idempotent.

### Consumer practices

- Commit offsets only after the chosen processing boundary succeeds.
- Separate transient failures from invalid messages.
- Use bounded retries and a dead-letter topic for records requiring investigation.
- Monitor consumer lag.
- Define schema compatibility rules, for example with Avro or Protobuf and a schema registry.
- Avoid putting secrets or unnecessary personal data in events.

---

## 9. Distributed transactions and sagas

A single `@Transactional` method normally governs one local transaction. It does **not** make HTTP calls or independent service databases part of that transaction.

For a business process spanning services, use a **saga**: a sequence of local transactions with compensating actions where appropriate.

### Choreography

Services react to events without a central coordinator:

```text
OrderCreated
    └──► Inventory reserves stock
              └──► InventoryReserved
                        └──► Payment charges customer
                                  └──► PaymentSucceeded
                                            └──► Order confirmed
```

If payment fails, a `PaymentFailed` event can cause inventory release and order cancellation.

Choreography suits smaller workflows but can become difficult to understand when many services respond to the same events.

### Orchestration

A coordinator explicitly directs each step and records workflow state. This improves visibility for complex processes but introduces a coordinator that must be operated reliably.

### Compensation is not rollback

Refunding a payment is a new business action, not a reversal of history. Design for:

- Idempotent forward and compensating actions.
- Missing, duplicate, and out-of-order messages.
- Timeouts and reconciliation jobs.
- An explicit state machine and audit trail.

---

## 10. Spring Data and database ownership

Use Spring Data JPA for suitable relational domain models; consider Spring Data JDBC or direct SQL when explicit query behavior is preferable.

```java
public interface OrderRepository extends JpaRepository<Order, UUID> {
    Page<Order> findByCustomerId(UUID customerId, Pageable pageable);
}
```

### Persistence practices

- Give each service ownership of its schema and migrations.
- Define indexes based on real queries.
- Use pagination for large result sets.
- Watch for JPA N+1 queries and unintended eager loading.
- Keep database transactions short; avoid remote calls inside them.
- Use optimistic locking for conflicting updates:

```java
@Version
private long version;
```

- Use Flyway or Liquibase for versioned schema changes.
- Prefer backward-compatible migrations during rolling deployments.

For cross-service queries, consider an API composition layer or a purpose-built read model. Do not create a shared database that bypasses service ownership merely to simplify joins.

---

## 11. Servlet request flow, filters, and exception handling

For a Spring MVC application, the simplified request path is:

```text
HTTP request
  → servlet container
  → servlet filters
  → Spring Security filter chain
  → DispatcherServlet
  → handler mapping
  → controller
  → service
  → repository
  → response/exception resolvers
```

`DispatcherServlet` is Spring MVC’s front controller. It selects a handler, invokes it, and coordinates response rendering.

### Filters versus interceptors

- **Servlet filter:** Runs at the servlet boundary; suitable for correlation IDs, wrapping requests, and security infrastructure.
- **Spring MVC interceptor:** Runs around matched MVC handlers; useful for handler-specific cross-cutting behavior.
- **Controller advice:** Converts controller-layer exceptions into consistent API responses.

Do not read a request body in a filter without correctly buffering or wrapping it for downstream consumers.

### Global exceptions

```java
@RestControllerAdvice
class GlobalExceptionHandler {

    @ExceptionHandler(OrderNotFoundException.class)
    ResponseEntity<ProblemDetail> notFound(OrderNotFoundException ex) {
        ProblemDetail problem = ProblemDetail.forStatus(404);
        problem.setTitle("Order not found");
        problem.setDetail(ex.getMessage());
        return ResponseEntity.status(404).body(problem);
    }
}
```

Use stable error codes, avoid exposing stack traces or secrets, and include a correlation identifier where useful. Handle validation errors and unexpected failures separately.

---

## 12. CORS and security

**CORS** is a browser policy controlling whether frontend JavaScript may read cross-origin responses. It is not an authentication mechanism and does not protect an API from non-browser clients.

Configure exact allowed origins, methods, and headers where possible. A browser preflight request uses `OPTIONS`; gateway and service security rules must allow it to complete appropriately. Do not combine wildcard origins with credentialed browser requests.

Other security requirements include:

- TLS for external and appropriate internal traffic.
- OAuth2/OIDC for user identity; validate token issuer, audience, expiry, and signatures.
- Service-to-service authentication, potentially using mTLS or workload identity.
- Authorization at the service that owns the resource.
- Least-privilege database and broker credentials.
- Input validation and dependency scanning.
- No secrets in source control, logs, or trace attributes.

The gateway can reject obviously unauthorized traffic, but downstream services must not assume that gateway routing alone proves authorization.

---

## 13. Configuration Server and Vault

**Spring Cloud Config Server** centralizes non-secret application configuration, often backed by Git. Applications may obtain configuration at startup and, with additional mechanisms, refresh selected values.

**Vault** stores secrets such as database credentials and API tokens. Prefer short-lived or dynamically issued credentials where feasible.

```text
Configuration Server → feature flags, service settings, timeouts
Vault                → passwords, tokens, signing material
Environment/platform → bootstrap identity and endpoint information
```

Protect bootstrap credentials carefully: an application needs a trusted way to authenticate to Vault before retrieving secrets. Define behavior when Config Server or Vault is unavailable, including startup policy, caching, rotation, and recovery.

Do not put secrets into a Git-backed configuration repository just because it is private.

---

## 14. Logs, trace IDs, span IDs, and metrics

### Distributed tracing

- A **trace ID** identifies one end-to-end operation.
- A **span ID** identifies one timed operation within that trace.
- A parent/child relationship connects spans across service calls.

Propagate trace context over HTTP and messaging, commonly using W3C Trace Context. Spring Boot observability integrations can connect Micrometer tracing to an OpenTelemetry-compatible backend.

```text
Trace: checkout request
  ├── Gateway span
  ├── Order Service span
  │     └── Order DB span
  └── Payment Service span
        └── Payment provider HTTP span
```

For Kafka, propagate tracing headers when publishing and consuming records. An asynchronous consumer may start work later; model the relationship accurately rather than assuming it is part of the original HTTP request’s latency.

### Structured logging

Prefer JSON logs with consistent fields:

```json
{
  "level": "ERROR",
  "service": "order-service",
  "traceId": "4f2c...",
  "spanId": "8a91...",
  "orderId": "123",
  "message": "Payment authorization failed"
}
```

Never log access tokens, passwords, full payment details, or unnecessary personal information.

### Metrics and alerting

Track the RED signals for services:

- **Rate:** Requests or messages per second.
- **Errors:** Failed requests, processing failures, dead-letter volume.
- **Duration:** Latency distributions, especially p95 and p99.

Also monitor saturation: thread pools, database connections, Kafka lag, CPU, and memory. Define service-level objectives (SLOs) and alert on user-impacting symptoms rather than every isolated exception.

---

## 15. Consistency, caching, and failure scenarios

### Consistency

Independent service databases imply eventual consistency for many workflows. Make intermediate states visible: `PENDING_PAYMENT` is more honest than reporting `CONFIRMED` before payment succeeds.

### Caching

Use caches for read-heavy data when staleness is acceptable. Define:

- Cache keys and tenant isolation.
- Expiration policy.
- Invalidation strategy.
- Behavior during cache outages.
- Protection against cache stampedes.

Do not use a cache as the sole source of truth for critical transactional state unless the design explicitly supports it.

### Questions to answer before launch

- What if a service responds after the caller times out?
- What if Kafka publishes an event twice?
- What if a consumer is offline for several days?
- What if a compensation action fails?
- What happens when Vault, Eureka, or Config Server is unavailable?
- Can one tenant exhaust a shared thread pool?
- How is a partially completed workflow reconciled?

---

## 16. Testing and delivery

Use multiple test levels:

1. **Unit tests:** Domain rules and state transitions.
2. **Slice/integration tests:** Controllers, persistence, and Kafka integration.
3. **Contract tests:** Compatibility between API or event producers and consumers.
4. **End-to-end tests:** A small number of critical workflows.
5. **Failure tests:** Timeouts, retries, duplicate messages, and unavailable dependencies.
6. **Load tests:** Throughput, tail latency, and saturation limits.

Testcontainers can provide real database and Kafka dependencies in integration tests. Use controlled test data and verify that asynchronous assertions wait for eventual outcomes without fixed sleeps.

For deployment, use rolling or canary releases, readiness probes, backward-compatible database and event changes, and a rollback plan. Scale based on the actual bottleneck: HTTP concurrency, database capacity, or Kafka partition count.

---

## 17. Design checklist

- [ ] Each service has a clear business owner and owns its data.
- [ ] APIs and events have compatibility and versioning rules.
- [ ] Remote calls have timeouts and bounded concurrency.
- [ ] Retries are limited and safe for the operation.
- [ ] Critical writes use an idempotency strategy.
- [ ] Database changes and outgoing events use an outbox or equivalent design.
- [ ] Kafka consumers tolerate duplicate delivery.
- [ ] Sagas define failure states, compensation, and reconciliation.
- [ ] Gateway routing, authentication, authorization, and CORS are tested.
- [ ] Secrets are managed separately from ordinary configuration.
- [ ] Logs, traces, and metrics can follow a request across services.
- [ ] Failure modes are documented and exercised before production.
````

----

Copy this file to `docs/system-design/spring-microservices-advanced.md` - `Spring Boot 3.3+ / Spring Cloud 2023.x` compatible.

````md
# Java + Spring Microservices - Advanced System Design

> End-to-end reference for Production-Grade Microservices: Gateway, Discovery, Resilience, Messaging, Observability & Data.

### Tech Stack
`Java 21 | Spring Boot 3 | Spring Cloud Gateway | Eureka | Resilience4j | Kafka | Spring Data JPA | Micrometer Tracing | Vault | Config Server | Redis | Docker/K8s`

---

## Table of Contents
1. [Architecture Overview](#1-architecture-overview)
2. [Request Lifecycle - DispatcherServlet](#2-request-lifecycle--dispatcherservlet)
3. [Service Discovery - Eureka Client/Server](#3-service-discovery--eureka-clientserver)
4. [API Gateway - Routing, Filters & Cross-Cutting](#4-api-gateway--routing-filters--cross-cutting)
5. [Load Balancing](#5-load-balancing)
6. [Rate Limiting](#6-rate-limiting)
7. [Sync vs Async Communication](#7-sync-vs-async-communication)
8. [Apache Kafka - Event Driven Architecture](#8-apache-kafka---event-driven-architecture)
9. [Distributed Transactions - Saga Choreography vs Orchestration](#9-distributed-transactions--saga)
10. [Circuit Breaker, Retry, Bulkhead](#10-circuit-breaker-retry-bulkhead)
11. [Spring Data](#11-spring-data)
12. [Filters, Interceptors & CORS](#12-filters-interceptors--cors)
13. [Global Exception Handling](#13-global-exception-handling)
14. [Centralized Config & Vault](#14-centralized-config--vault)
15. [Observability - Logs, TraceId, SpanId](#15-observability--logs-traceid-spanid)
16. [Security Checklist](#16-security-checklist)
17. [Production Ready Checklist](#17-production-ready-checklist)

---

### 1. Architecture Overview

```mermaid
graph LR
    Client --> CDN --> LB[ALB / Nginx]
    LB --> Gateway[Spring Cloud Gateway]
    Gateway -->|Route Predicate| MS1[Service A]
    Gateway --> MS2[Service B]
    Gateway --> MS3[Service C]
    MS1 <--> Eureka[Eureka Server]
    MS2 <--> Eureka
    MS3 <--> Eureka
    MS1 <--> Config[Config Server + Vault]
    MS1 --> Redis[Redis - RateLimit/Cache]
    MS1 --> Kafka[Kafka Cluster]
    MS2 --> Kafka
    MS3 --> DB[(Postgres per Service)]
    Gateway --> Zipkin[OTEL / Zipkin / ELK]
```

**Golden Rules:**
1. **Database per Service** - No shared DB.
2. **Smart endpoints, dumb pipes** - Gateway handles cross-cutting, not business logic.
3. **Fail Fast & Isolate** - Circuit breaker + Bulkhead on every remote call.
4. **Eventual Consistency** - Prefer SAGA over 2PC/XA.

---

### 2. Request Lifecycle — DispatcherServlet

`DispatcherServlet` is the Front Controller. `Tomcat -> DispatcherServlet -> HandlerMapping -> Controller -> Service -> Repo`

**Flow:**
1. `HttpServletRequest` hits `DispatcherServlet` (auto-configured in `DispatcherServletAutoConfiguration`).
2. `HandlerMapping` finds `@Controller` method for `Path + HTTP Method`.
3. `HandlerAdapter` executes method. `HttpMessageConverter (Jackson)` deserializes JSON.
4. `HandlerInterceptor` preHandle/postHandle runs.
5. Controller returns `ResponseEntity` -> `ViewResolver` / `MessageConverter` serializes.
6. `FilterChain (OncePerRequestFilter)` runs BEFORE servlet. Use for Auth/MDC.

> **Filter vs Interceptor vs AOP:** Filter (Servlet Layer, no Spring context) > Interceptor (Spring MVC, has ModelAndView) > AOP (Method level).

---

### 3. Service Discovery — Eureka Client/Server

**Eureka Server (Registry):** Holds `serviceId -> [host:port]` map. AP system (availability over consistency).

```yaml
# eureka-server application.yml
server:
  port: 8761
eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
```

```yaml
# eureka-client [Order-Service]
spring:
  application:
    name: order-service
eureka:
  client:
    service-url:
      defaultZone: http://eureka:8761/eureka
  instance:
    prefer-ip-address: true
    instance-id: ${spring.application.name}:${random.value}
```

**Advanced:** Use `Eureka Client Cache + @LoadBalanced WebClient`. Set `eureka.client.registry-fetch-interval-seconds=5` and enable `Self-Preservation` in Prod with 3-node peer replication.

> **Modern Alternative:** Kubernetes Service Discovery (DNS) or Consul. Eureka is in maintenance mode — for K8s, prefer `Spring Cloud Kubernetes`.

---

### 4. API Gateway — Routing, Filters & Cross-Cutting

Gateway = Single Entry Point. Handles Auth, SSL Termination, RateLimit, Routing, CORS, Logging.

**Spring Cloud Gateway (Reactive, Netty) > Zuul (Blocking).**

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: lb://order-service # lb = loadbalanced via Eureka
          predicates:
            - Path=/api/v1/orders/**
            - Method=GET,POST
            - Header=X-Request-Type, priority
          filters:
            - StripPrefix=2
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 10
                redis-rate-limiter.burstCapacity: 20
            - AddRequestHeader=X-Gateway-Trace, true
      globalcors:
        cors-configurations:
          '[/**]':
            allowedOrigins: "https://app.codetrove.com"
            allowedMethods: "*"
            allowedHeaders: "*"
```

**Custom Global Filter for TraceId:**
```java
@Component
public class TraceFilter implements GlobalFilter, Ordered {
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String traceId = UUID.randomUUID().toString();
        exchange.getRequest().mutate().header("X-Trace-Id", traceId).build();
        return chain.filter(exchange);
    }
    @Override public int getOrder() { return -1; }
}
```

---

### 5. Load Balancing

**1. Server-Side LB:** ALB/Nginx before Gateway (L4/L7).
**2. Client-Side LB:** `Spring Cloud LoadBalancer` inside service-to-service calls.

```java
@Configuration
public class LbConfig {
    @Bean @LoadBalanced
    public WebClient.Builder webClient() {
        return WebClient.builder();
    }
}
// Usage: webClient.build().get().uri("http://payment-service/api/pay").retrieve()...
```

**Algorithms:** `RoundRobin (default)` | `WeightedResponseTime` | `Random` | `ConsistentHash (for sticky session/cache)`

```yaml
spring:
  cloud:
    loadbalancer:
      configurations: health-check # enable health-check based LB
```

---

### 6. Rate Limiting

Protects downstream from DDoS/Thundering herd. Apply at **Gateway > Service Level**.

| Algorithm | Use Case |
|---|---|
| **Token Bucket** | Burst traffic allowed (Stripe, Bucket4j) |
| **Leaky Bucket** | Smoothen traffic at constant rate |
| **Sliding Window** | Most accurate for API quota (Redis) |

**Redis + Lua Implementation (Gateway):**
```java
@Bean
public RedisRateLimiter redisRateLimiter(){
    return new RedisRateLimiter(10, 20, 1); // 10 req/s, burst 20
}
```
**Service Level - Bucket4j + Resilience4j:**
```java
Bucket bucket = Bucket.builder().addLimit(Bandwidth.classic(100, Refill.greedy(100, Duration.ofMinutes(1)))).build();
if(!bucket.tryConsume(1)) throw new TooManyRequestsException();
```

Set headers: `X-RateLimit-Remaining, Retry-After`.

---

### 7. Sync vs Async Communication

| Sync (REST/gRPC) | Async (Kafka/RabbitMQ) |
|---|---|
| `OpenFeign / WebClient / RestClient` | `Spring Kafka / Spring Cloud Stream` |
| Immediate response, tight coupling | Eventual consistency, loose coupling |
| Use for Query / Real-time validation | Use for Commands, Events, SAGA |

**Sync - OpenFeign (Declarative):**
```java
@FeignClient(name = "payment-service")
public interface PaymentClient {
    @PostMapping("/api/pay")
    PaymentResponse pay(@RequestBody PayRequest req);
}
```

**Async - Outbox Pattern:** Never do `DB.save() -> kafka.send()` in same transaction. Write to `outbox` table in same DB txn, then CDC (Debezium) / Poller publishes to Kafka. Guarantees AT-LEAST-ONCE.

---

### 8. Apache Kafka - Event Driven Architecture

**Core:** Producer -> Topic (Partitions) -> Consumer Group. Partition = Ordering guarantee.

```yaml
spring:
  kafka:
    producer:
      acks: all # durability
      enable-idempotence: true
      retries: 3
    consumer:
      enable-auto-commit: false # manual ack
      isolation-level: read_committed
```

```java
@KafkaListener(topics = "order.created", groupId = "inventory-group")
@Transactional
public void handle(OrderEvent event, Acknowledgment ack){
    inventoryService.reserve(event); // idempotent consumer
    ack.acknowledge();
}
```

**Advanced Concepts:**
*   **Idempotent Consumer:** `eventId` unique key in DB to de-duplicate.
*   **Transactional Outbox + Exactly Once Semantics (EOS):** `KafkaTransactions + DB Transaction` via `ChainedKafkaTransactionManager` (deprecated - use Outbox).
*   **DLQ:** `@RetryableTopic(attempts=3, dltTopicSuffix=".DLT")`
*   **Ordering:** Use `orderId` as `Key` -> same partition.

---

### 9. Distributed Transactions — SAGA

**2PC/XA is Anti-Pattern** for microservices (blocking, not scalable).

**SAGA: Sequence of Local Transactions + Compensating Transactions.**

**a) Choreography (Event-Driven):**
`Order -> OrderCreatedEvent -> Payment -> PaymentFailedEvent -> Order Cancelled`
Pros: Decoupled. Cons: Hard to debug, cyclic dependency risk.
Use for simple flows (3-4 services).

**b) Orchestration (Recommended for Complex):**
Central `Orchestrator (Temporal/Camunda/Saga Orchestrator Service)` commands each service.
```java
// Orchestrator
saga.step("reserveInventory").compensate("releaseInventory");
saga.step("doPayment").compensate("refundPayment");
saga.execute();
```
Pros: Single place to track state, timeouts.

**Must Have:** Idempotency-Key header + Retry with ExponentialJitter + Compensating Action Table.

---

### 10. Circuit Breaker, Retry, Bulkhead

**Resilience4j (successor to Hystrix).**

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowSize: 100
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 10
  retry:
    instances:
      paymentService:
        maxAttempts: 3
        waitDuration: 500ms
```

```java
@CircuitBreaker(name = "paymentService", fallbackMethod = "fallback")
@Retry(name = "paymentService")
@Bulkhead(name = "paymentService", type = Bulkhead.Type.THREADPOOL)
public PaymentResponse pay(PayRequest req){
    return paymentClient.pay(req);
}
public PaymentResponse fallback(PayRequest req, Throwable t){
    return PaymentResponse.pending(); // graceful degradation
}
```
**States:** `CLOSED -> OPEN (fail fast) -> HALF_OPEN (test) -> CLOSED`

---

### 11. Spring Data

Abstraction over JPA/Mongo/Redis.

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    @Query("SELECT o FROM Order o WHERE o.status = :status")
    List<Order> findByStatus(@Param("status") String status);
    
    @Modifying @Query("UPDATE Order o SET o.status='CANCELLED' WHERE o.id=:id")
    void cancel(@Param("id") Long id);
}
```
**Advanced:** `Auditing (@CreatedDate)`, `Specifications (Dynamic Query)`, `@EntityGraph (N+1 fix)`, `Projections`, `QueryDSL`, Multi-tenancy.

Use `spring.jpa.open-in-view=false` in prod. Always use `FetchType.LAZY`.

---

### 12. Filters, Interceptors & CORS

**Filter Chain:** `OncePerRequestFilter` for JWT validation, MDC.

```java
@Component
public class AuthFilter extends OncePerRequestFilter {
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain) {
        // validate JWT, set SecurityContext
        chain.doFilter(req, res);
    }
}
```

**CORS (Gateway Level Only - Don't do in each service):**
```java
@Bean
public CorsWebFilter corsFilter(){
    CorsConfiguration config = new CorsConfiguration();
    config.addAllowedOrigin("https://codetrove.com");
    config.addAllowedMethod("*");
    config.addAllowedHeader("*");
    config.setAllowCredentials(true);
    return new CorsWebFilter(new UrlBasedCorsConfigurationSource());
}
```

---

### 13. Global Exception Handling

Single place to map exceptions to REST response.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ApiError> handleNotFound(ResourceNotFoundException ex, HttpServletRequest req){
        return ResponseEntity.status(404).body(new ApiError(Instant.now(), 404, ex.getMessage(), req.getRequestURI()));
    }
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String,String>> handleValidation(MethodArgumentNotValidException ex){
        Map<String,String> errors = ex.getBindingResult().getFieldErrors().stream()
            .collect(Collectors.toMap(FieldError::getField, FieldError::getDefaultMessage));
        return ResponseEntity.badRequest().body(errors);
    }
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiError> handle500(Exception ex){ /* log traceId */ return ResponseEntity.internalServerError().build(); }
}
```
Use `@Valid` on DTOs + `ProblemDetails (RFC 9457)` for Spring Boot 3.

---

### 14. Centralized Config & Vault

**Config Server (Git Backend):** `service -> Config Server -> Git Repo (order-service.yml)`. Supports refresh via `Bus + RabbitMQ + /actuator/refresh`.

```yaml
spring:
  cloud:
    config:
      uri: http://config-server:8888
      fail-fast: true
  config:
    import: configserver:http://config-server:8888
```

**Vault for Secrets:** Dynamic secrets, rotation, lease.
```yaml
spring:
  cloud:
    vault:
      uri: https://vault.example.com
      authentication: TOKEN
      token: ${VAULT_TOKEN}
```
Access via `VaultTemplate` or `@VaultPropertySource`. Never commit secrets to Git. Config Server encrypts with `{cipher}` using JCE.

---

### 15. Observability — Logs, TraceId, SpanId

**Goal:** Trace one request across 10 services.

**Stack:** `Micrometer Tracing + OpenTelemetry + Zipkin/Jaeger + ELK (Elasticsearch, Logstash, Kibana) + Prometheus/Grafana`

```yaml
management:
  tracing:
    sampling:
      probability: 1.0 # 1.0 in dev, 0.1 in prod
    propagation:
      type: w3c # traceparent header
  zipkin:
    tracing:
      endpoint: http://zipkin:9411/api/v2/spans
logging:
  pattern:
    level: "%5p [${spring.application.name},%X{traceId},%X{spanId}]"
```

**MDC Logging in Services:**
```java
log.info("Processing order {}", orderId); // auto prints [order-service, 4bf92f35..., 6e0a...]
```
Each log aggregator (Kibana) can filter by `traceId`.

**Metrics:** `@Timed`, `MeterRegistry.counter("order.created")` -> Prometheus.

---

### 16. Security Checklist

*   Gateway validates JWT (OAuth2 Resource Server) -> forwards `X-User-Id` downstream (services trust gateway).
*   `mTLS` for service-to-service.
*   Vault for DB creds rotation every 24h.
*   RateLimit per `userId` not just IP.

---

### 17. Production Ready Checklist

- [ ] Health Probes: `/actuator/health/readiness`, `/liveness` for K8s
- [ ] Graceful Shutdown: `server.shutdown=graceful`
- [ ] Idempotency on all POSTs
- [ ] Pagination + Sorting on all List APIs
- [ ] API Versioning: `/api/v1/`
- [ ] Distributed Lock for schedulers: `ShedLock + Redis`
- [ ] Chaos Test: Latency injection on Feign

> **Interview Tip:** If asked "Design Food Delivery System", start with Gateway->Discovery->SAGA (Order->Payment->Restaurant->Delivery via Kafka) -> CQRS for read models.

---
**Author:** CodeTrove | `feat/improvements`
```

Want me to also generate the `patch` file that adds this markdown to your repo and updates `README.md / _Sidebar.md` navigation?