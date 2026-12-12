# Support

Rook is in active development and has no supported public release. The tested development line is
a contract-3 build from the current source checkout.

## Where to ask

| Question | Where |
|---|---|
| Build or use a module; devkit commands and skills | [rook-devkit issues](https://github.com/rookstudio/rook-devkit/issues) |
| A shared platform seam is missing or awkward | [rook-devkit platform-friction template](https://github.com/rookstudio/rook-devkit/issues/new?template=platform_friction.md) |
| Launcher, host, kernel or CLI defect | [rook issues](https://github.com/rookstudio/rook/issues) |
| Contract, ABI or conformance defect | [rook-core issues](https://github.com/rookstudio/rook-core/issues) |
| Official game module | [rook-games issues](https://github.com/rookstudio/rook-games/issues) |
| Official provider or non-game module | [rook-modules issues](https://github.com/rookstudio/rook-modules/issues) |
| Registry format or signing | [rook-registry issues](https://github.com/rookstudio/rook-registry/issues) |
| Security vulnerability | Private reporting in the owning repository; see `SECURITY.md` |

## What to include

- the exact command and exit code;
- the output of `./tools/rook doctor` and `./tools/rook version` for devkit issues;
- the host line from the built `rl --version`;
- the operating system and how you run the toolchain (Git Bash, WSL or Linux);
- a minimal reproduction without tokens, account data or private paths.

The devkit never uploads `ROOK-FRICTION.md`. Review it before attaching it to an issue.
