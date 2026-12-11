# CHANGELOG.md

## Version 0.33 (2026-12-11)
### Changed
- Updated `boost` to 1.93.
- Updated `CMake` to 4.5.1.
- Updated `fmtlib` to 12.2.1.
- Updated the `libc++` GDB pretty printers to the current llvm-project `main` (includes the `std::pair` printer fix).
- Rebuilt with `llvm` 23.1.8 and Debian 13.8.

## Version 0.32 (2026-11-05)
### Changed
- Rebuilt with `llvm` 23.1.6 and Debian 13.7.
### Fixed
- Run `ldconfig` after installing boost, so the shared `libstdc++` boost libraries in `/usr/local/lib` are found at runtime (broken since 0.30).

## Version 0.31 (2026-10-27)
### Changed
- Rebuilt with `llvm` 23.1.5.
- Updated `CMake` to 4.4.5.

## Version 0.30 (2026-09-28)
Version 0.29 was deliberately skipped.
### Added
- `gcc` (latest in Debian, currently 14) alongside `llvm`.
- `spdlog`, using the external `fmt`.
### Changed
- `boost`, `fmt`, `spdlog` and `googletest` are built twice: `libstdc++` builds in `/usr/local`, `libc++` builds in `/opt/libc++`. See [README](README.md#two-c-standard-libraries).
- `CXXFLAGS=-stdlib=libc++` and `CC`/`CXX` are no longer set by default.

## Version 0.28 (2026-08-30)
### Changed
- Updated `llvm` to 23, rebuilt with 23.1.0.

## Version 0.27 (2026-08-19)
### Changed
- Updated `boost` to 1.92.

## Version 0.26 (2026-08-03)
### Changed
- Updated `boost` to 1.92-beta1.
- Updated `CMake` to 4.3.2.
- Updated `fmtlib` to 12.2.0.
- Rebuilt with `llvm` 22.1.8.

## Version 0.25 (2026-04-23)
### Changed
- Updated `boost` to 1.91.
- Updated `CMake` to 4.3.2.
- Rebuilt with `llvm` 22.1.4.

## Version 0.24 (2026-02-25)
### Changed
- Rebuilt with `llvm` 22.1.0.

## Version 0.23 (2026-02-04)
### Fixed
- Fixed LLVM repository, which still uses a SHA1 signature. That is is disallowed by Debian as of 2026-02-01. As a workaround, extended to 2026-12-31.

## Version 0.22 (2025-12-14)
### Removed
- Removed `cfssl` again, golang/stdlib flags a lot of vulnerabilities in the image.
### Changed
- Updated `boost` to 1.90.
- Removed `BOOST_PROCESS_USE_STD_FS` from build, fixed by [#516](https://github.com/boostorg/process/issues/516).
- Rebuilt and tagged v0.22 with `llvm` version 21.1.8.

## Version 0.21 (2025-10-25)
### Added
- Added `cfssl` for creating TLS keys and certificates.
- Rebuilt and tagged v0.21 with `llvm` version 21.1.5.

## Version 0.20 (2025-10-02)
### Changed
- Added GDB pretty printers for `libc++`.
- Updated `llvm` to 21.1.3.

## Version 0.19 (2025-09-26)
### Changed
- Don't install `ruby-dev`, it attracts several packages with high CVS scores and it seems to be unused.
- Updated to debian-13 `trixie`.

## Version 0.18 (2025-09-21)
### Changed
- Define `BOOST_PROCESS_USE_STD_FS` when building boost, see [Boost Process Issue \#516](https://github.com/boostorg/process/issues/516).

## Version 0.17 (2025-09-09)
### Changed
- Updated `llvm` to 21.1.0.

## Version 0.16 (2025-06-06)
### Changed
- Updated `boost` to version 1.89. When using this version, a change to your `CMakeLists.txt` may be becessary: Instead of <br> `find_package(Boost 1.88 COMPONENTS system ...)`, the `system` component must be made optional by using <br> `find_package(Boost 1.88 COMPONENTS ... OPTIONAL_COMPONENTS system ...)`.

## Version 0.15 (2025-06-06)
### Changed
- Updated `llvm` to version 20.1.7.

## Version 0.14 (2025-06-05)
### Fixed
- Remove `/googletest` after installing.
### Added
- Added `gtest-parallel`.

## Version 0.13 (2025-05-29)
### Changed
- Rebuild with latest security updates.
- Updated `boost` to 1.88 and added `boost::process`.
- Updated `CMake` to 3.31.7.

## Version 0.12 (2025-03-16)
### Changed
- Rebuild with latest security updates.
- Updated `CMake` to 3.31.6.

## Version 0.11 (2025-01-05)
### Changed
- Added `program_options` to `boost`.

## Version 0.10 (2024-12-16)
### Changed
- Updated `boost` from 1.86 to 1.87
- Updated `CMake` from 3.30.1 to 3.30.3.
- Updated `llvm` to version 19.1.6

## Version 0.9
### Changed
- Updated `CMake` from 3.30.1 to 3.30.3.
- Updated `llvm` to version 19.1.2

## Version 0.8 (2024-09-04)
### Changed
- Updated `CMake` from 3.30.1 to 3.30.3.
- Updated `boost` from 1.85.0 to 1.86.0.
- Updated `llvm` to version 18.1.8.

## Version 0.7 (2024-07-27)
### Changed
- Updated `CMake` from 3.29.2 to 3.30.1.

## Version 0.6 (2024-03-10)
### Added
- Added `tcpflow` to the set of networking utilities.
### Changed
- Updated `fmtlib` from 10.1.1 to 10.2.1.
- Updated `CMake` from 3.27.1 to 3.29.2.
- Updated `llvm` to version 18.1.0.

## Version 0.4 (2024-01-03)
### Added

- Added Google Test

## Version 0.3 (2024-01-01)
### Added

- Added CHANGELOG.md
