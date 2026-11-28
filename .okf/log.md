# Directory Update Log

## 2026-11-28

* **0.11.1**: the 0.11 line, as venusian/build 0.11.1 fetches it. What the SAPI copies from `php_cli.c` was re-checked against php-src 8.4.28, the build's newest 8.4, and is unchanged on Linux and macOS; CI builds 8.4.28. `tests/smoke.sh` passes on php-src 8.4.28 ZTS with the SAPI, built on macOS as CI builds it. The stub of a main-application app requires its entry script, whose shebang `CG(skip_shebang)` already skips. [Behaviour](core/behaviour.md).

## 2026-10-09

* **0.10.1**: `CG(skip_shebang)` set as the CLI sets it. Packaged Stargazer on the gaming PC printed `rocket`'s `#!/usr/bin/env php`, and its pool workers wrote it onto their protocol pipes. [Behaviour](core/behaviour.md).

* **Creation**: Venusian SAPI 0.10.0, the executable of a packaged app, replacing phpmicro in venusian/build's design. [Behaviour](core/behaviour.md) records what it reports and where it finds the phar.
