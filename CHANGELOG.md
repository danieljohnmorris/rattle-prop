# Changelog

## [0.1.0] - 2026-12-20

### Added
- **`rattle_prop_core` (`206 LOC`, zero OS deps, `#![total]` AnTT-proved):** Provably terminating integer & slice-length shrinking (`shrink_u64_step`, `shrink_len_step`), bounded range mapping (`range_map_u64`), monotonic failure verdicts (`verdict_step`), and contract-mutation gate soundness (`mutation_gate_ok`) with `0 axioms`, `0 holes`, and `15/15` negative mutations rejected across 3 targets.
- **`rattle_prop` (`230 LOC`):** `check_u64`, `check_vec_u8`, deterministic `SimCluster` chaos fuzzer (`check_sim_cluster`), and `evaluate_mutation_suite`.
