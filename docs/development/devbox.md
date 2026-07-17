# Development Environment

This project uses **Jetify Devbox** to provide a reproducible development environment with all required tools and dependencies.

## Prerequisites

Before using [Devbox][], ensure you have:

- **Git** installed and configured.
- **Nix** installed with flakes enabled (required by Devbox).
- **Jetify Devbox** installed.

> **Note:** Devbox builds on Nix, so Nix must be installed before installing or using Devbox.

Refer to theses installation guides:
- [Nix][Determinate-Nix-Installation]
- [Jetify Devbox][Devbox-Installation]

Once these prerequisites are installed, clone the repository and run:

```sh
devbox shell
```

Devbox will provision the development environment defined by the project's `devbox.json`.

[Devbox]: https://www.jetify.com/devbox
[Devbox-Installation]: https://www.jetify.com/docs/devbox/installing-devbox
[Determinate-Nix-Installation]: https://determinate.systems/install/