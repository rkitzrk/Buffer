# 📘 HLD (High-Level Design) — Top 100 SDE Interview Questions

> Questions are ranked by **interview importance**: how often a topic comes up and how much it affects the verdict. The ranking is a judgment call, not a measured statistic.

## 🧭 How to use this file

| Tier | Questions | When to study |
|---|---|---|
| 🔴 **Top 10** | Q1 – Q10 | Must know cold. Interview is tomorrow. |
| 🟠 **Top 25** | Q11 – Q25 | Strongly expected. One week left. |
| 🟡 **Top 50** | Q26 – Q50 | Separates good from great. SDE-2 and above. |
| 🟢 **Top 100** | Q51 – Q100 | Breadth and depth. Senior rounds. |

**Legend:** 🔷 Question · 🟢 Polished answer · 🟠 TL;DR · 🟣 Key mappings (*“when you hear X → think Y”*)

---

# 🔴 TOP 10 — Must Know

---

### 🔷 Q1: How do you approach any HLD interview question? (Requirements, estimation, API, data model, design, deep dive)

**🟢 Polished answer:**

The interviewer is grading **how you think**, not whether you reproduce one “correct” architecture. Drive the discussion with a fixed framework (timings assume a 45-minute round).

**Step 1: Clarify requirements (5–7 min)**

- **Functional:** what the user can do. Pick 3–4 core features and explicitly park the rest.
- **Non-functional:** scale, latency, availability, consistency, durability, security.
- **Ask:** How many daily active users? Read-heavy or write-heavy? Global or one region? Is stale data acceptable?

**Step 2: Back-of-the-envelope estimation (3–5 min)**

- Average QPS = DAU × actions per user per day ÷ 86,400 (round to 100,000)
- Peak QPS ≈ 2 to 5 × average QPS
- Storage = writes per day × size per record × retention days × replication factor
- Bandwidth = QPS × payload size
- Cache size ≈ 20% of daily hot data (80/20 rule)

**Worked example:** 10 million DAU, each posting 2 items of 1 KB per day.

- Writes: 20 million ÷ 100,000 = **200 write QPS** (≈ 1,000 at a 5× peak)
- Storage: 20 million × 1 KB = **20 GB per day** ≈ 7 TB per year ≈ 22 TB with 3 copies

**Step 3: API design (3–5 min)**

```
POST /v1/posts      { text, mediaIds }   -> { postId }
GET  /v1/feed?cursor=abc&limit=20        -> { items, nextCursor }
```

**Step 4: Data model (3–5 min)**

List entities, access patterns, partition keys, and then choose the database.

**Step 5: High-level diagram (10 min)**

```
Client -> CDN
       -> Load Balancer -> API Gateway -> Services -> Cache -> Database
                                             |
                                             +-> Queue -> Workers -> Blob store
```

**Step 6: Deep dive (10–15 min)**

Choose the hardest 1–2 problems (fan-out, hot keys, ordering, double booking) and compare at least two options.

**Step 7: Wrap up (3 min)**

Name bottlenecks, single points of failure, monitoring, and what you would improve with more time.

**Common mistakes:** jumping to the diagram, naming tools without a reason, over-engineering for tiny scale, and never stating trade-offs.

**🟠 TL;DR:** Requirements → Estimates → API → Data → Diagram → Deep dive → Bottlenecks. Always justify with trade-offs.

**🟣 Key mappings:**

- Vague question → clarify functional and non-functional requirements
- “How big?” → QPS, storage, bandwidth, memory
- 1 million requests per day → ≈ 12 QPS
- Read : write ratio high → cache and replicas
- Write ratio high → sharding, queues, LSM-based store

---

### 🔷 Q2: How do you scale a system from one server to millions of users? (Vertical vs horizontal, statelessness, load balancing)

**🟢 Polished answer:**

**Vertical scaling** means a bigger machine. It is simple and needs no code change, but has a hard ceiling and remains a single point of failure.

**Horizontal scaling** means more machines. It gives near-linear capacity and fault tolerance, but brings distributed-systems complexity.

**The usual evolution**

1. **Single server:** app and database together.
2. **Separate the database** so each tier scales independently.
3. **Add a load balancer and multiple app servers.**
4. **Make app servers stateless:** move sessions to Redis or signed tokens, and files to object storage.
5. **Add a cache** for hot reads and a **CDN** for static content.
6. **Add read replicas** for read-heavy traffic.
7. **Move slow work to queues** and background workers.
8. **Shard the database** when one primary cannot handle writes or data size.
9. **Split into services** and go **multi-region** when team size and availability demand it.

**Load balancer types**

| Type | Works on | Good for |
|---|---|---|
| **L4** | IP and port (TCP/UDP) | Very high throughput, long-lived connections |
| **L7** | HTTP path, headers, cookies | Routing, TLS termination, auth, canary releases |

**Algorithms**

- **Round robin:** identical servers and short requests.
- **Weighted round robin:** servers with different capacity.
- **Least connections:** uneven or long-running requests.
- **Consistent hashing:** when the same key should reach the same server (caches, WebSockets).

**Avoiding the load balancer as a single point of failure:** run it in active-passive or active-active pairs with a floating IP, or use DNS or anycast across several load balancers. Use **health checks** to remove bad instances and **connection draining** during deployments.

**Sticky sessions** are a shortcut that causes uneven load and lost sessions on failure. Prefer statelessness.

**🟠 TL;DR:** Make the app tier stateless, put it behind a load balancer, then scale the data tier with cache → replicas → shards.

**🟣 Key mappings:**

- Server CPU maxed → horizontal scaling and load balancer
- Sessions on server → externalize to Redis or JWT
- Path-based routing → L7 load balancer
- Raw TCP at huge volume → L4 load balancer
- Autoscaling → requires statelessness

---

### 🔷 Q3: Explain caching: where to cache, caching strategies, eviction, invalidation and common failures

**🟢 Polished answer:**

A cache keeps frequently used data in fast storage to cut latency and protect the database.

**Layers**

Browser → CDN → reverse proxy → application memory → distributed cache (Redis, Memcached) → database buffer pool.

**Strategies**

| Strategy | How it works | Trade-off |
|---|---|---|
| **Cache-aside** | App reads cache; on miss reads DB and fills cache | Most common; first read is slow, data can go stale |
| **Read-through** | Cache itself loads from DB | Cleaner app code |
| **Write-through** | Write cache and DB together | Fresh cache, slower writes |
| **Write-back** | Write cache now, DB later | Very fast writes, risk of data loss |
| **Write-around** | Write only to DB | Avoids filling cache with rarely read data |

**Eviction policies:** **LRU** (least recently used, the default choice), **LFU** (least frequently used), **FIFO**, and **TTL**-based expiry.

**Invalidation**

- Set a **TTL** as the safety net.
- On update, write the DB **then delete** the cache key. Deleting is safer than updating because concurrent writers can otherwise leave an old value behind.
- For stronger guarantees, invalidate from the database change log (**CDC**).

**Failure modes (favourite follow-ups)**

- **Cache stampede:** a hot key expires and thousands of requests hit the DB. Fix with a per-key lock (single flight), early refresh, or serving stale while revalidating.
- **Cache penetration:** repeated lookups for keys that do not exist. Fix by caching “not found” briefly or using a **Bloom filter**.
- **Cache avalanche:** many keys expire together or the cache cluster dies. Fix with **TTL jitter**, replicas, and DB rate limiting.
- **Hot key:** one key overloads one node. Fix with a local in-process cache or by replicating the key.

**When not to cache:** low reuse, write-heavy data, or data that must be exactly current (for example, the balance used to approve a debit).

**🟠 TL;DR:** Default to cache-aside + LRU + TTL with jitter; delete on write; guard against stampede, penetration and avalanche.

**🟣 Key mappings:**

- Read-heavy → cache-aside
- Write-heavy and loss tolerable → write-back
- Static files → CDN
- Keys expiring together → TTL jitter
- Missing-key flood → Bloom filter or negative caching

---

### 🔷 Q4: SQL vs NoSQL: how do you choose a database?

**🟢 Polished answer:**

Choose based on **access patterns, consistency needs, scale and data shape**, not popularity.

**Relational (PostgreSQL, MySQL)**

- Fixed schema, joins, constraints, **ACID** transactions.
- Best for payments, orders, inventory, anything with strong relationships.
- Scales reads with replicas; write scaling needs sharding.

**NoSQL families**

| Family | Examples | Best for |
|---|---|---|
| **Key-value** | Redis, DynamoDB | Sessions, carts, simple lookups |
| **Document** | MongoDB | Flexible, nested objects such as catalogs and profiles |
| **Wide-column** | Cassandra, HBase, ScyllaDB | Huge write volume, time-ordered data such as messages |
| **Graph** | Neo4j | Deep relationship traversal |
| **Search** | Elasticsearch, OpenSearch | Full-text search and filtering |
| **Time-series** | InfluxDB, TimescaleDB | Metrics and events |
| **Object store** | S3, GCS | Images, video, backups |

**ACID vs BASE**

- **ACID:** Atomicity, Consistency, Isolation, Durability.
- **BASE:** Basically Available, Soft state, Eventual consistency.

**Decision questions**

1. Do I need multi-row transactions? → SQL.
2. Are queries known and key-based at massive scale? → NoSQL.
3. Do I need ad-hoc queries and joins? → SQL.
4. Is it large binary data? → object store, with only metadata in the DB.

**Modelling difference:** in SQL you normalize and then query. In Cassandra or DynamoDB you **design tables around queries** and denormalize.

**Polyglot persistence** is normal: orders in PostgreSQL, sessions in Redis, search in Elasticsearch, media in S3. Keep one **source of truth** and derive the other copies from it.

**Nuance worth saying:** modern NoSQL stores may offer transactions, and distributed SQL (CockroachDB, Spanner) scales horizontally. The line is no longer absolute.

**🟠 TL;DR:** Transactions and relations → SQL. Massive scale with simple known queries → NoSQL. Blobs → object storage.

**🟣 Key mappings:**

- Money or inventory → relational and ACID
- Chat messages → wide-column
- Product catalog → document
- Friends-of-friends → graph
- “Search by text” → inverted index

---

### 🔷 Q5: How do you scale the data layer? (Replication, sharding and consistent hashing)

**🟢 Polished answer:**

**Replication** keeps copies of the same data. **Sharding** splits different data across machines. Large systems use both: each shard is replicated.

**Replication models**

| Model | Writes go to | Pros | Cons |
|---|---|---|---|
| **Leader–follower** | One leader | Simple, scales reads | Leader limits writes; failover needed |
| **Multi-leader** | Several leaders | Multi-region writes | Conflict resolution |
| **Leaderless** | Any replica, by quorum | High availability | Weaker consistency, repair needed |

- **Synchronous** replication protects data but adds latency. **Asynchronous** is fast but can lose recent writes.
- **Replication lag** breaks “read your own writes”. Fix by reading from the leader briefly after a write, or by tracking log positions.

**Sharding strategies**

- **Range-based:** good range queries, but can create hot shards.
- **Hash-based:** even spread, but range queries must hit all shards.
- **Directory-based:** a lookup table maps keys to shards; flexible but must itself be highly available.
- **Geo-based:** data near the user and supports residency rules.

**Choosing a shard key:** high cardinality, even traffic, and present in most queries. `userId` is usually good; `country` or `createdDate` is usually bad.

**Problems sharding creates:** cross-shard joins and transactions, hot partitions, rebalancing, and global unique IDs.

**Consistent hashing**

With `hash(key) % N`, changing `N` remaps almost every key. Consistent hashing places nodes and keys on a ring; each key belongs to the next node clockwise. Adding or removing a node moves only about **1/N** of keys.

```
        Node A
     k3        k1
  Node C  ring   Node B
          k2
```

**Virtual nodes** give each server many points on the ring, which evens out load and supports different machine sizes.

**Order of operations:** optimize queries and indexes → cache → read replicas → partition → shard. Shard last, because it is hard to undo.

**🟠 TL;DR:** Replicate for availability and reads, shard for writes and size, and use consistent hashing to limit data movement.

**🟣 Key mappings:**

- Too many reads → replicas
- Too many writes or too much data → sharding
- Adding nodes moves everything → consistent hashing
- Uneven ring → virtual nodes
- Stale read after write → read from leader

---

### 🔷 Q6: Explain the CAP theorem, PACELC and consistency models

**🟢 Polished answer:**

**CAP:** when a **network partition** happens, a distributed system must choose between:

- **Consistency (C):** every read sees the latest write (linearizability), otherwise it errors.
- **Availability (A):** every request to a live node gets a non-error response, possibly stale.

