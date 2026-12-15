# BLAKE3 Upstream Provenance

- Project: BLAKE3 cryptographic hash function
- Upstream repository: https://github.com/BLAKE3-team/BLAKE3
- Tag: 1.8.7
- Commit: f3149ec5bb5449af877ba20377a11008ff499fa2
- Source path used: c/
- Files vendored:
  - blake3.c
  - blake3_dispatch.c
  - blake3_portable.c
  - blake3.h
  - blake3_impl.h
- License: CC0 1.0 Universal (see LICENSE)
- Integration note: Portable C only. SIMD (SSE2/SSE41/AVX2/AVX512/NEON) disabled via CMake compile definitions for deterministic, architecture-independent builds.
- Date vendored: 2026-12-15
- Remediation ID: LEGIONCORE-BLAKE3-REMEDIATION-001
