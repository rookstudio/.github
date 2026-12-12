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

> **Project status: active development. No supported public release yet.** The premature `1.0.0`
> release was withdrawn. The supported development line is a contract-3 build from the current
> source checkout. Public APIs, module contracts and storage formats may change without notice.
> Read [Project status](https://github.com/rookstudio/rook/blob/main/STATUS.md) and the
> [support matrix](https://github.com/rookstudio/rook/blob/main/docs/support-matrix.md) before
> relying on a long-term compatibility claim.

## Repositories

| Repository | What it is |
|---|---|
| [rook](https://github.com/rookstudio/rook) | The platform and launcher: host, kernel, CLI, desktop shell and bundled platform modules. |
| [rook-core](https://github.com/rookstudio/rook-core) | The contract and ABI core: commands, kernel carriers, vocabulary and the conformance bench. Contract mode: stabilizing. |
| [rook-devkit](https://github.com/rookstudio/rook-devkit) | Agent-ready development environment: skills, doctor, scaffolder, verifier, packager, registry workflow and the local friction log. Start here to build a module. |
| [rook-games](https://github.com/rookstudio/rook-games) | First-party compiled game modules, one self-contained corner per game. |
| [rook-modules](https://github.com/rookstudio/rook-modules) | Official non-game modules: account providers, Steam, local library, netplay, Discord and the family game-pack runtime. |
| [rook-registry](https://github.com/rookstudio/rook-registry) | The signed discovery index for official and community registries. |
| [ReLib](https://github.com/rookstudio/ReLib) | A standalone Minecraft: Java Edition metadata, installation, launch, Java-runtime and authentication library. |

## Start here

| I want to... | Go to |
|---|---|
| Build a module or add a game | [rook-devkit](https://github.com/rookstudio/rook-devkit) and its [onboarding guide](https://github.com/rookstudio/rook-devkit/blob/main/docs/ONBOARDING.md). Rook has no supported public release; use a source checkout. |
| Build the launcher | [Install guide](https://github.com/rookstudio/rook/blob/main/docs/install.md), [architecture](https://github.com/rookstudio/rook/blob/main/docs/architecture.md) and the [contributing guide](https://github.com/rookstudio/rook/blob/main/CONTRIBUTING.md). |
| Understand the project | [Project status](https://github.com/rookstudio/rook/blob/main/STATUS.md), the [support matrix](https://github.com/rookstudio/rook/blob/main/docs/support-matrix.md) and the [vision](https://github.com/rookstudio/rook/blob/main/docs/vision.md). |
| Extend the platform | The [module SDK](https://github.com/rookstudio/rook/blob/main/docs/module-sdk.md). External module development is experimental; Linux x86-64 is the tested host. |

## Support

- Bugs and feature proposals: issues in the owning repository.
- Devkit and module-author support: [rook-devkit issues](https://github.com/rookstudio/rook-devkit/issues).
- Missing or awkward shared seam: use the devkit friction log and the platform-friction issue template.
- Security vulnerabilities: private reporting through the repository security policy. Do not open a public issue.
- External modules are trusted executable code, not a sandbox. Signatures decide admission, not
  isolation.
