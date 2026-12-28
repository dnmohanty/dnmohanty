# Durgesh Nandan Mohanty

Backend and systems engineer working in C++, Go, TypeScript, and Python. I build concurrency-safe data pipelines, durable storage engines, telemetry engines, and high-throughput API gateways, verified with failure tests and benchmarks.

## Featured Systems

### [Crowdsourced Data Reconciliation Engine](https://github.com/dnmohanty/data-recon-engine)
`TypeScript` · `BullMQ` · `PostgreSQL + pgvector` · `Next.js (SSE)`

Idempotent event pipeline that resolves duplicate company records ("Apex Corp" / "Apex, Inc.") under concurrent writes and streams committed state to a live dashboard.

- **Load & correctness:** 13,174 requests under k6 at 33.6 ms p95; after forced redeliveries, converged to exactly 50 entities, 150 processed events, and 0 failed jobs
- **Entity resolution:** 100% precision and 92.5% recall on a 100-pair labeled benchmark (cosine threshold 0.92)
- **Mutation-tested locking:** Removing the PostgreSQL advisory lock corrupted reputation scores and tripped the assertion suite

[Live Demo](https://frontend-lemon-omega-61.vercel.app) · [Correctness Decisions](https://github.com/dnmohanty/data-recon-engine#highlights)

---

### [ShardedKV](https://github.com/dnmohanty/sharded-kv)
`C++20` · `epoll` · `Consistent Hashing` · `Write-Ahead Log`

Crash-safe sharded in-memory key-value store with an edge-triggered epoll server, consistent-hashing routing proxy with health-checked ring eviction, CRC32 WAL, configurable fsync policies, TTL, and background compaction.

- **Durability:** Survives `kill -9` and restores committed state via WAL replay (demo in README)
- **Throughput (local Python client):** ~12.2K SET ops/s at `fsync=everysec` (2.9 ms p99); ~4.2K SET ops/s at `fsync=always` (18.5 ms p99)

---

### [AegisFast Gateway](https://github.com/dnmohanty/aegisfast-gateway)
`Python` · `FastAPI` · `Redis` · `OpenTelemetry` · `Prometheus`

Multi-tenant OpenAI-compatible LLM API gateway with Redis-backed distributed circuit breakers, atomic Lua budget/rate-limit enforcement, shielded SSE streaming, and asynchronous PostgreSQL usage metering.

- **Throughput & latency (k6, 20 VUs, 0% errors):** Async write-behind batching improved throughput from 61.57 req/s to 115.56 req/s (+87.7%, ~1.88x) and cut p95 latency by 42.8% (662.20 ms to 378.98 ms)
- **Budget integrity:** Verified 0 overspend under concurrent bursts with exact parity across Redis state and the PostgreSQL usage ledger

[Live API Docs](https://aegisfast-gateway.onrender.com/docs)

---

### [TailSieve](https://github.com/dnmohanty/tailsieve)
`Go` · `OTLP/gRPC` · `OpenTelemetry` · `Timing Wheel`

Pure Go OTLP/gRPC & OTLP/HTTP tail-sampling telemetry engine (64-shard store, tick-driven timing wheel, hard memory ceiling) ingesting `gen_ai.*` traces from AegisFast.

- **Throughput & contention:** Verified `-52.69%` ingest latency at 64 producers (`benchstat`) and `-61.3%` mutex contention delay (`pprof`)
- **Memory & concurrency safety:** `512 KiB` hard-cap chaos survival with `FlightRecorder` snapshots and `0` leaked goroutines (`testing/synctest` + `goleak`)

---

## Open Source

- **[Apache Fory](https://github.com/apache/fory)** — C++ serialization (3 merged PRs, 1 open PR)
  - [#4270](https://github.com/apache/fory/pull/4270) *(Open)*: `perf(cpp): batch std::vector<bool> I/O and hoist struct list read dispatch`
  - [#4267](https://github.com/apache/fory/pull/4267) *(Merged)*: `test(cpp): enable xlang Union tests for C++`
  - [#4194](https://github.com/apache/fory/pull/4194) *(Merged)*: Fixed a heap memory leak and out-of-bounds access on early-return paths in row decoding (`row.cc`)
  - [#4192](https://github.com/apache/fory/pull/4192) *(Merged)*: Fixed signed/unsigned comparison hazards in binary serialization (`writer.cc`)

- **[OpenTelemetry Collector Contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib)** — Go telemetry collector (1 open PR)
  - [#54765](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/54765) *(Open)*: `[processor/transform] Fix ParseELF quoted token and directive edge cases`

---

## Contact

[Email](mailto:durgeshnandanmohanty@gmail.com) · [LinkedIn](https://linkedin.com/in/durgesh-nandan-mohanty)