Partition tolerance is not really optional, so the real choice is **CP or AP during a partition**.

- **CP examples:** ZooKeeper, etcd. Used for locks, leader election, configuration.
- **AP examples:** Cassandra or DynamoDB in their eventually consistent settings. Used for feeds, carts, likes.

**PACELC** extends it: if **P**artitioned choose **A** or **C**; **E**lse (normal operation) choose **L**atency or **C**onsistency. This is the more practical trade-off, since partitions are rare but latency is constant.

**Consistency models, strongest to weakest**

1. **Linearizable:** behaves like a single copy.
2. **Sequential:** all see the same order, though not necessarily in real time.
3. **Causal:** cause is seen before effect (a reply never appears before its message).
4. **Session guarantees:** read-your-writes, monotonic reads.
5. **Eventual:** replicas converge if writes stop.

**Choose per feature, not per system**

| Feature | Consistency needed |
|---|---|
| Bank transfer, seat booking | Strong |
| Your own profile edit | Read-your-writes |
| Comment threads | Causal |
| Like counts, view counts | Eventual |

**Common traps:** “CA distributed system” is not meaningful once the network can fail, and the **C in CAP is not the C in ACID** (ACID means invariants are preserved).

**🟠 TL;DR:** During a partition pick consistency or availability; otherwise you trade latency against consistency. Decide per use case.

**🟣 Key mappings:**

- Payments and locks → CP
- Social feed → AP with eventual consistency
- “I don’t see my own post” → read-your-writes
- Tunable consistency → quorum `W + R > N`
- Normal-time trade-off → PACELC

---

### 🔷 Q7: When and how do you use message queues and event-driven architecture? (Kafka vs RabbitMQ, delivery guarantees)

**🟢 Polished answer:**

A queue lets a producer hand off work without waiting for the consumer.

**Why use one**

- **Decoupling:** services evolve and fail independently.
- **Buffering:** absorbs traffic spikes.
- **Async work:** emails, thumbnails, analytics.
- **Fan-out:** one event, many consumers.

**Queue vs log**

| Aspect | Message queue (RabbitMQ, SQS) | Log (Kafka) |
|---|---|---|
| After consumption | Message removed | Retained by time or size |
| Replay | Generally no | Yes, by offset |
| Ordering | Limited; FIFO variants exist | Per partition |
| Best for | Task distribution, routing | Event streams, high throughput |

**Delivery semantics**

- **At-most-once:** may lose, never duplicates.
- **At-least-once:** never loses, may duplicate. The usual choice.
- **Exactly-once:** achievable only within specific boundaries (for example Kafka transactions). Across external systems, use **at-least-once + idempotent consumers**.

**Making consumers idempotent**

Store a processed `eventId` with a unique constraint in the **same transaction** as the business change.

**Operational essentials**

- **Retries with exponential backoff and jitter.**
- **Dead-letter queue** for poison messages.
- **Consumer lag** monitoring; scale consumers when it grows.
- **Ordering:** send all events of one entity with the same partition key.
- **Outbox pattern:** write the event to an outbox table in the same DB transaction, then publish it, so the DB and broker never disagree.

**Cost of async:** eventual consistency, harder debugging, and the need for correlation IDs and tracing. Do not queue something the user needs an immediate answer to.

**🟠 TL;DR:** Queue slow or bursty work, assume at-least-once delivery, make consumers idempotent, and use a DLQ.

**🟣 Key mappings:**

- Traffic spike → queue as buffer
- Replay needed → Kafka
- Task distribution → RabbitMQ or SQS
- Duplicate events → idempotency key
- DB write plus publish → outbox pattern

---

### 🔷 Q8: Design a URL shortener (TinyURL / Bitly)

**🟢 Polished answer:**

**Requirements**

- Shorten a long URL, redirect, optional custom alias and expiry, click analytics.
- Redirects must be fast and highly available. Read : write ≈ 100 : 1.

**Estimation**

- 100 million new URLs per month ≈ 40 writes per second.
- Reads at 100 : 1 ≈ 4,000 per second (more at peak).
- 5 years = 6 billion records × 500 bytes ≈ **3 TB**.

**API**

```
POST /v1/urls   { longUrl, alias?, expiresAt? } -> { shortUrl }
GET  /{code}    -> 302 redirect
```

**Code generation options**

| Option | Idea | Issue |
|---|---|---|
| Hash and truncate | MD5 or SHA of URL, take 7 characters | Collisions need checks |
| Random string | Generate and insert if absent | Retries on collision |
| **Counter + Base62** | Unique number encoded in Base62 | Guessable unless scrambled |
| Pre-generated keys | Key service hands out unused codes | Extra service to run |

62^7 ≈ **3.5 trillion** codes, so 7 characters is plenty. To avoid a central counter bottleneck, each app server leases a **range** (for example 1,000 IDs) from a coordinator.

**Data model:** `code` (partition key), `longUrl`, `userId`, `createdAt`, `expiresAt`. A key-value store fits well.

**Architecture**

```
Client -> LB -> Redirect service -> Redis -> KV store
                     |
                     +-> Kafka -> Analytics consumers -> OLAP store
Client -> LB -> Create service  -> ID range allocator -> KV store
```

**301 vs 302**

- **301 (permanent):** browsers cache it, so less load but lost analytics and hard to change.
- **302 (temporary):** every click reaches you. Preferred when tracking.

**Deep-dive points:** cache hot codes; rate limit creation; block malicious URLs; expire lazily on read plus a cleanup job; use a unique constraint for custom aliases; make analytics asynchronous so redirects stay fast.

**🟠 TL;DR:** Counter or key ranges + Base62, KV store, heavy caching, 302 for analytics, async click events.

**🟣 Key mappings:**

- Short unique code → Base62 of unique ID
- 100 : 1 reads → cache
- Analytics → 302 and Kafka
- Central counter bottleneck → range allocation
- Abuse → rate limiter and URL scanning

---

### 🔷 Q9: Design a social media news feed (Twitter / Facebook timeline)

**🟢 Polished answer:**

**Requirements**

- Users post, follow others, and view a paginated feed.
- Feed loads fast (for example, p99 under 300 ms); a few seconds of staleness is fine.

**The core problem: fan-out**

| Approach | How it works | Pros | Cons |
|---|---|---|---|
| **Fan-out on write (push)** | On post, add `postId` to every follower’s feed | Very fast reads | Expensive for users with millions of followers |
| **Fan-out on read (pull)** | On open, gather posts from all followees | Cheap writes | Slow reads |
| **Hybrid** | Push for normal users, pull for celebrities | Balanced | More logic |

**Architecture**

```
Post -> Post service -> Posts DB (+ media to object store and CDN)
             |
             +-> Queue -> Fan-out workers -> Feed cache (per user list of postIds)

Read -> Feed service -> Feed cache + celebrity posts
                     -> Ranking -> Hydrate (post, author, counts) -> Client
```

**Data**

- `Posts(postId, authorId, text, mediaUrl, createdAt)`, sharded by `authorId` or `postId`.
- `Follows(followerId, followeeId)`, indexed both directions.
- Feed cache: Redis list or sorted set holding only IDs, capped at a few hundred entries.

**Deep dives**

- **Pagination:** use **cursor-based**, not offset, so new posts do not cause duplicates.
- **Ranking:** candidate generation → feature lookup → ML scoring → filtering and diversity.
- **Inactive users:** do not fan out to them; build their feed on demand.
- **Deletes and privacy changes:** filter at hydration time.
- **Counters:** likes and views are aggregated asynchronously.

**🟠 TL;DR:** Hybrid fan-out: precompute feeds for most users, merge celebrity posts at read time, cache IDs and hydrate later.

**🟣 Key mappings:**

- Fast reads → fan-out on write
- Celebrity → fan-out on read
- Infinite scroll → cursor pagination
- Relevance ordering → ranking service
- Media → object store and CDN

---

### 🔷 Q10: Design a chat application (WhatsApp / Messenger)

**🟢 Polished answer:**

**Requirements**

- One-to-one and group chat, delivery and read receipts, online presence, offline delivery, media.
- Low latency, no message loss, ordering within a conversation.

**Protocol:** **WebSocket** for a persistent two-way connection. Push notifications (APNs, FCM) reach offline or backgrounded devices.

**Architecture**

```
Sender <=WS=> Chat server A -> Message service -> Message DB
                    |                |
                    |                +-> Queue -> Push notifications
                    v
        Session registry (userId -> server)
                    |
                    v
              Chat server B <=WS=> Receiver
```

**Message flow**

1. Sender sends with a client-generated `messageId` (for retries and deduplication).
2. Server assigns a **per-conversation sequence number**, persists, then acknowledges (**sent**).
3. Server looks up the receiver’s connection server and forwards.
4. Receiver acknowledges (**delivered**), later marks **read**.
5. If offline, the message waits in storage; on reconnect the client asks for everything after its last sequence number.

**Storage:** write-heavy and read by conversation in time order, so a wide-column store fits: partition key `conversationId` (bucketed by time), clustering key `sequence`.

**Groups:** for small groups, fan out to each member. For very large channels, store once and let members pull.

**Presence:** heartbeats with a timeout held in Redis. Publish changes only to interested contacts to avoid a presence storm.

**Other points**

- **End-to-end encryption:** keys stay on devices; the server relays ciphertext (Signal protocol).
- **Media:** upload to object storage with a pre-signed URL and send only the reference.
- **Server failure:** clients reconnect with backoff and jitter, then sync.

**🟠 TL;DR:** WebSockets + connection registry + persist before acknowledging + per-chat sequence numbers + push for offline users.

**🟣 Key mappings:**

- Real-time two-way → WebSocket
- “Which server has the user?” → session registry
- Ordering → per-conversation sequence
- Duplicate sends → client message ID
- Offline user → store, push, sync on reconnect

---

# 🟠 TOP 25 — Questions 11 to 25

---

### 🔷 Q11: Design a distributed rate limiter

**🟢 Polished answer:**

**Goal:** limit requests per user, IP or API key, with low latency, across many servers.

**Where:** usually at the API gateway, with coarse limits at the edge.

**Algorithms**

| Algorithm | Idea | Note |
|---|---|---|
| **Fixed window** | Counter per time window | Allows double bursts at window edges |
| **Sliding log** | Store every timestamp | Accurate, memory heavy |
| **Sliding window counter** | Weighted current and previous windows | Good accuracy, low memory |
| **Token bucket** | Tokens refill at a fixed rate | Allows controlled bursts; most popular |
| **Leaky bucket** | Requests drain at a constant rate | Smooths traffic |

**Distributed design**

```
Client -> Gateway -> Limiter -> Redis (counter or bucket per key)
                        |
                        +-> allowed: backend
                        +-> rejected: HTTP 429 + Retry-After
```

- Use an **atomic Lua script** in Redis to read, refill and decrement, which avoids race conditions.
- Set TTLs so idle keys disappear. Shard Redis by limiter key.
- For very high volume, give each node a **local token allowance** synced periodically, trading accuracy for speed.

**Failure policy:** **fail open** for ordinary APIs (stay available), **fail closed** for sensitive ones such as login or OTP.

**Also mention:** tiered limits per plan, rules in a config store, and metrics on rejected requests.

**🟠 TL;DR:** Token bucket in Redis with atomic updates, return 429, and decide fail-open or fail-closed.

**🟣 Key mappings:**

- Bursts allowed → token bucket
- Smooth output → leaky bucket
- Race condition → Lua script
- Too many requests → 429 and `Retry-After`

---

### 🔷 Q12: How do you design for high availability and reliability? (SPOF, redundancy, failover, SLA / SLO)

**🟢 Polished answer:**

- **Availability:** the share of time the system serves requests successfully.
- **Reliability:** it does the right thing consistently.
- **Durability:** stored data is not lost.

**The nines**

| Availability | Downtime per year |
|---|---|
| 99% | ≈ 3.65 days |
| 99.9% | ≈ 8.8 hours |
| 99.99% | ≈ 53 minutes |
| 99.999% | ≈ 5 minutes |

**SLI** is the measured indicator, **SLO** the internal target, **SLA** the contract with penalties. The **error budget** is 1 minus the SLO.

**Math:** components in series multiply (99.9% × 99.9% ≈ 99.8%). Two independent redundant copies at 99% give 1 − (0.01 × 0.01) = 99.99%.

**Techniques**

- Remove every **single point of failure**: load balancers, services, DB, cache, network, region.
- **Active-active** (all serve) or **active-passive** (standby takes over).
- Spread across **availability zones**.
- **Health checks** and automatic failover, with **quorum** to avoid split brain.
- **Timeouts, retries, circuit breakers, load shedding.**
- **Graceful degradation:** hide recommendations, keep checkout working.
- Safe releases: canary, feature flags, fast rollback.
- Tested backups and recovery drills.

