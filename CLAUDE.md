# GTC 2026 Flox GPU/CUDA Demos — Claude Code Operational Guide

## Project Overview

Demo materials for the Flox booth at NVIDIA GTC 2026. Three demos
show how Flox eliminates GPU/CUDA environment pain by declaring
toolkit, compiler, runtime, and libraries in a TOML manifest.

**Core thesis**: The NVIDIA driver is a host kernel module.
Everything above it is managed declaratively by Flox.

## Repository Layout

```
intro-to-flox/          # Demo 1: Flox basics (no GPU)
cuda-cpp-cmake/         # Demo 2: CUDA C++ with pinned gcc13 (CUDA 12.4)
  src/gpu_gemm.cu       #   Tiled SGEMM benchmark kernel
  src/CMakeLists.txt    #   CMake build config
  .flox/env/manifest.toml
multi-gpu-workflow/     # Demo 3: PyTorch on any GPU (CUDA 12.8)
  test_gpu.py           #   GPU diagnostics + LLM inference
  .flox/env/manifest.toml
scripts/                # Operational scripts for Claude Code runtime
.claude/                # Claude Code hooks, commands, settings
```

## Working with This Repo

### Flox Environments

Each demo has an independent `.flox/` environment. **Never mix them.**

- `cd cuda-cpp-cmake && flox activate` — gets gcc13 + CUDA 12.4 nvcc
- `cd multi-gpu-workflow && flox activate` — gets Python 3.12 + CUDA 12.8

Both can run simultaneously on the same host (dual CUDA demo).

### Editing Guidelines

- **`.cu` files**: After editing `gpu_gemm.cu`, the project must be
  rebuilt via `flox activate` or manually with cmake in the build dir.
- **`manifest.toml`**: Changes require `flox activate` to take effect.
  Test with `flox activate -- echo ok` for a quick validation.
- **`test_gpu.py`**: Run modes: `--quick`, `--bench`, `--infer`.
  Default mode prints full environment report.
- **READMEs**: Hard-wrapped at 80 characters. Preserve this convention.

### Key Conventions

- Commit messages are imperative, descriptive, no prefix tags.
- No `LD_LIBRARY_PATH` overrides — Flox handles library resolution.
- No `outputs = "all"` in manifests — causes CUDA stub linking issues.
- GPU detection uses nvidia-smi with lspci fallback, never assume GPU.
- PyTorch wheel variant derived from nvcc version, not hardcoded.

## Operational Commands (Claude Code Slash Commands)

- `/gpu-check` — Run GPU hardware diagnostics and environment validation
- `/demo-validate` — Validate all demo environments and manifests
- `/run-benchmark` — Execute CUDA benchmarks and report results
- `/env-drift` — Detect environment drift between manifests and runtime

## Claude Code Hooks

- **SessionStart**: Auto-detects GPU hardware, validates Flox installation,
  reports environment readiness.
- **PostToolUse (Edit)**: When `.cu` or `manifest.toml` files are edited,
  emits rebuild/reactivation reminders.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `nvcc: unsupported GNU version` | gcc too new | Ensure manifest pins gcc13 |
| PyTorch says CUDA unavailable | Wrong wheel variant | Check `nvidia-smi` works, reactivate |
| `libstdc++` mismatch | System vs Flox gcc | Never mix system and Flox compilers |
| Build cache stale | Source newer than binary | Delete `$FLOX_ENV_CACHE/build` |
| venv has wrong PyTorch | GPU changed | Delete `$FLOX_ENV_CACHE/venv` |
