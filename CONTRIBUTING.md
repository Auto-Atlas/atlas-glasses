# Contributing to the Atlas glasses bridge

The software paths are unit-tested, but this code has never met physical
glasses (see the README banner) — so the single most valuable contribution
is running it on real hardware.

## What helps most right now

1. **Hardware runs.** If you own Mentra-compatible glasses (Mentra Live,
   Even Realities G1, …): follow the README quickstart and file an issue
   with what happened — logs included, pass or fail. First real-hardware
   reports are gold.
2. **Fixes with evidence.** PR with the failure you hit on hardware, the
   fix, and a green `npm test` run pasted in.

## Ground rules

- **Tests must be green:** `cd mentra-eve && npm ci && npm test` (CI runs
  exactly this on every PR). New behavior comes with a vitest case — the
  seams are thin and fakeable on purpose.
- **No silent fallbacks.** A dead server, bad token, or missing display
  must surface as a named error, never a quiet no-op.
- **No personal data or secrets in the tree** — everything host/token
  shaped comes from `.env` (see `.env.example`); CI runs a secrets scan.
- Server-side contract changes start in
  [Auto-Atlas/atlas](https://github.com/Auto-Atlas/atlas) (the
  `/v1/vision/frame` + `/narrate` endpoints).
- Security-sensitive findings go through [SECURITY.md](SECURITY.md), not
  public issues.
