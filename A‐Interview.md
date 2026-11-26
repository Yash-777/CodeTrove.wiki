
<details open><summary>60-Second Self-Introduction</summary>

```
Good morning. My name is Yashwanth Merugu. I have 11 years of experience as a Java developer.

I work mainly with Core Java, Spring Boot, and Microservices. I also have exposure to Kafka for event-driven communication between services.

Currently, I am a Principal Engineer at Innominds, working on the Royal Enfield project. I build backend services and payment integrations using Java 17 and Spring Boot.

Earlier, I worked on the Vorwerk DSPRO project. I built REST APIs, migrated the database from OrientDB to MySQL, and improved performance.

Along with coding, I do code reviews, production support, and deployments using Jenkins and Docker.

I like building clean, reliable applications and learning new things.

Thank you.
```

</details>


<details open><summary>Educational Background: Spoken Answer (about 20 seconds)</summary>

```
I completed my Master of Computer Applications (MCA) from Matrusri Institute of Post Graduate Studies, affiliated with Osmania University, Hyderabad, in 2014.

That's where I built my foundation in programming, data structures, databases, and software engineering. I started my career in 2015 as a Java developer, and over the last 11 years I've grown into a Principal Engineer, working on Java, Spring Boot, microservices, and payment systems.

I also keep learning on the job through new technologies and real project challenges.
```

</details>

<details><summary>Likely Bot Interview Questions (from your resume + role)</summary>

```
## A. Resume-Based Questions

**1. Tell me about your current project (RE Payment Service).**
It generates redirect URLs for payment gateways (BillDesk, Stripe, BoxPay) based on the user's region. After payment, the status is updated through webhooks. I built it with Java 17, Spring Boot, MongoDB and Docker, with JWT validation and HMAC-SHA256 signature checks on incoming requests.

**2. How did you handle failures when calling payment gateways?**
I used idempotency keys so a retry never charges twice, retries with limits, and timeouts so a slow PSP doesn't block the service. Webhooks are processed asynchronously and safely if the same event arrives twice.

**3. What is HMAC and why did you use it?**
HMAC-SHA256 signs the payload with a shared secret. When a webhook arrives, I recompute the signature and compare it. If it doesn't match, the request is rejected, so it can't be forged or tampered with.

**4. Tell me about the OrientDB to MySQL migration.**
OrientDB is a graph database and MySQL is relational, so I first remapped the data model into tables and relationships. I used Flyway for versioned scripts, validated data counts and integrity, tuned queries and indexes after migration, and cut over with minimal business impact.

**5. How did you improve performance in DSPRO?**
I profiled the Java code with VisualVM to find hot spots, and tuned slow SQL using MySQL Workbench and logs. [Add one real example with before/after numbers.]

**6. How do you keep payment data secure (PCI-DSS)?**
Card data is never stored. Logs are sanitized, data is separated per tenant, and tokens are used instead of card details.

## B. Kafka (key topic for this role)

**7. What is Kafka and why use it?**
It's a distributed, durable event-streaming platform. Services publish events to topics and others consume them, which decouples services and supports high throughput and replay.

**8. Explain topic, partition, offset.**
A topic is a category of messages. It is split into partitions for parallelism. Each message in a partition has an offset, which is its position, and consumers track the offsets they have read.

**9. What is a consumer group?**
Consumers sharing a group ID split the partitions among themselves, so each message is processed by only one consumer in the group. More consumers than partitions means some sit idle.

**10. How is ordering guaranteed?**
Only within a partition. Use the same key (for example orderId or customerId) so related events go to the same partition.

**11. How do you avoid message loss and duplicates?**
Producer: acks=all, retries, and enable.idempotence=true. Broker: replication factor 3 with min.insync.replicas=2. Consumer: commit offsets only after successful processing, and make processing idempotent, because delivery is at-least-once by default.

**12. What happens when a consumer fails?**
The group rebalances and its partitions go to other consumers, which resume from the last committed offset.

**13. What is a Dead Letter Topic?**
Messages that keep failing after retries are sent to a separate topic so they don't block the main flow and can be inspected later.

**14. What is consumer lag and how do you handle it?**
Lag is the gap between the latest offset and the consumer's offset. Fix it by adding consumers (up to the partition count), optimizing processing, or increasing partitions.

**15. Kafka vs RabbitMQ?**
Kafka is a log: messages are retained and replayable, with very high throughput. RabbitMQ is a traditional queue where messages are removed after consumption, with flexible routing.

**16. Where did you use Kafka in your projects?**
[Fill in with your real use: project, topic name, producer/consumer, what the event was. Resume mentions it in the Synchrony CDM project and in real-time transaction processing. Be ready for follow-ups on this.]

## C. Core Java

**17. HashMap internal working?**
It uses an array of buckets. The key's hashCode picks the bucket, and equals() resolves collisions. Collisions form a linked list, which becomes a tree after 8 entries (Java 8+). It resizes at a 0.75 load factor.

**18. HashMap vs ConcurrentHashMap?**
HashMap is not thread-safe. ConcurrentHashMap is thread-safe using fine-grained locking and CAS, and doesn't allow null keys or values.

**19. equals() and hashCode() contract?**
Equal objects must have equal hash codes. Override both together, or HashMap and HashSet behave wrongly.

**20. How does garbage collection work?**
Unreachable objects are reclaimed. Heap is split into young and old generations. G1 is the default in recent versions.

**21. synchronized vs ReentrantLock? What is volatile?**
ReentrantLock gives more control (tryLock, fairness, interruptible). volatile guarantees visibility across threads but not atomicity.

**22. How does ExecutorService / CompletableFuture help?**
Thread pools reuse threads instead of creating new ones. CompletableFuture lets you chain async tasks without blocking.

**23. Java 8 and 17 features?**
Java 8: lambdas, streams, Optional. Java 17: records, sealed classes, text blocks, switch expressions.

**24. Checked vs unchecked exceptions?**
Checked must be handled or declared at compile time (IOException). Unchecked are runtime errors (NullPointerException).

## D. Spring Boot and Microservices

**25. How does Spring Boot auto-configuration work?**
@SpringBootApplication enables component scan and auto-configuration, which creates beans based on the classpath and properties.

**26. How do microservices communicate and stay resilient?**
REST for synchronous calls, Kafka for asynchronous events. Use circuit breakers, retries, timeouts and fallbacks.

**27. How do you handle distributed transactions?**
The Saga pattern: each service does a local transaction and publishes an event, with compensating actions on failure.

**28. How do you secure your APIs?**
JWT validation, Spring Security, HTTPS, input validation, and signature checks for webhooks.

## E. Scenario Questions

**29. A payment succeeded at the PSP but your DB shows pending. What do you do?**
Check webhook logs, verify the signature, and look for failed or duplicate processing. Then reconcile by querying the PSP's status API and update the record idempotently.

**30. A Kafka consumer is slow and lag is growing. Steps?**
Check lag per partition, find the slow step (DB call, external API), optimize or batch it, scale consumers, and check for rebalancing issues.

---

## How to Answer in the Bot Interview
- Structure: direct answer, short explanation, then a real example from your project.
- Keep each answer to 45-90 seconds.
- Use your project names (Royal Enfield, Vorwerk) so answers sound experienced, not textbook.
- If you don't know something, say what you do know and how you'd find out. Don't bluff.
```

