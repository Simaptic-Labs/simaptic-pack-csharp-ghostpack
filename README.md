# simaptic-pack-csharp-ghostpack

GhostPack C# tools (SpecterOps)

This is a Simaptic module pack. Its modules are maintained in this repository. See
[CONTRIBUTING.md](CONTRIBUTING.md).

- The module list is in [`pack/README.md`](pack/README.md).
- The pack is installed through Simaptic's module marketplace and the plugin
  registry, not by cloning this repository. See [docs/INSTALLING.md](docs/INSTALLING.md).
- The modules are for authorized security testing, red-team engagements and
  research only. See [docs/SECURITY.md](docs/SECURITY.md).

Documentation: [docs/INSTALLING.md](docs/INSTALLING.md),
[docs/SECURITY.md](docs/SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md).

## Sources and licenses

Every C# library under `pack/module_source/csharp/<lib>/` is the tree of the
upstream commit pinned in [`UPSTREAM.yaml`](UPSTREAM.yaml) (the submodule
commit Empire-Compiler v3.0.0-beta.1 pins), minus the upstream binaries listed
as `excluded`. Simaptic compiles the modules against it with
`--source-root pack/module_source/csharp`. Where upstream ships a license, the
library directory carries it verbatim; where upstream has none, a `NOTICE`
records the author and upstream URL + commit.

<!-- sources:start -->
| Source | Upstream | Commit | License |
|---|---|---|---|
| `pack/module_source/csharp/Certify` | [Simaptic-Labs/Certify](https://github.com/Simaptic-Labs/Certify) | [`8818d3b`](https://github.com/Simaptic-Labs/Certify/tree/8818d3b29d6c3356041f8f17fe289a8e2ba38eff) | BSD-3-Clause |
| `pack/module_source/csharp/Rubeus` | [GhostPack/Rubeus](https://github.com/GhostPack/Rubeus) | [`6ce9544`](https://github.com/GhostPack/Rubeus/tree/6ce95440c7ff8c6a458d6999d197cab58c66dac7) | BSD-3-Clause |
| `pack/module_source/csharp/Seatbelt` | [GhostPack/Seatbelt](https://github.com/GhostPack/Seatbelt) | [`21547d7`](https://github.com/GhostPack/Seatbelt/tree/21547d74b0059efedee05117ed2f8f01dbbd4f55) | BSD-3-Clause |
| `pack/module_source/csharp/SharpDPAPI` | [GhostPack/SharpDPAPI](https://github.com/GhostPack/SharpDPAPI) | [`ea8abe4`](https://github.com/GhostPack/SharpDPAPI/tree/ea8abe46f2cf9bd40c2c81b998676256eca705ee) | BSD-3-Clause |
| `pack/module_source/csharp/SharpDump` | [GhostPack/SharpDump](https://github.com/GhostPack/SharpDump) | [`41cfcf9`](https://github.com/GhostPack/SharpDump/tree/41cfcf9b1abed2da79a93c201cbd38fbbe31684c) | BSD-3-Clause |
| `pack/module_source/csharp/SharpUp` | [GhostPack/SharpUp](https://github.com/GhostPack/SharpUp) | [`0b3f09f`](https://github.com/GhostPack/SharpUp/tree/0b3f09fd2d6f91251e62ad3702ad309f8ed5c6df) | BSD-3-Clause |

### Reference assemblies

| Assembly | Source | License | Author |
|---|---|---|---|
| `com/Interop.CERTCLILib.dll` | upstream `Simaptic-Labs/Certify@8818d3b2:Certify/Interop.CERTCLILib.dll` | none | Will Schroeder and Lee Christensen (GhostPack) (committed in upstream) |
| `com/Interop.CERTENROLLLib.dll` | upstream `Simaptic-Labs/Certify@8818d3b2:Certify/Interop.CERTENROLLLib.dll` | none | Will Schroeder and Lee Christensen (GhostPack) (committed in upstream) |
| `nuget/BouncyCastle/1.8.9/BouncyCastle.Crypto.dll` | NuGet `BouncyCastle@1.8.9` | MIT | Legion of the Bouncy Castle |
| `nuget/CommandLineParser/2.9.1/CommandLine.dll` | NuGet `CommandLineParser@2.9.1` | MIT | gsscoder / commandlineparser contributors |
<!-- sources:end -->
