---
source: https://designed-to-scale.vercel.app/#/load-balancing/1
module: 02. Scaling
lesson: 2 of 5
level: Beginner
tags: [system-design, scaling, load-balancing, health-checks, failover, deployment]
---
# Load Balancing

> [!abstract] Goal
> One front door for many servers, and the rules for who gets which request.

## The problem: three servers, one address
We scaled out to 3 servers, but users only know **one address** (the one in DNS). Every request lands on Server B (100% CPU, 12% errors) while A and C idle at 3%.

> [!warning] Watch out
> Adding servers only helps if traffic actually **reaches** them.

## Put a load balancer in front
A **load balancer (LB)** becomes the **one public address** of the service. Clients connect to it; it forwards each request to a server behind it and relays the answer back.
- Servers can come and go without clients ever knowing.
- The servers behind an LB are its **pool** (or **target group**).
- Result: CPU 3% / 100% / 3% → ~35% each, p95 1.8 s → 90 ms, errors 12% → 0%.

```mermaid
flowchart LR
    U[Users] --> VIP((VIP))
    VIP --> LB1[Active LB]
    LB2[Standby LB] -. heartbeat .- LB1
    LB1 --> A[Server A]
    LB1 --> B[Server B]
    LB1 --> C[Server C]
    LB1 -. health check .-> A & B & C
```

## Balancing strategies

### Round robin: take turns
A → B → C → A → … Cheap and fair, **as long as** servers are equally powerful and every request costs about the same.
- **Weighted round robin** gives bigger servers a bigger share, e.g. A : B : C = 2 : 1 : 1.

### When requests aren't equal
Real traffic is lumpy: a page load takes 5 ms; exporting a year of reports takes 5 s. **Round robin counts requests, not work.** When the heavy requests happen to land on Server B, its CPU goes 36% → 97% (23 queued) and p95 goes 90 ms → 1.2 s.

> [!warning] Watch out
> Round robin has no idea how busy a server actually is.

### Least connections
The LB tracks how many requests each server is busy with and sends the next one to the **least busy**. A server stuck on slow work holds more open connections, so it automatically gets less new work.
- Server B: 97% → 52%; p95: 1.2 s → 140 ms.

> [!note] Other strategies
> - **Least response time**: pick the server answering fastest.
> - **IP hash**: same client → same server.
> - **Power of two choices**: pick 2 servers at random, use the less busy one.

| Strategy | Good when | Weakness |
|----------|-----------|----------|
| Round robin | Equal servers, equal requests | Blind to actual load |
| Weighted round robin | Servers of different sizes | Still blind to load |
| Least connections | Uneven/slow requests | Must track connection counts |
| IP hash | Need client stickiness | Uneven if some clients are huge |
| Power of two choices | Large pools, cheap & adaptive | Slightly random |

## Health checks route around failure
Every few seconds the LB probes each server (e.g. `GET /health`). A server that **misses several checks in a row** is pulled out of the pool; once it recovers, it's put back.
- Server C crashed and users didn't notice: errors stay at **0%** (in the previous lesson, a dead server meant errors for 25% of users).

> [!important] Key idea
> Health checks + spare servers mean **no single server is a SPOF** any more.

## Who balances the balancer?
We removed one SPOF and created another: every request passes through **one LB**. When it dies, errors hit **100%**, even though all servers are healthy.

> [!warning] Watch out
> Anything that **every request depends on** must itself be redundant.

### Active–passive with a virtual IP
- Run **two LBs**: an **active** one serving traffic and a **passive standby**.
- They share a **virtual IP (VIP)**, the address clients actually use, and exchange **heartbeats** every second.
- **Failover:** the active LB dies, the standby notices the missing heartbeats, **claims the VIP**, and starts forwarding. Clients keep the same address; at worst a few in-flight requests are retried.

> [!important] Key idea
> **Active–passive failover** also protects databases, caches, and queues.

> [!note] Good to know
> Cloud LBs (AWS ELB, Google Cloud LB…) do this for you: they run redundantly across machines and zones.

## Layer 4 vs Layer 7

| | Layer 4 | Layer 7 |
|---|---|---|
| Sees | IP addresses and ports | The full HTTP request |
| Forwards | Whole connections | Individual requests |
| Can route by | IP/port | Path, host name, header, cookie |
| Extras | Fast and simple | TLS termination, caching, compression |

**Routing by path (L7):** `/api/*` goes to the API servers, `/images/*` to a separate image service, so each pool is **scaled and deployed on its own**.

## Case: deploying without downtime
**Rolling deploy**: update one server at a time.
1. The LB **drains** the server: no new requests, but in-flight ones finish.
2. Update it to v2.
3. It passes its health check and **rejoins** the pool.
4. Repeat for the next server.

Users never see an error.

> [!tip] Blue-green deploys
> Bring up a **full v2 pool**, then switch the LB over all at once, and switch **back** instantly if anything looks wrong.

## Recap
- An LB gives a pool of servers **one stable address**.
- **Round robin** is simple; **least connections** adapts to uneven work.
- **Health checks** pull dead servers out of the pool automatically.
- The LB must be redundant too: **active–passive with a shared VIP**.
- **L7** balancers route by path; **draining** enables zero-downtime deploys.

## Related
- Previous: [[Lesson 1 - Vertical vs Horizontal Scaling]]
- Next lesson: **Stateless Services**, about what breaks when a user's next request lands on a different server.