</details>

<details open><summary>Problem and Solution (about 30 seconds)</summary>

```
**Problem:**
In our microservices application, we used Hazelcast as an embedded cache. It ran inside each service, so every instance had its own copy of the data. Because of that, we faced data sync issues: one instance had updated data while another still had stale data.

**Solution:**
We moved the caching to Redis, running as a separate, centralized service. All service instances now read from and write to the same cache, so there is a single source of truth.

**Result:**
The sync issue was gone, cache data stayed consistent across all instances, and the services became simpler because they no longer had to keep caches in sync with each other.

---

## Remember in 3 Points
1. **Problem:** Hazelcast inside each service, so stale data between instances
2. **Fix:** Redis as a separate, central cache
3. **Result:** One shared cache, no sync issue

## Likely Follow-Ups

**Why Redis over Hazelcast?**
Redis is centralized and independent of the service lifecycle. Instances can scale up or down or restart without losing cache data or causing sync problems.

**Any downside of Redis?**
There is a network call for each cache access, and Redis could become a single point of failure. That is handled with replication or Sentinel/Cluster for high availability.

**How did you keep the cache fresh?**
[Say what you actually did, e.g. TTL expiry, or evicting the key when data is updated.]

**Hazelcast can also run as a separate cluster. Why not that?**
We were using it in embedded mode, which caused the sync issue. Redis gave us a simpler, centralized setup that fit our needs. [Add your team's real reason if different.]
```

</details>

```
pre code {
  white-space: pre-wrap;
  overflow-wrap: break-word;
  word-break: break-all; /* Breaks text at any character to prevent overflow */
}
code {
  white-space: pre-wrap;       /* Preserves spaces/indentation while allowing wrapping */
  overflow-wrap: break-word;   /* Breaks long unbroken strings (like URLs or variable names) */
}
```

```js
function applyCodeStyles() {
  document.querySelectorAll('code').forEach((code) => {
    Object.assign(code.style, {
      whiteSpace: 'pre-wrap',
      overflowWrap: 'break-word',
      wordBreak: 'normal'
    });
  });
}

// Apply styles
applyCodeStyles();
```