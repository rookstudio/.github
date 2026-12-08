# ROOK STUDIO

Open-source infrastructure for gaming environments. Local-first. Modular. In active development.

## Rook

[Rook](https://github.com/rookstudio/rook) is an open-source, modular, local-first gaming platform:
manage games, mods, profiles and multiplayer from one application, without a mandatory Rook
account. Games are startup modules, so the base launcher stays game-free and each ecosystem keeps
its own behavior.

> **Project status: active development.** Public releases exist and the tested first-party paths
> work, but the platform architecture and extension contracts are still being stabilized. Public
> APIs, module contracts and storage formats may change between releases. Read
> [Project status](https://github.com/rookstudio/rook/blob/main/STATUS.md) and the
> [support matrix](https://github.com/rookstudio/rook/blob/main/docs/support-matrix.md) before
> relying on a long-term compatibility claim.

## Repositories

| Repository | What it is |
|---|---|
| [rook](https://github.com/rookstudio/rook) | The platform and launcher: host, kernel, CLI, desktop shell and bundled platform modules. |
| [rook-core](https://github.com/rookstudio/rook-core) | The contract and ABI core: commands, kernel carriers, vocabulary and the conformance bench. Contract mode: stabilizing. |
| [rook-games](https://github.com/rookstudio/rook-games) | First-party compiled game modules, one self-contained corner per game. Active development; most integrations are automated-only. |
| [rook-modules](https://github.com/rookstudio/rook-modules) | Official non-game modules: account providers, Steam, local library, netplay, Discord and the family game-pack runtime. Active development. |
| [rook-registry](https://github.com/rookstudio/rook-registry) | The signed discovery index for official and community registries. |
| [ReLib](https://github.com/rookstudio/ReLib) | A standalone Minecraft: Java Edition metadata, installation, launch, Java-runtime and authentication library. |

## Start here

| I want to... | Go to |
|---|---|
| Play on Linux x86-64 | [Download Rook](https://github.com/rookstudio/rook/releases/latest) and read the [install guide](https://github.com/rookstudio/rook/blob/main/docs/install.md). Windows is experimental; macOS is unverified. |
| Understand the project | [Project status](https://github.com/rookstudio/rook/blob/main/STATUS.md), the [support matrix](https://github.com/rookstudio/rook/blob/main/docs/support-matrix.md) and the [vision](https://github.com/rookstudio/rook/blob/main/docs/vision.md). |
| Build it | [Architecture](https://github.com/rookstudio/rook/blob/main/docs/architecture.md) and the [contributing guide](https://github.com/rookstudio/rook/blob/main/CONTRIBUTING.md). |
| Extend it | The [module SDK](https://github.com/rookstudio/rook/blob/main/docs/module-sdk.md). External module development is experimental at this stage. |

## Support

- Bugs and feature proposals: issues in the owning repository.
- Security vulnerabilities: private reporting through the [security policy](https://github.com/rookstudio/rook/blob/main/SECURITY.md).
- External modules are trusted executable code, not a sandbox. Signatures decide admission, not
  isolation.
