# ROOK STUDIO

Open-source infrastructure for gaming environments. Local-first. Modular. In active development.

## Rook

[Rook](https://github.com/rookstudio/rook) is an open-source, modular, local-first gaming platform:
one application for games, mods, profiles and multiplayer, without a mandatory Rook account. Games
are startup modules, so the base launcher stays game-free and each ecosystem keeps its own
behavior.

Rook started as a personal launcher experiment: could unrelated game ecosystems share one local
hub instead of one launcher each? The experiment worked and the project grew beyond that private
scope. The story and design principles are in the
[vision](https://github.com/rookstudio/rook/blob/main/docs/vision.md).

> **Project status: active development; no supported public release yet.** The early `1.0.0`
> artifact was withdrawn. The platform architecture and extension contracts are still being
> stabilized; public APIs, module contracts and storage formats may change. Read
> [Project status](https://github.com/rookstudio/rook/blob/main/STATUS.md) and the
> [support matrix](https://github.com/rookstudio/rook/blob/main/docs/support-matrix.md) before
> relying on a long-term compatibility claim.

## Repositories

| Repository | What it is |
|---|---|
| [rook](https://github.com/rookstudio/rook) | The platform and launcher: host, kernel, CLI, desktop shell and bundled platform modules. |
| [rook-core](https://github.com/rookstudio/rook-core) | The contract and ABI core: commands, kernel carriers, vocabulary and the conformance bench. |
| [rook-games](https://github.com/rookstudio/rook-games) | First-party compiled game modules, one self-contained corner per game. |
| [rook-modules](https://github.com/rookstudio/rook-modules) | Official non-game modules: account providers, Steam, local library, netplay, Discord and the family game-pack runtime. |
| [rook-registry](https://github.com/rookstudio/rook-registry) | The signed discovery index for official and community registries. |
| [ReLib](https://github.com/rookstudio/ReLib) | A standalone Minecraft: Java Edition metadata, installation, launch, Java-runtime and authentication library. |

## Start here

| I want to... | Go to |
|---|---|
| Build and run | [Install guide](https://github.com/rookstudio/rook/blob/main/docs/install.md); there is no supported downloadable release yet. |
| Understand the project | [Project status](https://github.com/rookstudio/rook/blob/main/STATUS.md), the [support matrix](https://github.com/rookstudio/rook/blob/main/docs/support-matrix.md) and the [vision](https://github.com/rookstudio/rook/blob/main/docs/vision.md). |
| Extend it | The [module SDK](https://github.com/rookstudio/rook/blob/main/docs/module-sdk.md). External module development is experimental at this stage. |

## Support

- Bugs and feature proposals: issues in the owning repository.
- Security vulnerabilities: private reporting through the [security policy](https://github.com/rookstudio/rook/blob/main/SECURITY.md).
- External modules are trusted executable code, not a sandbox. Signatures decide admission, not
  isolation.
