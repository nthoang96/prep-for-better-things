---
source: https://designed-to-scale.vercel.app/#/latency-throughput/1
module: 01. Foundations
lesson: 2 of 3
level: Beginner
tags: [system-design, foundations, latency, throughput, percentiles, littles-law, batching]
---
# Latency & Throughput

> [!abstract] Goal
> Two different questions about speed, and why busy servers slow down **before** they're full.

## Concept
**Latency** – how long **one** request takes, from leaving the user to the answer coming back.

**Throughput** – how **many** requests the system finishes per second.

> [!tip] Highway analogy
> Latency is how long your drive takes; throughput is how many cars pass per hour. Extra lanes let more cars through, but on an empty road they don't get you there any sooner.

**Utilization** – the fraction of time the server is busy. At 70%, a new request often finds the server already working on something, so it **waits in a queue**, and waiting is latency too.

## The hockey stick: latency vs. utilization
Server capacity ≈ 500 req/s.

| Users | Throughput | Utilization | Queue | p50 | p99 |
|-------|-----------|-------------|-------|-----|-----|
| 1,000 | 50 req/s | 10% | none | 120 ms | 180 ms |
| 7,000 | 350 req/s | 70% | ~2 waiting | 160 ms | 600 ms |
| 9,600 | 480 req/s | 96% | ~6 waiting | 900 ms | **4.2 s** |

Going from 70% → 96% busy only adds ~37% throughput, but p99 latency gets **7× worse**.

**Why?** Requests don't arrive evenly spaced. With 30% spare capacity a burst is absorbed quickly; with 4% spare, each burst piles up behind requests already waiting and the line takes ages to clear.

> [!warning] Watch out
> Latency grows slowly, then **suddenly**. Plan to run at around **60–70% busy at peak** and keep the rest as headroom.

## Averages lie: use percentiles
At 70% busy: avg ≈ 180 ms (looks fine), p50 = 160 ms, p99 = 600 ms. The average blends the slow few away.

- **p50** – the time half of requests beat (median).
- **p99** – the time only 1 in 100 requests exceeds (the tail).

> [!warning] Tail latency is what users feel
> A page making 30 requests hits at least one p99 on about **1 load in 4**: `1 − 0.99³⁰ ≈ 26%`.

## Fix: add capacity, buy back latency
Double the cores (4 → 8): the same 350 req/s is now only **35%** utilization. The queue drains, and p99 drops 600 → 190 ms.
- Throughput didn't change, because demand didn't change. What changed is the **headroom** to absorb bursts.

> [!tip] Rule
> To lower latency under load, **lower utilization**: more capacity, or less work per request.

## Distance is latency too
Move the server New York → London: nothing got slower, but every round trip takes longer.
- Light in fiber ≈ **200 km per ms**. NY ↔ London ≈ 5,600 km means at least 56 ms per round trip, ~75 ms in practice.
- p50: 120 → 195 ms.

> [!important] Key idea
> No server upgrade beats physics. Move data closer to users: **caches, CDNs, regions**.

## Little's Law: how much is in flight
$$\text{in flight} = \text{throughput} \times \text{latency}$$

- 350 req/s × 0.12 s ≈ **42** requests in flight.
- Each one holds a thread, a connection, or memory. If latency rises to 1 s at the same throughput, **350** are in flight, and pools sized for 50 run dry.
- Use it to size **thread pools, connection pools, worker counts**, and to see why slow dependencies exhaust them.

## Fan-out: rare tails become common
A search page queries **100 index servers in parallel** and must wait for the slowest. Each server is slow only 1% of the time, yet:

`1 − 0.99¹⁰⁰ ≈ 63%` of searches wait on someone's p99.

> [!tip] Fix: hedged requests
> If a server hasn't answered by its p95, send the same request to a replica and take whichever answers first.

## Trade-off: batching
Analytics events written one row per INSERT: ~2,000 rows/s, because most of the cost is per-statement overhead.

Batch up to **100 rows / 50 ms** per INSERT: **50,000 rows/s (25×)**, with each event waiting ≤ 50 ms longer.

> [!important] Key idea
> Batching **trades latency for throughput**. Great for logs, analytics, and bulk imports; wrong for a user waiting on a click.

## Recap
- Latency = time per request; throughput = requests per second.
- Latency explodes as utilization nears 100%, so keep headroom (~60–70% at peak).
- Watch **p99**, not the average: the tail is what users feel.
- Distance adds latency that no server can remove.
- In flight = throughput × latency; fan-out turns rare tails into common ones.

## Related
- Previous: [[Lesson 1 - How a Request Travels]]
- [[Networking]]
- Next lesson: [[Lesson 3 - Napkin Math|Napkin Math]], about estimating how much capacity you need before you build anything.
