# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [v0.4.12](https://github.com/livebook-dev/pythonx/tree/v0.4.12) (2026-12-08)

### Added

- Bump `fine` dependency to support both 0.1.x and 0.2.x ([#54](https://github.com/livebook-dev/pythonx/pull/54))

## [v0.4.11](https://github.com/livebook-dev/pythonx/tree/v0.4.11) (2026-10-24)

### Fixed

- Objects sent with `pythonx.send_tagged_object` being freed too early ([#51](https://github.com/livebook-dev/pythonx/pull/51))
- Downloading binaries when the response has large headers

## [v0.4.10](https://github.com/livebook-dev/pythonx/tree/v0.4.10) (2026-05-18)

### Added

-  Support for `:python` and `:native_tls` options in compile-time config ([#48](https://github.com/livebook-dev/pythonx/pull/48))

## [v0.4.9](https://github.com/livebook-dev/pythonx/tree/v0.4.9) (2026-03-06)

### Added

-  Added `:type`, `:value` and `:traceback` fields back to Pythonx.Error ([#47](https://github.com/livebook-dev/pythonx/pull/47))

## [v0.4.8](https://github.com/livebook-dev/pythonx/tree/v0.4.8) (2026-03-04)

### Added

- `Pythonx.install_env/0` and `Pythonx.install_paths/0` to streamline usage with FLAME ([#35](https://github.com/livebook-dev/pythonx/pull/35))
- Python API for sending messages to Elixir ([#38](https://github.com/livebook-dev/pythonx/pull/38))
- Added `:native_tls` option to `Pythonx.uv_init/2` ([#41](https://github.com/livebook-dev/pythonx/pull/41))
- Added `:python` option to `Pythonx.uv_init/2` for free-threaded Python support ([#45](https://github.com/livebook-dev/pythonx/pull/45))
- Remote evaluation via `Pythonx.remote_eval/4` and FLAME integration ([#46](https://github.com/livebook-dev/pythonx/pull/46))

### Fixed

- Global uv config affecting `Pythonx.uv_init/2` ([#34](https://github.com/livebook-dev/pythonx/pull/34))

## [v0.4.7](https://github.com/livebook-dev/pythonx/tree/v0.4.7) (2025-08-08)

### Added

- Configuration option to specify the uv version ([#30](https://github.com/livebook-dev/pythonx/pull/30))

### Changed

- Default uv version to 0.8.5 ([#30](https://github.com/livebook-dev/pythonx/pull/30))

## [v0.4.6](https://github.com/livebook-dev/pythonx/tree/v0.4.6) (2025-08-05)

### Changed

- Lowered the runtime glibc version requirement ([#29](https://github.com/livebook-dev/pythonx/pull/29))

## [v0.4.5](https://github.com/livebook-dev/pythonx/tree/v0.4.5) (2025-07-29)

### Changed

- Optimised converstion from Python bytes and strings to Elixir binaries to avoid copying ([#19](https://github.com/livebook-dev/pythonx/pull/19))

### Fixed

- Evaluation crashing when group leader is from another node ([#27](https://github.com/livebook-dev/pythonx/pull/27))

## [v0.4.4](https://github.com/livebook-dev/pythonx/tree/v0.4.4) (2025-03-07)

### Fixed

- Added missing `:extra_applications`, which caused `Pythonx.uv_init/1` to fail in certain environments

## [v0.4.3](https://github.com/livebook-dev/pythonx/tree/v0.4.3) (2025-03-06)

### Changed

- `sys.executable` to point to a Python executable inside venv, instead of global one ([#14](https://github.com/livebook-dev/pythonx/pull/14))

### Fixed

- Waiting on a child process to finish indefinitely (for example `subprocess.run`) ([#15](https://github.com/livebook-dev/pythonx/pull/15))

## [v0.4.2](https://github.com/livebook-dev/pythonx/tree/v0.4.2) (2025-02-27)

### Changed

- `~PY` sigil to not reference undefined Elixir variables ([#12](https://github.com/livebook-dev/pythonx/pull/12))

## [v0.4.1](https://github.com/livebook-dev/pythonx/tree/v0.4.1) (2025-02-25)

### Fixed

- `~PY` sigil triggering unused variable warnings ([#6](https://github.com/livebook-dev/pythonx/pull/6))
- Segmentation fault caused by using libraries depending on pybind11 ([#9](https://github.com/livebook-dev/pythonx/pull/9))

## [v0.4.0](https://github.com/livebook-dev/pythonx/tree/v0.4.0) (2025-02-21)

### Added

- Options to `Pythonx.eval/3` for customizing stdout and stderr destination ([#5](https://github.com/livebook-dev/pythonx/pull/5))

### Removed

- Removed `Pythonx.init/3` in favour of always using `Pythonx.uv_init/2` ([#4](https://github.com/livebook-dev/pythonx/pull/4))

### Fixed

- `sys.executable` to point to a Python executable, instead of the BEAM one ([#4](https://github.com/livebook-dev/pythonx/pull/4))

## [v0.3.0](https://github.com/livebook-dev/pythonx/tree/v0.3.0) (2025-02-19)

Initial release.

## Previous versions

Prior to v0.3, this package was being published and developed in [this repository](https://github.com/elixir-pythonx/pythonx).
