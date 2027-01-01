# Durgesh Nandan Mohanty

Backend and systems engineer working in Go, C++ (C++20), and Python. Building high-throughput telemetry engines, durable storage engines, and LLM API gateways verified with benchmarks, chaos tests, and concurrency suites.

## Featured Systems

### [TailSieve](https://github.com/dnmohanty/tailsieve)
`Go` · `OTLP/gRPC` · `OTLP/HTTP` · `OpenTelemetry` · `Timing Wheel`

Pure Go OTLP/gRPC & OTLP/HTTP tail-sampling telemetry engine (64-shard store, tick-driven timing wheel, hard memory ceiling) ingesting `gen_ai.*` traces from [AegisFast](https://github.com/dnmohanty/aegisfast-gateway).

- **Throughput & contention:** -52.69% ingest latency at 64 producers (benchstat, p=0.002) and -61.3% mutex contention delay (pprof)
- **Memory & concurrency safety:** 512 KiB hard-cap chaos survival (0 overshoot, FlightRecorder snapshots) and 0 leaked goroutines (testing/synctest + goleak)

[Architecture](https://github.com/dnmohanty/tailsieve/blob/main/docs/ARCHITECTURE.md) · [Demo GIF](https://github.com/dnmohanty/tailsieve/blob/main/docs/demo.gif)

---

### [ShardedKV](https://github.com/dnmohanty/sharded-kv)
`C++20` · `epoll` · `Consistent Hashing` · `Write-Ahead Log`

Crash-safe sharded in-memory key-value store with an edge-triggered epoll server, consistent-hashing routing proxy with health-checked ring eviction, CRC32 WAL, configurable fsync policies, TTL, and background compaction.

- **Durability:** Survives `kill -9` and restores committed state via WAL replay
- **Throughput (local Python client):** ~12.2K SET ops/s at `fsync=everysec` (2.9 ms p99); ~4.2K SET ops/s at `fsync=always` (18.5 ms p99)

[Demo GIF](https://github.com/user-attachments/assets/dbd8af66-5022-496e-a104-8be2d6388a23)

---

### [AegisFast Gateway](https://github.com/dnmohanty/aegisfast-gateway)
`Python` · `FastAPI` · `Redis` · `Lua` · `OpenTelemetry` · `Prometheus` · `PostgreSQL` · `SSE` · `k6`

Multi-tenant OpenAI-compatible LLM API gateway with Redis-backed distributed circuit breakers, atomic Lua budget/rate-limit enforcement, shielded SSE streaming, and async PostgreSQL usage metering.

- **Throughput & latency:** Async write-behind batching increased throughput from 61.57 to 115.56 req/s (+87.7%, ~1.88x) and cut p95 latency 42.8% (662.20 ms to 378.98 ms) under k6 (20 VUs, 0% errors)
- **Correctness:** Verified 0 overspend under concurrent bursts with exact Redis/PostgreSQL ledger parity

[Demo GIF](https://github.com/dnmohanty/aegisfast-gateway/blob/main/docs/demo.gif)

---

## Open Source

### [Apache Fory](https://github.com/apache/fory) (C++ serialization — 3 merged PRs, 1 open PR)
- [#4270](https://github.com/apache/fory/pull/4270) (Open): batch `std::vector<bool>` I/O and hoist struct list read dispatch
- [#4267](https://github.com/apache/fory/pull/4267) (Merged): enable xlang Union tests for C++
- [#4194](https://github.com/apache/fory/pull/4194) (Merged): fixed heap memory leak and out-of-bounds access in `row.cc`
- [#4192](https://github.com/apache/fory/pull/4192) (Merged): fixed signed/unsigned comparison hazards in `writer.cc`

### [OpenTelemetry Collector Contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib) (Go telemetry collector — 1 Merged PR)
- [#54765](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/54765) (Merged): `[processor/transform]` Fix `ParseELF` quoted token and directive edge cases

---

## Contact
- Email: durgeshnandanmohanty@gmail.com
- LinkedIn: linkedin.com/in/durgesh-nandan-mohanty
