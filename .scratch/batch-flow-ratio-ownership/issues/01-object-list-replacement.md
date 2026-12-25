# Batch Flow Ratio object-list replacement ownership

## Status

Status: ready-for-agent

## Problem Statement

When Batch Flow Ratio calibration replaces a group of separate test objects with a single assembly, the object list and model are updated through separate index-based paths. This makes the GUI update depend on exactly aligned indices and creates an ownership trap: the assembly builder currently deletes the original model objects before the GUI layer can identify those same objects by pointer. The behavior currently appears correct, but the implementation is fragile and difficult to reason about or extend.

## Solution

Make assembly replacement an explicit, identity-based workflow. The model-level builder creates an assembly while retaining its original members. The GUI object list owns the coordinated model and sidebar replacement: it validates the complete replacement up front, deletes the old member entries by identity, adds the assembly through the existing object-list add path, refreshes state once, and selects the assembly. The calibration workflow coordinates the per-filament sequence and plate-removal notifications but does not separately delete retained model members. See ADR-0004.

## User Stories

1. As a user running Batch Flow Ratio calibration, I want each filament’s test members to appear as one assembly in the object list, so that the prepared print matches the single sequential unit shown in the UI.
2. As a user running multiple filament batches, I want every assembly to replace its original members without leaving stale list entries, so that the sidebar always reflects the actual printable objects.
3. As a user with a multi-nozzle printer, I want each assembly’s nozzle-specific placement to remain intact while its sidebar representation is replaced, so that calibration continues to honor nozzle assignments.
4. As a user canceling or encountering an invalid batch setup, I want no half-replaced object-list state, so that the application remains comprehensible and recoverable.
5. As a user selecting a calibration assembly, I want selection and settings UI to behave normally after replacement, so that I can inspect and adjust the resulting object.
6. As a user changing calibration parameters, I want repeated batch generation to use one consistent replacement path, so that behavior does not vary between single- and multi-filament batches.
7. As a developer extending batch calibration, I want object-list replacement to identify objects by pointer, so that unrelated insertions and deletions cannot silently shift the target entries.
8. As a developer maintaining the assembly builder, I want model construction and GUI cleanup to have explicit ownership boundaries, so that model objects are not deleted before consumers need their identities.
9. As a developer working in the object list, I want replacement validation to complete before mutation, so that a missing mapping cannot leave a partially deleted UI.
10. As a developer adding another calibration assembly type, I want a reusable replacement operation on the object list, so that I do not duplicate index bookkeeping and notification ordering.
11. As a developer debugging calibration failures, I want a failed UI replacement to leave the model state inspectable, so that diagnostics do not have to reconstruct a rolled-back model.
12. As a maintainer of ByObject calibration behavior, I want plate notifications to observe valid pre-cleanup model indices, so that plate state and object-list changes stay synchronized.
13. As a maintainer of the custom assembly design, I want member-level configuration to continue flowing into assembly volumes, so that the existing assembly contract is unchanged.
14. As a maintainer of the custom assembly design, I want shared object settings to continue being validated before assembly creation, so that invalid batches fail at the same model-level seam.
15. As a maintainer of wxWidgets behavior, I want UI deletion to reuse the existing selection-safe deletion pattern, so that event suppression remains consistent with other list operations.
16. As a maintainer of calibration tests, I want the builder’s ownership contract to be encoded by tests, so that future changes cannot quietly delete members before GUI replacement.
17. As a translator or documentation reader, I want this internal synchronization change not to introduce new user-facing strings, so that localization scope remains minimal.
18. As a user opening the resulting project, I want the saved object model to contain only completed assemblies, so that project loading is unaffected by intermediate calibration state.
19. As a user working with large batches, I want replacement cleanup to remain deterministic, so that object ordering remains understandable and reviewable.
20. As a code reviewer, I want one canonical replacement path, so that current and future call sites cannot maintain conflicting cleanup rules.

