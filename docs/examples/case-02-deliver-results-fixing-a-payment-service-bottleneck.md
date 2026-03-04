# Deliver Results: Fixing a Payment Service Bottleneck 72 Hours Before Black Friday

## Overview

**Behavioral Question:** "Tell me about a time you had to deliver under significant time pressure. How did you prioritize, and what did you do to make sure you hit the deadline?"

**Summary:** With 72 hours until Black Friday traffic hit, our payment order service was collapsing at 1,800 TPS during load testing — far short of our 10,000 TPS target. I independently diagnosed a PostgreSQL index hot-spot contention issue and shipped a Redis-based caching fix that brought peak throughput to 11,200 TPS, allowing us to go live on schedule with zero payment failures during the actual event.

**Time Format:** 5-minute verbal delivery

---

## Situation

This was during my third year as a backend engineer at a fintech startup in New York that processed payments for mid-market e-commerce merchants. Our team owned the core payment processing pipeline — everything from the moment a customer clicks "Pay Now" to the moment the order is confirmed — handling roughly 4 million transactions per day.

Every year before Black Friday, we ran a full-scale load test to validate that the system could handle peak holiday traffic. That year, our target was **10,000 TPS** — 2.3x the previous year's peak, driven by aggressive merchant growth projections.

Load testing started five days before Black Friday. The first two rounds were bad. Once TPS climbed past **1,800**, the order creation endpoint started throwing errors in volume. P99 latency spiked from a baseline of 80ms to over **4,200ms**. Kafka consumer lag started accumulating. PostgreSQL connection pool exhaustion alerts were firing every few minutes.

We had **72 hours** to fix it. If we weren't confident in the system by then, the business would have to make a call about throttling traffic — which would mean turning away paying customers on one of the highest-revenue days of the year.

> 💡 **Why this works:**
> Three numbers anchor this story immediately: **10,000 TPS target, 1,800 TPS reality, 72 hours remaining**. The gap is visceral — you don't need to understand distributed systems to feel how bad that is. The technical symptoms (P99 latency, Kafka lag, connection pool exhaustion) are specific enough to be credible without requiring explanation. Black Friday is universally understood as a high-stakes deadline in a North American business context.

---

## Task

My job was to find the bottleneck and fix it in time for a clean load test pass before the Black Friday cutoff.

Three things made this hard. First, the **timeline**: 72 hours to diagnose, fix, get through code review, deploy to staging, and run a full validation load test. Second, the **ambiguity**: we had multiple symptoms across different services simultaneously — it wasn't obvious which was cause and which was effect. Third, the **risk profile**: payment systems have strict change control requirements. Any code touching the transaction path needed security review and a rollback plan before it could ship, even under emergency conditions.

My tech lead was simultaneously working on a separate incident in our settlement reconciliation service. I took ownership of the order creation bottleneck.

> 💡 **Why this works:**
> This section makes the difficulty concrete across three dimensions — time, ambiguity, and compliance constraints. The compliance detail is especially important in a fintech context: it signals real-world understanding of how payment engineering actually works. Change control isn't bureaucratic overhead, it's a genuine constraint that shapes how you solve the problem. Establishing that you took independent ownership (while your lead handled a parallel incident) cleanly sets up your individual contribution.

---

## Action

**Step 1: Isolate the bottleneck — distributed trace analysis**

I pulled full request traces from our APM system (we were running Datadog APM) for the order creation endpoint under 1,800 TPS load. The breakdown of average request time looked like this:

- Input validation + business logic: **12ms**
- Redis distributed lock (idempotency check): **38ms**
- PostgreSQL order table write: **3,800ms** ⬅ anomalous
- Kafka async message dispatch: **290ms**

PostgreSQL was consuming **90% of request latency**. I pulled the slow query logs and found that a single `INSERT` into the orders table was averaging **3.6 seconds** under load — normally it runs in under **5ms**.

**Step 2: Find the root cause — index lock contention**

I queried `pg_stat_activity` during a load test run to observe live connection states, then joined against `pg_locks` to identify where blocking was occurring. The lock contention was concentrated on a composite index: `(user_id, created_at, status)`.

The problem: the `status` column was being updated constantly as orders moved through states — `pending` → `processing` → `completed` → `failed`. Every `UPDATE status` required PostgreSQL to maintain that composite index, and at high concurrency this created severe **index hot-spot contention**. Write throughput was effectively serialized.

Root cause confirmed: `status` should never have been part of a high-write composite index.

