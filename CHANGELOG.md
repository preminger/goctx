# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.17.72] - 2026-12-30

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.71] - 2026-12-17

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.70] - 2026-12-11

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.69] - 2026-12-08

### Changed

- Bump Go version to `1.27.4` and update module dependencies.
- Update `exhaustive` linter option `map` -> `mapliteral`.

## [0.17.68] - 2026-11-18

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.67] - 2026-11-16

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.66] - 2026-11-11

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.65] - 2026-11-10

### Fixed

- Correct target binary for Homebrew post-install hook.

## [0.17.64] - 2026-11-10

### Changed

- Bump Go version to `1.27.4` and update module dependencies.

## [0.17.63] - 2026-10-20

### Changed

- Bump Go version to `1.27.3` and update module dependencies.

## [0.17.62] - 2026-10-09

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.61] - 2026-10-06

### Changed

- Bump `stave` to `v0.17.4`.
- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.60] - 2026-09-17

### Fixed

- Handling of single-commit condition in `commitlint` functionality (in `stavefile.go`).

## [0.17.59] - 2026-09-16

### Changed

- Bump `stave` to `v0.17.2`.
- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.58] - 2026-09-16

### Added

- Added `force_token: github` to `.goreleaser.yaml`, so that it works even when multiple git hosts' tokens are set in the environment.

### Removed

- Bump `stave` to `v0.17.1`.
- Removed db-related leftovers from `stavefile.go`.

## [0.17.57] - 2026-09-15

### Changed

- Bump `stave` to `v0.17.0`.
- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.56] - 2026-09-01

### Changed

- Bump `stave` to `v0.16.20`.

## [0.17.55] - 2026-09-01

### Changed

- Bump Go version to `1.27.1` (and update dependencies).

## [0.17.54] - 2026-09-01

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.
- Run `golangci-lint` and `goreleaser` as executables (installed via the `Brewfile`) instead of `go tool`s, and adjust `go.mod`/`go.sum` accordingly.

## [0.17.53] - 2026-08-29

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.52] - 2026-08-13

### Changed

- Bump Go version to `1.26.7` (and update dependencies).

## [0.17.51] - 2026-08-13

### Changed

- Bump Go version to `1.26.6` (and update dependencies).

## [0.17.50] - 2026-08-08

### Fixed

- Handle single-commit condition in commitlint.yml workflow.

## [0.17.49] - 2026-08-08

### Changed

- Bump `stave` to `v0.16.10`.
- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.48] - 2026-08-08

### Added

- Added commitlint to pre-push checks.
- Added commitlint CI check.

### Changed

- Parallelized pre-push checks.
- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.47] - 2026-08-05

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.46] - 2026-07-21

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.45] - 2026-07-16

### Changed

- Transitioned `golangci-lint` configuration from whitelist-based to blacklist-based, and fixed newly-surfaced linting issues.
- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.44] - 2026-07-11

### Changed

- Bump Go version to `1.26.5` (and update dependencies).

## [0.17.43] - 2026-07-11

### Changed

- Test suite now produces better-styled HTML coverage output using `gocov-html`.
- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.42] - 2026-07-11

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.41] - 2026-07-01

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.40] - 2026-06-30

### Changed

- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.39] - 2026-06-08

### Fixed

- Goreleaser config for generation of completions in Homebrew release pipeline. (Broke as part of the transition in [0.17.34](#01734---2026-05-24).)

## [0.17.38] - 2026-06-08

### Changed

- Bump `stave` to `v0.14.16`.
- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.37] - 2026-06-04

### Changed

- Bump Go version to `1.26.4` (and update dependencies).

## [0.17.36] - 2026-05-25

### Changed

- Bump `stave` to `v0.14.11`.

## [0.17.35] - 2026-05-24

### Added

- Automatically "bless" `stave` (using `xattr`) on macOS to avoid quarantine shenanigans.

### Changed

- Bump `stave` to `v0.14.10`.

## [0.17.34] - 2026-05-24

### Changed

- Transition to new Goreleaser `homebrew_casks:` apparatus (after deprecation of `brews:`). This means that `stave` will now be released to Homebrew as a cask rather than a formula, and the new cask is intentionally configured to _conflict_ with the old formula.
- Bump all updatable Go dependencies to their latest versions as of this date.
- Bump `stave` to `v0.14.9`.

## [0.17.33] - 2026-05-19

### Changed

- Bump Go version to `1.26.3` (and update dependencies).

## [0.17.32] - 2026-04-23

### Changed

- Bump `stave` to `v0.14.7`.

## [0.17.31] - 2026-04-08

### Changed

- Bump Go version to `1.26.2` (and update dependencies).

## [0.17.30] - 2026-03-31

### Changed

- Bump `stave` to `v0.14.5`.

## [0.17.29] - 2026-03-31

### Changed

- Bump `stave` to `v0.14.4`.

## [0.17.28] - 2026-03-28

### Changed

- Update [CONTRIBUTING.md](./CONTRIBUTING.md) to remove outdated mention of `husky`. (Not necessary for quite some time now, given updates to `stave` that added native hooks-management capabilities.)

## [0.17.27] - 2026-03-28

### Changed

- Bump `stave` to `v0.14.3`.

## [0.17.26] - 2026-03-27

### Changed

- Bump `stave` to `v0.14.2`.

## [0.17.25] - 2026-03-24

### Changed

- Bump `stave` to `v0.13.5`.
- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.24] - 2026-03-07

