# Kiln-Open Soft-Fork Strategy

This repository is maintained as **Kiln-Open**, a soft fork of `Fredasterehub/kiln`.
Direction: stay close to parent Kiln, keep our custom behavior in a fork-local overlay.

## Core Intent

1. Preserve upstream compatibility and upgrade cadence.
2. Keep "for-us" behavior close to home in fork-local layers.
3. Upstream only runtime-agnostic value.
4. Avoid deep core divergence unless unavoidable.

## Fork Shape (What Lives Where)

Upstream-aligned core (prefer no divergence):

1. Stage model and orchestration contracts.
2. Project state/plan/validation schema expectations.
3. Generic install/update/doctor lifecycle behaviors.

Fork-local overlay (our home layer):

1. Codex/hybrid runtime routing and protocol targeting.
2. Terminal-native/operator ergonomics.
3. Cross-CLI adapter behavior and provider profile overlays.
4. Personalized workflow aids that are not upstream roadmap items.

## Branching Model

1. `upstream/v2` is source of truth for parent behavior.
2. `feature/codex-native-overlay` carries fork-local overlay deltas.
3. Keep commits modular and tagged by routing intent:
   - `[upstream-candidate]`
   - `[fork-only]`

## Delta Classification (Mandatory)

Every meaningful change must be classified before merge:

1. `Class A - Runtime-agnostic core improvement` -> upstream candidate.
2. `Class B - Adapter/overlay behavior` -> fork-only.
3. `Class C - Core divergence` -> fork-only by default; requires rationale + rollback note.

## Sync Workflow

```bash
git fetch upstream
git checkout feature/codex-native-overlay
git rebase upstream/v2
```

After rebase:

1. Run focused regression tests.
2. Run runtime matrix smoke checks (`claude`, `codex`, `hybrid`).
3. Verify marker insert/remove byte-preserving round-trip.
4. Push rebased branch to fork origin.

## Upstream Contribution Policy

Safe upstream targets:

1. Bugs not tied to runtime selection.
2. Test hardening and determinism.
3. Docs that are universally true across runtimes.

Keep fork-local:

1. open-runtime/hybrid behavior overlays.
2. AGENTS.md-specific protocol variants for Codex flows.
3. Cross-CLI adaptation glue and local operator conventions.

## PR Routing Rule

Before opening any PR:

1. If `Class A`, open/prepare upstream PR to `Fredasterehub/kiln`.
2. If `Class B/C`, merge in `sampurnamo/kiln` only.

## Shift Plan (Implementation Waves)

Wave 1: Stability and boundaries

1. Keep overlay boundaries explicit in docs and commit labels.
2. Ensure all runtime-specific behavior is routed through adapter/config layers.
3. Eliminate accidental core edits for fork-only concerns.

Wave 2: Terminal-native, cross-CLI adaptation

1. Standardize command and path handling for Claude/Codex/hybrid.
2. Keep platform-specific handling in adapters, not orchestration core.
3. Add compatibility checks for shell/OS/runtime combinations.

Wave 3: Upgrade resilience

1. Add a repeatable upstream sync checklist.
2. Maintain a simple delta manifest for non-trivial fork-only changes.
3. Keep rollback notes for any Class C change.