**🟠 TL;DR:** Redundancy at every layer, automatic failover, graceful degradation, and measurable SLOs.

**🟣 Key mappings:**

- “No downtime” → multi-AZ and no SPOF
- Dependency slow → circuit breaker
- Overload → shed load
- Two leaders → split brain, needs quorum and fencing

---

### 🔷 Q13: How do you handle failures between services? (Timeouts, retries, idempotency, circuit breaker)

**🟢 Polished answer:**

A remote call can succeed, fail, or be **unknown** (timed out after possibly succeeding). Design for the third case.

- **Timeouts:** set on every network call. Pass a **deadline** down the chain.
- **Retries:** only for transient errors and safe operations; use **exponential backoff with jitter** and a retry budget. Avoid retrying at every layer, which multiplies load.
- **Idempotency:** repeating a request has the same effect as doing it once.

```
POST /payments
Idempotency-Key: 7f3a...
```

The server stores the key under a unique constraint along with the result. A repeat returns the stored result.

- **Circuit breaker:** **Closed** (normal) → **Open** (fail fast after many errors) → **Half-open** (probe with a few requests).
- **Bulkhead:** separate thread or connection pools so one slow dependency cannot exhaust everything.
- **Fallback:** cached or default response.

`GET`, `PUT` and `DELETE` are idempotent by HTTP semantics; `POST` is not unless you make it so.

**🟠 TL;DR:** Timeout everything, retry carefully with jitter, make writes idempotent, and break the circuit when a dependency is sick.

**🟣 Key mappings:**

- Timeout on payment → retry with the same idempotency key
- Retry storm → backoff, jitter, retry budget
- Cascading failure → circuit breaker and bulkhead

---

### 🔷 Q14: How do you handle transactions across multiple services? (2PC, Saga, Outbox)

**🟢 Polished answer:**

With a database per service, one ACID transaction is no longer available.

**Two-Phase Commit (2PC)**

1. **Prepare:** coordinator asks all participants to vote.
2. **Commit or abort:** based on the votes.

Strong atomicity, but **blocking** if the coordinator fails, holds locks and scales poorly across services.

**Saga:** a chain of local transactions; on failure run **compensating actions**.

```
Create order -> Reserve stock -> Charge payment -> Ship
   cancel    <-  release      <-   refund       (on failure)
```

| Style | How | Trade-off |
|---|---|---|
| **Choreography** | Services react to each other’s events | Loose coupling, hard to trace |
| **Orchestration** | Central coordinator sends commands | Clear flow, coordinator to maintain |

Sagas are **not isolated**: others can see intermediate states, so use statuses such as `PENDING`. Compensations must be idempotent and retryable. Some actions (an email) cannot be undone, so place them last.

**Outbox pattern:** write business data and an event row in one local transaction; a relay or CDC publishes it. This solves the **dual-write problem**.

**🟠 TL;DR:** Prefer Saga + outbox + idempotency; reserve 2PC for tightly controlled systems needing atomic commit.

**🟣 Key mappings:**

- Order → payment → inventory → Saga
- DB and Kafka both need the change → outbox
- Undo a step → compensating transaction

---

### 🔷 Q15: Monolith vs microservices: how do you decide?

**🟢 Polished answer:**

| Aspect | Monolith | Microservices |
|---|---|---|
| Deployment | One unit | Independent |
| Scaling | Whole app | Per service |
| Data | Shared DB, easy transactions | DB per service, Sagas |
| Failure | One bug can take all down | Isolated if designed well |
| Operations | Simple | Needs CI/CD, tracing, discovery |
| Teams | Small teams | Many autonomous teams |

**Start with a modular monolith** and split when you see real pressure: teams blocking each other, very different scaling needs, or a need to isolate failures.

**Split by business capability** (orders, payments, catalog), following domain boundaries.

**What microservices require:** service discovery, API gateway, synchronous (REST, gRPC) and asynchronous (events) communication, centralized logs and tracing, contract testing.

**Anti-pattern:** the **distributed monolith**, where services share a database and must be deployed together.

**🟠 TL;DR:** Microservices solve organizational and scaling problems at the price of operational complexity.

**🟣 Key mappings:**

- Early startup → modular monolith
- Independent scaling and deploys → microservices
- Shared database across services → anti-pattern
- Gradual migration → strangler fig

---

### 🔷 Q16: How do you design good APIs? (REST vs gRPC vs GraphQL, pagination, versioning)

**🟢 Polished answer:**

| Style | Strength | Use when |
|---|---|---|
| **REST** | Simple, cacheable, universal | Public APIs |
| **gRPC** | Binary Protobuf over HTTP/2, streaming | Internal service calls |
| **GraphQL** | Client picks fields | Many UI clients with varied needs |

**REST practices**

- Nouns for resources: `GET /users/{id}/orders`.
- Correct status codes: 200, 201, 204, 400, 401, 403, 404, 409, 429, 500, 503.
- **Idempotency keys** for unsafe retries.
- Consistent error body with code, message and request ID.

**Pagination**

- **Offset:** `?page=5`; simple but slow on deep pages and unstable with inserts.
- **Cursor:** `?cursor=abc&limit=20`; stable and fast with an index.

**Versioning:** `/v1/` in the path or a header. Prefer backward-compatible additive changes; deprecate with notice.

**Security and control:** authentication, authorization, input validation, rate limiting, TLS.

**Long jobs:** return `202 Accepted` with a job ID; the client polls or receives a webhook.

**🟠 TL;DR:** REST outside, gRPC inside, GraphQL for flexible clients; cursor pagination and backward compatibility.

**🟣 Key mappings:**

- Internal low latency → gRPC
- Over-fetching → GraphQL
- Infinite scroll → cursor
- Long-running task → 202 and job ID

---

### 🔷 Q17: Polling vs long polling vs SSE vs WebSockets vs webhooks

**🟢 Polished answer:**

| Technique | Direction | How | Best for |
|---|---|---|---|
| **Short polling** | Client pulls | Ask every N seconds | Infrequent status checks |
| **Long polling** | Client pulls | Server holds request until data or timeout | Near real time, simple fallback |
| **SSE** | Server → client | One long HTTP stream, auto-reconnect | Notifications, live scores, LLM token streaming |
| **WebSocket** | Both ways | Upgraded persistent TCP connection | Chat, games, collaboration |
| **Webhook** | Server → server | HTTP callback on an event | Payment and integration events |

**Scaling persistent connections**

- Connections are stateful; keep a registry of which server holds which user.
- Use a **pub/sub** backplane (Redis, Kafka) to route messages between servers.
- Send heartbeats, and reconnect with backoff and jitter.
- Drain connections gradually during deployments.

**🟠 TL;DR:** One-way push → SSE; two-way → WebSocket; server-to-server events → webhooks.

**🟣 Key mappings:**

- Live dashboard → SSE
- Multiplayer or chat → WebSocket
- Payment gateway callback → webhook
- Old proxies or clients → long polling

---

### 🔷 Q18: Design a notification system (push, SMS, email)

**🟢 Polished answer:**

**Requirements:** multiple channels, templates, user preferences, priority, scheduling, retries, no duplicate spam.

```
Producers -> Notification API -> validate, preferences, dedupe, rate limit
                 |
                 v
        Priority queues per channel
          |          |          |
        Push        SMS       Email   workers
          |          |          |
       APNs/FCM   SMS vendor  Email vendor
                 |
                 +-> Delivery status store, DLQ
```

**Key decisions**

- **Separate queues per channel** so a slow email vendor does not delay OTPs.
- **Priority:** OTP and security alerts above marketing.
- **Idempotency:** dedupe on `eventId + userId + channel`.
- **Retries** with backoff, then DLQ; **fail over** to a second provider.
- **Preferences:** opt-outs, quiet hours, frequency caps.
- **Broadcasts** to millions: split the audience into batches and throttle to vendor limits.
- **Tracking:** sent, delivered, opened, via vendor callbacks.

You cannot guarantee exactly-once delivery to a phone or inbox; aim for at-least-once with deduplication.

**🟠 TL;DR:** API → per-channel priority queues → workers → providers, with preferences, dedupe, retries and tracking.

**🟣 Key mappings:**

- OTP delayed by campaign → priority queues
- Vendor outage → secondary provider
- Spam complaints → frequency cap

---

### 🔷 Q19: Design a video streaming platform (YouTube / Netflix)

**🟢 Polished answer:**

**Requirements:** upload, process, stream smoothly worldwide, search, view counts.

**Upload pipeline**

```
Client -> API (get pre-signed URL) -> Object store (chunked, resumable upload)
                                          |
                                     Event -> Queue -> Transcoding DAG
                                          |   (split, encode, thumbnails, checks)
                                          v
                              Encoded segments -> Object store -> CDN
                                          |
                                     Metadata DB
```

**Playback:** the player fetches a **manifest**, then small segments of a few seconds. **Adaptive bitrate streaming (HLS, DASH)** switches quality based on bandwidth.

**Why split into segments:** parallel transcoding, fast start, seeking, and retry of only the failed piece.

**CDN strategy:** popular videos at the edge; long-tail served from origin or regional caches. Cost is dominated by **bandwidth**.

**Metadata:** sharded relational or wide-column DB plus cache. Search uses an inverted index.

**View counts:** stream events to Kafka and aggregate; do not update one DB row per view.

**Extras:** DRM, signed URLs, deduplication, moderation, recommendations.

**🟠 TL;DR:** Chunked upload → async parallel transcoding → object store → CDN → adaptive bitrate playback.

**🟣 Key mappings:**

- Varying networks → adaptive bitrate
- Large upload → chunked and resumable
- Global latency → CDN
- Heavy processing → queue and workers

---

### 🔷 Q20: Design a ride-hailing service (Uber / Ola)

**🟢 Polished answer:**

**Requirements:** drivers stream location; riders see nearby drivers, get a fare and ETA, request and track a trip, pay.

**Scale insight:** 1 million active drivers updating every 4 seconds ≈ **250,000 writes per second**.

```
Driver app -> Location service -> In-memory geo index (by cell)
Rider app  -> Trip service -> Matching service -> geo index
                                  |
                                  +-> ETA and pricing services
Trip events -> Kafka -> billing, analytics
```

**Geospatial indexing**

- **Geohash:** encodes latitude and longitude into a string; shared prefixes usually mean nearby. Also check **neighbouring cells**.
- **Quadtree:** splits dense areas further.
- **H3 or S2:** hexagonal or spherical cells; Uber built H3.

**Matching:** find candidates in nearby cells, rank by road ETA, offer to a driver with a timeout. **Atomically** move the driver from `AVAILABLE` to `OFFERED` so two riders cannot get the same driver.

**Trip state machine:** requested → matched → arrived → in progress → completed or cancelled. Persist this durably.

**Storage:** latest location in memory (ephemeral), trips and payments in a transactional DB, location history in a wide-column store or data lake.

**Sharding:** by city or region, since matching is local.

**🟠 TL;DR:** High-rate location updates into an in-memory cell index; match atomically; keep trip state durable.

**🟣 Key mappings:**

- “Find nearby” → geohash, quadtree, H3
- Double assignment → atomic status change
- Surge pricing → demand and supply per cell
- Frequent location writes → memory, not the primary DB

---

### 🔷 Q21: Design a file storage and sync service (Dropbox / Google Drive)

**🟢 Polished answer:**

**Requirements:** upload, download, sync across devices, share, version history, offline edits.

**Central idea:** split files into **chunks** (for example 4 MB) identified by a content hash.

- Upload only changed chunks (**delta sync**).
- Resume interrupted transfers.
- **Deduplicate** identical chunks.

```
Client (watcher, chunker, local DB)
   |-> Metadata service -> Metadata DB (files, versions, chunk lists, ACLs)
   |-> Block service    -> Object storage
   <-- Notification service (long polling or WebSocket)
```

**Upload flow:** client hashes chunks → asks which are missing → uploads those → commits a new file version atomically.

**Sync:** other devices are notified, fetch the change list since their **cursor**, and download missing chunks.

**Conflicts:** if the base version is stale, keep both as a “conflicted copy” rather than silently overwriting.

**Metadata** needs strong consistency, so use a relational DB sharded by user or namespace.

**Also:** encryption, sharing permissions, quotas, cold storage for old versions, garbage collection of unreferenced chunks.

**🟠 TL;DR:** Chunk + hash + metadata DB + object store + change notifications.

**🟣 Key mappings:**

- Small edit to a big file → delta sync
- Same file from many users → dedup by hash
- Concurrent offline edits → version conflict copy

