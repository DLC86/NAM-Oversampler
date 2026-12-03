NAM On Steroids v2.3.5

- Experimental optimized A2 Full and Lite inference kernels for supported x86-64 AVX2/FMA processors and AArch64 NEON processors, inspired by nam-runtime-x86-turbo.
- Retains existing model format, shared stereo weights, oversampling and phase processing.
- CPU capability dispatch selects the original A2 kernel on unsupported CPUs. Set NAM_DISABLE_A2_TURBO=1 before launching the host to compare with the previous kernel.
- Existing explicit OpenMP Full large-block path is preserved.
- This is a 2.3.x maintenance release for static NAM models. The parametric model runtime and its HyperA2/FiLMA2 optimizations remain in the separate 3.0.0 development branch.
- Performance gains are not quantified until full-model parity and host benchmarks are completed.