### Changed

- Bump `stave` to `v0.13.2`.

## [0.17.23] - 2026-03-06

### Changed

- Bump Go version to `1.26.1` (and update dependencies).

## [0.17.22] - 2026-03-04

### Changed

- Bump `stave` to `v0.13.0`.

## [0.17.21] - 2026-02-26

### Changed

- Bump `stave` to `v0.12.0`.

## [0.17.20] - 2026-02-21

### Changed

- Bump `stave` to `v0.11.1`.

## [0.17.19] - 2026-02-19

### Changed

- Change pre-push [trufflehog](https://github.com/trufflesecurity/trufflehog) hook to only scan _changes_, rather than entire repo.
- Bump `stave` to `v0.10.10`.

## [0.17.18] - 2026-02-19

### Added

- Secrets scanning (based on [trufflehog](https://github.com/trufflesecurity/trufflehog) GitHub action) in CI.
- Wire in [trufflehog](https://github.com/trufflesecurity/trufflehog) to project's stavefile.gp

### Changed

- Bump `stave` to `v0.10.8`.
- Bump all updatable Go dependencies to their latest versions as of this date.

## [0.17.17] - 2026-01-31

### Changed

- Bump `stave` to `v0.10.5`.

## [0.17.16] - 2026-01-28

### Fixed

- Reference to root-command flags in `spf13/cobra` usage.

## [0.17.15] - 2026-01-16

### Changed

- Bump `stave` to `v0.9.10`.

## [0.17.14] - 2026-01-16

### Changed

- Bumped Go version to `1.24.12`, updated 3rd-party Go dependencies.

## [0.17.13] - 2026-01-15

### Changed

- Various tweaks to stavefile.go and stave.yaml pre-push hooks.
- Bump `stave` to `v0.9.8`.

## [0.17.12] - 2026-01-08

### Changed

- Bump `stave` to `v0.9.6`.

## [0.17.11] - 2026-01-08

### Changed

- "Double-dip" running of `golangci-lint` in stavefile.go: run once with `--fix` & without reporting exit code, then run a second time without `--fix` & report exit code as well as any output.
- Bump `stave` to `v0.9.5`.

## [0.17.10] - 2026-01-07

### Changed

- Bump `stave` to `v0.9.4`.

## [0.17.9] - 2026-01-04

### Fixed

- Package description in stavefile.go

## [0.17.8] - 2026-01-03

### Changed

- Bump `stave` to `v0.8.3`.

## [0.17.7] - 2026-01-02

### Changed

- Bump `stave` to `v0.8.1`.

## [0.17.6] - 2025-12-31

### Changed

- Bump `stave` to `v0.7.0`, and introduced newly-supported `Default` targets in stavefile namespaces.

## [0.17.5] - 2025-12-25

### Changed

- Bump `stave` to `v0.6.6`.

## [0.17.4] - 2025-12-23

### Fixed

- Use `stave check:gitStateClean` in checks.yml workflow instead of cumbersome bash code.

## [0.17.3] - 2025-12-23

### Fixed

- More smoothing-out of rough edges in new goreleaser wiring.

## [0.17.2] - 2025-12-23

### Removed

- Reference to (non-existent) `NOTICE` file in .goreleaser.yaml

## [0.17.1] - 2025-12-23

### Changed

- Adaptations to new .goreleaser.yaml re-adopted from `stave` project (`v0.6.1`).

## [0.17.0] - 2025-12-23

### Changed

- Use `stave` version `0.6.x`'s [_Keep a Changelog_](https://keepachangelog.com/en/1.1.0/)-based release notes functionality.
- Ship to Homebrew as a formula rather than a cask, and ship with completions support.

## [0.16.4] - 2025-12-22

### Added

- `prep:LinkifyChangelog` build target (alias: `lcl`).

### Changed

- Bump `stave` to `v0.5.4`.

## [0.16.3] - 2025-12-22

### Added

- `prep:LinkifyChangelog` build target (alias: `lcl`).

### Changed

- Bump `stave` to `v0.5.2`.

## [0.16.2] - 2025-12-16

### Changed

- Adapted latest stavefile.go from `stave` project (`v0.3.4`).
- Renamed `test` job in checks.yml to `checks`.
- Excluded `godot` linter from stavefile linting.
- Bump `stave` to `v0.3.4`.

### Removed

- Extra printing of errors in main.go (`ExecuteWithFang(...)` already pretty-prints error; eliminates duplicate error printing).

## [0.16.1] - 2025-12-11

### Changed

- Bump Go version to `1.25.5`.
- Bumped all updatable Go dependencies as of this date.

## [0.16.0] - 2025-12-10

### Changed

- Move from [Mage](https://magefile.org/) to [Stave](https://github.com/yaklabco/stave) as build tool.
- Change `release.yml` workflow triggering to manual-only.

## [0.15.0] - 2025-12-09

### Added

- Added `-t`/`--tags` option to the CLI to control Go build tags affecting file visibility during analysis.

## [0.14.7] - 2025-12-08

### Changed

- Changelog catch-up.

## [0.14.6] - 2025-12-08

### Changed

- Re-release of `v0.14.5` due to tagging problem.

## [0.14.5] - 2025-12-08

### Changed

- Bumped all updatable Go dependencies as of this date.

## [0.14.4] - 2025-12-08

### Changed

- Upgraded `caarlos0/svu` to `v3`, and removed deprecated `--force-patch-increment` flag from all its invocations.

## [0.14.3] - 2025-12-08

### Changed

- Drop minimum Go version to `1.24.11` (was: `1.25.4`).

## [0.14.2] - 2025-12-02

### Changed

- Modernize testing code.

## [0.14.1] - 2025-12-01

### Changed

- Inhibit pre-push `svu next --force-patch-increment` CHANGELOG.md hook in release flow.

## [0.14.0] - 2025-12-01

### Added

- Add to pre-push hook a check that output of `svu next --force-patch-increment` is represented in CHANGELOG.md

## [0.13.0] - 2025-12-01

### Added

- Treat `func TestMain(m *testing.M)` as boundary, along the same lines as `func main()`.

## [0.12.0] - 2025-12-01

### Added

- Regression tests for the fixes contained in this release (see below).

### Fixed

- When you are in a subdir _below_ where the `go.mod` is, and you run `goctx` with a TARGET argument that specifies a function in a source file in the current dir - but that function is called elsewhere in the module _outside_ of this subdir - the app now adjusts all the relevant call sites within the module, not just the ones in the current subdir.
- Both functions defined in `*_test.go` files, and callsites contained in `*_test.go` files (even in cases where no signatures of functions defined in `*_test.go` were changed), are now correctly handled.
- App now correctly distinguishes between `MyFunc()`, `xyz.MyFunc()` (where `xyz` is a package name), `a.MyFunc()` (where `a` is an object of type `TypeA`), and `b.MyFunc()` (where `b` is an object of type `TypeB`). Changes to the function signature of one of these will not affect call sites where the others are called.
- When a function `MyFunc` contains calls to two functions `MyOtherFunc1` and `MyOtherFunc2`, and a context argument has been added to both `MyOtherFunc1` and `MyOtherFunc2`, only one context argument will be added to `MyFunc`'s signature (and that single argument will be used in the calls to both `MyOtherFunc1` and `MyOtherFunc2`).

### Changed

- Structure and dir- and file-naming under `pkg/goctx/testdata/{input,golden}` has been organized & rationalized. In particular, subdirs of `pkg/goctx/testdata/input` and `pkg/goctx/testdata/golden` are now named identically to the test in which they are used.

## [0.11.4] - 2025-12-01

### Added

- CHANGELOG.md catch-up.

## [0.11.3] - 2025-11-30

### Added

- CHANGELOG.md dates correction

## [0.11.2] - 2025-11-30

### Added

- CHANGELOG.md catch-up.

## [0.11.1] - 2025-11-30

### Changed

- Update documentation to reflect move to [mage](https://magefile.org/) (contributed by [James Ainslie](https://github.com/jamesainslie)).

## [0.11.0] - 2025-11-29

### Changed

- Changed build system from make to [mage](https://magefile.org/).

## [0.10.8] - 2025-11-29

### Changed

- Some light refactoring of cmd/goctx/version.go

## [0.10.7] - 2025-11-29

### Added

- Add `goreleaser check` step to Makefile `build` target.

## [0.10.6] - 2025-11-29

### Changed

- Propagate recent documentation changes to README.md

## [0.10.5] - 2025-11-29

### Changed

- Misc. documentation improvements.

## [0.10.4] - 2025-11-28

### Fixed

- Loop re-entry & termination logic in `fs.TruePath(...)` (used for path normalization, calculating absolute paths & resolving symlinks).

## [0.10.3] - 2025-11-28

### Removed

- Removed a misleading debug log message.

## [0.10.2] - 2025-11-28

### Fixed

- When calculating absolute paths for the purposes of paths-comparison, resolve symlinks as well.

## [0.10.1] - 2025-11-28

### Changed

- Removed colorization of dashes in version-string.

## [0.10.0] - 2025-11-28

### Added

- Colorization of version string in `goctx --version`.

## [0.9.4] - 2025-11-28

### Changed

- Maximize parallelism in build & CI flows.

## [0.9.3] - 2025-11-28

### Changed

- Bumped all updatable Go dependencies as of this date.

## [0.9.2] - 2025-11-28

### CI

- Make use of caching within GitHub workflows.

## [0.9.1] - 2025-11-28

### Developer infrastructure

- Added first "wave" of debug-logging.

## [0.9.0] - 2025-11-26

### New features

- Add basic logging infrastructure, and `-v`/`--verbose` flag to enable debug-logging.

### API changes

- Refactored `internal/contextualize` -> `pkg/goctx`.

### Testing

- Fixed initialization & handling of command-line flags to be compatible with current testing approach.

## [0.8.6] - 2025-11-17

### Changed

- Bumped all updatable Go dependencies as of this date.

## [0.8.5] - 2025-11-08

### Changed

- Bumped Go version to `1.25.4`.

## [0.8.4] - 2025-11-03

### Added

- Use `gotestsum` for human-readable `go test` output.

### Changed

- Makefile target for running Go tests renamed from `test-unit` to `test-go`.
- Added `-count 1` flag to Go test command-line to circumvent test caching.

## [0.8.3] - 2025-11-03

### Fixed

- Links at the bottom of the CHANGELOG now point to the right repo.

## [0.8.2] - 2025-11-03

### Added

- Documentation comment on `ExecuteWithFang(...)` function.

## [0.8.1] - 2025-11-03

### Changed

- Change `cobra` description of app to match GitHub & Homebrew descriptions.

## [0.8.0] - 2025-11-03

### Fixed

- When no TARGET function provided on command-line, print out help.

## [0.7.0] - 2025-11-03

### Added

- Pre-push hook to ensure that PRs include a change to the CHANGELOG.

## [0.6.0] - 2025-11-03

### Added

- Use `"github.com/charmbracelet/fang"` wrapping for `"github.com/spf13/cobra"` functionality.

## [0.5.6] - 2025-11-03

### Added

- The `$(SVU_BIN)` binary in the Makefile `release` target is explicitly run with `$(REPO_ROOT)` as the working directory.

## [0.5.5] - 2025-11-03

### Changed

- Makefile targets `test`, `build`, and `release` now depend on `init` target.

## [0.5.4] - 2025-11-02

### Fixed

- Invoke `svn` from Makefile using `$(shell ... )` notation.

## [0.5.3] - 2025-11-02

### Removed

- Printing of what next git tag _would_ be in Makefile `test` target, and associated flags in `actions/checkout@v7` step in `checks` workflow.

## [0.5.2] - 2025-11-02

### Fixed

- Changelog fixes.

## [0.5.1] - 2025-11-02

### Fixed

- Swap inner & outer quotation marks in Homebrew description in .goreleaser.yaml

## [0.5.0] - 2025-11-02

### Added

- Print message about what next git tag _would_ be in Makefile `test` target.

### Fixed

- Computation of next git tag in `release` workflow.

## [0.4.6] - 2025-11-02

### Changed

- Include the term "tag" in the message about next computed tag in Makefile `release` target.

## [0.4.5] - 2025-11-02

### Fixed

- Use explicit output of `go env` to determine `svu` binary path in Makefile.

## [0.4.4] - 2025-11-02

### Added

- Output result of `svu` call to stdout before using value in `git tag` command.

## [0.4.3] - 2025-11-02

### Changed

- Update the Homebrew cask description in .goreleaser.yaml so that it matches the current description of the GitHub repo at <https://github.com/preminger/goctx/>.

## [0.4.2] - 2025-11-01

### Changed

- Original contents of `func main()` now reside in a function `func actualMain() int`, which returns a value that `main()` then feeds to `os.Exit(...)`. This allows `defer` patterns to work correctly in main function.

## [0.4.1] - 2025-11-01

### Added

- This CHANGELOG!

## [0.4.0] - 2025-10-30

[unreleased]: https://github.com/preminger/goctx/compare/v0.17.72...HEAD
[0.17.72]: https://github.com/preminger/goctx/compare/v0.17.71...v0.17.72
[0.17.71]: https://github.com/preminger/goctx/compare/v0.17.70...v0.17.71
[0.17.70]: https://github.com/preminger/goctx/compare/v0.17.69...v0.17.70
[0.17.69]: https://github.com/preminger/goctx/compare/v0.17.68...v0.17.69
[0.17.68]: https://github.com/preminger/goctx/compare/v0.17.67...v0.17.68
[0.17.67]: https://github.com/preminger/goctx/compare/v0.17.66...v0.17.67
[0.17.66]: https://github.com/preminger/goctx/compare/v0.17.65...v0.17.66
[0.17.65]: https://github.com/preminger/goctx/compare/v0.17.64...v0.17.65
[0.17.64]: https://github.com/preminger/goctx/compare/v0.17.63...v0.17.64
[0.17.63]: https://github.com/preminger/goctx/compare/v0.17.62...v0.17.63
[0.17.62]: https://github.com/preminger/goctx/compare/v0.17.61...v0.17.62
[0.17.61]: https://github.com/preminger/goctx/compare/v0.17.60...v0.17.61
[0.17.60]: https://github.com/preminger/goctx/compare/v0.17.59...v0.17.60
[0.17.59]: https://github.com/preminger/goctx/compare/v0.17.58...v0.17.59
[0.17.58]: https://github.com/preminger/goctx/compare/v0.17.57...v0.17.58
[0.17.57]: https://github.com/preminger/goctx/compare/v0.17.56...v0.17.57
[0.17.56]: https://github.com/preminger/goctx/compare/v0.17.55...v0.17.56
[0.17.55]: https://github.com/preminger/goctx/compare/v0.17.54...v0.17.55
[0.17.54]: https://github.com/preminger/goctx/compare/v0.17.53...v0.17.54
[0.17.53]: https://github.com/preminger/goctx/compare/v0.17.52...v0.17.53
[0.17.52]: https://github.com/preminger/goctx/compare/v0.17.51...v0.17.52
[0.17.51]: https://github.com/preminger/goctx/compare/v0.17.50...v0.17.51
[0.17.50]: https://github.com/preminger/goctx/compare/v0.17.49...v0.17.50
[0.17.49]: https://github.com/preminger/goctx/compare/v0.17.48...v0.17.49
[0.17.48]: https://github.com/preminger/goctx/compare/v0.17.47...v0.17.48
[0.17.47]: https://github.com/preminger/goctx/compare/v0.17.46...v0.17.47
[0.17.46]: https://github.com/preminger/goctx/compare/v0.17.45...v0.17.46
[0.17.45]: https://github.com/preminger/goctx/compare/v0.17.44...v0.17.45
[0.17.44]: https://github.com/preminger/goctx/compare/v0.17.43...v0.17.44
[0.17.43]: https://github.com/preminger/goctx/compare/v0.17.42...v0.17.43
[0.17.42]: https://github.com/preminger/goctx/compare/v0.17.41...v0.17.42
[0.17.41]: https://github.com/preminger/goctx/compare/v0.17.40...v0.17.41
[0.17.40]: https://github.com/preminger/goctx/compare/v0.17.39...v0.17.40
[0.17.39]: https://github.com/preminger/goctx/compare/v0.17.38...v0.17.39
[0.17.38]: https://github.com/preminger/goctx/compare/v0.17.37...v0.17.38
[0.17.37]: https://github.com/preminger/goctx/compare/v0.17.36...v0.17.37
[0.17.36]: https://github.com/preminger/goctx/compare/v0.17.35...v0.17.36
[0.17.35]: https://github.com/preminger/goctx/compare/v0.17.34...v0.17.35
[0.17.34]: https://github.com/preminger/goctx/compare/v0.17.33...v0.17.34
[0.17.33]: https://github.com/preminger/goctx/compare/v0.17.32...v0.17.33
[0.17.32]: https://github.com/preminger/goctx/compare/v0.17.31...v0.17.32
[0.17.31]: https://github.com/preminger/goctx/compare/v0.17.30...v0.17.31
[0.17.30]: https://github.com/preminger/goctx/compare/v0.17.29...v0.17.30
[0.17.29]: https://github.com/preminger/goctx/compare/v0.17.28...v0.17.29
[0.17.28]: https://github.com/preminger/goctx/compare/v0.17.27...v0.17.28
[0.17.27]: https://github.com/preminger/goctx/compare/v0.17.26...v0.17.27
[0.17.26]: https://github.com/preminger/goctx/compare/v0.17.25...v0.17.26
[0.17.25]: https://github.com/preminger/goctx/compare/v0.17.24...v0.17.25
[0.17.24]: https://github.com/preminger/goctx/compare/v0.17.23...v0.17.24
[0.17.23]: https://github.com/preminger/goctx/compare/v0.17.22...v0.17.23
[0.17.22]: https://github.com/preminger/goctx/compare/v0.17.21...v0.17.22
[0.17.21]: https://github.com/preminger/goctx/compare/v0.17.20...v0.17.21
[0.17.20]: https://github.com/preminger/goctx/compare/v0.17.19...v0.17.20
[0.17.19]: https://github.com/preminger/goctx/compare/v0.17.18...v0.17.19
[0.17.18]: https://github.com/preminger/goctx/compare/v0.17.17...v0.17.18
[0.17.17]: https://github.com/preminger/goctx/compare/v0.17.16...v0.17.17
[0.17.16]: https://github.com/preminger/goctx/compare/v0.17.15...v0.17.16
[0.17.15]: https://github.com/preminger/goctx/compare/v0.17.14...v0.17.15
[0.17.14]: https://github.com/preminger/goctx/compare/v0.17.13...v0.17.14
[0.17.13]: https://github.com/preminger/goctx/compare/v0.17.12...v0.17.13
[0.17.12]: https://github.com/preminger/goctx/compare/v0.17.11...v0.17.12
[0.17.11]: https://github.com/preminger/goctx/compare/v0.17.10...v0.17.11
[0.17.10]: https://github.com/preminger/goctx/compare/v0.17.9...v0.17.10
[0.17.9]: https://github.com/preminger/goctx/compare/v0.17.8...v0.17.9
[0.17.8]: https://github.com/preminger/goctx/compare/v0.17.7...v0.17.8
[0.17.7]: https://github.com/preminger/goctx/compare/v0.17.6...v0.17.7
[0.17.6]: https://github.com/preminger/goctx/compare/v0.17.5...v0.17.6
[0.17.5]: https://github.com/preminger/goctx/compare/v0.17.4...v0.17.5
[0.17.4]: https://github.com/preminger/goctx/compare/v0.17.3...v0.17.4
[0.17.3]: https://github.com/preminger/goctx/compare/v0.17.2...v0.17.3
[0.17.2]: https://github.com/preminger/goctx/compare/v0.17.1...v0.17.2
[0.17.1]: https://github.com/preminger/goctx/compare/v0.17.0...v0.17.1
[0.17.0]: https://github.com/preminger/goctx/compare/v0.16.4...v0.17.0
[0.16.4]: https://github.com/preminger/goctx/compare/v0.16.3...v0.16.4
[0.16.3]: https://github.com/preminger/goctx/compare/v0.16.2...v0.16.3
[0.16.2]: https://github.com/preminger/goctx/compare/v0.16.1...v0.16.2
[0.16.1]: https://github.com/preminger/goctx/compare/v0.16.0...v0.16.1
[0.16.0]: https://github.com/preminger/goctx/compare/v0.15.0...v0.16.0
[0.15.0]: https://github.com/preminger/goctx/compare/v0.14.7...v0.15.0
[0.14.7]: https://github.com/preminger/goctx/compare/v0.14.6...v0.14.7
[0.14.6]: https://github.com/preminger/goctx/compare/v0.14.5...v0.14.6
[0.14.5]: https://github.com/preminger/goctx/compare/v0.14.4...v0.14.5
[0.14.4]: https://github.com/preminger/goctx/compare/v0.14.3...v0.14.4
[0.14.3]: https://github.com/preminger/goctx/compare/v0.14.2...v0.14.3
[0.14.2]: https://github.com/preminger/goctx/compare/v0.14.1...v0.14.2
[0.14.1]: https://github.com/preminger/goctx/compare/v0.14.0...v0.14.1
[0.14.0]: https://github.com/preminger/goctx/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/preminger/goctx/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/preminger/goctx/compare/v0.11.4...v0.12.0
[0.11.4]: https://github.com/preminger/goctx/compare/v0.11.3...v0.11.4
[0.11.3]: https://github.com/preminger/goctx/compare/v0.11.2...v0.11.3
[0.11.2]: https://github.com/preminger/goctx/compare/v0.11.1...v0.11.2
[0.11.1]: https://github.com/preminger/goctx/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/preminger/goctx/compare/v0.10.8...v0.11.0
[0.10.8]: https://github.com/preminger/goctx/compare/v0.10.7...v0.10.8
[0.10.7]: https://github.com/preminger/goctx/compare/v0.10.6...v0.10.7
[0.10.6]: https://github.com/preminger/goctx/compare/v0.10.5...v0.10.6
[0.10.5]: https://github.com/preminger/goctx/compare/v0.10.4...v0.10.5
[0.10.4]: https://github.com/preminger/goctx/compare/v0.10.3...v0.10.4
[0.10.3]: https://github.com/preminger/goctx/compare/v0.10.2...v0.10.3
[0.10.2]: https://github.com/preminger/goctx/compare/v0.10.1...v0.10.2
[0.10.1]: https://github.com/preminger/goctx/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/preminger/goctx/compare/v0.9.4...v0.10.0
[0.9.4]: https://github.com/preminger/goctx/compare/v0.9.3...v0.9.4
[0.9.3]: https://github.com/preminger/goctx/compare/v0.9.2...v0.9.3
[0.9.2]: https://github.com/preminger/goctx/compare/v0.9.1...v0.9.2
[0.9.1]: https://github.com/preminger/goctx/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/preminger/goctx/compare/v0.8.6...v0.9.0
[0.8.6]: https://github.com/preminger/goctx/compare/v0.8.5...v0.8.6
[0.8.5]: https://github.com/preminger/goctx/compare/v0.8.4...v0.8.5
[0.8.4]: https://github.com/preminger/goctx/compare/v0.8.3...v0.8.4
[0.8.3]: https://github.com/preminger/goctx/compare/v0.8.2...v0.8.3
[0.8.2]: https://github.com/preminger/goctx/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/preminger/goctx/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/preminger/goctx/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/preminger/goctx/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/preminger/goctx/compare/v0.5.6...v0.6.0
[0.5.6]: https://github.com/preminger/goctx/compare/v0.5.5...v0.5.6
[0.5.5]: https://github.com/preminger/goctx/compare/v0.5.4...v0.5.5
[0.5.4]: https://github.com/preminger/goctx/compare/v0.5.3...v0.5.4
[0.5.3]: https://github.com/preminger/goctx/compare/v0.5.2...v0.5.3
[0.5.2]: https://github.com/preminger/goctx/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/preminger/goctx/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/preminger/goctx/compare/v0.4.6...v0.5.0
[0.4.6]: https://github.com/preminger/goctx/compare/v0.4.5...v0.4.6
[0.4.5]: https://github.com/preminger/goctx/compare/v0.4.4...v0.4.5
[0.4.4]: https://github.com/preminger/goctx/compare/v0.4.3...v0.4.4
[0.4.3]: https://github.com/preminger/goctx/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/preminger/goctx/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/preminger/goctx/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/preminger/goctx/releases/tag/v0.4.0
