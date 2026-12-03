# Experimental A2 SIMD optimization

The pinned NAM Core revision adds AVX2/FMA and AArch64 NEON layer kernels for the existing A2 fast path (Full and Lite). It retains original model parsing, gain staging, state, head processing and fallback. Disable the experiment before process startup with NAM_DISABLE_A2_TURBO=1. See the core docs/a2_simd_experimental.md for source attribution and implementation details.

This branch is experimental and uncompiled. The shared parametric core now includes a single-network mutable A2 path, sample-accurate SIMD delta ramps, and native FiLMA2 Linear/Neural conditioning. Non-A2 HyperWaveNet remains on its generic path. No speedup is claimed without benchmarks. No oversampling or resampling changes.

The full-model numerical parity, realtime safety, and performance tests have not been executed. All changes are experimental. The existing resampling, oversampling and output-level behavior are retained.

The shared parametric core includes opt-in test_a2_simd_layer, test_film_a2_fold and test_film_a2 CMake targets. The latter uses an independent analytical signal for both conditioner types and widths, tests knob/switch encoding and sample-wise ramp partitioning. These targets have not been compiled or run.
