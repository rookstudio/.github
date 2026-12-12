# Security policy

## Reporting a vulnerability

Do not open a public issue. Use GitHub's private vulnerability reporting
("Security" -> "Advisories" -> "Report a vulnerability") in the repository that owns the affected
code.

Include:

- the repository and commit or release;
- the command and exit code, or the smallest reproduction;
- the host line (`rl --version`) and the operating system;
- the observed result and the expected result.

Never include a private key, session token, account cookie, Steam ticket or a module archive that
contains one.

## Which repository

| Area | Repository |
|---|---|
| Launcher, host, kernel, CLI, desktop | [rook](https://github.com/rookstudio/rook) |
| Contracts, ABI, conformance | [rook-core](https://github.com/rookstudio/rook-core) |
| Official game modules | [rook-games](https://github.com/rookstudio/rook-games) |
| Official non-game modules and providers | [rook-modules](https://github.com/rookstudio/rook-modules) |
| Discovery index, signing and registry format | [rook-registry](https://github.com/rookstudio/rook-registry) |
| Skills, devkit CLI, templates and guidance | [rook-devkit](https://github.com/rookstudio/rook-devkit) |

The devkit does not ship or run a launcher. A devkit security issue is wrong guidance that makes a
user run an unsafe command, a tool that writes outside its target, or a skill that recommends
storing a secret in arguments, environment, facts or logs.
