# Changes in this copy

This repository is Cicada Park's copy of [https://github.com/ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) at `b11600` (commit `ace20f679e30`), with the fixes
below, one commit each on the branch `cicadapark/main` (tag `cp-b11600-1`). Each fix also has its own branch,
cut from the base tag `base/b11600`. The upstream licence and notice files are unchanged.

Report bugs to the upstream project, unless they are in one of these fixes.

## Fixes

- 583986323 model loader: release the mapped pages of tensors copied out of the mmap

## Modified files

| File | Why |
|---|---|
| `src/llama-mmap.h`, `src/llama-mmap.cpp` | New `llama_mmap::release_pages()`: drop the resident pages of a still-mapped range (madvise `MADV_DONTNEED`; `VirtualUnlock` on Windows). |
| `src/llama-model-loader.cpp` | `load_all_data()` releases the source pages of every tensor copied out of the mapping (repacked CPU weights, device weights), so they are not held twice. |
| `CHANGES-cicadapark.md` | This list. |
| `README.md` | One line at the top that points here. |
