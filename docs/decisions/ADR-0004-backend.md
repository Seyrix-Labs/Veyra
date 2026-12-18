# ADR-0004: Backend architecture

Status: proposed. Start without a separate Rust daemon. Use QML and existing compositor/service APIs for UI and integration; add a small Rust component only after profiling or capability/security boundaries demonstrate a need. This avoids process, IPC, startup, packaging, and failure complexity. If introduced, define a narrow typed IPC and run unprivileged.