## Implementation Decisions

- Refactor now rather than waiting for a second assembly-replacement caller.
- Change the flow-ratio assembly builder’s contract to create the assembly and retain all original members; its signature remains the same.
- Add a transactional replacement method to the GUI object list.
- The replacement method accepts the original member objects and the assembly object by identity, not integer indices, and returns the assembly's post-replacement model index.
- The replacement method performs a complete preflight before any mutation:
  - reject null members, duplicate members, and an assembly that is also a member;
  - every original member must resolve to a current object-list item;
  - the assembly must resolve to a current model index;
  - derive the assembly's post-replacement index from the number of surviving objects that precede it;
  - any invalid lookup fails the operation without deleting or adding list items.
- The replacement method canonicalizes member deletion order to descending current model index, independent of the caller's member-vector order.
- The replacement method deletes each member directly with `Model::delete_object` and removes its resolved sidebar item under event suppression. It must not call `Plater::delete_object_from_model`, preserving the calibration workflow's existing behavior of creating no per-member undo snapshots.
- The replacement method adds the assembly at its post-replacement index using the existing object-list add operation with part-plate notification and selection callbacks disabled.
- The replacement method preserves and restores the previous list-event suppression state, then performs one coordinated refresh: canvas/plater update, object-list refresh, and selection of the newly added assembly.
- The calibration workflow performs plate-removal notifications before UI replacement, preserving reverse model-index order within each assembly.
- The workflow invokes UI replacement while the original member model objects remain alive, records the returned assembly index for its `CalibrationObjectGroup`, and completes each filament's replacement before loading the next filament's source members.
- The object-list replacement method is declared publicly with the other list add/remove operations.
- The existing per-index cleanup and standalone assembly-add code in the batch flow-ratio workflow are removed in favor of the canonical replacement path.
- A post-preflight replacement failure is an internal invariant violation. It stops without rollback and returns failure without a new user-facing string; normal callers cannot reach this path after successful preflight.
- Respect ADR-0002: each flow-ratio test remains a custom `ModelObject` assembly, with member settings copied into assembly volumes and shared object settings validated before creation.
- Respect ADR-0004: the builder retains members and the object-list replacement operation owns coordinated model and sidebar state.

## Testing Decisions

- Good tests assert externally observable ownership and content, not private widget internals or exact index bookkeeping.
- Update the existing model-level `Calib` tests in `tests/libslic3r/test_calib.cpp` to assert that assembly construction retains the original members, that caller deletion works, and that repeated assembly construction preserves deterministic object ordering.
- Continue testing assembly content at the existing model seam: assembly name, member volume names, member and assembly configuration preservation, validation errors, multiple assemblies, and real calibration resources.
- Do not add a wxWidgets unit-test harness for this change; validate object-list replacement manually with Batch Flow Ratio calibration.
- Manual validation should cover single- and multi-filament batches, including the sidebar containing only assemblies after replacement and selection/settings behavior for each assembly.
- Run a targeted build or syntax check for the changed GUI and model-level code.

## Out of Scope

- Changes to shared arrangement behavior.
- Changes to the custom assembly format or configuration-copy rules described by ADR-0002.
- Changes to nozzle-aware placement policy described by ADR-0003.
- A bulk model replacement or deletion API.
- A wxWidgets object-list automated test harness.
- Model rollback or undo integration beyond the existing calibration workflow behavior.
- New user-facing strings or translations.
- Refactoring other batch calibration flows that do not use flow-ratio assemblies.

## Further Notes

- The original report claiming that cleanup deletes only `members.size() - 1` entries is an off-by-one misreading: the current loop deletes all original entries. The refactor is therefore a robustness and ownership-boundary change, not a behavioral bug fix for lost sidebar entries.
- The key risk addressed by this spec is pointer lifetime: identity-based UI cleanup must happen before the builder or workflow deletes the original model objects.
- The ownership and synchronization decision is recorded in ADR-0004.
