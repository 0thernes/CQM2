# Limitations, Threats to Validity, and Real-vs-Metaphor Boundary

## 1. Real-vs-Metaphor Boundary (`NOT SENTIENT / indicatorOnly`)

- **No Phenomenal Consciousness, Sentience, or Life:** All artificial-life creatures (`Asmodenius v42`, `Xylos v2`, `Glitchling`, and ecological populations) and all consciousness-framework metrics (`Casali PCI`, `Butlin-14`, `HOT-3`, `AST-1R`, `IIT` surrogate, `Thaler-9`, `CQM-25`) are deterministic classical numerical proxies (`indicatorOnly: true`). Nothing in `CQM2` is sentient, conscious, or biologically alive.
- **No Physical Quantum Hardware Speedup:** All quantum statevector, Hoggar-bound, QGTL, and QRNG routines run classically in TypeScript, Zig, C/C++, or Rust arithmetic on standard CPUs/GPUs.
- **Not Peer-Reviewed:** Technical documentation and self-inspection reports in `docs/` are unreviewed independent engineering artifacts developed with AI coding assistance under human direction by Alexander Stephen Donahue.

## 2. CI and Platform Scope Boundaries

- **Ubuntu CI vs Windows Native Stack:** `.github/workflows/ci.yml` executes the TypeScript/Bun stack (`typecheck`, `lint`, `test`, `build`, `pages`, `smoke`, `repo-check.mjs`) on `ubuntu-24.04`. Native Windows x64 OpenGL 3.3 / Jolt 5.5 / CUDA 12.9 / Intel NPU LevelZero / DirectML / Zig / Rust / Go builds (`bun run build:native`) are workstation-specific and not compiled or run in Ubuntu CI.
- **Self-Assessment Report Scope:** `docs/REPORT.md` is an author self-assessment graded on `2026-11-11` (`Rows` digest `3c6be787cb32516f`), not an independent third-party audit or certification.

## 3. Owner-Controlled Legal & Historical Records

- **Root `LICENSE` File:** The root `LICENSE` file (Cosmogonic License — Non-Commercial Research & Play) retains its original copyright holder line (`0thernes (0thernes LLC)`) pending explicit owner decision; all live non-LICENSE metadata (`CITATION.cff`, `package.json`, `README.md`, `.github/*`, `public/*`, `src/*`, active `docs/*`) attributes the project to `Alexander Stephen Donahue (Independent Researcher, 0thernes, Spokane, WA, USA)` because no LLC entity has been formed.
- **Dated `docs/REPORT.md` Snapshot Rows:** Five table rows in the dated `2026-11-11` self-assessment (`I-327`, `I-393`, `I-490`, `I-493`, `I-498`) are cryptographically bound into the `Rows` SHA-256 digest verified by `scripts/repo-check.mjs` and are preserved verbatim as a historical snapshot until the owner re-grades `docs/REPORT.md`.
