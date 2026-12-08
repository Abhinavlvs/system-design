# Fanout Service and Fanout Workers, From First Principles

Sourcing note: derived from first principles plus general system-design knowledge (news feed designs such as the one in *System Design Interview* by Alex Xu). Numbers are illustrative, not measured.

<!-- toc -->

## Table of contents

- [1. The problem](#1-the-problem)
- [2. Naive solution: compute at read time](#2-naive-solution-compute-at-read-time)
- [3. Key insight: move work to the rarer event](#3-key-insight-move-work-to-the-rarer-event)
- [4. Why fanout is a separate service](#4-why-fanout-is-a-separate-service)
- [5. Why a queue, then workers](#5-why-a-queue-then-workers)
  - [5.1 Splitting one large fanout](#51-splitting-one-large-fanout)
- [6. Consequences you must handle](#6-consequences-you-must-handle)
- [7. Where the model breaks: skew](#7-where-the-model-breaks-skew)
- [8. The hybrid model](#8-the-hybrid-model)
- [9. The shape that falls out](#9-the-shape-that-falls-out)
- [10. Quick reference](#10-quick-reference)

<!-- /toc -->

---

## 1. The problem

Data: users, follow edges ("A follows B"), and posts (author, time, content).

Query: "show me the latest posts from everyone I follow."

Two facts shape the whole design:

- **Reads vastly outnumber writes.** Many people open the app each day. Few post.
- **The follow graph is skewed.** Most users have about 100 followers. A few have 100 million.

---

## 2. Naive solution: compute at read time

```
feed(u) = top 20 by time of posts WHERE author IN follows(u)
```

Cost per read is about `F` lookups, where `F` is how many accounts the reader follows. With F = 500, every app open means 500 index lookups plus a merge sort. Multiply by read volume and the database falls over. It is also slow for the user.

The cost is paid on the **read path**, which is the hot path. This is called **fanout on read** (pull).

---

## 3. Key insight: move work to the rarer event

If reads outnumber writes 100 to 1, do the expensive work once at write time so reads become cheap.

Precompute each reader's feed:

```
feed_store[u] = list of post_ids, newest first
```

- A **read** becomes one key lookup.
- A **write** becomes: for each follower `f` of the author, `feed_store[f].prepend(post_id)`.

That "for each follower, do a write" step is **fanout**: one input splits into N outputs. This is **fanout on write** (push).

![Fanout on read versus fanout on write](assets/fanout-read-vs-write.svg)

| | Fanout on read (pull) | Fanout on write (push) |
|---|---|---|
| Expensive step happens | When the reader opens the app | When the author posts |
| Read latency | Higher | Very low |
| Write cost | Low | High for authors with many followers |
| Wasted work | None | Writes for followers who never log in |
| Weak spot | Slow reads | The celebrity problem (section 7) |

---

## 4. Why fanout is a separate service

Fanout cost is `O(followers)`. If the post request did it inline:

- **Latency is unbounded.** The poster would wait on 5M writes.
- **Failure is awkward.** If it dies at follower 2M, what does the user see?
- **Load is bursty.** A viral account spikes the write path.

So decouple. The post request does only the cheap, durable part: store the post and enqueue an event. Then it returns. This is the standard answer whenever work is unbounded and the caller does not need the result immediately.

---

## 5. Why a queue, then workers

The **queue** gives you:

- **Durability:** the event survives crashes, so a fanout is not lost.
- **Buffering:** bursts turn into lag instead of overload.
- **Retry:** a failed job runs again.

**Workers** exist because one machine cannot do millions of writes quickly. The math:

```
time = followers * time_per_write / parallelism
```

Only `parallelism` is adjustable. Workers are stateless, so adding more makes fanout faster.

![Fanout pipeline from post to feed cache](assets/fanout-pipeline.svg)

The steps, in order:

1. The author sends a post.
2. The post service stores it in the post DB.
3. The post service enqueues an event such as `{post_id, author_id}` and returns to the author.
4. A worker consumes the event.
5. The worker asks the graph service for the author's followers.
6. The worker writes the `post_id` into each follower's feed cache, after filtering (muted accounts, privacy settings, inactive users).

### 5.1 Splitting one large fanout

One event can be too large for one worker. Split the follower list into ranges (chunks) and make each chunk its own job.

![One big fanout split into chunks processed by parallel workers](assets/fanout-sharding.svg)

Chunks are independent, so a failed chunk can be retried alone. Because the feed cache is sharded by user id, workers writing different follower ranges also spread their writes across cache shards instead of hammering one.

---

## 6. Consequences you must handle

These follow directly from the design above.

| Consequence | Why it happens | What to do |
|---|---|---|
| Duplicate writes | Queues deliver at least once, so retries repeat work | Make writes idempotent. "Add post_id to a sorted set" is safe. "Append to a list" is not. |
| No cross-reader order guarantee | Parallel workers finish in any order | Sort by post timestamp or ID at read time, not by insertion order |
| Eventual consistency | Between posting and fanout finishing, some followers see the post and some do not | Accept it. A feed is not a bank balance. |
| Finite memory | Every follower gets an entry | Store IDs only and cap each list at N entries. Memory is then `users * N * id_size`. |
| Wasted work | Fanning out to followers who never log in | Skip inactive users, or build their feed on next login |
| Deletes and edits | The post already sits in many caches | Run a delete fanout, or check the post's state when hydrating the feed |
| Follow and unfollow | A new follow has no history in the cache | Backfill on follow, remove on unfollow |
| Backpressure | A slow cache or workers make the queue grow | Watch queue lag. It measures how stale feeds are. Alert on it. |

---

## 7. Where the model breaks: skew

Cost per post is `O(followers)`. For an account with 100M followers:

- One post means 100M writes, which takes minutes even with many workers.
- The work delays everyone else's fanouts, because the queue is shared.
- Most of those writes go to inactive followers and are wasted.

Pushing does not scale to the tail of the distribution. This is the **celebrity problem**.

The opposite approach costs `O(1)` per post for the author, but readers must then fetch that author's posts themselves.

---

## 8. The hybrid model

Use each strategy where its cost is low:

- **Normal authors** (few followers): push. Fanout is cheap and reads stay fast.
- **Celebrities** (above a follower threshold): do not push. At read time, merge the reader's cached feed with the recent posts of the celebrities that reader follows. A user follows only a handful of celebrities, so this adds only a few lookups.

The threshold sits where `followers * write_cost` exceeds the extra read cost.

![Hybrid fanout: push for normal authors, pull for celebrities](assets/fanout-hybrid.svg)

---

## 9. The shape that falls out

```
post -> store + enqueue -> [queue] -> workers
                                   -> get followers
                                   -> filter (muted, inactive, privacy)
                                   -> idempotent write to each feed cache
read -> feed cache IDs + celebrity posts -> hydrate -> sort -> return
```

Every component answers one constraint:

| Constraint | Component or technique |
|---|---|
| Cost is unbounded | Async fanout |
| Async work must not be lost | Durable queue |
| Volume is large | Parallel workers, chunked jobs |
| Retries repeat work | Idempotent writes |
| Follower counts are skewed | Hybrid push and pull |
| Memory is finite | IDs only, capped lists |

---

## 10. Quick reference

- **Fanout:** one write copied to many destinations.
- **Fanout service:** the component that performs the copying. It reads the follower list, filters it, and writes into feed caches.
- **Fanout workers:** stateless consumers of the queue that run the fanout in parallel.
- **Fanout on write:** copy at post time. Fast reads, costly writes.
- **Fanout on read:** gather at read time. Cheap writes, slow reads.
- **Hybrid:** push for normal authors, pull for celebrities.
- **Idempotent write:** safe to repeat, which makes at-least-once delivery acceptable.
- **Queue lag:** how far behind the workers are, and so how stale feeds are.
