# Changelog

All notable changes to `simaptic-pack-csharp-ghostpack` are documented here, in the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. Versions follow
[semver](https://semver.org): patch for a module fix, minor for a new module or
option, major for a removed or renamed module or a removed option.

## [1.0.2]

### Fixed

- `Certify` now declares its own third-party references, so it compiles self-contained
  against the current engine (which no longer bundles them). Pinned as
  NuGet references: `BouncyCastle@1.8.9` and `CommandLineParser@2.9.1`. The two CERT COM
  interop stubs (`Interop.CERTCLILib`, `Interop.CERTENROLLLib`) ship as committed DLLs
  under `pack/module_source/references/com/`, deployed via `Merge` (Roslyn refuses to
  embed their coclasses). Provenance recorded in `UPSTREAM.yaml`.
- `Certify` provenance now points at the real upstream `GhostPack/Certify`
  (was a `Simaptic-Labs/Certify` fork URL that does not resolve). The pinned
  commit `8818d3b2` and both committed CERT COM stubs are present there
  verbatim; the vendored source is unchanged.

## [1.0.1]

### Fixed

- `Sharpdump` is now marked `opsec_safe: false`, since it writes a `.bin` memory dump to disk.

## [1.0.0]

### Added

- Initial release: 6 `csharp-ghostpack` modules, split from Empire core.
  Library source ships in the pack under `pack/module_source/csharp/`
  (Certify, Rubeus, Seatbelt, SharpDPAPI, SharpDump, SharpUp), pinned to the commits Empire-Compiler
  v3.0.0-beta.1 uses, and is compiled against in CI.
