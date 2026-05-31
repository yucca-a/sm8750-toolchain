# sm8750-toolchain

Slim Samsung **clang-r510928** prebuilts for building the Galaxy S25 (sm8750)
android15-6.6 GKI kernel in CI. Distributed as a release asset:

- `clang/host/linux-x86/clang-r510928` — Clang/LLVM toolchain
- `kernel-build-tools/linux-x86` — host build libs/tools
- `gcc/linux-x86` — host gcc sysroot

The tarball root is the `TOOLCHAIN_DIR` expected by the kernel `build.sh`.
Extract with `tar -xf`. Sourced from AOSP/Samsung prebuilts (redistributable).

Used by https://github.com/yucca-a/kernel_ci_center
