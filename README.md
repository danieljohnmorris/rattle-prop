<p align="center">
  <img src="docs/assets/banner.svg" alt="rattle-prop — AnTT-verified property testing, shrinking & SimCluster chaos fuzzing" width="100%">
</p>

<p align="center">
  <a href="https://github.com/danieljohnmorris/rattle-prop/actions/workflows/ci.yml"><img src="https://github.com/danieljohnmorris/rattle-prop/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://danieljohnmorris.github.io/rattle-prop/"><img src="https://img.shields.io/badge/docs-rattle--prop-7E22CE" alt="Docs"></a>
  <a href="https://maraca.dev/#/seeds/rattle_prop_core"><img src="https://maraca.dev/badge/rattle_prop_core.svg" alt="rattle_prop_core proof"></a>
  <a href="https://maraca.dev/#/seeds/rattle_prop_core"><img src="https://maraca.dev/badge/rattle_prop_core.svg?metric=score" alt="rattle_prop_core score"></a>
  <a href="https://maraca.dev/#/seeds/rattle_prop"><img src="https://maraca.dev/badge/rattle_prop.svg" alt="rattle_prop proof"></a>
  <a href="https://maraca.dev/#/seeds/rattle_prop"><img src="https://maraca.dev/badge/rattle_prop.svg?metric=score" alt="rattle_prop score"></a>
  <img src="https://img.shields.io/badge/AnTT-0%20axioms%20%C2%B7%200%20holes-1B6B4A" alt="AnTT 0 axioms 0 holes">
  <img src="https://img.shields.io/badge/C%20code-0%20lines-15181C" alt="0 C code">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-4B525C" alt="Apache-2.0"></a>
</p>

# rattle-prop

