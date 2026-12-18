# ADR-0005: Development isolation and recovery

Status: proposed. Use an explicit Quickshell config/profile and nested compositor where feasible. Keep DMS and production Niri configuration intact. Test compositor modifications in a VM or separate session, with a documented return path. Nested sessions cannot validate physical scanout/VRR behavior; final hardware validation needs a separate acceptance stage.
