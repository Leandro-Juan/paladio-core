# Contributing to Paladio Core

`paladio-core` is the C++20 combinatorial optimization engine behind [Paladio](https://github.com/Leandro-Juan/paladio), created and maintained by **Leandro Juan**. It implements deterministic TCOPTW/TSPTW branch-and-bound routing and budget knapsack solvers, exposed to Python via `pybind11`.

## Mirroring and licensing

`cpp_core/` inside [`Leandro-Juan/paladio`](https://github.com/Leandro-Juan/paladio) is the source of truth and is automatically mirrored to [`Leandro-Juan/paladio-core`](https://github.com/Leandro-Juan/paladio-core) by `.github/workflows/sync_core.yml`.

- **License:** `cpp_core/` is licensed under **Apache-2.0** (see [LICENSE](LICENSE)). Keep this directory completely free of AGPL-only code and `backend/app/` coupling.
- **DCO 1.1:** Every commit must carry a `Signed-off-by` line (`git commit -s`), certifying the [Developer Certificate of Origin 1.1](https://developercertificate.org/). Only submit code you wrote or have the right to submit under Apache-2.0; if you use AI tools to write code, you remain responsible for understanding and explaining every line in review.
- **Conventional Commits:** Prefix commit messages with `feat:`, `fix:`, `perf:`, `refactor:`, `docs:`, `test:`, or `build:` to match the monorepo release workflow.

## Engineering invariants

1. **Deterministic output:** Identical input topologies and constraints must produce identical routes across runs and platforms.
2. **Zero heap allocations in hot loops:** The inner Branch & Bound recursion (`SearchState` in `src/engine.cpp`) must use stack-allocated fixed buffers (`std::array`, bitmasks) with no `malloc`, `new`, or `std::vector::push_back`.
3. **Warning-free and sanitizer-clean:** Code must compile with zero warnings under `-Wall -Wextra -Werror` and pass AddressSanitizer and UndefinedBehaviorSanitizer (`-fsanitize=address,undefined`, which also enables LeakSanitizer on Linux) on both GCC and Clang.
4. **Operations research soundness:** New pruning rules or bounds must be mathematically justified in comments (admissible relaxation vs. heuristic) and backed by benchmark numbers.
5. **Keep Python stubs in sync:** If you change `src/bindings.cpp`, update `src/paladio_core.pyi` (and `backend/paladio_core.pyi` in the Paladio monorepo).

## Build and test workflow

### Prerequisites

- C++20 compiler (GCC 12+, Clang 16+, or MSVC 2022+)
- CMake 3.20+ (Ninja recommended)
- Python 3.10+ (`scikit-build-core` handles extension builds; FetchContent pulls `pybind11` and `GoogleTest`)

### 1. Native C++ tests with ASan and UBSan

Disable Python bindings (`-DPALADIO_BUILD_PYTHON=OFF`) during sanitizer builds so CPython's memory pools do not trigger false positives, matching `.github/workflows/ci.yml`:

```bash
cmake -B build -S . -G Ninja \
  -DCMAKE_BUILD_TYPE=Debug \
  -DPALADIO_BUILD_TESTS=ON \
  -DPALADIO_ENABLE_SANITIZERS=ON \
  -DPALADIO_BUILD_PYTHON=OFF
cmake --build build --target paladio_tests -j"$(nproc)"
ctest --test-dir build --output-on-failure
```

### 2. Python bindings and pytest

Build and test the `paladio_core` Python extension in Release mode via `scikit-build-core` (pass `-Ccmake.define.PALADIO_ENABLE_NATIVE=ON` only for local `-march=native` builds):

```bash
pip install -e ".[test]"
pytest tests/python/ -q
```

When working inside the Paladio monorepo, verify backend integration against the compiled binary rather than the default Python mock:

```bash
(cd ../backend && MOCK_PALADIO_CORE=0 pytest tests/test_bridge.py -q)
```

## Formatting and linting

Format C++ sources using `.clang-format` (avoid globbing `tests/cpp/*.hpp` so auto-generated fixture headers such as `tests/cpp/real_pois_data.hpp` stay untouched) and check Python tests with `ruff`:

```bash
clang-format -i include/paladio/*.hpp src/*.cpp tests/cpp/*.cpp
ruff check tests/python/ && ruff format --check tests/python/
```

## Submitting contributions

1. Open an issue in [`Leandro-Juan/paladio`](https://github.com/Leandro-Juan/paladio/issues) first to discuss substantial algorithmic, constraint, or API changes.
2. Fork and branch from `main` (`feat/…`, `fix/…`, `perf/…`).
3. Ensure `ctest` (under ASan/UBSan) and `pytest` pass, sign every commit with `git commit -s`, and include benchmark numbers for solver changes in your PR description.
