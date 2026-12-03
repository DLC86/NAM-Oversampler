# Experimental A2 SIMD optimization

The pinned NAM Core revision adds AVX2/FMA and AArch64 NEON layer kernels for the existing A2 fast path (Full and Lite). It retains original model parsing, gain staging, state, head processing and fallback. Disable the experiment before process startup with NAM_DISABLE_A2_TURBO=1. See the core docs/a2_simd_experimental.md for source attribution and implementation details.

This branch is experimental and uncompiled. The shared parametric core now includes a single-network mutable A2 path, sample-accurate SIMD delta ramps, and native FiLMA2 Linear/Neural conditioning. Non-A2 HyperWaveNet remains on its generic path. No speedup is claimed without benchmarks. No oversampling or resampling changes.

The full-model numerical parity, realtime safety, and performance tests have not been executed. All changes are experimental. The existing resampling, oversampling and output-level behavior are retained.
