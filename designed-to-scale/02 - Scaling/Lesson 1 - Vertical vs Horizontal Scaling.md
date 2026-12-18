---
source: https://designed-to-scale.vercel.app/#/vertical-horizontal/1
module: 02. Scaling
lesson: 1 of 5
level: Beginner
tags: [system-design, scaling, vertical-scaling, horizontal-scaling, autoscaling, spof]
---
# Vertical vs Horizontal Scaling

> [!abstract] Goal
> Your one server is melting. Do you buy a **bigger** one, or **more** of them?

## Concept
A server has a fixed budget of **CPU, memory, disk, and network**. Its **capacity** is how many requests per second it can serve before one of those runs out.

## The story

| Stage | Setup | Users | Req/s | p95 | Errors | Cost/month |
|-------|-------|-------|-------|-----|--------|-----------|
| Start | 1 × 4 vCPU · 16 GB (1% CPU) | 100 | 4 | 80 ms | 0% | $150 |
| Viral spike | same server, CPU 100% | 12,000 | 480 | 2.4 s | 17% | $150 |
| Scale up | 1 × 16 vCPU · 64 GB (30% CPU) | 12,000 | 480 | 110 ms | 0% | $600 |
| The ceiling | 1 × 192 vCPU · 768 GB (100% CPU) | 500,000 | 20,000 | 3.1 s | 12% | $7,200 |
| SPOF fails | that server down | 500,000 | 20,000 | timeout | **100%** | $7,200 |
| Scale out | 4 × 96 vCPU (~52% CPU each) | 500,000 | 20,000 | 95 ms | 0% | $14,400 |
| Autoscaled at night | 2 servers (~10% CPU) | 50,000 | 2,000 | 90 ms | 0% | avg $10,800 |

### Symptoms of overload
> [!warning] Watch out
> Overload looks like: **CPU near 100% → growing request queues → rising latency → timeouts.**

In the spike: capacity ≈ 400 req/s, but 480 req/s arrive, so requests queue, latency balloons, and some time out.

## Way 1: scale up (vertical scaling)
Move to a **bigger machine**: more cores, more memory, faster disks. The design doesn't change; the code doesn't even know.

> [!tip] Good first move
> Zero code changes and nothing new to operate. 4× the machine costs ~4× the price.

### …until you hit the ceiling
- Machines only get so big. Even the largest general-purpose server eventually can't keep up.
- Software rarely uses 192 cores as well as 16: **locks, memory, and one shared disk** get in the way.
- Every upgrade is a **migration**: a restart and downtime while you move.
- Price grows roughly linearly with size **until the top of the range**, where exotic machines carry a premium and 2× cores ≠ 2× throughput.

### …and it's a single point of failure
**SPOF (single point of failure)**: a component whose failure takes the entire system down. A bad deploy, a full disk, or a dead power supply means the whole product is offline.

> [!warning] Watch out
> However big it is, one box is always one failure away from a full outage.

## Way 2: scale out (horizontal scaling)
Run **several mid-size machines side by side**, all running the same code. Need more capacity? Add another server.
- Mid-size machines are the **best value**.
- **No hard ceiling.**
- Each server is a small slice of the whole, so one failing isn't fatal.
- This is how virtually every large system grows.

> [!note] Good to know
> Four 96-vCPU servers have **2× the capacity** of the biggest single machine, and any one can fail while the other three carry the load.

## Autoscaling: follow the demand
Traffic follows the clock: consumer apps commonly swing **3–10×** between daily peak and trough. At 4 a.m., 4 servers sit at 5% CPU, so you're paying for peak capacity 24/7.

Because the servers are interchangeable, an **autoscaler** adds and removes them automatically (e.g. keep average CPU near 50%).
- At night it scales **in** to 2 servers (never fewer, so one can still fail).
- In the evening it scales back **out**.
- Average cost drops from $14,400 to $10,800/month: you pay roughly for what you use.

> [!important] Prerequisite
> Autoscaling only works when servers are **stateless** and sit behind a **load balancer** (the next two lessons).

## Case: the flash sale
At noon, 2 servers serve 150,000 users. A flash sale makes traffic jump **5× in 2 minutes**. The autoscaler reacts, but a new server takes **~3 minutes to boot and warm up**. Meanwhile the 2 servers can only handle ~⅔ of the traffic, and errors hit 36%.

> [!warning] Autoscaling reacts; it can't predict
> - **Scheduled scaling** for known events (launches, sales, big broadcasts): pre-warm.
> - **Spare headroom** for unknown spikes.

## But who sends users where?
If each group of users is hard-wired to one server's address, when Server B dies **25%** of users get errors, even though 3 healthy servers are right there. Clients can't tell which servers are alive or busy.

Something must sit in front and steer every request to a healthy server: a **load balancer** (next lesson).

## Recap: up vs out

| | Scale up | Scale out |
|---|---|---|
| **How** | Bigger machine | More machines |
| **Code changes** | None | Some (servers must be interchangeable, see *Stateless Services*) |
| **Ceiling** | Hardware limit | Practically none |
| **Failure** | Total outage | Partial (zero once a load balancer routes around failures) |
| **To grow** | Migrate + restart | Add a server |
| **Cost** | Premium at the top | Linear |

Scaling out also enables **autoscaling**: add servers for the evening peak, remove them at night.

> [!tip] Rule of thumb
> **Scale up while it's cheap and simple, then scale out.**

## Related
- Previous module: [[Lesson 3 - Napkin Math]], which estimated 10 web servers for PhotoShare
- [[Lesson 2 - Latency and Throughput]] covers why to keep ~60–70% headroom
- Next lesson: [[Lesson 2 - Load Balancing|Load Balancing]]
