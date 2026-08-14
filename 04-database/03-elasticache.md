[← Back to Database](README.md) | [Main index](../README.md)

# ElastiCache

## What & Why

ElastiCache is a managed in-memory data store — Redis (now also "Valkey," the open-source fork ElastiCache supports) or Memcached — used to cache expensive database reads, store ephemeral/fast-changing data (sessions, rate limit counters, leaderboards), and support pub/sub or queue-like patterns at sub-millisecond latency.

**Real-world usage:**
- Cache-aside layer in front of RDS/DynamoDB to absorb read-heavy traffic and reduce database load/latency.
- Session storage for stateless application servers (so any instance can serve any user without sticky sessions).
- Rate limiting / distributed counters (Redis `INCR` + `EXPIRE` is a classic building block).
- Real-time leaderboards (Redis sorted sets), pub/sub for lightweight real-time notifications, distributed locks (Redlock-style patterns).

## Key Concepts

- **Redis vs Memcached**: Redis supports rich data structures (lists, sets, sorted sets, hashes, streams), persistence, replication, pub/sub, and Lua scripting; Memcached is simpler — pure key-value, multi-threaded, no persistence/replication — appropriate only for the simplest pure-cache use cases.
- **Cluster mode disabled vs enabled (Redis)**: disabled = single shard with up to 5 read replicas (simpler, limited by one node's memory); enabled = data sharded across multiple shards for horizontal scale beyond a single node's capacity.
- **Eviction policies**: `allkeys-lru`, `volatile-ttl`, `noeviction`, etc. — determines behavior when memory is full; picking `noeviction` for a pure cache use case causes write errors instead of silently dropping old data, a common misconfiguration.
- **Replication & failover**: Multi-AZ with automatic failover promotes a replica to primary on failure — client libraries need to handle reconnection to the new primary endpoint.
- **Serverless ElastiCache**: a newer deployment option that auto-scales capacity without managing node types/shard counts, similar in philosophy to Aurora Serverless.
- **TTL and cache stampede**: without jitter/locking, many keys expiring simultaneously under high load can cause a "thundering herd" of simultaneous cache-miss database queries.

## Go Integration (go-redis, the standard Redis client)

Note: like RDS, application code talks to ElastiCache using a standard Redis/Memcached client library, not the AWS SDK — the AWS SDK is only used to manage the ElastiCache *resource* itself.

Cache-aside pattern for a Go API:

```go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"math/rand"
	"time"

	"github.com/redis/go-redis/v9"
)

var rdb = redis.NewClient(&redis.Options{
	Addr: "my-cluster.abc123.ng.0001.use1.cache.amazonaws.com:6379",
})

func getUser(ctx context.Context, userID string) (*User, error) {
	cacheKey := "user:" + userID

	cached, err := rdb.Get(ctx, cacheKey).Result()
	if err == nil {
		var user User
		if json.Unmarshal([]byte(cached), &user) == nil {
			return &user, nil // cache hit
		}
	}

	user, err := fetchUserFromDB(ctx, userID) // cache miss, hit RDS/DynamoDB
	if err != nil {
		return nil, err
	}

	data, _ := json.Marshal(user)
	// jittered TTL to avoid synchronized expiry / thundering herd
	ttl := 5*time.Minute + time.Duration(rand.Intn(60))*time.Second
	rdb.Set(ctx, cacheKey, data, ttl)
	return user, nil
}
```

A fixed-window distributed rate limiter using one Lua script so increment and expiry are atomic:

```go
func allowRequest(ctx context.Context, key string, limit int64, window time.Duration) (bool, error) {
	const script = `
local count = redis.call("INCR", KEYS[1])
if count == 1 then
  redis.call("PEXPIRE", KEYS[1], ARGV[1])
end
return count
`
	result, err := rdb.Eval(ctx, script, []string{key}, window.Milliseconds()).Result()
	if err != nil {
		return false, err
	}
	count, ok := result.(int64)
	if !ok {
		return false, fmt.Errorf("unexpected Redis result type %T", result)
	}
	return count <= limit, nil
}
```

Two separate `INCR` and `EXPIRE` commands are not safe: a process/network failure between them can leave a counter with no TTL. A transaction or Lua script closes that failure window. Fixed windows still permit bursts at boundaries; use a Lua-scripted token bucket/sliding window when that matters.

## Implementation Patterns

- **Cache-aside (lazy loading)**: application checks cache first, falls through to the database on miss and populates the cache — the most common pattern, simple and resilient to cache failures (worst case, every request hits the DB).
- **Write-through cache**: writes go to the cache and database together (or the cache writes through to the DB), keeping the cache always fresh at the cost of write latency/complexity — used when staleness is unacceptable.
- **Distributed locking**: Redis `SET key value NX PX <ttl>` implements a simple distributed lock for coordinating exclusive access across multiple Go service instances.
- **Rate limiting / token bucket**: use a Lua script (or transaction) so counter mutation and expiry are atomic; choose fixed window, sliding window, or token bucket based on burst semantics.
- **Session store for stateless app servers**: store session data in Redis instead of in-process memory, so any instance behind a load balancer can serve any request.

## Pros & Cons

**Pros**
- Sub-millisecond latency, dramatically reduces load on primary databases for read-heavy access patterns.
- Rich data structures (Redis) enable patterns beyond simple caching: leaderboards, rate limiting, pub/sub, distributed locks — often replacing bespoke infrastructure.
- Managed failover/replication removes a lot of the operational burden of running Redis yourself.

**Cons**
- Introduces a consistency/staleness trade-off: cached data can be stale between writes and cache invalidation/expiry — needs deliberate invalidation strategy.
- Adds a new failure mode/dependency: cache outages or misconfigured eviction policies can cause cascading load spikes on the primary database ("cache stampede") if not designed defensively.
- Data is (mostly) in-memory and can be lost on failover/restart unless persistence (AOF/RDB snapshots) is configured — not a durable system of record.
- Cluster mode resharding and client-side cluster-aware routing add operational/implementation complexity once you outgrow a single shard.

## How It Wires With Other Services

```mermaid
flowchart LR
    App["Go App"] --> Cache[(ElastiCache Redis)]
    Cache -- cache miss --> RDS[(RDS/Aurora)]
    Cache -- cache miss --> DDB[(DynamoDB)]
    App --> Cache
    CW[CloudWatch] --> Cache
    Cache -.Multi-AZ failover.-> ReplicaNode[(Replica node)]
```

- Sits directly in front of RDS/Aurora or DynamoDB in the request path as a cache-aside layer, reducing read load and latency on the primary store.
- Also used independently (not fronting another database) for pure ephemeral state — sessions, rate limits, real-time leaderboards.
- CloudWatch monitors cache hit/miss ratio, memory usage (eviction pressure), and CPU/network — key metrics for right-sizing node type/count.

## Interview Q&A

**Q: Walk through the cache-aside pattern and its failure modes.**
A: On read, check the cache first; on a hit, return immediately; on a miss, read from the source-of-truth database, populate the cache with a TTL, and return the result. Failure modes include cache stampede (many simultaneous misses for a popular key hammering the database, e.g. right after that key expires under high traffic — mitigated with jittered TTLs, request coalescing/locking, or a "never expire, always refresh in background" pattern), and stale reads if the cache isn't invalidated on writes.

**Q: How do you keep a Redis cache consistent when the underlying database is updated?**
A: Either invalidate (delete) the cache key on write so the next read repopulates it fresh (cache-aside with invalidation), or use write-through (update cache and DB together in the write path). Pure TTL-based expiry without invalidation is acceptable when some staleness (bounded by the TTL) is tolerable for the use case; explicit invalidation is needed when staleness is not acceptable (e.g. account balance).

**Q: How would you implement a distributed rate limiter across multiple Go service instances using Redis?**
A: Use an atomic `INCR` on a key scoped to the rate-limit window (e.g. `ratelimit:<userID>:<minuteTimestamp>`), setting an `EXPIRE` on first increment so the key naturally resets each window; compare the returned count against the limit. For more precise sliding-window behavior, use a Lua script or Redis's sorted-set-based sliding window log pattern to avoid the "burst at window boundary" issue of fixed windows.

**Q: What's the risk of choosing `noeviction` as your Redis eviction policy for a cache use case, and when is it actually correct?**
A: With `noeviction`, once memory is full, write commands start failing instead of evicting old keys — appropriate for Redis used as a primary data store (not a cache) where losing data silently would be worse than an explicit write error. For a pure cache, `allkeys-lru` (or `allkeys-lfu`) is usually correct so old/unused entries are evicted automatically to make room, since losing cached data is recoverable (falls through to the source of truth) while write failures in application code are often mishandled.

**Q: Redis cluster mode enabled vs disabled — when do you need cluster mode?**
A: Cluster mode disabled (single shard + up to 5 read replicas) is simpler and sufficient while your dataset and write throughput fit comfortably on one node. Cluster mode enabled shards data across multiple primary nodes, needed once you outgrow a single node's memory/throughput capacity or need to scale writes horizontally — at the cost of added client-side complexity (cluster-aware client, no multi-key operations across shards without hash tags).
