# Isolation and recovery

Run Quickshell with an explicit development config directory and per-session runtime/config paths; do not overwrite the active DMS or Niri configuration. Prefer a nested compositor session for UI iteration where the host compositor/backend supports it. A nested compositor is not equivalent to testing DRM/KMS presentation, direct scanout, VRR, or multi-GPU behavior.

Launch from a documented script that tracks only its child process and handles termination; never use broad process-name kills. Keep DMS and its configuration untouched as fallback. Test compositor patches in a VM or separate user session with a recoverable login path; do not switch the production compositor during development. Confirm restoration by terminating the development process/session and returning to the existing desktop.

Use a dedicated profile/config directory and temporary runtime directory owned by the user. Avoid setting global environment or session services. Capture tests require explicit consent and should not write frames to disk.
