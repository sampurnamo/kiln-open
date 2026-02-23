# Fork Delta Manifest

Tracks non-trivial divergences from upstream for `feature/codex-native-overlay`.

Use with:

- `docs/OPEN-FORK-STRATEGY.md`
- commit labels: `[upstream-candidate]`, `[fork-only]`

## Usage Rules

1. Record every meaningful `Class B` or `Class C` change.
2. `Class A` items can be omitted if already opened upstream as PR, but preferred to track until merged.
3. Keep entries short, factual, and rollback-oriented.

## Delta Classes

- `Class A` - Runtime-agnostic core improvement (upstream candidate)
- `Class B` - Adapter/overlay behavior (fork-only)
- `Class C` - Core divergence (fork-only unless later upstreamed)

## Template

```markdown
## DELTA-XXXX
- Class: A | B | C
- Status: active | upstreamed | retired
- Introduced In: <commit sha>
- Branch: feature/codex-native-overlay
- Area: <install|doctor|markers|runtime-routing|protocol|adapter|other>
- Files:
  - <path>
  - <path>
- Summary:
  - <what changed>
- Why:
  - <reason this exists>
- Upstream Plan:
  - <PR link or "fork-only by design">
- Rebase Risk:
  - low | medium | high
- Rollback:
  - <exact revert guidance>
- Verification:
  - <tests/smokes to run>
```

## Active Deltas

## DELTA-0001
- Class: B
- Status: active
- Introduced In: `1fa7af0`
- Branch: `feature/codex-native-overlay`
- Area: `runtime-routing`
- Files:
  - `src/*` (runtime routing paths)
  - `assets/protocol-codex.md`
  - `assets/data/runtime-profiles.json`
  - `assets/data/default-config.json`
- Summary:
  - Added open-runtime/hybrid runtime overlay (`--runtime claude|codex|hybrid`).
- Why:
  - Required for fork-local Codex operator workflow.
- Upstream Plan:
  - fork-only by design (unless upstream adopts multi-runtime contract).
- Rebase Risk:
  - medium
- Rollback:
  - revert overlay routing commits and retain upstream claude-only behavior.
- Verification:
  - runtime lifecycle smoke: install -> doctor -> update -> uninstall for all runtime modes.

## DELTA-0002
- Class: A
- Status: active
- Introduced In: `e7cb76f`
- Branch: `feature/codex-native-overlay`
- Area: `markers`
- Files:
  - `src/markers.js`
- Summary:
  - Marker insertion/removal preserves original line endings and surrounding bytes.
- Why:
  - Prevent non-semantic file drift during protocol round-trip.
- Upstream Plan:
  - upstream candidate (PR/cherry-pick path).
- Rebase Risk:
  - low
- Rollback:
  - revert commit; reintroduces newline drift risk.
- Verification:
  - byte-identical round-trip checks on `CLAUDE.md` and `AGENTS.md`.

## DELTA-0003
- Class: A
- Status: active
- Introduced In: `fb3e93e`
- Branch: `feature/codex-native-overlay`
- Area: `tests`
- Files:
  - `test/install.e2e.test.js` (assertion relaxation)
- Summary:
  - Relaxed brittle data-file count assertion in install E2E.
- Why:
  - Avoid false failures from non-contractual file-count drift.
- Upstream Plan:
  - upstream candidate (PR/cherry-pick path).
- Rebase Risk:
  - low
- Rollback:
  - revert commit; restores stricter assertion.
- Verification:
  - run install E2E and ensure contract-level checks still pass.


