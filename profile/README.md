# ROOK STUDIO

Status: current · Owner: workspace · Read next: [../../docs-map.md](../../docs-map.md)

Open-source infrastructure for gaming environments. Local-first. Modular. In active development.

## Rook

[Rook](https://github.com/rookstudio/rook) is an open-source, modular, local-first gaming platform:
one application for games, mods, profiles and multiplayer, without a mandatory Rook account. Games
are startup modules, so the base launcher stays game-free and each ecosystem keeps its own behavior.

Rook started as a personal launcher experiment and grew into a platform for more people. The story
and design principles are in the
[vision](https://github.com/rookstudio/rook/blob/main/docs/vision.md).

**Status:** pre-release; no supported public release. Contracts are stabilizing. Read
[Project status](https://github.com/rookstudio/rook/blob/main/STATUS.md) and the
[support matrix](https://github.com/rookstudio/rook/blob/main/docs/support-matrix.md) before
relying on compatibility.

## Repositories

| Repository | What it is |
|---|---|
| [rook](https://github.com/rookstudio/rook) | Platform and launcher: host, kernel, CLI, desktop shell. |
| [rook-core](https://github.com/rookstudio/rook-core) | Contract and ABI core: commands, kernel carriers, vocabulary, conformance bench. |
| [rook-devkit](https://github.com/rookstudio/rook-devkit) | Module-author workflow, skills, templates and local friction log. |
| [rook-games](https://github.com/rookstudio/rook-games) | First-party compiled game modules. |
| [rook-modules](https://github.com/rookstudio/rook-modules) | Accounts, Steam, library, netplay, Discord and family data packs. |
| [rook-registry](https://github.com/rookstudio/rook-registry) | Signed discovery index for official and community registries. |
| [ReLib](https://github.com/rookstudio/ReLib) | Minecraft: Java Edition metadata, install, launch and auth library. |

## Start here

| I want to... | Go to |
|---|---|
| Build or add a module | [rook-devkit](https://github.com/rookstudio/rook-devkit) and its [onboarding guide](https://github.com/rookstudio/rook-devkit/blob/main/docs/ONBOARDING.md); use a source checkout. |
| Build the launcher | [Install guide](https://github.com/rookstudio/rook/blob/main/docs/install.md) and [architecture](https://github.com/rookstudio/rook/blob/main/docs/architecture.md). |
| Understand the project | [Project status](https://github.com/rookstudio/rook/blob/main/STATUS.md) and [vision](https://github.com/rookstudio/rook/blob/main/docs/vision.md). |

## Support

- Bugs and proposals: issues in the owning repository. Security: private reporting via the
  [security policy](https://github.com/rookstudio/rook/blob/main/SECURITY.md).
- External modules are trusted executable code, not a sandbox.
