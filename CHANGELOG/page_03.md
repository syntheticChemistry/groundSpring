# CHANGELOG — page 3 of 3

#### Quality
- `cargo fmt --check`: PASS
- `cargo clippy --workspace --all-targets -- -D warnings`: PASS
- `cargo test --workspace`: PASS (812+ tests, 27 validation binaries, 0 failures)

### V80 Fused Ops Rewire + barraCuda/ToadStool Catch-Up (Mar 5, 2026)

#### Added
- **Fused `correlation_full` GPU dispatch**: New `stats::pearson_full()` function and `CorrelationFull` struct expose barraCuda's 5-accumulator `CorrelationF64::correlation_full` shader — returns mean_x, mean_y, var_x, var_y, and Pearson r in a single GPU dispatch (no intermediate readbacks). DF64 precision tier auto-selected on consumer GPUs via `Fp64Strategy::Hybrid`
- **Covariance GPU path**: `stats::covariance()` now has a GPU dispatch via `correlation_full`, deriving sample covariance from population covariance with Bessel correction. Was CPU-only
- **5 new tests**: `pearson_full` perfect positive/negative, empty, constant, and agreement-with-`pearson_r` tests

#### Changed
- **Welford single-pass CPU stats**: `std_dev`, `sample_std_dev`, and `mean_and_std_dev` CPU fallbacks now use `welford_population()` — numerically stable single-pass algorithm replacing the two-pass mean-then-variance pattern
- **barraCuda catch-up**: Validated against barraCuda HEAD (`15d3774`) — chi_squared GPU feature gate fix, DF64 precision tiers, TensorContext migration inherited as free upgrades via path dependency
- **Delegation count**: 85 → 87 active delegations (51 CPU + 36 GPU) — +2 GPU from `correlation_full` wiring (pearson_full, covariance)
- **Test count**: 807 → 812 workspace tests

#### Ecosystem
- **ToadStool S94b review**: Full primal decoupling confirmed, barraCuda standalone verified, V68 groundSpring work fully absorbed
- **coralReef awareness**: New ecosystem primal (sovereign Rust shader compiler) at Phase 2. groundSpring assigned Level 4 (driver/memory/queue) per sovereign compute roadmap

#### Quality
- `cargo fmt --check`: PASS
- `cargo clippy --workspace --all-targets -- -D warnings`: PASS
- `cargo doc --workspace --no-deps`: PASS
- `cargo test --workspace`: PASS (812 tests)
- Python Phase 0: 29 experiments, 390 checks PASS
- Rust Phase 1: 34 binaries, 395/395 PASS

### V79 Exp 035 Multi-Method ET₀ + Delegation Strengthening (Mar 5, 2026)

#### Added
- **Exp 035: Multi-Method ET₀ Cross-Validation** — New experiment comparing five ET₀ methods (Penman-Monteith, Hargreaves, Makkink, Turc, Hamon) at the FAO-56 Example 18 reference site. Python control (15/15 PASS) + Rust validation binary (19/19 PASS). Validates the full pipeline: Python baseline → pure Rust math → barracuda CPU delegation
- **Python control**: `control/et0_methods/et0_methods.py` — 5-method comparison with seasonal variation, input sensitivity analysis (Makkink radiation CV, Hamon temperature CV), and cross-method agreement checks
- **Rust validation binary**: `validate-et0-methods` — matches Python baselines within 0.005 mm/day tolerance (trig intermediate rounding differences documented)
- **Benchmark JSON**: `control/et0_methods/benchmark_et0_methods.json` — full provenance for Rust validation

#### Changed
- **Seismic `origin_time_and_rms`**: Now delegates mean computation to `crate::stats::mean` (which uses barracuda CPU when enabled), strengthening the delegation chain
- **Delegation count**: 84 → 85 active delegations (51 CPU + 34 GPU) — seismic mean delegation
- **Test count**: 806 → 807 workspace tests

#### Quality
- `cargo fmt --check`: PASS
- `cargo clippy --workspace --all-targets -- -D warnings`: PASS
- `cargo doc --workspace --no-deps`: PASS
- `cargo test --workspace`: PASS (807 tests)
- Python Phase 0: 29 experiments, 390 checks PASS
- Rust Phase 1: 34 validation binaries, 395/395 PASS

