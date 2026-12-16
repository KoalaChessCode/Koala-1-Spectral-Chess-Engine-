# Koala 1 — Spectral Chess Engine

Copyright (C) 2026 KoalaChessCode  
Copyright (c) 2017 Anders Øen Fylling

An experimental chess engine exploring alternative approaches to chess AI.

## Project

Koala 1 is developed publicly as an ongoing experiment.

The project explores:

- FFT-based representations
- Graph Attention Networks (GATv2)
- PUCT Bayes search
- Experimental chess programming techniques

The goal is not simply to reproduce existing engines, but to explore a different way of representing and evaluating chess positions.

---

## Dependencies

Koala 1 requires a C++ host compiler. The LLVM/Clang AMDGPU toolchain is optional when using the CPU backend.

### 1. Build Dependencies (Ubuntu / Linux Mint)

Install the standard development tools:

```bash
sudo apt update

sudo apt install -y \
    git \
    build-essential \
    cmake
```

For GPU builds, also install LLVM packages:

```bash
sudo apt install -y \
    llvm-17 \
    llvm-17-dev \
    clang-17 \
    clang-tools-17
    lld-17 \
    libomp-17-dev
```

**Compiler requirements:**

- GCC 12+ or Clang 15+ for host code.
- Clang 17+ for GPU kernel compilation.
- CMake 3.28 or newer.

### 2. GPU Compute Dependencies

The GPU backend uses AMDGPU OpenMP Offloading.

The GPU toolchain must provide:

- Clang with `amdgcn-amd-amdhsa` target support.
- LLVM OpenMP Offloading runtime (`libomptarget`).
- OpenMP host runtime (`libomp`).
- AMDGPU device runtime and device libraries.
- ROCr HSA Runtime.
- ROCt / AMD KFD runtime support.

The HSA runtime and AMDGPU compute components must be compatible with the installed LLVM/Clang toolchain.

**Important:** Installing standard LLVM and Clang packages does not necessarily provide AMDGPU OpenMP Offloading. A compatible GPU-enabled LLVM toolchain is required.

### 3. GPU Driver

An AMDGPU-compatible Linux kernel driver is required to execute GPU kernels.

On Ubuntu and Linux Mint, the open-source `amdgpu` kernel driver is normally provided by the Linux kernel.

Verify driver availability:

```bash
lspci -k | grep -A 3 -E 'VGA|Display'
```

For AMDGPU compute, the system must also provide access to the HSA runtime and `/dev/kfd`.

A separate proprietary graphics driver installation is not normally required when the existing kernel driver already supports the GPU.

---

## Building

### 4. Clone Repository

```bash
git clone https://github.com/KoalaChessCode/Koala-1-Spectral-Chess-Engine-.git
cd Koala-1-Spectral-Chess-Engine-
```

### 5. Configure

By default, CMake uses `KOALA_BACKEND=AUTO`: it selects GPU if the GPU toolchain probe succeeds, otherwise it falls back to CPU. Select a backend explicitly with an environment variable or CMake option:

```bash
KOALA_BACKEND=AUTO cmake -S . -B build
# or: cmake -S . -B build -DKOALA_BACKEND=GPU
# or: cmake -S . -B build -DKOALA_BACKEND=CPU
```

`GPU` requires a working GPU toolchain; specify its location and architecture if needed:

```bash
cmake -S . -B build \
    -DKOALA_BACKEND=GPU \
    -DGPU_CLANGXX=/path/to/clang++ \
    -DGPU_ARCH=gfx803
```

`GPU_ARCH` defaults to `gfx803`.

### 6. Build

Compile Koala 1:

```bash
cmake --build build --parallel
```

CMake automatically:

- Builds the FFT data generator.
- Generates the FFT binary and C++ initializer.
- Compiles AMDGPU kernels when the GPU backend is selected.
- Compiles the host application.
- Links the final executable.

### 7. Run

Start the engine:

```bash
./build/Koala1
```

**Note:** GPU builds require a compatible GPU compiler, OpenMP offloading runtime and AMDGPU device libraries.

---

## Status & Community Sandbox

Koala 1 Lite is a functional baseline: it already generates legal chess moves and completes full games without freezing.

The Lite repository is provided as an open sandbox for the community. Its core forward pass and search loop are in place, and anyone is welcome to experiment, modify, and improve the readout, search, or runtime components.


## License

Koala 1 is released under the **GNU General Public License v3.0**.

See [`LICENSE`](LICENSE) for the full license text.

## Third-Party Software

This project includes the UCI library by Anders Fylling, licensed under the MIT License.

Repository: https://github.com/andersfylling/uci

## Status

**Playable Sandbox / Experimental**

Koala 1 Lite has reached a functional gameplay stage: the engine generates legal chess moves, completes full games, and operates without freezing during gameplay.

Unlike the closed commercial runtime, Lite is provided as an open experimental sandbox. The baseline forward pass and search loop run end-to-end, while the readout and experimental components remain lightweight and open for community exploration, modification, and improvement.


## Note on Ethical Use

I designed this neural network primarily for chess-related tasks. Its architecture is flexible and could theoretically be adapted for image generation or image-to-image (img2img) transformations, so I ask anyone who uses or builds on this code to do so responsibly.

Please do not modify or use this project to create deepfakes, non-consensual content, sexually explicit (NSFW) material, or any other harmful, deceptive, or illegal material. GPLv3 grants broad legal permissions for modification and distribution, and that freedom is fully respected here. Still, I expect users to respect the original purpose of the project and the ethical boundaries I have set for it, of their own will.
