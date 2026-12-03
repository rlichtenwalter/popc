# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

No changes yet.

## [1.2.3] - 2026-12-03

### Changed

- Bump pre-commit hooks: prettier 3.9.10 → 3.10.1, markdownlint-cli2 0.24.0 → 0.24.2

### Fixed

- Accept a header with zero data rows as an empty dataset instead of rejecting it
- Cluster a single-instance input instead of exiting with no output
- Reject cluster-file labels that are signed, non-numeric or overflow instead of crashing or being misreported; sparse labels still work
- Reject input whose final row is truncated by end of file instead of reading past the dataset
- Report a final row missing its newline as unexpected end of input instead of an invalid 0xFF character

## [1.2.2] - 2026-11-20

### Changed

- Bump clang-format pre-commit hook 23.1.3 → 23.1.5
- Bump pre-commit hooks: prettier 3.9.10 → 3.10.1, markdownlint-cli2 0.24.0 → 0.24.1
- Keep changelog fragments on one line under Prettier by setting proseWrap never for changelog.d.
- Run the cmake, clang, lld and Boost CI jobs on the cpp runner label (the ci-runner-image-cpp image) instead of installing distro packages at job time.
- Stop Prettier from rewrapping changelog fragments

## [1.2.1] - 2026-11-07

### Added

- CI exercises the plain build, install and find_package() flow on CMake 3.24.0.

### Changed

- Add a `ci` CMake workflow preset; presets now need CMake 3.25.
- Bump actions/checkout to v7
- Bump pre-commit hook markdownlint-cli2 to v0.24.0
- Bump pre-commit hook mirrors-clang-format to v23
- Bump pre-commit hook pre-commit-hooks to v6
- Bump pre-commit hooks
- Install CI tools from PyPI directly; link changelog to GitHub
- Pin actions/checkout to a commit digest
- Switch the changelog to towncrier fragments

### Fixed

- Refresh the CHANGELOG version comparison links

## [1.2.0] - 2026-09-08

### Added

- Validate TOML syntax at the commit stage with the `check-toml` pre-commit hook
- A `secret-scan` CI job that scans the tree with a pinned gitleaks — the commit-stage hook scans only staged changes, so it scans nothing on a clean CI checkout

### Fixed

- The gitleaks crypt-hash rule no longer captures a group, which made `--redact` print the hash it had just caught and entropy read zero

## [1.1.0] - 2026-09-05

### Added

- Scan for hardcoded secrets with gitleaks at the commit stage

### Changed

- Markdown is now formatted by prettier and linted by markdownlint for semantics only, with CHANGELOG entries unwrapped one-per-line and other docs wrapped at 80 columns
- CHANGELOG version headers now link to their comparison ranges
- Give the README's three bare fences (two formulas and a usage block) a language
- Pin the `mixed-line-ending` pre-commit hook to `--fix=lf` so every commit normalises files to LF
- Remove retired develop branch from CI triggers and pre-commit branch guard

### Removed

- Remove the unused `.kacl.yml`: nothing invoked kacl, and its structural rules are stricter than the Keep a Changelog spec states

## [1.0.1] - 2026-05-05

### Added

- Gitea Actions workflow `.gitea/workflows/mirror-release-to-github.yml` that mirrors Gitea releases to GitHub on every `release: published` event. Closes the gap left by Gitea's push mirror, which only mirrors git refs and not release metadata. Includes a `workflow_dispatch` path with a `tag` input for manual testing/debugging against any existing Gitea release. Idempotent (skip-if-exists). Prepends `> Originally released YYYY-MM-DD.` to the GitHub body only when the original Gitea release date differs from today, so real-time mirrors are unannotated and backfill-style runs are clearly marked.
- Ignore `.env` and `.env.*` in `.gitignore` so locally-rendered environment files cannot leak into commits, while still permitting a committed `.env.example` template. Closes the `universal.gitignore_env_secrets` standards-check finding.

## [1.0.0] - 2026-05-04

### Added