### V78 Modern Rewiring + Cross-Spring Benchmark Evolution (Mar 5, 2026)

#### Added
- **Fused `mean_and_std_dev`**: New `stats::mean_and_std_dev()` function uses `VarianceF64::mean_variance()` (Welford single-pass GPU shader) when `barracuda-gpu` is enabled, replacing the 2-dispatch pattern. Wired into `rarefaction::rarefaction_at_depth` (saves 2 GPU dispatches) and `gillespie::birth_death_ssa_batch_{cpu,gpu}` (saves 1 dispatch each)
- **Makkink ET₀**: `fao56::makkink_et0()` — radiation-only method, delegates to `barracuda::stats::hydrology::makkink_et0` (airSpring → barraCuda v0.3.2)
- **Turc ET₀**: `fao56::turc_et0()` — temperature + radiation + humidity method, delegates to `barracuda::stats::hydrology::turc_et0` (airSpring → barraCuda v0.3.2)
- **Hamon ET₀**: `fao56::hamon_et0()` — temperature + daylight hours method, delegates to `barracuda::stats::hydrology::hamon_et0` (airSpring → barraCuda v0.3.2)
- **16 new unit tests**: 12 for Makkink/Turc/Hamon individual behavior + 1 cross-method comparison, 3 determinism tests

#### Changed
- **Cross-spring benchmark**: Updated `benchmark_cross_spring.rs` to barraCuda v0.3.3 / toadStool S94b state — added fused mean+variance benchmark, ET₀ method comparison table, Phase 5 evolution timeline (DF64 tiers, fused shaders, TensorContext, new ET₀ ops), 8 new provenance entries in shader table
- **Delegation count**: 81 → 84 active delegations (50 CPU + 34 GPU) — 3 new CPU delegations (Makkink, Turc, Hamon) + 1 fused GPU optimization

#### Quality
- `cargo fmt --check`: PASS
- `cargo clippy --workspace --all-targets -- -D warnings`: PASS
- `cargo doc --workspace --no-deps`: PASS
- `cargo test --workspace`: PASS (806 tests, up from 790)
- Deep debt zero maintained
- Cross-spring provenance tracked for all new delegations

### V77 wgpu 28 Migration + barraCuda v0.3.3 Sync (Mar 5, 2026)

#### Changed
- **wgpu 22 → 28**: Bumped `wgpu` dependency from v22 to v28 in both `crates/groundspring/Cargo.toml` and `metalForge/forge/Cargo.toml`, synchronized with barraCuda v0.3.3 (`4629bdd`)
- **`validate_metalforge_titan_v.rs` wgpu 28 API migration**: `entry_point: Some("main")`, `set_bind_group(0, Some(&bg), &[])`, `Instance::new(&desc)`, async `enumerate_adapters` via `tokio_block_on`, `PollType::Wait` (replaces `Maintain::Wait`), `DeviceDescriptor` new fields (`experimental_features`, `trace`), removed `request_device` trace path argument
- **`probe.rs` wgpu 28 API migration**: `Instance::new(&desc)`, async `enumerate_adapters` via `barracuda::device::test_pool::tokio_block_on`

#### Free Upgrades (inherited from barraCuda v0.3.3)
- **DF64 precision tiers**: 15 barracuda ops auto-select f64/DF64/f32 per GPU hardware via `Fp64Strategy`. groundSpring's delegations to `variance_f64`, `correlation_f64`, `covariance_f64`, `beta_f64` etc. get ~10× throughput on consumer GPUs
- **Fused reduction shaders**: Single-pass Welford mean+variance, 5-accumulator Pearson correlation
- **TensorContext pooled buffers**: Stats ops use pipeline/buffer caching
- **DF64 naga rewriter fix**: NAK compound assignment bug fixed — Titan V DF64 works correctly
- **`sourdough-core` removed**: Broken path dependency eliminated from barracuda

#### Pins
- **barraCuda**: v0.3.3 (`4629bdd`)
- **toadStool**: S94b (`9d359814`)

#### Quality
- `cargo fmt --check`: PASS
- `cargo clippy --workspace --all-targets -- -D warnings`: PASS
- `cargo doc --workspace --no-deps`: PASS
- `cargo test --workspace`: PASS (790 tests)
- Deep debt zero maintained

### V76 Structural Evolution + Deep Debt Zero + Absorption Handoff (Mar 5, 2026)

