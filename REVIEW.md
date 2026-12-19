<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/TAC-FUSE

## What matters

- TAC-FUSE is a local-first edge command-and-control emulator: the core product is local operator authority over drones, and detection/inference is supporting.
- A change under `src/tac_fuse/` keeps core C2 behavior independent of Intel NPU availability; `web/` owns the local operator visualization.
- Core actions write local SQLite state before any external sync attempt.
- A change to the project thesis keeps `docs/problem_statement_alignment.md` aligned with README, runbook, and UI copy.
- A change adding RTX and CPU spatial parity work keeps CPU fallback tests mandatory.
- The POV visualization works from static files with deterministic local demo data.

## Blocking

- A change that adds a test requiring Foundry, internet access, Hugging Face downloads, OpenVINO, an Intel NPU, or RTX hardware.
- A change that lets core runtime depend on Foundry API responses instead of staying behind export/upload boundaries.
- A change that imports OpenVINO outside the NPU adapter path, or gates core C2 behavior on NPU availability.
- A change that commits model assets instead of reading them from `models/` or `TAC_FUSE_SIGLIP_MODEL_DIR`.
- A behavior, interface, demo workflow, dependency, or validation change without a `CHANGELOG.md` update.

## Accepted

- Intel NPU SigLIP2 support stays optional and lazy; do not flag its absence from the core path.
- The NPU status card may mark the NPU as unverified rather than implying local C2 waits on hardware.
- Foundry integration is represented by export-ready records (`mission_events.jsonl`, `asset_states.jsonl`, `operator_tasks.jsonl`, `alerts.jsonl`, `sync_manifest.json`).

## Severity calibration

- **critical:** Data loss, a credential or private data leaking, a guard bypassed.
- **high:** A contract the repository depends on is broken.
- **medium:** A real gap that does not break the contract: a missing test, a missing co-change.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- `uv run pytest` passes on the change, with its exit code in the PR body.
- `uv run ruff check src tests` passes on the change.
- A change to the thesis lands with `docs/problem_statement_alignment.md` alongside README, runbook, and UI copy.
