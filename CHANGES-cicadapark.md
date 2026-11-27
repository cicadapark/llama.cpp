# Changes in this copy

This branch, `cicadapark/pr-24156`, is Cicada Park's copy of
[https://github.com/ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) at `b11600` (commit `ace20f679e30`,
tag `base/b11600`) with the seven commits of upstream pull request
[ggml-org/llama.cpp#24156](https://github.com/ggml-org/llama.cpp/pull/24156) at its head `10a3f96b7ef9`,
cherry-picked unchanged (`git cherry-pick -x`, each still carrying its author). The upstream licence and notice files
are unchanged.

Report bugs to the upstream project, unless they are in these changes.

## The pull request's commits

| Commit here | Upstream commit | Author | Title |
|---|---|---|---|
| 80f1283a7 | dd73e95d7cc1 | Mark Ko | model-loader : reclaim mmap source pages after CPU_REPACK by default (#24156) |
| b88a0f820 | caed30e401ee | Mark Ko | rebased and better matched to code convention |
| c38f0ce5c | abe0af83b897 | Mark Ko | address review point 3 |
| fa248a7f8 | 62a805636153 | Mark Ko | fix indent |
| fcdc0c06b | b952b9810079 | Mark Ko | fix indent2 |
| ee03bbb88 | a55f3f172e84 | Mark Ko | fix counter |
| cc89e6e46 | 10a3f96b7ef9 | Mark Ko | fix indent |

## Modified files

| File | Why |
|---|---|
| `src/llama-mmap.h`, `src/llama-mmap.cpp` | The pull request: `llama_mmap::discard_fragment()`, which drops the resident pages of a range of the mapped model file and keeps it mapped. |
| `src/llama-model-loader.h`, `src/llama-model-loader.cpp` | The pull request: once the model is loaded, the mapped source pages of every tensor copied out of the mapping (weights repacked for the CPU, weights sent to a device) are given back with `madvise(MADV_DONTNEED)` (Linux, mapped loading without mlock; elsewhere nothing changes). |
| `.github/workflows/cicadapark-build.yml` | This copy's build: the upstream release's Linux x64 CPU build (ubuntu-22.04, its options), of `base/b11600` and of this branch, each archive with its sha256. |
| `CHANGES-cicadapark.md` | This list. |
| `README.md` | One line at the top that points here. |