#### Changed
- **`validate_gpu_tier.rs` → domain-split binary**: 895-line monolith refactored into `validate_gpu_tier/{main,stats,spectral,bio}.rs` (58+167+290+422 lines). Split follows scientific domain boundaries: stats (metrics/regression/bootstrap/jackknife), spectral (Anderson/Almost-Mathieu/Tikhonov/eigendecomp/PRNG), bio (diversity/kinetics/ODE/Gillespie/Wright-Fisher/FAO-56/tissue)
- **`groundspring_forge::nucleus` module**: Extracted shared `discover_uid()`, `biomeos_socket_dir()`, and `NucleusHarness` from `validate_nucleus_pipeline.rs` and `validate_nestgate_ncbi.rs` into forge library — eliminates ~120 lines of duplication with 4 unit tests
- **Observation-gap benchmark parity chain**: `validate_weather.rs` now loads `benchmark_observation_gap.json` via `include_str!` and validates acceptance criteria (temperature R², RMSE range, precipitation hit rate) against synthetic data — 21/21 checks (up from 14/14)
- **`unwrap()` elimination**: All `unwrap()` calls in production binaries replaced with `if let` / graceful error handling
- **Tolerance constant migration**: Bare float literals in `validate_gpu_tier.rs` replaced with `tol::ANALYTICAL`, `tol::EXACT`, `tol::CDF_APPROX`, `tol::RECONSTRUCTION`, `tol::INTEGRATION`
- **Provenance headers**: Runtime provenance prints added to 3 validation binaries missing them
- **Clippy fixes**: `cast_precision_loss` (u128→f64 via `as_secs_f64()`), `suboptimal_flops` (→ `mul_add`), `doc_markdown` (backticks), `too_many_lines` (`#[expect]`), `manual_midpoint` (→ `f64::midpoint`)

#### Quality
- `cargo fmt --check`: PASS
- `cargo clippy --workspace -- -D warnings`: PASS
- `cargo doc --workspace --no-deps`: PASS
- `cargo test --workspace`: PASS (790 tests)
- All files < 1000 lines (largest: `bio.rs` at 422)
- Zero TODO/FIXME/HACK/STUB/MOCK in Rust source
- Zero `unwrap()` in production code
- Zero unsafe code

### V74 Deep Debt + ToadStool/barraCuda Catch-Up + Full Validation Benchmark (Mar 4, 2026)

#### Fixed
- **Clippy pedantic `let_and_return`**: `wdm.rs` map closure simplified to direct expression
- **Clippy pedantic `too_many_lines`**: `drift.rs` `wf_batch_gpu` refactored — extracted `wf_generate_prng_state` and `wf_readback_fixations` helpers
- **`eps::UNDERFLOW` dead code**: integrated into `linalg.rs` QL convergence detection against subnormal values

#### Changed
- **CI clippy pedantic enforcement**: all `cargo clippy` commands in `.github/workflows/ci.yml` now include `-W clippy::pedantic` across default, barracuda, and all-features modes
- **Tolerance deduplication**: `groundspring-validate` re-exports 7 core tolerance constants from `groundspring::tol` instead of defining local duplicates
- **`freeze_out.rs` magic numbers → named constants**: 7 L-BFGS constants (behind `#[cfg(feature = "barracuda")]`) + 3 Nelder-Mead constants (behind `#[cfg(feature = "barracuda-gpu")]`) + PRNG seed
- **`fao56/pipeline.rs` magic numbers → named constants**: `RH_MIN_FLOOR_PCT`, `RH_MAX_CEIL_PCT`, `RHMAX_FLOOR_PCT`, `WIND_SPEED_FLOOR_KMH` for Monte Carlo clamp bounds
- **`biomeos/mod.rs` magic numbers → named constants**: `DEFAULT_CONNECT_TIMEOUT_SECS`, `DEFAULT_READ_TIMEOUT_SECS`
- **`benchmark_cross_spring.rs`**: updated to ToadStool S93, barraCuda v0.3.1; added S89 budding and S90-S93 evolution timeline entries; provenance table expanded with barraCuda standalone and D-DF64 transfer
- **ABSORPTION_MANIFEST.md**: updated from V61 (32 delegations) to V74 (81 delegations) — full inventory with CPU/GPU breakdown, Tier B/C resolution
- **BARRACUDA_EVOLUTION.md**: V74 header + fresh benchmark table (28 binaries × 2 modes)
- **CROSS_SPRING_SHADER_EVOLUTION.md**: V74 benchmark results, S87–S93 + barraCuda budding section, universal precision architecture documented, cross-spring provenance for speedups

