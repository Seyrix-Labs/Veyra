# Proposed architecture

Status: proposal for discussion; no subsystem is implemented. Keep one Quickshell process initially unless measurements or fault isolation justify another process.

| Area | Responsibility | Boundary |
|---|---|---|
| Veyra Shell | Bar, workspaces, controls, launcher, notifications, widgets, activity indicator, settings | Quickshell/QML surfaces; delegate desktop operations to compositor and standard services |
| Veyra Glass | Glass material parameters, highlights, contrast, and effect presentation | Shell simulation first; actual underlying-scene refraction requires compositor cooperation |
| Veyra Motion | Transitions, spring motion, feedback, reduced motion | Shared QML behavior; honor user accessibility preferences |
| Veyra Atmosphere | Wallpaper selection and, if justified, procedural animation | Independent quality/pause policy; suspend under fullscreen or gaming pressure |
| Veyra Core | Configuration, profiles, telemetry, service integration | Start in-process or via existing APIs; Rust daemon only if a measured need warrants it |

Quickshell surfaces can request layer-shell roles but do not thereby gain access to other clients' buffers. Do not treat screencopy as a continuous effect API: it is a privacy-sensitive capture path with synchronization, bandwidth, and latency costs. Integrate compositor effects where the scene and renderer are owned.

Prefer Niri IPC for compositor state/actions, portal-mediated capture for user-authorized capture, PipeWire/WirePlumber for audio, NetworkManager for networking, and BlueZ for Bluetooth. Probe optional services and expose unavailable state rather than failing the shell.

Security boundary: pixels from other applications may contain private data. Any future capture must be opt-in, scoped, never persisted, and visibly indicated; compositor-internal sampling should remain within the compositor process and obey output/client policy.
