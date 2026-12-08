---
source: https://designed-to-scale.vercel.app/#/request-lifecycle/1
module: 01. Foundations
lesson: 1 of 3
level: Beginner
tags: [system-design, foundations, latency, dns, tcp, tls, http]
---
# How a Request Travels

> [!abstract] Goal
> Follow one page load hop by hop and find out **where the time really goes**. You can't make something faster until you know which step is slow.

> [!tip] Key idea
> Every web request is a conversation between machines. Each step costs time, and the costs add up.

## The path
```mermaid
sequenceDiagram
    participant B as Browser (you)
    participant D as DNS resolver
    participant S as Web server
    participant DB as Database
    B->>D: where is shop.example?
    D-->>B: 203.0.113.7 (20 ms, cached by TTL)
    B->>S: TCP handshake (1 RTT)
    B->>S: TLS handshake (1 RTT)
    B->>S: GET /products (1 RTT + ~10 ms work)
    S->>DB: SELECT … FROM products
    DB-->>S: rows (15 ms)
    S-->>B: HTML 120 KB (download 20 ms)
```

## Step by step (baseline: RTT = 30 ms)

| # | Step | What happens | Cost | Running total |
|---|------|--------------|------|---------------|
| 1 | **Hit Enter** | You type `shop.example` and press Enter | – | 0 ms |
| 2 | **DNS lookup** | Networks route by IP, not name, so the browser asks a DNS resolver for the address | 20 ms | 20 ms |
| 3 | **Connect** | TCP handshake (agree to talk) + TLS handshake (set up encryption), each 1 round trip | 2 × 30 = 60 ms | 80 ms |
| 4 | **Send request** | `GET /products`; the server parses it, checks the session, runs the code | 1 RTT + 10 ms = 40 ms | 120 ms |
| 5 | **Query database** | Data lives in the DB, not the web server; the server waits for rows | 15 ms | 135 ms |
| 6 | **Response** | Rows → HTML, sent back and downloaded; the browser renders the page | 20 ms | **155 ms (page ready)** |
| 7 | **More files** | ~40 more files (images, CSS, JS, fonts) fetched over the same connection | +120 ms | 275 ms (fully loaded) |

### Details worth remembering
**DNS** – answers are cached for a **TTL** (time-to-live). For the next few minutes, repeat visits skip the lookup entirely.

**Round-trip time (RTT)** – set by **distance and the network**, not by how fast your server is. Connecting costs round trips before a single byte of the page is requested.

**Stateless servers** – keeping the server stateless and the data in a database is what later lets us run many servers (see *Scaling*).

**Connection reuse** – follow-up requests for images and stylesheets reuse the open connection, which saves them the handshake.

**HTTP/1.1 vs HTTP/2**
- HTTP/1.1: one request at a time per connection, so browsers open ~6 connections and queue the rest.
- HTTP/2: **multiplexes** all requests at once over the single connection already open.

> [!note] Front-end hygiene
> Fewer, smaller files still help: bundle scripts, compress text (gzip/brotli), use modern image formats, lazy-load what's below the fold.

## Case studies

### Case 1: one slow query
A new "recommended for you" box sorts **every product by score on each page view** (`ORDER BY score`, full scan).
- DB time: 15 → **400 ms**
- Total: 155 → **540 ms**
- Same network, same handshakes; requests just wait at the database.

> [!important] Lesson
> **Measure before optimising.** Here the network is fine; the fix belongs in the database (see the *Indexes* lesson).

### Case 2: a user in Sydney
Same fast query, but the user is in Sydney and the server in Virginia: **~200 ms per round trip** instead of 30.
- Connect: 60 → **400 ms**
- 2 handshake RTTs + 1 request RTT = **600 ms** before the page even downloads
- Total: 155 → **705 ms** (over 4× slower with the same server and code)

> [!important] Fixes
> - **Cut round trips**: TLS 1.3, HTTP/3, keep connections open.
> - **Move content closer to users**: CDNs and multiple regions (Module 02).

## Recap: where the time went

| Phase | Time |
|-------|------|
| DNS lookup | 20 ms |
| TCP + TLS handshake | 60 ms |
| Request + server | 55 ms |
| Download | 20 ms |
| **Total** | **155 ms** |

Only **~25 ms** of the 155 ms was the server and database actually working. The other **~130 ms was waiting on the network**.

- DNS turns names into addresses; answers are cached.
- Connections cost round trips, so reuse them.
- Server code is often the smallest slice of latency, unless a slow query sneaks in.
- Distance multiplies every round trip.

## Related
- [[Networking]]
- Next lesson: [[Lesson 2 - Latency and Throughput|Latency & Throughput]], about what happens to that 155 ms when thousands of users arrive at once.