**Step 3: Design a solution within the change control constraints**

The clean fix was to drop `status` from the composite index. But that required a DBA review, a migration script, regression testing across all order query paths, and sign-off from the security team. Realistic timeline: 48 hours minimum — which left no buffer for another load test run.

I proposed an alternative that required **no schema changes**: move order status lookups to a Redis cache. On order creation, we write a status entry to Redis with a 24-hour TTL. Application-layer status queries read from cache first; only compliance, risk, and reconciliation workflows — which need strong consistency — go directly to the database. This reduces write-path index pressure by an estimated **80–85%**, based on traffic analysis showing that the vast majority of status queries come from the user-facing polling loop ("is my payment done yet?"), not from internal systems.

Simultaneously, I changed our Kafka producer from synchronous dispatch (`send().get()`) to async with a callback handler, decoupling message publishing from the critical payment path. That alone brought Kafka latency from 290ms to **under 15ms**.

Both changes were small enough in scope to qualify for our **Emergency Change Request** process — an expedited review track that compressed approval to roughly 8 hours instead of the standard 3-day window.

> 💡 **Why this works:**
> This Action section demonstrates the core of Deliver Results: **making pragmatic decisions under constraint**. The story isn't "I found the perfect solution." It's "I found a solution that was good enough, fast enough, and safe enough to ship in the time available — while keeping the right fix on the roadmap." The technical depth (pg_stat_activity, pg_locks, index hot-spot contention, Kafka sync vs. async) is used to show genuine hands-on experience, not to show off. The Emergency Change Request detail shows that you understand and respected the compliance process rather than cutting corners.

---

## Result

- After deploying both fixes, the third load test run showed order creation P99 latency drop from **4,200ms to 61ms** — back within our SLA target.
- Peak throughput reached **11,200 TPS** sustained over a 45-minute load test window with zero errors — exceeding our 10,000 TPS target.
- On Black Friday itself, the payment pipeline handled a peak of **9,700 TPS** with P99 latency holding at **94ms**. Zero payment processing failures across the event window.
- The Redis status caching pattern was adopted as a standard architectural recommendation in our internal High-Throughput Services Design Guide, used by two other teams over the following quarter.
- The underlying index schema issue was logged as technical debt and addressed in the next sprint: the DBA team completed a proper index restructure two weeks later, removing `status` from the composite index entirely.

> 💡 **Why this works:**
> Results land on two levels: **precise, time-bound numbers** (P99 from 4,200ms to 61ms, 11,200 TPS, zero failures on the actual day) and **downstream organizational impact** (the pattern became a standard recommendation, the root cause got properly fixed). The final point — the proper index fix shipped two weeks later — is a detail that builds trust. It shows you didn't just patch the symptom and forget about it. You shipped a pragmatic emergency fix *and* closed the loop on the real problem. That's the engineering maturity interviewers want to see.

---

## Follow-Up Questions to Prepare For

1. **"You said the Redis cache reduced index pressure by 80–85%. How did you arrive at that number?"**
   - Angle: Traffic analysis — break down what generates status queries in your system. The user-facing polling loop ("is my order confirmed?") is the dominant source, and that's entirely cache-friendly. Internal reconciliation and risk systems need strong consistency and go direct to the database. The 80–85% is a calculated estimate from query log analysis, not a guess.

2. **"Why didn't you just do the index fix directly? Why the workaround?"**
   - Angle: Engineering is about tradeoffs between correctness and delivery. The index fix was the right long-term answer, but it required a migration path and DBA review that wouldn't fit in the window. The cache layer was the right short-term answer — safe, reversible, and fast to ship. Holding out for the perfect solution would have meant going into Black Friday with an unvalidated system.

3. **"With async Kafka dispatch, how do you guarantee message delivery?"**
   - Angle: The producer was configured with `acks=all` — messages are only acknowledged after replication to all in-sync replicas. The callback handler implements retry logic with exponential backoff, and undeliverable messages route to a dead-letter queue for manual review. Order processing is idempotent on the consumer side, so duplicate delivery is handled safely.

4. **"What would you have done if the fixes hadn't worked and you ran out of time?"**
   - Angle: Plan B was application-layer rate limiting using a token bucket algorithm capped at 6,000 TPS — enough to protect the service from cascading failures while we continued diagnosing. We also had a pre-drafted communication ready for the business team about partial traffic throttling. Having a fallback isn't pessimism, it's responsible engineering.