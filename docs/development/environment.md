# Development environment audit

Read-only snapshot, 2026-12-18. Details below are confirmed from this machine; they are not project requirements. Full identifying audit output is intentionally kept out of Git.

## Confirmed hardware

- x86_64, AMD Ryzen 9 5900X: 1 socket, 12 cores, 2 threads/core (24 logical CPUs).
- NVIDIA GeForce RTX 5070 Ti, 16,303 MiB reported VRAM; driver reports display active.
- 62 GiB RAM visible to Linux, 4 GiB zram swap.
- Storage: 1 TiB Kingston NVMe (Btrfs root/home), two 2 TB SATA disks (NTFS and ext4), and a 224 GiB SATA SSD (partitions include FAT and NTFS). Mounts and models omitted from public audit beyond this summary.
- Two Samsung displays: 2560x1440 at 144 Hz and 1920x1080 at 71.91 Hz. Both report VRR unsupported in current mode. Multi-monitor refresh matching is therefore per-output, not a single global rate.
- DRM nodes and hwmon interfaces exist. Exact exposed telemetry sensors/permissions were not exhaustively enumerated.

## Confirmed software and availability

- Arch Linux, kernel 7.3.6-arch1-2; NVIDIA userspace/KMD 620.85.02.
- Niri 26.04; DMS 2.2.0; Quickshell 0.3.2; Qt 6.12.1, Qt Quick 6.12.1.
- Rust/Cargo 1.100.0; GCC 16.2.1; Git 2.56.1. Git object format is SHA-256.
- `glslangValidator`, `spirv-val`, `glxinfo`, and `eglinfo` executables are present. `glslangValidator` is 16.7.0 and `spirv-val` is v2026.5. GLX reports NVIDIA GeForce RTX 5070 Ti with OpenGL 4.6; EGL reports NVIDIA EGL 1.5 for available platforms. These are active client/API queries, not proof of Niri's frame renderer. Niri loads NVIDIA EGL libraries, but its selected rendering path was not independently established. The Vulkan loader is installed; `vulkaninfo` is not.
- PipeWire and WirePlumber user services, plus NetworkManager and BlueZ system services, were active during the read-only health check. Client tools `nmcli` and `bluetoothctl` are present.
- The active Wayland session and Niri output IPC are confirmed. `wlr-randr` successfully queried both outputs through output-management; `wayland-info`/`wayland-utils` is not installed, so the full advertised global/protocol list was not enumerated. No protocol discovery tool or package was installed.

The expected hardware specification is substantially confirmed. Package database checks confirmed installed versions for the named graphical stack and toolchain, although Rust and DMS are not named as pacman packages on this host. The DMS version command confirms its executable version. Missing commands/versions are unknown, not absent. No package was installed or changed.

## Reproduction

Use read-only commands such as `uname -a`, `lscpu`, `free -h`, `lsblk`, `nvidia-smi`, `niri --version`, `niri msg outputs`, `wlr-randr`, `systemctl --user is-active pipewire.service wireplumber.service`, `systemctl is-active NetworkManager.service bluetooth.service`, `glxinfo -B`, `eglinfo`, `glslangValidator --version`, `spirv-val --version`, `dms version`, `qs --version`, `qmake6 --version`, `rustc --version`, `cargo --version`, `cc --version`, `git --version`, `pacman -Q`, `command -v`, and `pkg-config --modversion Qt6Core Qt6Quick`. Sanitize serials, usernames, mount paths, process arguments, and other identifying details before sharing output.