#### Quality
- `cargo fmt --check`: PASS
- `cargo clippy --workspace --all-targets -- -D warnings -W clippy::pedantic`: PASS (default + barracuda)
- `cargo doc --workspace --no-deps`: PASS
- `cargo test --workspace`: PASS (790 tests)
- `cargo test --workspace --features barracuda`: PASS
- **Validation binaries (default)**: 28/28 PASS, 21.7s total (release)
- **Validation binaries (barracuda CPU)**: 28/28 PASS, 19.6s total (release, **−10%**)
- **Cross-spring benchmark**: 23/23 PASS, 4.5s
- **barraCuda**: v0.3.1 (standalone primal, `f6895ca`)
- **toadStool**: S93 (`9319668d`)
- **Delegations**: 81 active (47 CPU + 34 GPU), unchanged

### V73 Tolerance Architecture + Epsilon Guards + Idiomatic Evolution (Mar 4, 2026)

#### Added
- **13-tier named tolerance module (`tol::`)**: `DETERMINISM` (1e-15), `STRICT` (1e-14), `EXACT` (1e-12), `ANALYTICAL` (1e-10), `INTEGRATION` (1e-8), `CDF_APPROX` (1e-6), `ROUNDTRIP` (1e-5), `RECONSTRUCTION` (1e-4), `LITERATURE` (0.001), `DECOMPOSITION` (0.005), `STOCHASTIC` (0.01), `NORM_2PCT` (0.02), `EQUILIBRIUM` (0.1) — each with scientific justification
- **Production epsilon guard module (`eps::`)**: `SAFE_DIV` (1e-10), `SSA_FLOOR` (1e-15, behind `barracuda-gpu` feature), `UNDERFLOW` (1e-300) — replaces inline magic numbers in drift, gillespie, anderson
- `tol` module now `pub` for integration test and downstream crate access

#### Changed
- **~170 bare float tolerance literals → named `tol::` constants** across 35 library modules and 6 integration test files — every assertion now carries semantic meaning
- **3 inline epsilon guards → `eps::` constants**: `drift.rs` division guard, `gillespie.rs` SSA floor, `anderson.rs` underflow guard
- **`f64::midpoint` applied**: overflow-safe midpoint in Spearman rank tie handling (`stats/correlation.rs`)
- **18 explicit `return` statements → tail expressions**: idiomatic Rust in cfg-gated functions across `stats/agreement.rs`, `stats/metrics.rs`, `stats/distributions.rs`, `kinetics.rs`, `rarefaction.rs`, `band_structure.rs`, `fao56/pipeline.rs`, `almost_mathieu.rs`
- **`biomeos/discovery.rs` capability evolution**: `NUCLEUS_SOCKET_NAMES` → `CAPABILITY_SOCKET_NAMES` with `find_capability_socket` fallback scan

#### Removed
- `eps::SAFE_DIV_STRICT` (unused outside validate crate; validate crate has its own `EPS_SAFE_DIV_STRICT`)

#### Quality
- `cargo fmt --check`: PASS
- `cargo clippy --workspace -- -D warnings`: PASS
- `cargo doc --workspace --no-deps`: PASS
- `cargo test --workspace`: PASS (790 tests)
- `cargo llvm-cov`: 97.25% line coverage (target 90%)
- Zero bare tolerance literals in library test code (all use `tol::*`)
- Zero inline epsilon guards in library production code (all use `eps::*`)

### V72 Deep Audit + Debt Evolution + Idiomatic Maturation (Mar 3, 2026)

#### Fixed
- **Clippy failure**: `missing_const_for_fn` in `freeze_out::nelder_mead_multi_start` — extracted shared `const fn validate_config_lengths()` used by both `grid_fit_2d` and `nelder_mead_multi_start` (DRY + const-correct)
- **Silent data loss**: `unwrap_or(0.0)` / `unwrap_or("")` in GHCND and IRIS JSON parsing replaced with `let Some(...) else { continue }` — invalid records now skipped instead of injected with zeroed defaults
- **Non-deterministic iteration**: `HashMap` → `BTreeMap` for GHCND temperature maps in `validate_real_ghcnd_et0.rs` — DOY assignment now reproducible across runs
- **Provenance enforcement**: `print_provenance_header` now `expect()`s mandatory `_source`, `baseline_commit`, `baseline_date` instead of defaulting to "unknown" — malformed benchmark JSON fails loudly

