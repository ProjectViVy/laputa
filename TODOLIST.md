# Laputa · Garden TODO

External v1 design is published; implementation and live changes remain **unauthorized**. The existing Hermes-native plugin is a separate profile; its prior acceptance does not close any external v1 story.

Read the [external v1 plan](docs/external-v1/README.md), [Story details](docs/external-v1/STORIES.md), and [release gates](docs/external-v1/ACCEPTANCE.md).

## Wave 1 — establish the baseline

- [ ] **S00** Qualify Hermes, Codex CLI, Claude Code CLI and the managed MemPalace backend. Prove native persona/recovery, real hook loading and isolated shared recall; follow the [reuse baseline](docs/external-v1/MEMPALACE-BACKEND.md). No Rust rewrite or existing-palace migration.
- [ ] **S01** Define package, storage and shared adapter contracts. Keep persona text out of control-plane state.

## Wave 2 — independent control and data planes

- [ ] **S02** Native persona preview, sync, readback and host-side recovery (after S01).
- [ ] **S03** Managed Mentle/MemPalace gateway, scopes, source lookup, idempotency and restoration (after S00/S01).

## Wave 3 — first complete path

- [ ] **S04** Opt-in read-only Obsidian indexing and section backlinks (after S03).
- [ ] **S05** Hermes isolated profile: native persona and memory retained, shared recall and failure behavior proven (after S02/S03).

## Wave 4 — additional hosts and console

- [ ] **S06** Qualify Codex CLI (after S05).
- [ ] **S07** Qualify Claude Code CLI (after S05).
- [ ] **S08** WebUI sync, diagnostics, and recovery (after S02/S04/S05).

## Wave 5 — release verification

- [ ] **S09** Verify the packaged three-host install, real automatic and explicit recall, scope revocation, outages and restores. Keep the real Hermes pilot separately owner-approved (after S06/S07/S08).

The [machine-readable status](docs/external-v1/status.json) records dependencies and authorization. Do not mark a task complete without the named acceptance evidence.