---

### 🔷 Q22: Design a payment system

**🟢 Polished answer:**

**Priority:** correctness over latency. Never lose money, never charge twice, always be auditable.

```
Client -> Payment API -> Payment orchestrator -> PSP / bank
                |                 |
                +-> Payments DB   +-> Ledger (double-entry)
                        |
                        +-> Outbox -> Kafka -> notifications, orders
Reconciliation job <-> PSP settlement files
```

**Essentials**

- **Idempotency key** on every payment request and every PSP call.
- **State machine:** `CREATED → PENDING → SUCCESS or FAILED → REFUNDED`.
- **Double-entry ledger:** every transaction has equal debits and credits; entries are append-only.
- **Unknown outcomes:** on timeout stay `PENDING`, then query the PSP or wait for its webhook. Never assume failure.
- **Webhooks:** verify signatures and handle duplicates and out-of-order delivery.
- **Reconciliation:** compare internal records with bank or PSP reports daily.
- Store money as **integer minor units** (paise, cents), never floating point.
- **Security:** tokenize card data to reduce PCI DSS scope; encrypt; audit.

**🟠 TL;DR:** ACID DB, idempotency, ledger, state machine, reconciliation.

**🟣 Key mappings:**

- Double charge → idempotency key
- Timeout → pending and verify
- Audit → append-only ledger
- Mismatch with bank → reconciliation

---

### 🔷 Q23: What are CDNs and object storage, and how do they serve static and media content?

**🟢 Polished answer:**

**Object storage** (S3 style) holds blobs with metadata in a flat namespace: very durable, cheap and scalable. Not for low-latency transactional updates.

**CDN:** edge servers near users cache content from the origin.

| CDN model | How | Best for |
|---|---|---|
| **Pull** | Edge fetches on first miss | Most websites |
| **Push** | You upload to the CDN in advance | Large, predictable releases |

**Cache control:** `Cache-Control` and `ETag` headers; **versioned file names** (`app.9f2c.js`) are better than purging.

**Direct upload pattern**

1. Client asks your API for a **pre-signed URL**.
2. Client uploads straight to object storage.
3. Storage emits an event for processing.
4. DB stores only the object key and metadata.

This keeps large files out of your app servers. Use **signed URLs** for private content and lifecycle rules to move old data to cold tiers.

**🟠 TL;DR:** Blobs in object storage, metadata in DB, delivery through CDN.

**🟣 Key mappings:**

- Images and video → object store and CDN
- Large uploads → pre-signed URL and multipart
- Stale asset → versioned filename
- Private content → signed URL

---

### 🔷 Q24: Design a distributed unique ID generator

**🟢 Polished answer:**

**Requirements:** unique, high throughput, ideally roughly time-ordered and compact.

| Option | Pros | Cons |
|---|---|---|
| **DB auto-increment** | Simple | Bottleneck; hard across shards |
| **UUID v4** | No coordination | 128-bit, random, poor index locality |
| **UUID v7** | Time-ordered, no coordination | Still 128-bit |
| **Ticket server ranges** | Simple, compact | Gaps; allocator must be available |
| **Snowflake** | 64-bit, time-sortable, fast | Depends on clocks and worker IDs |

**Snowflake layout**

```
| 1 bit sign | 41 bits timestamp (ms) | 10 bits worker | 12 bits sequence |
```

- About **69 years** of timestamps from a custom epoch.
- **1,024** workers, **4,096** IDs per millisecond each.

**Clock rollback:** refuse to issue or wait until time catches up. Assign worker IDs through a coordinator such as ZooKeeper or etcd.

Snowflake IDs are only **roughly** ordered across machines.

**🟠 TL;DR:** Snowflake for compact sortable IDs; UUID v7 when you want no coordination.

**🟣 Key mappings:**

- Sortable 64-bit → Snowflake
- No coordinator → UUID
- Short codes → Base62 of numeric ID

---

### 🔷 Q25: Design a ticket booking system (BookMyShow / Ticketmaster). How do you prevent double booking?

**🟢 Polished answer:**

**Requirements:** browse events, view seat map, hold seats, pay, confirm. No seat is ever sold twice, even in a flash rush.

**Flow**

```
Browse (cache/CDN) -> Waiting room -> Hold seats (with TTL) -> Pay -> Confirm
```

**Seat states:** `AVAILABLE → HELD (expires) → BOOKED`.

**Preventing double booking**

- **Conditional update (simple and strong):**

```sql
UPDATE seats
SET status = 'HELD', held_by = ?, hold_until = ?
WHERE show_id = ? AND seat_id = ?
  AND (status = 'AVAILABLE'
       OR (status = 'HELD' AND hold_until < NOW()));
```

If zero rows change, someone else has it. For several seats, run in one transaction and require all to succeed.

- **Pessimistic locking:** `SELECT ... FOR UPDATE`; safe, more contention.
- **Optimistic locking:** version column; good when conflicts are rare.
- **Redis hold** with `SET key value NX EX 600`: fast, but the database must still enforce the final rule.

**Payment edge case:** payment succeeds after the hold expired. Recheck at confirmation; if the seat is gone, auto-refund.

**Traffic spikes:** virtual queue, rate limiting, cached seat map (slightly stale is fine; the booking step is strict).

**🟠 TL;DR:** Temporary holds plus an atomic conditional write in a transactional DB.

**🟣 Key mappings:**

- Same seat, two users → conditional update or row lock
- Abandoned cart → hold TTL
- Huge rush → virtual waiting room
- Late payment → verify and refund

---

# 🟡 TOP 50 — Questions 26 to 50

---

### 🔷 Q26: Design a distributed key-value store (Dynamo / Cassandra style)

**🟢 Polished answer:**

**Goals:** `put` and `get`, huge scale, high availability, tunable consistency.

- **Partitioning:** consistent hashing with virtual nodes.
- **Replication:** copy each key to **N** nodes across racks or zones.
- **Quorum:** with `N=3, W=2, R=2`, `W + R > N` means read and write sets overlap. This alone does not guarantee linearizability.
- **Conflicts:** last-write-wins (simple, can lose data) or **vector clocks** (detect concurrent writes).
- **Temporary failure:** **sloppy quorum** and **hinted handoff**.
- **Repair:** read repair and **Merkle tree** anti-entropy.
- **Membership:** gossip protocol.

**Storage engine (LSM tree)**

```
Write -> Commit log -> MemTable -> flush -> SSTables -> compaction
Read  -> MemTable -> Bloom filters -> SSTables
```

**🟠 TL;DR:** Consistent hashing + replication + quorum + LSM storage + repair mechanisms.

**🟣 Key mappings:**

- Always writable → leaderless and hinted handoff
- Replicas diverged → Merkle trees
- Concurrent writes → vector clocks
- Fast writes → LSM tree

---

### 🔷 Q27: Design search autocomplete (typeahead)

**🟢 Polished answer:**

**Requirements:** top 5–10 suggestions per prefix in under about 100 ms; ranked by popularity.

**Data structure:** a **trie**, with the **top K results precomputed at each node**, so lookup costs only the prefix length.

```
Query logs -> Kafka -> Aggregator (counts with time decay) -> Trie builder
                                                                |
Client -> CDN/LB -> Suggestion service -> In-memory trie <------ +
```

**Key points**

- Build the trie **offline** and swap it in atomically; do not update on every keystroke.
- Shard by prefix, balanced by traffic (some letters are far more popular).
- Client **debounces** typing and caches results.
- Add a small real-time layer for trending terms.
- Filter offensive suggestions; personalize as a separate re-ranking step.

**🟠 TL;DR:** Precomputed top-K trie in memory, updated offline, plus debouncing and caching.

**🟣 Key mappings:**

- Prefix lookup → trie
- Low latency → precomputed top K
- Trending now → stream processing
- Too many requests while typing → debounce

---

### 🔷 Q28: Design a web crawler

**🟢 Polished answer:**

**Requirements:** crawl billions of pages, be polite, avoid duplicates, refresh content.

```
Seeds -> URL frontier -> Fetchers -> Parser -> Content store
             ^                          |
             +---- URL filter and dedup <+
```

**Components**

- **Frontier:** priority queues (importance, freshness) plus **per-host queues** for politeness.
- **DNS cache** to avoid lookup bottlenecks.
- **robots.txt** compliance and per-domain rate limits.
- **URL dedup:** normalize, then check a **Bloom filter** backed by a store.
- **Content dedup:** checksum for exact copies, **SimHash** for near duplicates.
- **Spider traps:** limit depth and URL length.
- **Fault tolerance:** checkpoint the frontier; partition by host hash.

**Estimate:** 1 billion pages per month ≈ 400 pages per second; at 100 KB each ≈ 100 TB per month.

**🟠 TL;DR:** A BFS at scale with a polite prioritized frontier and two levels of dedup.

**🟣 Key mappings:**

- Don’t overload a site → per-host queue
- Seen this URL? → Bloom filter
- Similar page? → SimHash

---

### 🔷 Q29: Design a distributed cache (like Redis Cluster)

**🟢 Polished answer:**

- **API:** `get`, `set` with TTL, `delete`.
- **Single node:** hash map + doubly linked list gives **O(1) LRU**.
- **Partitioning:** consistent hashing. Redis Cluster instead uses **16,384 hash slots** assigned to nodes.
- **Routing:** smart client, or a proxy.
- **Availability:** primary with replicas and automatic failover. Asynchronous replication can lose recent writes.
- **Persistence (optional):** snapshots (**RDB**) and append-only file (**AOF**).
- **Expiry:** lazy check on read plus periodic sampling.
- **Hot keys:** local caching or key replication.

**Redis vs Memcached:** Redis has rich data structures, persistence and replication; Memcached is a simple multithreaded key-value cache.

**🟠 TL;DR:** Hash map + LRU per node, hash slots or consistent hashing across nodes, replicas for failover.

**🟣 Key mappings:**

- O(1) LRU → hash map + doubly linked list
- Rebalancing → hash slots
- Leaderboard → Redis sorted set

---

### 🔷 Q30: How does database indexing work? B-tree vs LSM tree

**🟢 Polished answer:**

An index avoids scanning the whole table, at the cost of extra storage and slower writes.

| Aspect | B-tree (B+ tree) | LSM tree |
|---|---|---|
| Writes | Update pages in place | Append to memory, flush sorted files |
| Reads | Predictable and fast | May check several files |
| Best for | Read-heavy, transactional | Write-heavy |
| Used by | PostgreSQL, MySQL InnoDB | Cassandra, RocksDB |

**Index types**

- **Clustered:** table rows are stored in index order.
- **Secondary:** points to the row or primary key.
- **Composite:** `(a, b, c)` helps queries on `a`, or `a, b` (leftmost prefix).
- **Covering:** answers the query from the index alone.
- **Hash:** equality only. **Inverted:** text search.

**Tuning:** use `EXPLAIN`, index filter and join columns, avoid indexing very low-selectivity columns alone, and remove unused indexes.

**🟠 TL;DR:** B-trees favour reads, LSM trees favour writes; index for your actual queries.

**🟣 Key mappings:**

- Range query → B+ tree
- Heavy ingestion → LSM
- Slow query → `EXPLAIN`
- Multi-column filter → composite index

---

### 🔷 Q31: Explain isolation levels and concurrency control

**🟢 Polished answer:**

| Level | Prevents |
|---|---|
| **Read uncommitted** | Almost nothing |
| **Read committed** | Dirty reads |
| **Repeatable read** | Also non-repeatable reads |
| **Serializable** | Also phantoms and write skew |

Actual behaviour varies by database. PostgreSQL defaults to read committed, MySQL InnoDB to repeatable read.

**Anomalies**

- **Lost update:** two read-modify-writes overwrite each other.
- **Write skew:** two transactions read the same condition, update different rows and together break a rule.

**Controls**

- **Pessimistic:** lock first (`SELECT ... FOR UPDATE`).
- **Optimistic:** `UPDATE ... WHERE version = ?`, retry on failure.
- **MVCC:** keeps row versions so readers do not block writers.
- **Deadlocks:** lock in a consistent order and retry the victim.

**🟠 TL;DR:** Higher isolation gives safety at the cost of concurrency; choose per transaction.

**🟣 Key mappings:**

- High contention → pessimistic lock
- Rare conflicts → optimistic lock
- Write skew → serializable
- Counter increment → atomic update

---

### 🔷 Q32: How does Kafka work internally? (Partitions, consumer groups, ordering)

**🟢 Polished answer:**