**Pure-Rattle, zero-C, AnTT-verified property testing, provably terminating shrinking, `SimCluster` chaos fuzzing, and contract-mutation harness built on [`rattle-async`](https://github.com/danieljohnmorris/rattle-async).**

- **Documentation:** [danieljohnmorris.github.io/rattle-prop](https://danieljohnmorris.github.io/rattle-prop/)
- **Registry:** `maraca add rattle_prop` (or zero-OS-dep `rattle_prop_core`)

---

## Why `rattle-prop`?

| Property | Guarantee |
| :--- | :--- |
| **Provably Terminating Shrinking** | AnTT-proved `#![total]` `shrink_u64_step` & `shrink_len_step`: strict measure decrease on every step makes infinite shrinking loops mathematically impossible. |
| **Exact Bounded Generators** | Proved `range_map_u64`: maps SplitMix64 outputs strictly inside `[lo, hi]` with zero out-of-range inputs. |
| **Monotonic Failure Verdicts** | Proved `verdict_step`: once any case fails, no subsequent passing case can reset the suite to passing. |
| **`SimCluster` Chaos Fuzzing** | `check_sim_cluster` sweeps randomized network latency, packet drops, and partition timings deterministically and shrinks failing chaos schedules! |
| **Contract-Mutation Gate** | Proved `mutation_gate_ok`: evaluates AnTT negative-mutation suites requiring `rejected == 1 && binary_emitted == 0`. |

---

## Quickstart

```rust
use rattle_prop::{PropConfig, PropResult, check_u64, check_vec_u8, check_sim_cluster};

// Finds a counterexample and shrinks `133335` -> exact minimal `42`!
let res = check_u64(PropConfig::new(1_000, 0x2026_02), 0, 1_000_000, |x| x < 42);
// -> PropResult::Failed { original: 133335, shrunk: 42, shrink_steps: 34, ... }

// Fuzzes & shrinks deterministic SimCluster network chaos schedules!
let chaos = check_sim_cluster(PropConfig::new(64, 0x2026_05), |cluster, sched| {
    cluster.add_host("n1");
    cluster.add_host("n2");
    cluster.set_drop_rate_pct(sched.drop_rate_pct);
    sched.drop_rate_pct < 12
});
```

---

## Crate Budget & AnTT Proof Ledger

| Crate | LOC | OS Deps | Role |
| :--- | ---: | :--- | :--- |
| `crates/core` (`rattle_prop_core`) | 206 | None | `#![total]` AnTT-proved shrink-termination, range-map, monotonic-verdict & mutation-gate laws + SplitMix64 PRNG |
| `crates/prop` (`rattle_prop`) | 230 | `rattle-async` | `check_u64`, `check_vec_u8`, `check_sim_cluster` chaos fuzzer & `evaluate_mutation_suite` |

| Law (`rattle_prop_core`) | Proved Property | Negative Mutation Guard | Result |
| :--- | :--- | :--- | :---: |
| `shrink_u64_step` | `(x > target) -> (target <= next < x)` | `shrink-non-decreasing` | **REJECTED (3/3)** |
| `shrink_len_step` | `(len > 0) -> (next_len < len)`, stops at `0` | `shrink-len-infinite-loop` | **REJECTED (3/3)** |
| `range_map_u64` | `lo <= result <= hi` | `range-out-of-bounds` | **REJECTED (3/3)** |
| `verdict_step` | `(prev_failed == 1) -> (result == 1)` | `verdict-forgets-failure` | **REJECTED (3/3)** |
| `mutation_gate_ok` | `(ok == 1) <-> (rejected == 1 && binary == 0)` | `mutation-accepts-binary` | **REJECTED (3/3)** |

---

## Run Locally

```bash
python3 scripts/ci_check.py
python3 scripts/prove.py --target arm64-macos --negative
python3 scripts/build.py tests/test_prop.rt --target arm64-macos -o build/test_prop-arm64-macos && build/test_prop-arm64-macos
```

---

## Rattle Verified Stack

| Crate | Purpose | Docs |
| :--- | :--- | :--- |
| [`rattle-async`](https://github.com/danieljohnmorris/rattle-async) | 6-mode Tokio-grade async runtime (`LocalIoUring`, `Kqueue`, `Epoll`, `SimCluster`) | [docs](https://danieljohnmorris.github.io/rattle-async/) |
| [`rattle-cli`](https://github.com/danieljohnmorris/rattle-cli) | Zero-dep AnTT-verified CLI & subcommand parser | [docs](https://danieljohnmorris.github.io/rattle-cli/) |
| [`rattle-tls`](https://github.com/danieljohnmorris/rattle-tls) | Pure-Rattle TLS 1.3 (AES-128-GCM, ChaCha20-Poly1305, ALPN, OpenSSL interop) | [docs](https://danieljohnmorris.github.io/rattle-tls/) |
| [`rattle-h2`](https://github.com/danieljohnmorris/rattle-h2) | AnTT-verified HTTP/2 (Rapid-Reset proved) + WebSocket + `curl --http2` interop | [docs](https://danieljohnmorris.github.io/rattle-h2/) |
| [`rattle-pg`](https://github.com/danieljohnmorris/rattle-pg) | AnTT-verified async PostgreSQL v3 + SCRAM-SHA-256 + TLS 1.3 driver | [docs](https://danieljohnmorris.github.io/rattle-pg/) |
| [`rattle-web`](https://github.com/danieljohnmorris/rattle-web) | AnTT-verified async HTTP/1.1 + HTTPS/2 + WebSocket web framework | [docs](https://danieljohnmorris.github.io/rattle-web/) |
| [`rattle-sqlite`](https://github.com/danieljohnmorris/rattle-sqlite) | Pure-Rattle AnTT-verified SQLite3 v3 B-tree reader & writer | [docs](https://danieljohnmorris.github.io/rattle-sqlite/) |
| **`rattle-prop`** | **AnTT-verified property testing, terminating shrinking & `SimCluster` chaos fuzzing** | **[docs](https://danieljohnmorris.github.io/rattle-prop/)** |

Licensed under the [Apache License, Version 2.0](LICENSE).
