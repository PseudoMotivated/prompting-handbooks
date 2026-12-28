# Prompting Handbook: Principal Software Architect / Systems Engineer

> Instead of prompting *"make this scalable"*, *"fix this bug"*, or *"make it faster"*, use the exact distributed-systems, performance, and reliability terminology from the classic engineering literature.

## Canonical ("Dusty") Literature

- **Martin Kleppmann**, *Designing Data-Intensive Applications* (O'Reilly, 2017) — replication, partitioning, linearizability, serializability, consensus, log-based systems.
- **Brendan Gregg**, *Systems Performance* (Prentice Hall) — **USE Method**, **RED Method**, profiling, flame graphs, queuing.
- **Michael T. Nygard**, *Release It!* (Pragmatic Bookshelf) — circuit breakers, bulkheads, backpressure, timeouts, cascading failures.
- **Mark Richards & Neal Ford**, *Fundamentals of Software Architecture* — architectural characteristics (*-ilities*), trade-off analysis, coupling/connascence.
- **Gene Amdahl** (Amdahl's Law) & **John Little** (Little's Law, $L = \lambda W$) — mathematical bounds on speedup and concurrency.
- **Leslie Lamport** — logical clocks, state-machine replication, *safety vs. liveness*.

---

## Task 1: Distributed System Architecture & Trade-Offs

**Amateur prompt:** *"Design a scalable, reliable architecture for this app."*

### Key Unlocker Terms

- **CAP / PACELC trade-off** → forces an explicit choice between consistency vs. availability during a partition—and latency vs. consistency during normal operation
- **consistency model (linearizability vs. sequential vs. eventual)** → specifies exactly what stale reads clients are allowed to see
- **isolation level (read committed, snapshot, serializable)** → names the exact anomalies prevented (dirty read, lost update, write skew, phantom read)
- **idempotency key & at-least-once vs. exactly-once** → makes retries safe when networks drop packets after a server already committed
- **coupling, cohesion & connascence** → measures how tightly modules break together when one changes
- **partitioning / sharding key & skew (hot key)** → prevents one tenant or timestamp from overloading a single shard
- **outbox pattern / write-ahead log (WAL)** → guarantees database writes and published events don't silently diverge (dual-write problem)
- **safety vs. liveness properties** → separates *"nothing bad happens"* (no double-charge) from *"something good eventually happens"* (job completes)
- **back-of-the-envelope capacity math** → quantifies QPS, payload size, read/write ratio, storage growth, and fan-out before drawing boxes
- **blast radius & failure domains** → limits how much of the system dies when one zone, dependency, or deploy fails

### Key Distinctions

- **Concurrency vs. parallelism:** Managing many overlapping tasks vs. executing many simultaneously on multiple cores.
- **Synchronous vs. asynchronous:** Tight temporal coupling vs. queue-buffered decoupling (trading latency for resilience).

### Classic Trap to Forbid

Never design a microservice sprawl without naming concrete scale/team-boundary numbers. Never promise "exactly-once delivery" over an unreliable network without idempotency + transactional outbox.

### Copy-Paste Prompt

```text
Design the architecture for [SYSTEM] given [QPS, DATA VOLUME, SLA, TEAM SIZE].
1. Perform back-of-the-envelope capacity math (reads/writes/s, storage/yr, peak factor).
2. State explicit PACELC, consistency model (linearizable vs. eventual), and DB isolation level trade-offs.
3. Solve dual-write/retry hazards with idempotency keys, transactional outbox/WAL, and partition-key selection (checking hot-key skew).
4. Map failure domains, blast radius, and the top 3 trade-offs we are intentionally accepting (no "best practices" hand-waving).
```

---

## Task 2: Debugging & Root-Cause Analysis

**Amateur prompt:** *"Why is this broken? Fix it."*

### Key Unlocker Terms

- **minimal reproducible example (MRE)** → strips the bug down to the smallest deterministic snippet that still fails
- **invariant violation** → asks which system assumption stopped holding right before the crash
- **binary search / git bisect** → cuts the search space in half across commits, inputs, or pipeline stages instead of guessing
- **symptom vs. proximate cause vs. root cause** → stops patching the line that threw `NullPointerException` when bad data entered three services upstream
- **race condition & happens-before ordering** → catches timing-dependent bugs, lock inversions, and stale-state interleavings
- **heisenbug / observer effect** → flags failures that vanish under debuggers or extra logging
- **fault isolation / differential diagnosis** → rules hypotheses in/out with one falsifying experiment each
- **silent failure / swallowed exception** → hunts places where errors are caught, logged generically, or turned into default values
- **state-transition audit** → traces the exact input → state change → output sequence across boundaries
- **regression test pinning the bug** → proves the fix targets the exact failure mode before declaring victory

### Key Distinctions

- **Workaround vs. root-cause fix:** Suppressing the crash (retry/null-check) vs. eliminating the impossible state.
- **Deterministic vs. nondeterministic fault:** Reproducible every run vs. dependent on concurrency, clock skew, or GC/timing.

### Classic Trap to Forbid

Never guess blindly or edit code before forming falsifiable hypotheses. Never swallow exceptions or patch only the crash site without tracing where the invalid state originated.

### Copy-Paste Prompt

```text
Diagnose this bug systematically—do NOT jump to a patch yet.
1. Define the broken invariant and separate symptom, proximate cause, and candidate root causes.
2. Rank 3–5 falsifiable hypotheses (including race conditions, boundary/off-by-one, null/empty, clock/timeout, or stale cache).
3. For each hypothesis, give the cheapest single experiment/log/bisect step that rules it in or out.
4. Once confirmed, propose the minimal fix and a regression test reproducing the exact MRE.
```

---

## Task 3: Performance, Latency & Bottleneck Optimization

**Amateur prompt:** *"Make this code/system faster."*

### Key Unlocker Terms

- **USE Method (Utilization, Saturation, Errors)** → checks every *resource* (CPU, memory, disk, network, lock pool, connection pool) systematically (Brendan Gregg)
- **RED Method (Rate, Errors, Duration)** → measures every *request-driven service* from the caller's perspective
- **Little's Law ($L = \lambda W$)** → relates concurrency ($L$), throughput ($\lambda$), and latency ($W$) to find saturation points
- **Amdahl's Law** → proves parallelizing code won't help if a serial fraction dominates runtime
- **tail latency (p95 / p99 / p99.9) vs. mean** → exposes outliers caused by GC pauses, lock contention, or fan-out amplification
- **CPU-bound vs. I/O-bound vs. memory-bound** → picks the right fix (algorithm vs. batching/async vs. cache locality)
- **N+1 query problem & index selectivity** → eliminates hidden per-row database round-trips and full table scans
- **flame graph / critical-path profiling** → measures actual wall-clock/CPU time instead of optimizing code that takes 0.5%
- **amortized complexity & allocation pressure** → catches GC/allocator thrashing hidden inside innocent loops
- **head-of-line blocking & queuing delay** → explains why latency explodes nonlinearly as utilization passes ~70–80%

### Key Distinctions

- **Latency vs. throughput:** Time for one request vs. requests completed per second.
- **Optimization vs. caching:** Making work cheaper vs. storing stale answers (adding invalidation complexity).

### Classic Trap to Forbid

Never optimize without **profiling evidence** first. Never report average latency without **p95/p99** tail latency and saturation metrics.

### Copy-Paste Prompt

```text
Analyze the performance bottleneck of [SYSTEM / QUERY / FUNCTION] using Brendan Gregg's USE/RED methods.
1. Classify the workload (CPU-bound, I/O-bound, memory/GC-bound, lock-bound, or queuing/HOL-blocking).
2. Apply Little's Law (L = λW) and Amdahl's Law to bound what optimization can realistically achieve.
3. Inspect for p99 tail-latency drivers, N+1 queries, missing index selectivity, allocation pressure, and serial bottlenecks.
4. Recommend the exact profiling step to verify before changing code, then list fixes ordered by expected impact-to-complexity ratio.
```

---

## Task 4: APIs, Schemas & Data Modeling

**Amateur prompt:** *"Design a clean API and database schema for this."*

### Key Unlocker Terms

- **interface contract & backwards compatibility** → treats every field, status code, and error shape as a promise callers depend on
- **expand-and-contract migration (parallel change)** → allows zero-downtime schema changes across rolling deploys
- **normalization (3NF) vs. intentional denormalization** → eliminates update anomalies first; duplicates only for measured read patterns
- **cardinality & ownership (1:1, 1:N, M:N)** → catches hidden join explosions and orphan-record bugs early
- **composite keys, constraints & foreign keys** → enforces domain invariants inside the database, not just app code
- **cursor pagination vs. offset pagination** → prevents duplicate/skipped rows and slow `OFFSET 100000` scans
- **HTTP semantics & idempotent methods** → keeps `GET` safe, `PUT/DELETE` idempotent, and `POST` guarded with idempotency keys
- **error taxonomy (retryable vs. fatal)** → tells clients explicitly whether to back off and retry or stop immediately
- **bounded vs. unbounded payloads** → prevents a single endpoint from returning 200k rows and OOMing a service
- **schema evolution (additive vs. breaking)** → separates safe new optional fields from breaking renames/type changes

### Key Distinctions

- **Domain model vs. wire format vs. storage schema:** Decoupling these keeps a database tweak from breaking external clients.
- **Hard delete vs. soft delete vs. append-only ledger:** Permanent removal vs. flag vs. auditable history.

### Classic Trap to Forbid

Never use unbounded list endpoints, offset pagination on large mutable tables, or float types for money (`NUMERIC`/integer minor units only). Never mutate a live schema destructively in one step.

### Copy-Paste Prompt

```text
Review/design the API contract and database schema for [FEATURE].
1. Specify entity cardinality, PK/FK/unique/check constraints enforcing invariants, and normalization vs. justified denormalization.
2. Check pagination (cursor vs. offset), bounded payload limits, money/timestamp precision (UTC), and idempotency keys.
3. Define an explicit retryable vs. non-retryable error taxonomy and HTTP status semantics.
4. Provide a zero-downtime expand-and-contract migration plan separating additive from breaking changes.
```

---

## Task 5: Reliability, Fault Tolerance & Operational Resilience

**Amateur prompt:** *"Make sure this doesn't crash in production."*

### Key Unlocker Terms

- **SLI / SLO / error budget** → measures user-facing reliability precisely and defines when to freeze features and fix stability
- **timeouts (connect, read, deadline propagation)** → stops slow dependencies from pinning worker threads forever
- **exponential backoff with jitter** → prevents synchronized retry storms (*thundering herd*) from finishing off a recovering service
- **circuit breaker** → fails fast when a dependency is down instead of piling up queued requests
- **bulkhead isolation** → partitions thread/connection pools so one noisy dependency can't sink unrelated features
- **backpressure & load shedding** → gracefully drops excess load at the edge instead of collapsing globally
- **graceful degradation / fallback** → defines reduced-functionality behavior when non-critical dependencies fail
- **retry amplification factor** → flags stacked retries (client × gateway × service = 27× load)
- **blameless post-mortem & runbook** → fixes systemic failure triggers, not human scapegoats
- **canary / progressive rollout & automatic rollback** → limits broken deploys to 1% of traffic with objective abort signals

### Key Distinctions

- **Fault vs. failure:** A component misbehaving internally vs. the user experiencing broken service.
- **Liveness probe vs. readiness probe:** Restarting a wedged process vs. temporarily stopping traffic to an overloaded one.

### Classic Trap to Forbid

Never configure retries without **timeouts, max attempts, jitter, and idempotency**. Never omit **retry amplification** across service hops.

### Copy-Paste Prompt

```text
Audit [SERVICE / WORKFLOW] for production resilience using Release It! stability patterns.
1. Define 2–3 user-facing SLIs/SLOs and an error-budget trigger.
2. Check every outbound call for connect/read timeouts, deadline propagation, retry amplification, exponential backoff with jitter, circuit breaker, and bulkhead isolation.
3. Specify backpressure/load-shedding thresholds and graceful-degradation fallbacks per dependency.
4. Outline canary rollout gates, rollback criteria, and a concise failure-mode runbook.
```

---

## Quick Swap Table

- *"Make it scalable"* → *"Capacity math, PACELC trade-off, consistency/isolation level, shard key skew, idempotency + transactional outbox."*
- *"Fix this bug"* → *"State broken invariant, separate symptom/root cause, falsifiable hypotheses, bisect/MRE, regression test."*
- *"Make it faster"* → *"USE/RED methods, Little's Law, Amdahl's Law, p99 tail latency, CPU vs. I/O bound, N+1/index selectivity."*
- *"Clean API & DB"* → *"Domain invariants as DB constraints, cursor pagination, retryable error taxonomy, expand-and-contract migration."*
- *"Production-ready"* → *"SLI/SLO, deadlines, backoff+jitter, circuit breaker, bulkhead, load shedding, retry amplification check."*