- A **topic** is split into **partitions**, each an append-only log on a **broker**.
- Messages have an **offset**. The same key goes to the same partition while the partition count is unchanged.
- **Ordering** is guaranteed only within a partition.
- In a **consumer group**, each partition is read by one consumer, so partitions cap parallelism. Different groups read independently.
- **Replication:** one leader per partition plus followers; the **ISR** is the set in sync.
- **Durability:** `acks=all` with `min.insync.replicas=2`.
- **Offsets:** commit after processing for at-least-once.
- **Rebalancing** happens when consumers join or leave.
- Newer versions use **KRaft** instead of ZooKeeper.

**Why fast:** sequential disk I/O, page cache, batching, compression, zero-copy transfer.

**🟠 TL;DR:** A partitioned, replicated log; partitions give scale and per-key ordering.

**🟣 Key mappings:**

- Order per user → key by `userId`
- More consumer throughput → more partitions
- No data loss → `acks=all`
- Keep latest value per key → log compaction

---

### 🔷 Q33: Explain consensus and leader election (Raft, Paxos)

**🟢 Polished answer:**

**Consensus** lets nodes agree on a value or log despite failures.

**Raft**

1. Nodes are followers, candidates or a leader.
2. Without heartbeats, a follower times out, starts a new **term** and requests votes.
3. A **majority** elects the leader; randomized timeouts reduce split votes.
4. The leader replicates log entries; an entry from its term is **committed** once on a majority.

A cluster of **2f + 1** nodes tolerates **f** crash failures (5 nodes tolerate 2).

**Paxos** solves the same problem and is harder to understand. **ZooKeeper** uses ZAB; **etcd** uses Raft.

**Uses:** leader election, configuration, locks, metadata. Keep heavy application data out of consensus clusters.

**🟠 TL;DR:** Majority quorum agreement; use etcd or ZooKeeper rather than building your own.

**🟣 Key mappings:**

- Exactly one leader → consensus
- Tolerate 2 failures → 5 nodes
- Split brain → majority quorum

---

### 🔷 Q34: How do you implement a distributed lock?

**🟢 Polished answer:**

First ask whether you need one; a unique constraint or conditional update is often enough.

- **Redis:** `SET lock:x <token> NX PX 30000`; release with a script that deletes only if the token matches.
- **ZooKeeper / etcd:** ephemeral nodes or leases backed by consensus.
- **Database:** row lock or advisory lock.

**The danger:** a process pauses (for example during garbage collection), its lease expires, another takes the lock, and then both write.

**Fix: fencing tokens.** The lock service issues an increasing number, and the storage layer rejects older ones.

**Efficiency locks** (avoid duplicate work) can tolerate Redis. **Correctness locks** need consensus plus fencing. Redlock’s safety guarantees are debated.

**🟠 TL;DR:** Lease + unique owner token; add fencing when correctness matters.

**🟣 Key mappings:**

- Stale lock holder → fencing token
- Crashed holder → TTL or lease
- Run a cron once → lock or leader election

---

### 🔷 Q35: How do you handle hot keys, hot partitions and the celebrity problem?

**🟢 Polished answer:**

**Detect** using per-key and per-shard metrics or sampling.

**Hot reads**

- Local in-process cache with short TTL.
- Replicate the key across cache nodes.
- CDN for public content.
- **Request coalescing** so one backend call serves many waiters.

**Hot writes**

- **Key salting:** split `post123` into `post123#0` to `post123#9`, then sum on read.
- Buffer and batch increments.
- Queue writes to smooth bursts.

**Skewed data:** use composite partition keys (`chatId + month`), split shards dynamically, or give very large tenants dedicated shards.

**Celebrity fan-out:** pull their posts at read time.

**🟠 TL;DR:** Replicate hot reads, split hot writes, special-case outliers.

**🟣 Key mappings:**

- One key, many reads → local cache
- One key, many writes → salting
- Time-based partition hotspot → composite key

---

### 🔷 Q36: Load balancer vs reverse proxy vs API gateway vs service mesh

**🟢 Polished answer:**

| Component | Main job |
|---|---|
| **Load balancer** | Distribute traffic among instances |
| **Reverse proxy** | Front servers: TLS, caching, compression |
| **API gateway** | API entry point: auth, rate limits, routing, aggregation |
| **Service mesh** | Service-to-service traffic: mTLS, retries, telemetry via proxies |

A **forward proxy** acts for clients; a **reverse proxy** acts for servers.

- **North-south** traffic (client to system) → gateway.
- **East-west** traffic (service to service) → mesh.
- **BFF (Backend for Frontend):** a tailored API per client type.
- **Service discovery:** a registry or DNS tracks live instances.

Keep business logic out of the gateway, and run it redundantly.

**🟠 TL;DR:** Overlapping tools with different focus: spread, shield, manage APIs, manage internal traffic.

**🟣 Key mappings:**

- Central auth and limits → API gateway
- mTLS between services → service mesh
- Different mobile and web payloads → BFF

---

### 🔷 Q37: How do you design authentication and authorization? (Sessions, JWT, OAuth, SSO)

**🟢 Polished answer:**

**Authentication** = who you are. **Authorization** = what you may do.

| Method | Pros | Cons |
|---|---|---|
| **Server session** | Easy revocation | Needs shared session store |
| **JWT** | Verified without lookup | Hard to revoke before expiry |

**Practical pattern:** short-lived access token (≈ 15 minutes) + rotating, revocable **refresh token**.

- **OAuth 2.0:** delegated authorization. **OpenID Connect:** adds identity on top. Use **Authorization Code with PKCE**.
- **SSO:** OIDC or SAML.
- **Authorization models:** **RBAC** (roles), **ABAC** (attributes), **ReBAC** (relationships).
- **Passwords:** hash with Argon2id or bcrypt and a salt.
- **Cookies:** `HttpOnly`, `Secure`, `SameSite`.
- **Services:** mTLS or signed service tokens.

A JWT payload is only encoded, not encrypted, so keep secrets out of it.

**🟠 TL;DR:** Short access token, revocable refresh token, OIDC for login, check permissions on every request.

**🟣 Key mappings:**

- “Login with Google” → OIDC
- Third-party API access → OAuth 2.0
- Instant logout → sessions or denylist

---

### 🔷 Q38: How do you monitor and observe a distributed system?

**🟢 Polished answer:**

**Three pillars**

- **Metrics:** numbers over time (Prometheus, Grafana).
- **Logs:** structured events (ELK, Loki).
- **Traces:** one request across services (OpenTelemetry, Jaeger).

**Golden signals:** latency, traffic, errors, saturation. **RED** for services; **USE** for resources.

**Good practice**

- Propagate a **correlation or trace ID**.
- Track percentiles (p50, p95, p99), not only averages.
- Alert on user-facing symptoms and **SLO burn rate**, with runbooks.
- Sample traces; never log passwords or card data.

**🟠 TL;DR:** Metrics say something is wrong, traces say where, logs say why.

**🟣 Key mappings:**

- Slow request across services → tracing
- Alert noise → SLO-based alerts
- Tail latency → p99

---

### 🔷 Q39: Design a search system (inverted index, Elasticsearch)

**🟢 Polished answer:**

An **inverted index** maps each term to the documents containing it.

```
"cache" -> [doc1, doc7]
"queue" -> [doc2, doc7]
```

**Indexing:** tokenize → lowercase → remove or handle stop words → stem → index.

**Ranking:** **BM25**, plus signals such as popularity and freshness; optionally ML re-ranking or vector (semantic) search.

**Scaling:** split into shards with replicas. A query is **scattered** to shards and results **gathered** and merged.

**Keeping in sync:** primary DB → CDC → Kafka → indexer → search cluster. Search is eventually consistent and is **not the source of truth**.

**🟠 TL;DR:** Inverted index, sharded and replicated, fed asynchronously from the primary DB.

**🟣 Key mappings:**

- Full-text search → inverted index
- Typos → fuzzy matching
- Meaning-based search → vector index
- Sync DB and index → CDC

---

### 🔷 Q40: Design a flash sale / e-commerce inventory and order system

**🟢 Polished answer:**

**Challenge:** 100,000 users, 1,000 items, no overselling.

```
CDN -> Waiting room / rate limit -> Order API -> Redis stock counter
                                                    |
                                            success -> Queue -> Order workers -> DB
                                            fail    -> "Sold out"
```

- Preload stock into Redis; **atomically decrement** with a Lua script that rejects below zero.
- One purchase per user with a dedupe key.
- The DB remains authoritative: `UPDATE stock SET qty = qty - 1 WHERE id = ? AND qty > 0`.
- **Reservation with expiry** until payment; release on failure.
- Reconcile Redis and DB.

**General e-commerce:** catalog (document DB + search + CDN), cart (key-value), orders and payments (relational), Saga across them.

**🟠 TL;DR:** Filter traffic early, decrement atomically, create orders asynchronously.

**🟣 Key mappings:**

- Overselling → atomic conditional decrement
- Spike → queue and waiting room
- Unpaid order → release reservation

---

### 🔷 Q41: Design a Top-K / trending system (trending hashtags, top videos)

**🟢 Polished answer:**

**Goal:** the K most frequent items in the last minute, hour or day.

```
Events -> Kafka (keyed by item) -> Stream processor (windowed counts)
       -> local top K per partition -> merger -> Redis -> API
```

- **Exact:** hash map + min-heap of size K.
- **Approximate:** **Count-Min Sketch** + heap, with bounded memory; it can overestimate but not underestimate.
- **Windows:** tumbling, hopping or sliding.
- **Trending is growth, not volume:** compare with a baseline.
- **Exact history:** batch job over the data lake.

**🟠 TL;DR:** Stream aggregate by window; use sketches when cardinality is huge.

**🟣 Key mappings:**

- Memory too large → Count-Min Sketch
- Keep K largest → min-heap
- Last 5 minutes → sliding window

---

### 🔷 Q42: Design an ad click event aggregator

**🟢 Polished answer:**

**Requirements:** ingest billions of clicks, aggregate per ad per minute, accurate for billing, queryable.

```
Click -> Collector -> Kafka -> Flink (dedupe, window) -> OLAP (ClickHouse, Druid)
                        |
                        +-> Raw events in object storage -> Batch recompute
```

- Deduplicate with a unique `clickId`.
- Use **event time** with **watermarks** for late events.
- Checkpoints and transactional or idempotent sinks for effectively-once results.
- Salt hot ad IDs.
- Keep **raw data** to replay and reconcile billing.

**🟠 TL;DR:** Stream for fresh numbers, raw storage and batch reconciliation for correctness.

**🟣 Key mappings:**

- Late events → watermarks
- Duplicate clicks → `clickId`
- Fast aggregates → OLAP store

---

### 🔷 Q43: How do you design multi-region systems and disaster recovery? (RPO / RTO)

**🟢 Polished answer:**

- **RPO:** how much data you can afford to lose.
- **RTO:** how long you can be down.

| Strategy | RTO | Cost |
|---|---|---|
| **Backup and restore** | Hours or more | Low |
| **Pilot light** | Tens of minutes or more | Low to medium |
| **Warm standby** | Minutes | Medium to high |
| **Active-active** | Near zero | Highest |

**Active-active challenges:** write conflicts and cross-region latency. Common solution: give each user a **home region** that owns their writes. Alternative: globally consistent databases, paying latency per write.

Use geo-DNS or anycast for routing, respect data residency, and **rehearse failover**. Replication is not a backup, because deletions replicate too.

**🟠 TL;DR:** Pick RPO and RTO from business need, then pay for only that much redundancy.

**🟣 Key mappings:**

- Zero data loss → synchronous replication
- Global low latency → multi-region
- Accidental delete → point-in-time backup

---

### 🔷 Q44: How do you deploy and migrate schemas with zero downtime?

**🟢 Polished answer:**

**Deployment strategies**

- **Rolling:** replace instances gradually.
- **Blue-green:** switch between two environments; instant rollback.
- **Canary:** small share of traffic first.
- **Feature flags:** separate deploy from release.

**Expand and contract migration**

1. Add the new column or table (backward compatible).
2. Write to both old and new.
3. **Backfill** in small batches.
4. Verify, then switch reads.
5. Stop old writes.
6. Remove the old structure later.

Old and new code run together during rollout, so APIs, events and schemas must be compatible both ways. **Resharding** follows the same pattern: copy, catch up through change logs, verify, cut over.

**🟠 TL;DR:** Never make a breaking change in one step.

**🟣 Key mappings:**

- Rename column → expand and contract
- Risky release → canary
- Instant rollback → blue-green

---

### 🔷 Q45: Design a collaborative editor (Google Docs)

**🟢 Polished answer:**

**Requirements:** many users edit at once, see cursors, converge to the same document, keep history.