- Doxygen-style API docstrings on every public class, method, and free function in `include/popc/`, matching the convention used by the sibling C++ libraries (vcp, mRMR). The `popc::detail::bitpacked_kmodes_seed` family in the internal `detail/` namespace is also documented. The CLI-internal helpers in `src/popc.cpp` (verbosity_level, message_type, log_message, parse_double, parse_verbosity, run, main) also carry Doxygen briefs.
- CMake build system replacing custom Makefile (CMake 3.24+, presets for release/debug/sanitize)
- BSD 3-Clause license replacing MIT
- `.clang-format` and `.clang-tidy` configuration matching sibling library conventions
- `.pre-commit-config.yaml` with file hygiene and clang-format hooks
- Gitea Actions CI with build/test, quality, lint, and sanitize jobs
- CMake install targets with package config and pkg-config support
- CLI integration tests via CTest
- Full Catch2-based unit test suite (one test file per public header) covering cluster, dataset, popc, and the bitpacked k-modes seeder; auto-discovered via `catch_discover_tests`
- Regression test that pins popc's output on `test/data.tsv + test/clusters.list` against a captured baseline so future refactors cannot silently drift
- Expanded CLI/E2E test coverage: custom delimiter, custom multiplier/power, all eight verbosity values, missing-cluster-file path, multi-character delimiter rejection, malformed numeric arguments, malformed input data
- README expanded with algorithm summary, attribution to Peter Taraba, citations to the WCECS 2017 paper and the Springer chapter, link to the C# reference, and an explicit list of enhancements over the reference implementation

### Changed

- `popc::cluster` exposes `const_iterator begin() const` / `end() const` overloads so range-based `for` works on a const cluster
- Headers moved from `include/` to `include/popc/` subdirectory; consumers now use `#include <popc/popc.hpp>` etc.
- Drop `-march=native` from the Release build of `popc-cli`; the binary is now portable across x86-64 baselines, so a release artifact built on one machine no longer SIGILLs on a host with a lower ISA. Power users can rebuild with their preferred `-march` flag if they need maximum local performance.
- LICENSE copyright year updated to 2020-2026
- C++ standard raised from C++14 to C++20 throughout the codebase
- k-means seeding replaced with a header-only bitpacked binary k-modes implementation (`popc::detail::bitpacked_kmodes_seed`) using `std::popcount` for Hamming distance; eliminates the mlpack and Armadillo system dependencies
- `--version` now reports the actual version from the `VERSION` file (was hardcoded as `0.2 (beta)`)
- Dataset parse errors throw `std::runtime_error` instead of calling `exit(2)`; caught at the CLI boundary and translated to exit code 2

### Fixed

- `-v info` no longer collides with `-v warning` (was matching `"1"` instead of `"2"`); `-v debug` now correctly maps to verbosity 3 (was matching `"2"`)
- Invalid `-m`/`-p` values now exit non-zero instead of printing a warning and continuing with garbage values
- Read loop no longer reassigns the dataset on every stream iteration
- Sanitize preset now runs ASan with `detect_leaks=1`; first-party-only build no longer needs to suppress leaks from uninstrumented system libraries
- Empty input (zero-instance dataset) no longer dereferences `end()` of an empty assignment vector; CLI exits cleanly with no output
- Reformat the test_*.cpp files with the project's pinned clang-format v22.1.2; they predated the pre-commit hook install and had drifted slightly from the canonical formatting, which was caught by the CI quality job's `pre-commit run --all-files` step on the first pipeline execution
- Replace the C-style index loop in `test_cluster.cpp` with a range-based `for` over `std::as_const(c)`, and `std::max_element(begin, end)` with `std::ranges::max_element(range)` in `test_popc.cpp` — both flagged by the CI lint job's clang-tidy `modernize-*` checks (which run only against source TUs, not headers, so they were not caught by the pre-commit hooks)
- Dataset stream parser now reports the correct line number on malformed input. `instance_num` was declared in the body loop but never incremented, so every error message used to claim "line 2" regardless of which row was actually offending. Also added the missing `+ 2` adjustment on the "invalid character at separator position" error site
- Bitpacked k-modes majority-vote test rewritten as `count > size - count` (mathematically equivalent to `2 * count > size` but overflow-free on 32-bit `size_t` for cluster sizes above ~2 billion)
- `dataset::operator<<` casts `std::vector<bool>` proxy reference values through `int` before stream insertion, so output remains correct if the storage type is ever changed

## [0.5.0] - 2020-12-07

### Added

- Initial release with POPC binary feature clustering algorithm implementation
- Header-only library (`popc.hpp`, `cluster.hpp`, `dataset.hpp`)
- Command-line interface supporting file and stdin input, pre-computed k-means cluster seeding, configurable multiplier and power parameters, and verbosity control

[Unreleased]: https://github.com/rlichtenwalter/popc/compare/v1.2.3...main
[1.2.3]: https://github.com/rlichtenwalter/popc/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/rlichtenwalter/popc/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/rlichtenwalter/popc/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/rlichtenwalter/popc/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/rlichtenwalter/popc/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/rlichtenwalter/popc/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/rlichtenwalter/popc/compare/v0.5.0...v1.0.0
[0.5.0]: https://github.com/rlichtenwalter/popc/releases/tag/v0.5.0
