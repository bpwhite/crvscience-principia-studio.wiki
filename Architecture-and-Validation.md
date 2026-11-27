# Principia Studio — Architecture, Modules & Validation

**Version**: `1.2.0`  
**Repository**: `crvscience-principia-studio`

## Source Modules (`src/`)
- `src/cli.rs`
- `src/combinatorics_opt.rs`
- `src/digest.rs`
- `src/formal_verification.rs`
- `src/geometric_proofs.rs`
- `src/geometry_topology.rs`
- `src/gui.rs`
- `src/icon.rs`
- `src/lib.rs`
- `src/main.rs`
- `src/number_theory.rs`
- `src/numerical_pde.rs`
- `src/render3d.rs`
- `src/storage.rs`
- `src/symbolic_algebra.rs`

## Test Suites (`tests/`)
- `tests/headless_algorithm_validation.rs`
- `tests/integration_suite.rs`

## Preprints & Documentation
- Preprint PDF: `Preprints/crv-science-public-apps-network.pdf`
- Preprint PDF: `Preprints/principia-studio-computational-math.pdf`
- Doc: `docs/SCIENTIFIC_METHODS.md`
- Doc: `docs/USER_GUIDE.md`

## Standard Build & Test
```bash
cargo test --release
```