| Technique | Idea | Note |
|---|---|---|
| **OT** | Transform operations against concurrent ones | Usually needs a central server |
| **CRDT** | Data type that merges in any order | Good offline and P2P; extra metadata |

```
Clients <=WS=> Collaboration server (one owner per document)
                    |-> Operation log
                    |-> Periodic snapshots
```

- Route all editors of a document to the same server.
- Apply locally first, then sync (**optimistic UI**).
- Load = latest snapshot + later operations.
- Cursor and presence data are ephemeral.

**🟠 TL;DR:** WebSockets + OT or CRDT + operation log with snapshots.

**🟣 Key mappings:**

- Concurrent edits → OT or CRDT
- Offline-first → CRDT
- Version history → operation log

---

### 🔷 Q46: Design a proximity service (Yelp / nearby places)

**🟢 Polished answer:**

**Requirements:** find businesses within a radius; data changes rarely, reads are heavy. This differs from ride-hailing, where locations change constantly.

**Options:** bounding box on two indexes (inefficient), **geohash**, **quadtree**, **R-tree** (PostGIS).

| Geohash length | Cell size (approx.) |
|---|---|
| 4 | 39 km × 20 km |
| 5 | 5 km × 5 km |
| 6 | 1.2 km × 0.6 km |

**Query:** compute the user’s cell and its neighbours → fetch IDs → filter by exact distance → rank.

Cache cell → business IDs, add read replicas, and expand the radius if results are too few.

**🟠 TL;DR:** Index space into cells, search neighbours, then filter precisely.

**🟣 Key mappings:**

- Static places → geohash and cache
- Uneven density → quadtree
- Boundary misses → neighbour cells

---

### 🔷 Q47: Design a distributed job scheduler

**🟢 Polished answer:**

**Requirements:** one-time and recurring jobs, on-time execution, retries, no lost jobs.

```
API -> Job DB (next_run_at index) -> Scheduler (partitioned) -> Queue -> Workers
                 ^                                                        |
                 +------------------ status and heartbeat ----------------+
```

- Schedulers claim due jobs atomically (`FOR UPDATE SKIP LOCKED`).
- Workers hold a **lease** and heartbeat; expired leases are retried.
- Execution is **at-least-once**, so jobs must be idempotent.
- Exponential backoff, max attempts, DLQ.
- Priorities, per-tenant fairness, and dependency graphs (DAG) if needed.

**🟠 TL;DR:** Durable job table + queue + leased workers + idempotency.

**🟣 Key mappings:**

- Worker died → lease expiry
- Double pickup → atomic claim
- Delayed tasks → time index or delay queue

---

### 🔷 Q48: What are Bloom filters and other probabilistic data structures?

**🟢 Polished answer:**

They trade a little accuracy for large memory savings.

| Structure | Question | Error |
|---|---|---|
| **Bloom filter** | Is it in the set? | False positives, no false negatives |
| **Count-Min Sketch** | How often? | May overestimate |
| **HyperLogLog** | How many unique? | ≈ 1% (about 0.81% in Redis, using 12 KB) |

A Bloom filter sets k hash positions in a bit array. About **10 bits per item** gives ≈ 1% false positives. Standard Bloom filters cannot delete; counting Bloom or cuckoo filters can.

**🟠 TL;DR:** Use them when “probably” is good enough and memory matters.

**🟣 Key mappings:**

- Avoid useless disk reads → Bloom filter
- Daily unique visitors → HyperLogLog
- Frequency in a stream → Count-Min Sketch

---

### 🔷 Q49: Explain CQRS and event sourcing

**🟢 Polished answer:**

**CQRS:** separate the write model from read models.

```
Command -> Write model -> Event -> Projectors -> Read models (cache, search, reports)
```

**Event sourcing:** store the sequence of events as the truth (`Deposited`, `Withdrawn`); current state is derived by replay, sped up by **snapshots**.

**Benefits:** audit trail, rebuildable views, independent read scaling.

**Costs:** eventual consistency, event schema versioning, harder deletion of personal data, more moving parts.

The two are often combined but **independent**. Do not use them for simple CRUD.

**🟠 TL;DR:** CQRS splits reads and writes; event sourcing keeps history as the source of truth.

**🟣 Key mappings:**

- Very different read and write shapes → CQRS
- Full audit and replay → event sourcing
- Slow replay → snapshots

---

### 🔷 Q50: What happens when you type a URL and press Enter?

**🟢 Polished answer:**

1. Browser parses the URL and checks HSTS and its cache.
2. **DNS:** browser → OS → resolver → root → TLD → authoritative server.
3. **Connection:** TCP three-way handshake (or QUIC for HTTP/3).
4. **TLS handshake:** verify certificate, agree on keys.
5. **HTTP request** goes through CDN, load balancer, reverse proxy or gateway.
6. **Application** checks cache and database and builds a response.
7. **Browser** parses HTML, builds DOM and CSSOM, runs JavaScript, renders, fetches further assets.

Mention optimizations at each step: DNS caching, connection reuse, CDN, compression, lazy loading.

**🟠 TL;DR:** DNS → TCP/QUIC → TLS → HTTP → server → render.

**🟣 Key mappings:**

- Slow first byte → backend or network distance
- Repeated handshakes → keep-alive
- Global users → CDN and anycast

---

# 🟢 TOP 100 — Questions 51 to 100

---

### 🔷 Q51: Design a ChatGPT-like LLM chat application

**🟢 Polished answer:**

**Requirements:** send prompts, stream replies, keep history, control cost and abuse.

```
Client -> Gateway (auth, token limits) -> Chat service -> history DB
                                              |
                              safety checks -> Inference router -> GPU model servers
Client <------------- SSE token stream -------+
```

- **Continuous batching** raises GPU utilization.
- **Prompt (prefix) caching** and KV cache reuse cut latency and cost.
- Manage the **context window** by truncating or summarizing history.
- Queue with priorities; route simple requests to smaller models.
- **Metrics:** time to first token, tokens per second, GPU utilization, cost per request.
- Rate limit by **tokens**, not only requests.

**🟠 TL;DR:** Stream over SSE, batch on GPUs, cache prefixes, meter tokens.

**🟣 Key mappings:**

- Slow full response → streaming
- GPUs scarce → queueing and batching
- Long chats → summarization

---

### 🔷 Q52: Design a RAG (Retrieval-Augmented Generation) system

**🟢 Polished answer:**

**Goal:** answer from private or fresh documents without retraining the model.

```
Ingest: Documents -> parse -> chunk -> embed -> vector and keyword index
Query:  Question -> embed -> retrieve top K -> re-rank -> prompt + context -> LLM
```

- **Hybrid search** (BM25 + vectors) usually beats either alone on mixed queries.
- Chunk size and overlap strongly affect quality.
- **ANN indexes** such as HNSW trade recall for speed.
- Enforce **document permissions at retrieval time**.
- Cite sources, evaluate retrieval and answers separately, and guard against prompt injection from documents.

**🟠 TL;DR:** Index chunks, retrieve relevant ones, let the model answer from them.

**🟣 Key mappings:**

- Private knowledge → RAG
- Semantic similarity → embeddings and vector DB
- Exact IDs or names → keyword search

---

### 🔷 Q53: Design a photo sharing app (Instagram)

**🟢 Polished answer:**

**Features:** upload, follow, feed, likes, comments, stories.

- Upload through **pre-signed URL** to object storage.
- Workers create multiple sizes and formats; serve by CDN.
- Metadata in a sharded DB; follow graph indexed both ways.
- Feed uses **hybrid fan-out** (see Q9).
- Likes and comment counts are aggregated asynchronously.
- **Stories** expire by TTL (24 hours).

**🟠 TL;DR:** A media pipeline plus a news feed.

**🟣 Key mappings:**

- Many image sizes → async processing
- Expiring content → TTL

---

### 🔷 Q54: Design a metrics monitoring and alerting system

**🟢 Polished answer:**

```
Agents -> Collectors -> Queue -> Stream aggregation -> Time-series DB
                                                        |-> Dashboards
                                                        +-> Alert evaluator -> Notifier
```

- **Pull** (Prometheus) simplifies health detection; **push** suits short-lived jobs.
- **Downsample** and tier old data.
- Watch **cardinality**: labels such as `userId` explode series count.
- Deduplicate, group and silence alerts.
- The monitoring system must not depend on what it monitors.

**🟠 TL;DR:** Collect → store as time series → downsample → alert.

**🟣 Key mappings:**

- Series explosion → limit labels
- Long retention → downsampling
- Alert storm → grouping

---

### 🔷 Q55: Design a distributed logging system

**🟢 Polished answer:**

```
Services -> Log agent -> Kafka -> Processors (parse, mask) -> Index store -> Query UI
                                                     +-> Object storage (archive)
```

- Structured logs with trace IDs.
- Buffer locally and in Kafka to survive spikes.
- **Mask sensitive data** before storage.
- Hot, warm and cold tiers with retention rules.
- Index everything (fast search, costly) or index only labels (cheaper).
- Sample noisy logs; logging must never block the request path.

**🟠 TL;DR:** Async agents, Kafka buffer, indexed hot storage, cheap archive.

**🟣 Key mappings:**

- Log spikes → Kafka buffer
- Storage cost → tiering and sampling

---

### 🔷 Q56: Design a real-time leaderboard

**🟢 Polished answer:**

Use a **Redis sorted set**.

```
ZINCRBY board 10 user42
ZREVRANGE board 0 9 WITHSCORES
ZREVRANK board user42
```

- Updates and rank lookups are **O(log N)**.
- One key per period (daily, weekly).
- Persist score events in a DB to rebuild.
- For huge boards, shard by score range, or serve approximate percentile ranks.
- Define tie-breaking, and validate scores server-side to stop cheating.

**🟠 TL;DR:** Redis sorted set plus durable event storage.

**🟣 Key mappings:**

- Top 10 and my rank → sorted set
- Weekly reset → time-based keys

---

### 🔷 Q57: Design a distributed message queue from scratch

**🟢 Polished answer:**

**API:** produce, consume, acknowledge.

- **Topics and partitions** for parallelism.
- Append-only **segment files** with offset indexes.
- **Replication** per partition with a leader; configurable acknowledgements.
- **Metadata and leader election** through a consensus group.
- **Pull-based consumers** control their own pace.
- Offsets stored durably; retention by time or size.
- Batching and compression for throughput; idempotent producer to remove retry duplicates.

**🟠 TL;DR:** A replicated partitioned log with consensus for metadata.

**🟣 Key mappings:**

- Slow consumers → pull model
- Fast writes → sequential append

---

### 🔷 Q58: Design object storage (Amazon S3)

**🟢 Polished answer:**

```
Client -> API -> Auth -> Metadata service (bucket, key -> location)
                      -> Data nodes (actual bytes)
```

- Separate **metadata** from **data**.
- Durability by **replication** or **erasure coding** (less overhead, more compute on repair).
- Spread copies across failure domains.
- Checksums and background scrubbing detect corruption.
- **Multipart upload** for large files.
- Pack small objects into larger files; garbage collect deleted data.

**🟠 TL;DR:** Sharded metadata index + durable, checksummed data nodes.

**🟣 Key mappings:**

- Cheaper durability → erasure coding
- Bit rot → checksums and scrubbing

---

### 🔷 Q59: How do you count likes and views at massive scale?

**🟢 Polished answer:**

A single row updated on every event becomes a hotspot.

```
Events -> Kafka -> Aggregator (batch every few seconds) -> Counter store -> Cache
```

- **Sharded counters:** write to one of N rows, sum on read.
- Likes need a unique `(userId, postId)` record to prevent double counting.
- Views can be approximate; use HyperLogLog for unique viewers.
- Display eventually consistent totals and reconcile from raw events.

**🟠 TL;DR:** Shard and batch counters; accept slight staleness.

**🟣 Key mappings:**

- Hot row → sharded counter
- One like per user → unique key

---

### 🔷 Q60: Design a hotel reservation system (Airbnb / Booking)

**🟢 Polished answer:**

The difference from seat booking is that inventory spans a **date range**.

- Table: `inventory(hotelId, roomType, date, total, booked)`.
- One transaction updates **every night** with condition `booked < total`; if any night fails, roll back.
- Search uses a separate read index, allowed to be slightly stale; booking checks the primary DB.
- Idempotency key on booking; hold with expiry during payment.
- Cancellation returns inventory; overbooking limits are a business rule.

**🟠 TL;DR:** Per-night inventory rows updated atomically.

**🟣 Key mappings:**

- Date range → row per night
- Fast search, strict booking → separate read and write paths

---

### 🔷 Q61: Design a food delivery system (Swiggy / Zomato / DoorDash)

**🟢 Polished answer:**

**Three actors:** customer, restaurant, delivery partner.

