# Durgesh Nandan Mohanty

Backend and systems engineer working in C++ and TypeScript. I build concurrency-safe data pipelines and durable storage engines, verified with failure tests and benchmarks.

## Featured Systems

### [Crowdsourced Data Reconciliation Engine](https://github.com/dnmohanty/data-recon-engine)
`TypeScript` · `BullMQ` · `PostgreSQL + pgvector` · `Next.js (SSE)`

Idempotent event pipeline that resolves duplicate company records ("Apex Corp" / "Apex, Inc.") under concurrent writes and streams committed state to a live dashboard.

- **Load & correctness:** 13,174 requests under k6 at 33.6 ms p95; after forced redeliveries, converged to exactly 50 entities, 150 processed events, and 0 failed jobs
- **Entity resolution:** 100% precision and 92.5% recall on a 100-pair labeled benchmark (cosine threshold 0.92)
- **Mutation-tested locking:** Removing the PostgreSQL advisory lock corrupted reputation scores and tripped the assertion suite

[Live Demo](https://frontend-lemon-omega-61.vercel.app) · [Correctness Decisions](https://github.com/dnmohanty/data-recon-engine#correctness-decisions)

---

### [ShardedKV](https://github.com/dnmohanty/sharded-kv)
`C++20` · `epoll` · `Consistent Hashing` · `Write-Ahead Log`

Crash-safe sharded in-memory key-value store with an edge-triggered epoll server, consistent-hashing routing proxy with health-checked ring eviction, CRC32 WAL, configurable fsync policies, TTL, and background compaction.

- **Durability:** Survives `kill -9` and restores committed state via WAL replay (demo in README)
- **Throughput (local Python client):** ~12.2K SET ops/s at `fsync=everysec` (2.9 ms p99); ~4.2K SET ops/s at `fsync=always` (18.5 ms p99)

---

## Open Source

**[Apache Fory](https://github.com/apache/fory)** — C++ serialization (2 merged PRs)
- [#4194](https://github.com/apache/fory/pull/4194): Fixed a heap memory leak and out-of-bounds access on early-return paths in row decoding (`row.cc`)
- [#4192](https://github.com/apache/fory/pull/4192): Fixed signed/unsigned comparison hazards in binary serialization (`writer.cc`)

---

## Contact

[Email](mailto:durgeshnandanmohanty@gmail.com) · [LinkedIn](https://linkedin.com/in/durgesh-nandan-mohanty)
