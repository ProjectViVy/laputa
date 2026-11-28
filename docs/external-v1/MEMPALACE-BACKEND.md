# MemPalace backend reuse baseline

**Recommendation:** do not rewrite MemPalace for External Laputa v1. Qualify the official service/backend first and consider its Rust accelerator as an optional optimization. Garden implements authorization, lifecycle binding, provenance, idempotency and operations around the managed shared instance. No existing host provider or data store is replaced.

| Source (pinned) | What can be reused | What is not established |
|---|---|---|
| [Official MemPalace v3.12.0 native workspace](https://github.com/MemPalace/mempalace/blob/v3.12.0/crates/README.md) (`4df7b830`) | `mempalace-core` exact-vector search, PyO3 bindings, native search CLI; optional `rust_exact` reads the same `sqlite_exact` format as its Python counterpart. | Not a full Rust service: Python handles writes, document hydration and complex filters. No claim that a Chroma palace can be opened in place, or that the CLI embeds text. |
| [bunkerlab-net/mempalace](https://github.com/bunkerlab-net/mempalace/tree/b71d4ebc1054dba5690faaf4392d421a6bd81ec1) | Independent MIT Rust reimplementation; source includes MCP and Turso/SQLite-oriented storage/search. Candidate for native-only service qualification. | Not an official successor or a drop-in replacement; API, storage, write ownership, recovery and parity must be proven. |
| [jxoesneon/mempalace-rs](https://github.com/jxoesneon/mempalace-rs/tree/11ed4e4ea0aa216f50763f9302b2fa4facfaf8e5) | Independent MIT Rust implementation with SQLite, usearch/fastembed, vector storage and MCP sources. Alternative candidate. | Separate storage and retrieval design; no existing-palace compatibility or Garden conformance assumed. |

## S00 gate

- Record source commit, licenses and feature/API surface. Verify scoped search and source expansion, one write owner, stable event-key deduplication, unknown-write recovery, restart, backup/restore and data export. Use a clean synthetic instance, never the existing palace.
- If testing `rust_exact`, force native loading rather than silently benchmarking Python fallback; measure correctness and latency with the same corpus and embeddings. The Rust CLI is a search tool, not an end-to-end substitute.
- Only if a concrete consumer requires end-to-end Rust, qualify the two independent candidates against the same matrix. Reuse the closest qualified implementation, or fill only proven gaps. Do not schedule a full rewrite or a runtime migration by default.
- Source and documentation inspected; no candidate has been executed or qualified here. The selected version and any migration require their own decisions.