- Services: restaurant search and menu, cart, order, payment, dispatch, tracking, notification.
- **Order state machine:** placed → accepted → preparing → picked up → delivered or cancelled.
- Geo index for nearby restaurants and partners.
- Dispatch considers preparation time, partner distance and batching of orders.
- Live tracking via WebSocket or SSE; events through Kafka; Saga for payment and refunds.

**🟠 TL;DR:** Catalog search + order state machine + geo-based dispatch.

**🟣 Key mappings:**

- Order lifecycle → state machine
- Assign partner → geo matching

---

### 🔷 Q62: Design Slack / Discord (channel-based messaging)

**🟢 Polished answer:**

Builds on chat (Q10), but channels can have very many members.

- WebSocket gateways subscribe to channels of their connected users.
- Persist once per channel, then **pub/sub** to interested gateways.
- Partition messages by `channelId + time bucket`.
- Store a **last-read pointer** per user per channel for unread counts.
- Throttle presence and typing events in large servers.
- Search through an asynchronous index with permission filtering.

**🟠 TL;DR:** Store once, fan out to connected members, track read pointers.

**🟣 Key mappings:**

- Huge channel → pull history, push live events
- Unread count → last-read pointer

---

### 🔷 Q63: Design a video conferencing system (Zoom / Meet)

**🟢 Polished answer:**

| Topology | How | Fit |
|---|---|---|
| **Mesh** | Everyone sends to everyone | 2–4 people |
| **SFU** | Server forwards streams | Most meetings |
| **MCU** | Server mixes into one stream | Weak clients, costly server |

- **WebRTC** media over UDP; separate **signaling** service.
- **STUN** finds public addresses; **TURN** relays when direct connection fails.
- **Simulcast** lets the SFU choose quality per receiver.
- Deploy media servers close to users.

**🟠 TL;DR:** WebRTC + SFU + signaling + TURN fallback.

**🟣 Key mappings:**

- Real-time media → UDP
- Large meeting → SFU with simulcast

---

### 🔷 Q64: Design a live streaming platform (Twitch / Hotstar)

**🟢 Polished answer:**

```
Broadcaster -> RTMP or SRT ingest -> Live transcoder -> segments -> CDN -> Viewers (HLS / DASH)
```

- Short or partial segments reduce delay (**low-latency HLS**).
- **Request coalescing** and origin shielding protect the origin.
- **Pre-scale** before big events; spikes are too fast for reactive scaling.
- Chat is a separate pub/sub system with sampling and rate limits.
- Degrade quality gracefully under load.

**🟠 TL;DR:** Live transcoding plus heavy CDN fan-out.

**🟣 Key mappings:**

- Millions watching one stream → CDN and origin shield
- Known event → pre-scaling

---

### 🔷 Q65: Design Google Maps routing and ETA

**🟢 Polished answer:**

- Roads form a **weighted graph**.
- Dijkstra is too slow at continental scale; use **A\*** and precomputation such as **contraction hierarchies**.
- Partition the map into tiles.
- Edge weights come from live GPS traces through stream processing, plus historical patterns.
- ETA = route cost, corrected by an ML model.
- Map tiles are precomputed and served via CDN.

**🟠 TL;DR:** Partitioned road graph, precomputed shortcuts, live traffic weights.

**🟣 Key mappings:**

- Fast shortest path → contraction hierarchies
- Traffic → stream of GPS data

---

### 🔷 Q66: Design a recommendation system

**🟢 Polished answer:**

```
Candidate generation -> Filtering -> Ranking -> Re-ranking -> Results
```

- **Candidates:** collaborative filtering, content similarity, embeddings, trending.
- **Ranking:** ML model using user, item and context features.
- **Feature store** keeps training and serving features consistent.
- Offline training plus online serving; log feedback to retrain.
- **Cold start:** popularity and content features.
- Evaluate with A/B tests.

**🟠 TL;DR:** Narrow millions to hundreds cheaply, then rank precisely.

**🟣 Key mappings:**

- New user → popular items
- Similar users → collaborative filtering

---

### 🔷 Q67: Design a digital wallet and ledger

**🟢 Polished answer:**

- **Append-only double-entry ledger** is the truth; balance is a maintained projection.
- Transfer in one transaction: debit, credit, balance check.
- Lock accounts in a consistent order to avoid deadlocks.
- Idempotency key per transfer.
- Across shards use a Saga with a pending or hold state.
- Reconcile balances against the ledger regularly; fraud and limit checks.

**🟠 TL;DR:** Ledger first, strong consistency, idempotent transfers.

**🟣 Key mappings:**

- Negative balance → conditional update
- Audit → immutable entries

---

### 🔷 Q68: Design a stock exchange matching engine

**🟢 Polished answer:**

```
Gateway -> Risk checks -> Sequencer -> Matching engine (in memory) -> Trades and market data
                             |
                             +-> Durable event log
```

- Order book per symbol with **price-time priority**.
- **Single-threaded matching per symbol** gives determinism and avoids locks.
- The sequencer gives a total order; replaying the log rebuilds state.
- Hot standby consumes the same stream.
- Microsecond latency: keep the database out of the hot path.

**🟠 TL;DR:** Sequenced input, deterministic in-memory matching, replayable log.

**🟣 Key mappings:**

- Fairness → sequencer
- Ultra low latency → single thread, in memory

---

### 🔷 Q69: Design an email service (Gmail)

**🟢 Polished answer:**

- **Sending:** API → outbound queue → SMTP servers, with retries and bounce handling.
- **Receiving:** MX servers → spam and virus filtering → mailbox store.
- **Protocols:** SMTP to send; IMAP or POP to retrieve.
- Metadata partitioned by `userId`; bodies and attachments in object storage.
- Per-user search index.
- **SPF, DKIM, DMARC** for sender authentication.

**🟠 TL;DR:** Queued SMTP pipeline plus per-user mailbox storage and search.

**🟣 Key mappings:**

- Spoofing → SPF, DKIM, DMARC
- Large attachments → object store

---

### 🔷 Q70: Design Pastebin

**🟢 Polished answer:**

- Short key generation as in the URL shortener (Q8).
- Text in **object storage**, metadata in a DB.
- Cache and CDN for popular pastes.
- Expiry by TTL or lifecycle rules.
- Size limits, rate limiting, private links, abuse scanning.

**🟠 TL;DR:** URL shortener plus blob storage.

**🟣 Key mappings:**

- Large text → object store
- Auto delete → TTL

---

### 🔷 Q71: Design an online judge (LeetCode / HackerRank)

**🟢 Polished answer:**

```
Submit -> API -> Queue -> Sandboxed workers -> Result store -> poll or push to client
```

- Run untrusted code in isolated **containers or microVMs** with CPU, memory and time limits and **no network**.
- Separate queues per language; autoscale on queue depth.
- Test cases cached on workers.
- Contests: pre-scale and keep a Redis leaderboard.

**🟠 TL;DR:** Async execution in strict sandboxes.

**🟣 Key mappings:**

- Untrusted code → sandbox
- Contest spike → queue and pre-scale

---

### 🔷 Q72: Design a nested comment system (Reddit / YouTube)

**🟢 Polished answer:**

| Model | Trade-off |
|---|---|
| **Adjacency list** (`parentId`) | Simple; deep trees need recursion |
| **Materialized path** | Easy subtree reads |
| **Closure table** | Flexible queries, more storage |

- Partition by `postId`.
- Load top-level first, replies lazily, cursor pagination.
- Precompute sort scores; soft delete to keep the tree intact.

**🟠 TL;DR:** Partition by post and page the tree lazily.

**🟣 Key mappings:**

- Show subtree → materialized path
- Deleted parent → soft delete

---

### 🔷 Q73: Design a webhook delivery system

**🟢 Polished answer:**

```
Events -> Queue per tenant or endpoint -> Delivery workers -> Customer URL
                                              |-> retry with backoff -> DLQ
```

- At-least-once; include an **event ID** for receiver dedup.
- Sign payloads with **HMAC** and a timestamp.
- Short timeouts; isolate slow endpoints.
- Disable repeatedly failing endpoints; offer replay and delivery logs.
- Block internal addresses to prevent **SSRF**.

**🟠 TL;DR:** Signed, retried, isolated, observable deliveries.

**🟣 Key mappings:**

- One slow customer → per-endpoint queue
- Forged calls → HMAC signature

---

### 🔷 Q74: Design a dating app (Tinder)

**🟢 Polished answer:**

- **Geo index** plus preference filters to build candidate decks.
- Precompute and cache decks.
- Store swipes in a write-optimized DB keyed by user pair.
- **Match check:** on a right swipe, atomically check for the reverse swipe.
- Exclude seen profiles (Bloom filter can help).
- Matches trigger notification and chat.

**🟠 TL;DR:** Geo-filtered decks, high-volume swipes, atomic match detection.

**🟣 Key mappings:**

- Don’t repeat profiles → seen set
- Simultaneous swipes → atomic check

---

### 🔷 Q75: Design an online multiplayer game backend (chess)

**🟢 Polished answer:**

- **Matchmaking** by rating and latency.
- Each game is owned by one **authoritative server**; clients send moves over WebSocket.
- Server validates moves and keeps clocks.
- Append moves to a log so another server can recover the game.
- Spectators receive updates via pub/sub.
- Fast action games use UDP with client prediction.

**🟠 TL;DR:** Server is authoritative; one owner per game.

**🟣 Key mappings:**

- Cheating → server validation
- Server crash → replay move log

---

### 🔷 Q76: TCP vs UDP, and HTTP/1.1 vs HTTP/2 vs HTTP/3

**🟢 Polished answer:**

- **TCP:** connection-based, reliable, ordered. **UDP:** connectionless, no delivery guarantee, low overhead.

| Version | Key idea |
|---|---|
| **HTTP/1.1** | Persistent connections; one response at a time in practice |
| **HTTP/2** | Multiplexed streams and header compression over TCP |
| **HTTP/3** | QUIC over UDP; avoids TCP-level head-of-line blocking between streams, faster setup |

**🟠 TL;DR:** TCP for reliability, UDP for timeliness; HTTP/3 builds reliability on UDP.

**🟣 Key mappings:**

- Live video call → UDP
- Lossy mobile network → HTTP/3

---

### 🔷 Q77: How do DNS, GeoDNS and Anycast work?

**🟢 Polished answer:**

- **DNS** maps names to addresses, cached according to TTL.
- **Records:** A, AAAA, CNAME, MX, NS, TXT.
- **GeoDNS** returns different addresses by user location.
- **Anycast** advertises one IP from many places; network routing picks a nearby one.
- DNS failover is slowed by caching.

**🟠 TL;DR:** GeoDNS chooses by answer, Anycast by routing.

**🟣 Key mappings:**

- Route to nearest region → GeoDNS or Anycast
- Slow failover → DNS TTL

---

### 🔷 Q78: What security basics should every design cover?

**🟢 Polished answer:**

- **TLS** in transit, encryption at rest with a **key management service**.
- Authentication, authorization and **least privilege**.
- Secrets in a vault, rotated, never in code.
- Input validation and parameterized queries (SQL injection, XSS, CSRF, SSRF).
- Rate limiting, audit logs, patching.
- Private networks and **zero trust** between services.

**🟠 TL;DR:** Encrypt, verify, limit, log.

**🟣 Key mappings:**

- Stolen database → encryption and hashing
- Injection → parameterized queries

---

### 🔷 Q79: How do you protect a system against DDoS and abuse?

**🟢 Polished answer:**

Defend in layers.

- **Network:** anycast and CDN absorb volume; provider scrubbing.
- **Transport:** SYN cookies and connection limits.
- **Application:** WAF, rate limits, bot detection, challenges.
- Cache aggressively, shed low-priority load, hide the origin IP.

**🟠 TL;DR:** Absorb at the edge, filter early, protect the origin.

**🟣 Key mappings:**

- Volumetric attack → anycast and CDN
- Credential stuffing → rate limit and MFA

---

### 🔷 Q80: What latency numbers should you know, and how do you cut tail latency?

**🟢 Polished answer:**

| Operation | Rough latency |
|---|---|
| Main memory access | 100 ns |
| SSD random read | 100 µs |
| Round trip in a data centre | 0.5 ms |
| Disk seek (HDD) | 10 ms |
| Cross-continent round trip | 100–200 ms |

These are orders of magnitude, not hardware specs.

**Tail latency:** with fan-out to 100 servers, even a 1% slow chance each means about 63% of requests hit at least one slow server.

**Fixes:** timeouts, **hedged requests**, less fan-out, load-aware routing, caching, isolating background work.

**🟠 TL;DR:** Memory beats disk beats network distance; watch p99.

