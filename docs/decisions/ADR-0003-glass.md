# ADR-0003: Liquid Glass rendering strategy

Status: pending prototype. Recommended sequence: build a shell-level simulated-material baseline, then investigate a small upstream-compatible Niri/Smithay rendering extension for true refraction. Do not use continuous desktop screencopy as a substitute for compositor scene access. If required hooks cannot be upstreamed, maintain any Niri fork in a separate repository.

**Shell simulation:** simplest and low maintenance; blur/tint/highlights and possibly wallpaper-derived imagery, but cannot reliably refract live windows. Low/moderate cost depending on blur and update rate.

**Compositor-assisted effect:** best balance if Niri exposes a stable hook; compositor can sample the already composed scene around eligible shell surfaces and run a GPU pass. Medium/high implementation and upstream coordination cost. Must preserve damage, scale, output, and presentation behavior.

**Niri fork/extension:** technically plausible because Smithay has GPU renderers, texture elements, shader facilities and damage-aware elements, but this requires integration into Niri's actual frame graph and access to scene textures. High ongoing rebase/compatibility cost. Renderer APIs alone do not prove Niri exports a reusable scene texture or arbitrary post-process hook.

Damage propagation must include both the glass surface and changed content beneath its sampling footprint. Multi-output coordinates, fractional scale, transforms, color formats, synchronization and cross-GPU buffers complicate sampling. Extra passes/copies can break direct scanout, add latency/bandwidth, interfere with VRR/fullscreen optimizations, and vary on NVIDIA. Gate effects by surface/output/fullscreen policy; measure fallback paths.

Layer-shell defines surface roles and stacking, not framebuffer access. Portal/screencopy capture is permission-sensitive and may sample at a later time with copies and latency; it is unsuitable as an implicit real-time glass feed. Compositor-side sampling keeps pixels local but remains security-sensitive: constrain regions and clients, do not persist or expose captures, and honor sharing/secure-content policy.
