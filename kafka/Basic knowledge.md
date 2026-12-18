## The mental model: it's a log, not a queue
An **event** is a record that something happened: _"order 42 was paid at 10:01"_. It has a **key**, a **value**, a **timestamp** and optional **headers**. Events are immutable: you never update one, you append a new one.

A **topic** is a named log of events, such as `orders` or `page-views`. Unlike a traditional queue, **reading doesn't delete anything**. Events stay until the retention policy removes them (by time, e.g. 7 days, or by size), or forever with **log compaction**, which keeps only the latest value for each key.

Because the log is kept, many independent systems can read the same topic. A fraud detector, a search indexer and a data lake loader can all consume `orders` without knowing about each other, and a new consumer can **replay history** from the beginning.

## Partitions, keys & ordering
A topic is split into **partitions**. Each partition is its own ordered log stored on a broker, and each event in it gets a sequential **offset** (0, 1, 2, …).

- **Ordering is guaranteed only within a partition**, never across the whole topic.
- The producer picks the partition by hashing the **key**: `hash(key) % numPartitions`. Same key → same partition → events for that key stay in order.
- With no key, events are spread across partitions (the "sticky" partitioner fills a batch for one partition, then moves on).
- Partitions are the **unit of parallelism**: a topic with 6 partitions can be read by at most 6 consumers in one group at the same time.

**Choosing a key:** use the thing whose events must stay in order, like `order_id`, `user_id` or `device_id`. Watch out for **hot keys**: if 40% of traffic has one key, one partition (and one consumer) does 40% of the work.

You can add partitions later but never remove them, and adding them changes which partition a key maps to. Pick a sensible number up front: for learning, 3–6.

## Producers & delivery guarantees
A producer batches events in memory and sends them to the leader of each partition. The key settings:

|Setting|What it does|
|---|---|
|`acks=all`|Wait until all in-sync replicas have the write. Safest; the default in modern clients.|
|`enable.idempotence=true`|Retries can't create duplicates or reorder events (default on in modern clients).|
|`linger.ms`, `batch.size`|Wait a few ms to build bigger batches → much higher throughput.|
|`compression.type`|`lz4` or `zstd`: less network and disk usage, usually a free win.|

### The three delivery guarantees

- **At-most-once:** may lose events, never duplicates (commit the offset before processing).
- **At-least-once:** never loses events, may duplicate (process, then commit). _The normal choice._ Make your consumers **idempotent**, for example by upserting by id.
- **Exactly-once:** Kafka **transactions** let a read-process-write app commit its output and its input offsets atomically. Flink uses this for end-to-end exactly-once.

## Consumers, groups & offsets

