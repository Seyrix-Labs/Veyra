# Engineering instructions

- Inspect the relevant code, callers, configuration, and repository state before changing anything.
- Respect the active phase; do not implement unrelated features or start a later phase without instruction.
- Prefer the smallest complete change and existing project patterns. Add dependencies only with a clear need and license review.
- Validate trust boundaries, handle errors that could lose data, and consider security and accessibility.
- Add automated checks for non-trivial logic where applicable. Keep benchmarks reproducible; never invent results.
- Keep documentation accurate. Do not claim work or validation that was not performed; report blockers and limits.
- Do not modify system packages, drivers, boot, services, compositor configuration, or production shell without explicit authorization. Never expose credentials or personal data in commits.
- Use small, logically organized commits. Do not force-push or perform destructive Git operations without approval. Do not push without explicit approval.
