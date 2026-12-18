# ADR-0001: Compositor selection

Status: proposed. Niri is the target compositor because it is the stated primary environment and exposes compositor IPC and Wayland surfaces. This does not establish support for compositor-integrated Veyra effects. Keep shell functions portable through Wayland standards where practical; isolate Niri-specific state/action integration. Revisit if upstream interfaces or required rendering hooks prove insufficient.
