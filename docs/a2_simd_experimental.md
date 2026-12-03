# Experimental A2 SIMD optimization

The pinned NAM Core revision adds AVX2/FMA and AArch64 NEON layer kernels for the existing A2 fast path (Full and Lite). It retains original model parsing, gain staging, state, head processing and fallback. Disable the experiment before process startup with NAM_DISABLE_A2_TURBO=1. See the core docs/a2_simd_experimental.md for source attribution and implementation details.

This branch is experimental and uncompiled. Current generic HyperWaveNet weight smoothing and FiLMA2 support are not replaced by this change. A mutable A2 fast path benefits where the host already dispatches to it, but sample-accurate SIMD weight ramps still require dedicated integration and verification. No speedup is claimed without benchmarks. No oversampling or resampling changes.
