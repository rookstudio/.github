# ROOK STUDIO

Open-source infrastructure for gaming environments. Local-first. Modular. In active development.

## Rook

[Rook](https://github.com/rookstudio/rook) is an open-source, modular, local-first gaming platform:
manage games, mods, profiles and multiplayer from one application, without a mandatory Rook
account. Games are startup modules, so the base launcher stays game-free and each ecosystem keeps
its own behavior.

> **Project status: active development.** Public releases exist and the tested first-party paths
> work, but the platform architecture and extension contracts are still being stabilized. Public
> APIs, module contracts and storage formats may change between releases. Read the
> [repository README](https://github.com/rookstudio/rook) and
> [known gaps](https://github.com/rookstudio/rook/blob/main/docs/known-gaps.md) before relying on a
> long-term compatibility claim.

## Repositories

| Repository | What it is |
|---|---|
| [rook](https://github.com/rookstudio/rook) | The platform and launcher: host, kernel, CLI, desktop shell and bundled platform modules. |
| [rook-core](https://github.com/rookstudio/rook-core) | Contract and SDK packages: ABI, commands, kernel carriers, vocabulary and the conformance bench. Contract mode: stabilizing. |
| [rook-games](https://github.com/rookstudio/rook-games) | First-party compiled game modules, one self-contained corner per game. |
| [rook-modules](https://github.com/rookstudio/rook-modules) | Official non-game modules: account providers, Steam, local library, netplay, Discord and the family game-pack runtime. |
| [rook-registry](https://github.com/rookstudio/rook-registry) | The signed discovery index for official and community registries. |
| [ReLib](https://github.com/rookstudio/ReLib) | A standalone Minecraft Java metadata, installation, launch, Java and authentication library. |

## Start here

| I want to... | Go to |
|---|---|
| Play | [Download Rook](https://github.com/rookstudio/rook/releases/latest) and read the [install guide](https://github.com/rookstudio/rook/blob/main/docs/install.md). |
| Understand the project | The [repository README](https://github.com/rookstudio/rook) and [known gaps](https://github.com/rookstudio/rook/blob/main/docs/known-gaps.md). |
| Build it | The [contributing guide](https://github.com/rookstudio/rook/blob/main/CONTRIBUTING.md) and the [module SDK](https://github.com/rookstudio/rook/blob/main/docs/module-sdk.md). |
| Extend it | The [module SDK](https://github.com/rookstudio/rook/blob/main/docs/module-sdk.md). External module development is experimental at this stage. |

## Support

- Bugs and feature proposals: issues in the owning repository.
- Security vulnerabilities: private reporting through the repository's security policy
  ([Rook security model](https://github.com/rookstudio/rook/blob/main/docs/security.md)).
- External modules are trusted executable code, not a sandbox. Signatures decide admission, not
  isolation.