**🟣 Key mappings:**

- Large fan-out → tail amplification
- Sequential calls → parallelize

---

### 🔷 Q81: What are backpressure and load shedding?

**🟢 Polished answer:**

- **Backpressure:** slow down producers when consumers cannot keep up (bounded queues, pull model, flow control).
- **Load shedding:** reject excess or low-priority requests early (429 or 503).
- **Graceful degradation:** turn off non-essential features.

Unbounded queues only hide overload until memory runs out.

**🟠 TL;DR:** Bound every queue and fail fast.

**🟣 Key mappings:**

- Growing queue → backpressure
- Overload → drop low priority first

---

### 🔷 Q82: How do containers, orchestration and autoscaling work?

**🟢 Polished answer:**

- **Container:** packages app and dependencies, sharing the host kernel.
- **Kubernetes:** scheduling, self-healing, discovery, rolling updates.
- **Autoscaling:** horizontal (more pods), vertical (bigger pods), cluster (more nodes).
- Scale on CPU, request rate or **queue depth**; use readiness and liveness probes.
- New instances take time, so keep headroom and use scheduled scaling for known peaks.

**🟠 TL;DR:** Declare desired state; the orchestrator maintains it.

**🟣 Key mappings:**

- Queue backlog → scale workers
- Predictable peak → scheduled scaling

---

### 🔷 Q83: When would you use serverless?

**🟢 Polished answer:**

- **Good:** spiky or infrequent traffic, event processing, small teams.
- **Poor:** long-running jobs, strict low latency, steady heavy load (often cheaper on servers).
- **Limits:** cold starts, execution time caps, statelessness, database connection exhaustion, vendor lock-in.

**🟠 TL;DR:** Pay per use and less operations, with less control.

**🟣 Key mappings:**

- Image resize on upload → function
- Too many DB connections → connection proxy

---

### 🔷 Q84: What is Change Data Capture (CDC)?

**🟢 Polished answer:**

CDC reads the database’s change log and streams changes to other systems.

```
DB log -> Debezium -> Kafka -> search index, cache, warehouse
```

- Avoids unreliable dual writes.
- At-least-once, so consumers must be idempotent.
- Needs initial snapshot and schema change handling.

**🟠 TL;DR:** Turn database changes into an event stream.

**🟣 Key mappings:**

- Keep search in sync → CDC
- Cache invalidation → CDC

---

### 🔷 Q85: How do you order events in a distributed system? (Clocks)

**🟢 Polished answer:**

- **Physical clocks** drift, even with NTP.
- **Lamport clocks:** preserve causal order, but cannot prove two events were concurrent.
- **Vector clocks:** detect concurrency, at larger size.
- **Hybrid logical clocks:** physical time plus a counter.
- **TrueTime** (Spanner): bounded clock uncertainty, waits it out.

**🟠 TL;DR:** Don’t trust wall clocks for correctness; use logical order or a sequencer.

**🟣 Key mappings:**

- Detect conflicts → vector clocks
- Total order → single sequencer or consensus

---

### 🔷 Q86: How do nodes detect failures? (Heartbeats and gossip)

**🟢 Polished answer:**

- **Heartbeats:** periodic signals; missed ones raise suspicion.
- **Gossip:** nodes exchange state with random peers; scales well and converges quickly.
- **Phi accrual detector:** gives a suspicion level instead of yes or no.
- A slow node looks like a dead one, so tune timeouts and use quorum before acting.

**🟠 TL;DR:** Heartbeats detect, gossip spreads.

**🟣 Key mappings:**

- Large cluster membership → gossip
- False failovers → longer timeout and quorum

---

### 🔷 Q87: What is a Merkle tree and where is it used?

**🟢 Polished answer:**

A tree where leaves are hashes of data blocks and each parent hashes its children.

Two replicas compare root hashes; if they differ, they descend only into mismatching branches, transferring very little data.

**Used in:** Dynamo-style anti-entropy, Git (similar idea), blockchains, file sync.

**🟠 TL;DR:** Find differences in large datasets cheaply.

**🟣 Key mappings:**

- Compare replicas → Merkle tree
- Verify integrity → root hash

---

### 🔷 Q88: OLTP vs OLAP; data warehouse vs data lake

**🟢 Polished answer:**

| Aspect | OLTP | OLAP |
|---|---|---|
| Work | Many small transactions | Large analytical scans |
| Storage | Row-oriented | Column-oriented |

- **Warehouse:** structured, modelled data (BigQuery, Snowflake, Redshift).
- **Lake:** raw data in object storage.
- **Lakehouse:** table features on top of a lake.

Never run heavy analytics on the production primary.

**🟠 TL;DR:** Separate serving from analytics.

**🟣 Key mappings:**

- Aggregate billions of rows → columnar store
- Keep raw data → data lake

---

### 🔷 Q89: Batch vs stream processing; Lambda vs Kappa architecture

**🟢 Polished answer:**

- **Batch:** bounded data, high throughput, higher latency (Spark).
- **Stream:** continuous, low latency (Flink, Kafka Streams).
- **Lambda:** batch and speed layers; accurate but two codebases.
- **Kappa:** one streaming pipeline; reprocess by replaying the log.

**🟠 TL;DR:** Batch for completeness, stream for freshness.

**🟣 Key mappings:**

- Real-time fraud → stream
- Nightly reports → batch

---

### 🔷 Q90: How does a time-series database work?

**🟢 Polished answer:**

- Append-heavy data: series labels, timestamp, value.
- **Time-partitioned** chunks make expiry cheap.
- Compression: delta-of-delta timestamps, XOR values.
- Downsampling and retention policies.
- High label cardinality is the main scaling problem.

**🟠 TL;DR:** Optimized for appends and time-range queries.

**🟣 Key mappings:**

- IoT or metrics → time-series DB
- Delete old data → drop partition

---

### 🔷 Q91: How do you store and query a social graph?

**🟢 Polished answer:**

- **Adjacency lists** in a sharded SQL or key-value store: `follows(followerId, followeeId)`, plus the reverse index.
- Cache hot neighbour lists.
- Mutual friends = set intersection.
- **Graph DB** helps with deep traversals.
- Precompute “people you may know” offline.
- Sharding a graph is hard because edges cross shards.

**🟠 TL;DR:** Adjacency lists serve most cases; graph DBs for deep queries.

**🟣 Key mappings:**

- One-hop queries → indexed table
- Multi-hop → graph DB or offline jobs

---

### 🔷 Q92: How does a distributed file system work? (GFS / HDFS)

**🟢 Polished answer:**

- **Metadata master** (NameNode) knows files and block locations.
- **Data nodes** store large blocks (HDFS default 128 MB), usually 3 replicas, rack aware.
- Clients get locations from the master, then read data directly.
- Heartbeats trigger re-replication.
- Master needs a standby and an edit log.
- Suited to large sequential reads, poor for many tiny files.

**🟠 TL;DR:** One metadata brain, many data nodes.

**🟣 Key mappings:**

- Huge files → large blocks
- Node loss → re-replication

---

### 🔷 Q93: How do you design a multi-tenant SaaS system?

**🟢 Polished answer:**

| Model | Isolation | Cost |
|---|---|---|
| **Shared tables** with `tenantId` | Low | Lowest |
| **Schema per tenant** | Medium | Medium |
| **Database per tenant** | High | Highest |

- Enforce tenant filtering centrally (row-level security).
- Per-tenant quotas prevent **noisy neighbours**.
- Move large tenants to dedicated resources.

**🟠 TL;DR:** Choose isolation level by customer need and cost.

**🟣 Key mappings:**

- Noisy neighbour → quotas and isolation
- Compliance customer → dedicated DB

---

### 🔷 Q94: What are cell-based architecture and shuffle sharding?

**🟢 Polished answer:**

- **Cell:** a complete, independent copy of the stack serving a subset of users. A thin router maps users to cells.
- A bad deploy or overload affects only one cell (**small blast radius**).
- **Shuffle sharding:** each tenant gets a random small subset of nodes, so two tenants rarely share all of them.

**🟠 TL;DR:** Limit how many users any one failure can hurt.

**🟣 Key mappings:**

- Blast radius → cells
- One tenant breaking others → shuffle sharding

---

### 🔷 Q95: How do you migrate a monolith to microservices?

**🟢 Polished answer:**

Use the **strangler fig** pattern.

1. Put a routing layer in front.
2. Extract one low-risk, well-bounded capability.
3. Give it its own data; sync through CDC or events.
4. Shift traffic gradually and compare results.
5. Remove the old code. Repeat.

Avoid a big-bang rewrite. An **anti-corruption layer** keeps old models from leaking into new services.

**🟠 TL;DR:** Carve out incrementally, with rollback at every step.

**🟣 Key mappings:**

- Legacy rewrite → strangler fig
- Data split → CDC and expand and contract

---

### 🔷 Q96: How do you handle data privacy and deletion?

**🟢 Polished answer:**

- Know the rules that apply (GDPR, India’s DPDP Act and others).
- Classify and **minimize** personal data.
- Access controls and audit trails.
- **Deletion pipeline** across DB, cache, search, warehouse and backups.
- **Crypto-shredding:** destroy a user’s key to make data unreadable.
- Data residency by region.

**🟠 TL;DR:** Know where personal data lives and be able to delete it.

**🟣 Key mappings:**

- Immutable logs + deletion → crypto-shredding
- Residency → geo-partitioning

---

### 🔷 Q97: How do you optimize the cost of a system?

**🟢 Polished answer:**

- Measure first; tag costs by service.
- Right-size and autoscale.
- Reserved capacity for steady load, spot instances for interruptible work.
- Storage tiering and retention limits.
- CDN, compression, and less cross-region traffic.
- Trim logs and metric cardinality.

**🟠 TL;DR:** Find the biggest bill first, then trade without breaking SLOs.

**🟣 Key mappings:**

- High egress → CDN and compression
- Batch jobs → spot instances

---

### 🔷 Q98: Design a feature flag and configuration service

**🟢 Polished answer:**

- Admin UI → config DB → distribution by streaming or polling.
- SDKs **evaluate locally** from an in-memory copy.
- Targeting rules and percentage rollout by hashing `userId`.
- Safe defaults if the service is down.
- Versioning, audit, kill switch, staged config rollout.

**🟠 TL;DR:** Central control, local evaluation, safe fallback.

**🟣 Key mappings:**

- Turn off a feature instantly → kill switch
- 5% rollout → stable hash

---

### 🔷 Q99: Design a calendar system (Google Calendar)

**🟢 Polished answer:**

- Store events with UTC times **plus the original time zone**.
- Recurring events: store the **rule** (RRULE) and exceptions; expand on read for the visible window.
- Index by user and time range.
- Invitations update attendee status.
- Reminders through a scheduler (Q47).
- Free-busy lookup from cached intervals.

**🟠 TL;DR:** Rules plus exceptions, careful time zones, scheduled reminders.

**🟣 Key mappings:**

- Weekly meeting → recurrence rule
- Daylight saving bugs → keep time zone ID

---

### 🔷 Q100: Your production system is suddenly slow. How do you diagnose and fix it?

**🟢 Polished answer:**

1. **Assess impact:** who, what, since when.
2. **Check recent changes:** deploys, config, flags, traffic.
3. **Mitigate first:** roll back, scale, shed load, fail over.
4. **Locate:** golden signals, then traces to find the slow hop.
5. **Inspect resources:** CPU, memory, GC, connection pools, slow queries, locks, cache hit ratio, queue lag, dependencies.
6. **Fix and verify** with metrics.
7. **Blameless postmortem** with action items.

**🟠 TL;DR:** Stop the bleeding, then find the root cause.

**🟣 Key mappings:**

- Slow after deploy → roll back
- DB CPU high → slow query or cache miss
- Threads waiting → pool exhaustion or slow dependency

---

# 🧾 Final Revision Cheat Sheet

| When the interviewer says… | Think of… |
|---|---|
| Read-heavy | Cache, replicas, CDN |
| Write-heavy | Sharding, queue, LSM tree |
| Strong consistency | Relational DB, transactions, consensus |
| High availability | Redundancy, multi-AZ, failover |
| Traffic spikes | Queue, autoscaling, rate limiting |
| Real-time updates | WebSocket, SSE, pub/sub |
| Large files | Object storage, chunking, pre-signed URL |
| Find nearby | Geohash, quadtree, H3 |
| Full-text search | Inverted index |
| No duplicates | Idempotency key, unique constraint |
| Cross-service workflow | Saga, outbox |
| Huge-scale counting | Sketches, sharded counters |

**Closing tip:** for every choice, say **why this**, **why not the alternative**, and **when it breaks**.
