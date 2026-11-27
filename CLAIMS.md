# Claims Ledger (`CLAIMS.md`)

Every substantive technical claim for `CQM2` (`v5.0.0`) is scoped below with its epistemic tier, executable verification command, evidence artifact, and explicit refutation criterion.

## Epistemic Tiers

- **`program-audited`:** Verified deterministically by TypeScript typechecking, static linting, automated Bun unit/integration tests, production & GitHub Pages bundle builds, HTTP smoke tests, and `scripts/repo-check.mjs` on the current commit.
- **`indicator-only`:** Computational proxies for artificial-life, cognitive, or neuroplasticity metrics (`indicatorOnly: true`); explicitly **not** evidence of sentience, consciousness, biological life, or physical quantum computation.
- **`hardware-local`:** Native Windows x64 (`CQM2.exe`, CUDA/NPU/iGPU/Zig/Rust/Go) capabilities requiring local Windows toolchains and workstation hardware beyond Ubuntu CI.

## Scoped Claims

| ID | Epistemic Tier | Scoped Claim | Verification Command | Artifact | What Would Prove Us Wrong |
|---|---|---|---|---|---|
| C01 | `program-audited` | Strict TypeScript typechecking (`tsc --noEmit`) and static hygiene/security/OpenAPI/version-sync/OBLITERATUS-quarantine linting pass with 0 errors. | `bun run typecheck && bun run lint` | `tsconfig.json`, `scripts/lint.ts`, `docs/openapi.json`, `src/tsotchke/corpus.ts` | Any TypeScript error, secret pattern match, version desync, CSP inline-style violation, or missing `OBLITERATUS` quarantine guard. |
| C02 | `program-audited` | The automated test suite (9 test files, 39 tests, 3,576 assertions) passes with 0 failures, verifying deterministic PRNG substream isolation, First-Law metabolic conservation (`< 1e-12`), quantum state norm invariants, SQLite 3NF migrations, exporters, and API security rules. | `bun run test` | `tests/*.test.ts`, `docs/badges/coverage.json` | Any failing test assertion, conservation residual `>= 1e-12`, or PRNG cross-stream perturbation. |
| C03 | `program-audited` | Production bundle, GitHub Pages static bundle (`site/`), local server HTTP smoke test, and 20-point repository hygiene audit pass cleanly. | `bun run build && bun run pages && bun run smoke && node scripts/repo-check.mjs .` | `scripts/build.ts`, `scripts/build-pages.ts`, `scripts/smoke.ts`, `scripts/repo-check.mjs` | Any build/bundle failure, smoke test HTTP error, missing doc index entry, or `repo-check.mjs` failure. |
| C04 | `indicator-only` | Every cognitive, neuroplasticity, and consciousness-indicator metric (`PCI`, `Butlin-14`, `HOT-3`, `AST`, `Thaler-9`, `CQM-25`) is a deterministic classical simulation proxy (`indicatorOnly: true`) with zero claim of phenomenal sentience or biological life. | Inspect `AGENTS.md`, `LIMITATIONS.md`, `src/brains/` | `AGENTS.md`, `LIMITATIONS.md`, `src/brains/asmodenius.ts`, `src/brains/xylos.ts` | Any claim asserting phenomenal consciousness, subjective experience, or physical quantum hardware speedup. |
| C05 | `hardware-local` | Native Windows `CQM2.exe` OpenGL 3.3 / Jolt 5.5 / CUDA / NPU / iGPU / Zig / Rust / Go acceleration paths require Windows x64 native toolchains and specific GPU/NPU drivers and are not executed on Ubuntu GitHub Actions runners. | `bun run build:native` (Windows x64 host with CUDA/LLVM/Zig/Rust/Go toolchains) | `native/`, `zig/`, `rust/`, `go/`, `scripts/build-native.ts` | Native build or parity test failure on a configured Windows x64 host. |
