# Replication Protocol (`REPLICATION.md`)

Clean-clone instructions to independently verify `CQM2` (`v5.0.0`).

## 1. Prerequisites

- **Core Web/Server/Test Verification (Linux, macOS, or Windows):**
  - Bun `1.3.14` (or `>= 1.3.0`)
  - Node.js `>= 24.0.0` (for `scripts/repo-check.mjs`)
- **Optional Native Windows Workstation Build:**
  - Windows x64, LLVM/Clang 21, MSVC Build Tools, Zig `0.17`, Rust `1.94`, Go `1.26`, CUDA 12.9 SDK (optional GPU acceleration).

## 2. Clean-Clone Verification Steps

```bash
git clone https://github.com/0thernes/CQM2.git
cd CQM2
bun install --frozen-lockfile
bun run typecheck
bun run lint
bun run test
bun run build && bun run pages
bun run smoke
node scripts/repo-check.mjs .
```

Expected results:
- `bun run typecheck`: exit `0`
- `bun run lint`: exit `0` (`version-sync (5.0.0)` and all static/security/quarantine checks pass)
- `bun run test`: `39 pass, 0 fail` across 9 test files (`3,576 expect()` calls)
- `bun run build && bun run pages`: builds production app and `site/` static bundle
- `bun run smoke`: starts local server and confirms HTTP health/API responses
- `node scripts/repo-check.mjs .`: `18 of 20 present, 0 missing or unfilled, 2 not checked` (exit `0`)

## 3. Replication Log

| Date | Replicator | Environment | Scope Verified | Result |
|---|---|---|---|---|
| 2026-11-27 | Alexander Stephen Donahue (AI-assisted audit) | Windows 11, Bun 1.3.14, Node.js | `typecheck`, `lint`, `test` (39/39, 3,576 assertions), `build`, `pages`, `smoke`, `repo-check.mjs` (18/20 local, 0 missing), 0 private-repo leaks | PASS |