#### Changed
- **Bare `unwrap()` → descriptive `expect()`**: 10 sites across `bench_cpu_vs_gpu.rs`, `three_tier_parity_gpu.rs`, `three_tier_parity_bio.rs`, `validate_drift.rs`, `validate_transport.rs`, `drift.rs`
- **Hardcoded constants → documented `mod station`**: GHCND station params (ID, lat, alt, weather defaults) in `validate_real_ghcnd_et0.rs` now live in a documented `station` module with NOAA source URLs
- **Idiomatic iterator**: `find_band_edges` in `band_structure.rs` evolved from manual stateful `for` loop to `.map().collect()` + `.windows(2).filter_map()` pattern
- **Python CI coverage enforced**: Added `pytest --cov=control --cov-fail-under=80` to CI workflow

#### Added
- **4 analytical ODE tests**: exponential decay (`e^{-t}`), simple harmonic oscillator (energy conservation), coupled rotation (`sin/cos`), logistic growth (`1/(1+9e^{-t})`) — `ode` module coverage from 2 → 6 tests
- **3 benchmark JSON `data_origin` fields**: `sensor_noise`, `precision_drift`, `vendor_parity` — all 28/28 benchmarks now have complete provenance

#### Quality
- `cargo fmt --check`: PASS
- `cargo clippy --all-targets -D warnings`: PASS (was FAIL before V72)
- `cargo doc -D warnings`: PASS
- `cargo test --workspace`: PASS (all tests)
- 28/28 validation binaries: PASS (exit 0)
- 27/27 Python experiments: PASS (1 skip: NPU hardware)
- 252/252 Python baseline integrity: PASS

### V71 barraCuda 0.3.1 Pin + Ecosystem Maturation (Mar 3, 2026)

#### Changed
- **barraCuda pin**: `b53c3de` (v0.2.1) → `f6895ca` (v0.3.1) — tarpc parity, 73 new tests, IPC E2E, debt cleanup
- **toadStool pin**: S87 (`2dc26792`) → S93 (`9319668d`) — complete untangle, DF64 transfer, sovereignty audit
- **wateringHole sync**: Pulled 16 new handoffs documenting budding, untangle, DF64 transfer, spring absorptions
- **Maturity assessment**: barraCuda now Nascent-Stable (builds in CI, full toadStool untangle, 2,965 tests, version-aligned at 0.3.1)
- **Zero breaking impact**: 0.3.1 tarpc type changes (MatmulResult, FheResult, DispatchResult) do not affect groundSpring
- **Architecture clarified**: akida-driver stays with toadStool permanently (hardware, not math); barraCuda owns precision/quantization path (fp64 → int4)
- **Handoff**: V71 budding maturation handoff with ecosystem guidance

#### Quality
- 786+ tests passing, 0 failed
- `cargo clippy --all-features -- -W clippy::pedantic -W clippy::nursery`: zero warnings
- barraCuda toadStool dependency fully removed upstream (toadstool_integration.rs deleted, npu/ops deleted)
- barraCuda version alignment issue resolved (0.3.1 consistent across Cargo.toml, CHANGELOG, spec)

### V70 barraCuda Budding — Standalone Primal (Mar 3, 2026)

#### Changed
- **barracuda dependency**: Rewired from `phase1/toadstool` to standalone `barraCuda` primal at `ecoPrimals/barraCuda/`
- **New S80-S87 primitive delegations**: StatefulPipeline, BatchedEncoder, batched_nelder_mead_gpu, device-lost resilience, spectral diagnostics
- **Handoff**: Updated wateringHole handoff for barraCuda budding from phase1/toadstool to standalone primal

---

For entries prior to V70 (Feb 25 – Mar 2, 2026), see `ecoPrimals/whitePaper/gen3/baseCamp/GROUNDSPRING_CHANGELOG_ARCHIVE.md` (fossil record in the whitePaper repo).
