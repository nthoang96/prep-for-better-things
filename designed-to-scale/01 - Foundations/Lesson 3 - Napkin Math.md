---
source: https://designed-to-scale.vercel.app/#/napkin-math/1
module: 01. Foundations
lesson: 3 of 3
level: Beginner
tags: [system-design, foundations, estimation, capacity-planning, napkin-math]
---
# Napkin Math

> [!abstract] Goal
> Turn a product idea into servers and terabytes with math that fits on a napkin. You don't need exact numbers, just the right **order of magnitude**.

> [!tip] Key idea
> Interviewers and architects both start here: **rough numbers first, then design to fit them.**

## The brief: PhotoShare
- 10M daily active users
- each makes ~20 requests a day
- 1M photo uploads a day, 2 MB each
- **Will one server cope? How much storage?**

## 1. Daily users → requests per second
```
10M users × 20 = 200M requests/day
1 day = 86,400 s  (round to ≈ 100,000)
200M ÷ 86,400 ≈ 2,300 req/s (average)
```
> [!tip] Shortcut
> **1M requests/day ≈ 12 req/s**

## 2. Plan for the peak, not the average
Traffic isn't flat: people browse in the evening and around big events. A typical peak is **2–3× the daily average**.
```
2,300 × 3 ≈ 7,000 req/s (peak)
```
> [!warning] Watch out
> A system sized for its average load is down at exactly the moment most people use it.

## 3. How many servers?
```
1 server ≈ 1,000 req/s   (measured by load test, not guessed)
7,000 ÷ 1,000 = 7 servers
+ ~30% headroom for spikes & failures → 10 servers
```
Each server runs at ~70% busy at peak (matches the headroom rule from [[Lesson 2 - Latency and Throughput]]). Spreading traffic across them is the job of a **load balancer** (Module 02).

## 4. How much storage?
```
1M photos × 2 MB = 2 TB per day
× 365 days       ≈ 730 TB per year
× 3 copies       ≈ 2.2 PB → plan for ~2 PB in year one
```
Data is usually stored **three times** so a dead disk loses nothing. That rules out "one database server" immediately.

> [!important] Key idea
> Storage grows every day and never resets. Requests per second come and go; **bytes stay**.

## 5. How much network (bandwidth)?
```
in:  2 TB/day ÷ 100k s ≈ 20 MB/s                 (uploads, small)
out: 10M users × 100 views × 200 KB thumbnails
     = 200 TB/day ≈ 2 GB/s ≈ 16 Gbit/s average  (views, big)
```
More at peak: that's a job for a **CDN**, not ten web servers.

> [!important] Key idea
> Read-heavy media apps usually hit **bandwidth limits before CPU**. Estimate bytes out, not just requests.

## 6. Will it fit in memory?
Hot data that feeds read constantly:
```
profiles:   10M × 2 KB = 20 GB
new photos: 1M × 1 KB  = 1 GB   (metadata)
total ≈ 21 GB → fits in one 64 GB cache server (+1 for redundancy)
```
> [!note] Good to know
> Napkin math often says "this is **smaller** than you think". That's just as valuable as finding something big.

## Numbers worth memorising
Learn the orders of magnitude, not the decimals.

| Operation | Time |
|-----------|------|
| Read from memory | 100 ns |
| Read from SSD | 100 µs |
| Round trip, same data center | 0.5 ms |
| Round trip, across an ocean | 75–150 ms |

| Handy conversion | Value |
|------------------|-------|
| Seconds in a day | ~100,000 |
| 1M req/day | ≈ 12 req/s |
| 1 KB × 1M | = 1 GB |
| 1 MB × 1M | = 1 TB |

## The final estimate
```mermaid
flowchart LR
    U[10M daily users] --> CDN[CDN<br/>images ~16 Gbit/s]
    U --> W[Web tier<br/>10 servers<br/>peak 7,000 req/s]
    W --> C[Cache<br/>~21 GB hot data]
    W --> S[(Storage<br/>~730 TB/yr ×3)]
    S -. cache fill .-> CDN
```

| Metric | Estimate |
|--------|----------|
| Average load | ≈ 2,300 req/s |
| Peak load | ≈ 7,000 req/s |
| Web servers | 10 |
| Storage | ≈ 730 TB/year (×3 copies ≈ 2 PB) |
| Egress | ≈ 16 Gbit/s → CDN |
| Cache | ≈ 21 GB |

## Recap: the formulas
- **Avg req/s** = users × actions ÷ 100k s
- **Peak** = avg × 2–3, and size for that
- **Servers** = peak ÷ per-server capacity, + headroom
- **Storage** = items/day × size × 365 × copies
- Estimate **bytes out** and **memory** too, because they often decide the design.

## Related
- Previous: [[Lesson 2 - Latency and Throughput]]
- [[Lesson 1 - How a Request Travels]]
- Next module (02): [[Lesson 1 - Vertical vs Horizontal Scaling|Vertical vs Horizontal Scaling]], about what to do when the numbers say one machine won't do.
