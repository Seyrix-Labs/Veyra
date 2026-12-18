# Veyra

Veyra is an experimental Linux desktop shell from Seyrix Labs, intended for Arch Linux, Niri, Quickshell, and Qt Quick. The repository currently contains project documentation only. No shell, rendering effect, backend, or installer is implemented.

## Goals

Explore a responsive, customizable desktop shell with measured performance, reliable recovery, and a genuine glass effect that samples the composed desktop. Reuse established Linux services where possible. Keep gaming performance, accessibility, stability, and maintainability in scope.

## Proposed architecture

The initial proposal keeps the interface in Quickshell/QML. Shell modules provide panels, launcher, notifications, settings, and widgets. Shared QML components and shaders support visual effects and motion. A small Rust backend is conditional on demonstrated need for privileged boundaries, efficient telemetry, or integration that QML cannot handle cleanly; it is not an assumed separate service. Wallpaper rendering and system integration remain separately evaluated modules. See [architecture](docs/architecture/overview.md) and the [ADRs](docs/decisions/).

## Technology

Proposed: Niri, Quickshell, Qt Quick/QML, GLSL, and Rust where justified. These are design choices, not implemented runtime dependencies. See [development environment](docs/development/environment.md).

## Status and roadmap

**Phase 0: foundation and architecture.** This repository establishes research, constraints, and provisional decisions; there is no working Veyra application. See [roadmap and acceptance criteria](docs/development/roadmap.md). Phase 1 requires a separate instruction; it does not start automatically.

## License

GPL-3.0-or-later; see [LICENSE](LICENSE). New contributions should identify third-party assets and code licenses.

Veyra is experimental and is not a replacement for a stable desktop shell. DMS remains the user's production fallback.
