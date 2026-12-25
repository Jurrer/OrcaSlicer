# Batch calibration retrospective review roadmap

## Status

Status: ready-for-agent

## Problem Statement

The `batch-calibration` branch accumulated a large feature without a clear incremental development process. Most of the implementation is concentrated in two very large commits (`5f66b4a61c` and `d00444f861`), and the later fixes were made as follow-up patches rather than integrated review slices. The branch now works, but its implementation is not sufficiently reviewed, and future development does not yet define a standard path that keeps each change small, testable, and independently reviewable.

This issue does not request feature redesign. It records how to look back at the implementation, how to divide the existing branch into reviewable chunks, and how to develop future changes incrementally.

## Branch Baseline

- Feature branch: `batch-calibration`
- Merge base: `db9ef4684b` (`main` at the time of branching)
- Change surface: 29 files, 3,056 insertions, 61 deletions
- Main history shape:
  - `5f66b4a61c` — initial idea: 14 files, 1,104 insertions
  - `d00444f861` — per-filament setup and domain docs: 13 files, 1,786 insertions
  - `68796f686e` — build fix
  - `d413c4a810` — assembly replacement ownership fix
  - `9d2992f2c2` — silent flow-ratio model loading
  - The remaining commits are small cleanup, spacing, ignore rules, and issue documents.

## Retrospective Review Path

Review the current final state in the following order. Each chunk has a single review focus, a bounded file set, and a validation path. Do not review the entire branch diff at once.

### Chunk 1 — Domain contract and print-sequence decision

**Files**

- `docs/adr/0001-batch-calibration-byobject.md`
- `GLOSSARY.md`
- `src/libslic3r/Print.cpp`
- `src/libslic3r/Print.hpp`
- `src/libslic3r/GCode.cpp`
- `src/libslic3r/GCode.hpp`
- `tests/fff_print/test_gcode.cpp`

**Review focus**

- Confirm the ByObject print-sequence decision is clearly explained and matches implementation behavior.
- Review whether calibration changes in `Print` and `GCode` are isolated from non-calibration slicing.
- Check that filament-change behavior is delegated to existing G-code behavior rather than introducing batch-specific tool-change commands.
- Review test coverage for sequential filament behavior, markers, and generated G-code.

**Acceptance**

- The ADR states the chosen behavior, trade-off, and out-of-scope behavior without implementation history.
- No non-calibration print is affected when batch calibration is inactive.
- G-code tests cover the observable calibration contract, not incidental formatting.

### Chunk 2 — Calibration model and flow-ratio assembly construction

**Files**

- `docs/adr/0002-batch-flow-ratio-custom-assembly.md`
- `src/libslic3r/calib.cpp`
- `src/libslic3r/calib.hpp`
- `tests/libslic3r/test_calib.cpp`
- `tests/fff_print/test_model.cpp`

**Review focus**

- Review the custom `ModelObject` assembly construction contract: member-to-volume conversion, per-member region config preservation, shared object config validation, and deterministic naming.
- Confirm no calibration assembly silently changes unrelated `Model` behavior.
- Verify model-level tests prove assembly content and validation without coupling to GUI state.
- Check that real calibration resources are used only where the behavior depends on them.

**Acceptance**

- The assembly construction API has a clear ownership contract and stable input/output behavior.
- Invalid batches fail before partial model mutation.
- Tests cover single- and multi-assembly construction, configuration preservation, and failure cases.

### Chunk 3 — Nozzle-aware placement and single-plate arrangement

**Files**

- `docs/adr/0003-nozzle-aware-flow-ratio-placement.md`
- `src/libslic3r/calib.cpp`
- `src/libslic3r/calib.hpp`
- `src/slic3r/GUI/Plater.cpp`
- `tests/libslic3r/test_calib.cpp`
- `tests/libslic3r/test_arrange.cpp`

**Review focus**

- Review filament-to-physical-nozzle mapping, nozzle-diameter validation, and per-extruder printable-area handling.
- Confirm mixed nozzle batches use a deterministic placement order and fail clearly when no valid placement exists.
- Check that placement metadata does not bind slicing or preset configuration to a nozzle.
- Confirm the custom arrangement path does not alter shared generic arrangement behavior.

**Acceptance**

- Single-area and mixed-area placement behavior are tested.
- Unsupported printer configurations fall back consistently to the documented full-bed behavior.
- No generic arrangement path changes without its own tests.

### Chunk 4 — Batch calibration dialogs and user workflow

**Files**

- `src/slic3r/GUI/calib_dlg.cpp`
- `src/slic3r/GUI/calib_dlg.hpp`
- `src/slic3r/GUI/MainFrame.cpp`
- `src/slic3r/GUI/MainFrame.hpp`
- `src/slic3r/GUI/Widgets/LabeledStaticBox.cpp`

**Review focus**

- Review dialog construction, filament selection, color swatches, nozzle selection, temperature inputs, validation, and generated batch parameters.
- Confirm the batch UI is resizable and follows the project's wxWidgets sizing conventions.
- Check every new user-visible string is translatable and complete in a single message.
- Review error behavior for invalid or empty filament selection.

**Acceptance**

- Dialog state maps cleanly to one batch parameter object.
- User-facing errors identify the invalid input without translated-fragment concatenation.
- GUI manual verification covers both single-filament and multi-filament workflows.

### Chunk 5 — Plater workflow, project lifecycle, and state coordination

**Files**

- `src/slic3r/GUI/Plater.cpp`
- `src/slic3r/GUI/Plater.hpp`
- `src/slic3r/GUI/MainFrame.cpp`
- `src/slic3r/GUI/MainFrame.hpp`

**Review focus**

- Review the full workflow from dialog result to prepared plate: project creation, model loading, batch generation, placement, slicing readiness, dirty state, and save-prompt behavior.
- Check that failure paths do not leave a misleading project state.
- Review snapshot/undo behavior at the workflow boundary rather than per internal object replacement.
- Confirm calibration cannot export or mutate an incomplete batch.

**Acceptance**

- Each user-visible workflow state has a defined success and failure path.
- The project lifecycle behavior matches existing calibration workflows.
- Manual verification records single-filament, multi-filament, cancellation, and failure behavior.

### Chunk 6 — Object-list replacement ownership

**Files**

- `docs/adr/0004-calibration-assembly-replacement-ownership.md`
- `src/slic3r/GUI/GUI_ObjectList.cpp`
- `src/slic3r/GUI/GUI_ObjectList.hpp`
- `src/libslic3r/calib.cpp`
- `src/slic3r/GUI/Plater.cpp`
- `tests/libslic3r/test_calib.cpp`

**Review focus**

- Review identity-based member resolution, preflight validation, descending deletion order, sidebar event suppression, assembly insertion, refresh, and selection.
- Confirm the operation does not create one undo snapshot per replaced member.
- Check that model deletion and sidebar cleanup remain in the same ownership boundary.
- Review residual post-preflight failure behavior as an internal invariant failure, not a user-facing recovery flow.

**Acceptance**

- Replacement leaves only assemblies in the object list.
- All preflight failures are non-mutating.
- The model-level tests retain the original-member ownership contract.

### Chunk 7 — Silent bundled 3MF loading

**Files**

- `docs/adr/0005-silent-batch-flow-ratio-model-loading.md`
- `src/slic3r/GUI/Plater.cpp`
- `src/slic3r/GUI/Plater.hpp`

**Review focus**

- Review the dedicated silent model-loading path, `LoadStrategy::Silence`, saved geometry-import options, project name/title preservation, and internal 3MF path restoration.
- Confirm manual geometry-only 3MF imports still show the normal dialog.
- Confirm other calibration workflows retain their existing model-loading behavior.

**Acceptance**

- Batch Flow Ratio loads bundled assets without an interactive import dialog.
- General import behavior is unchanged.
- Failure handling returns a clear workflow error rather than a partial load.

### Chunk 8 — Repository housekeeping and local issue docs

**Files**

- `.gitignore`
- `.ignore`
- `.scratch/batch-flow-ratio-ownership/issues/01-object-list-replacement.md`
- `.scratch/flow-ratio-import-dialog/issues/01-suppress-flow-ratio-3mf-import-dialog.md`

**Review focus**

- Confirm ignore rules are minimal and justified.
- Confirm local issue documents are not accidentally treated as product documentation.
- Remove any ignore or local-ticket entry that no longer has a purpose.

**Acceptance**

- No generated, temporary, or private development artifact is required by the feature.
- Ignore changes have no runtime effect.

### Chunk 9 — Consolidated regression pass

**Files**

- All files changed by the feature.

**Review focus**

- Re-run targeted test suites and manual workflows after the focused reviews.
- Search for cross-chunk regressions: untranslated strings, inconsistent filament color sources, shared-state assumptions, placement/config mismatches, or duplicated batch paths.
- Confirm all batch calibration entry points follow the same project lifecycle and review standard.

**Validation**

- `cmake --build build/arm64 --config Release --target OrcaSlicer`
- `ctest --test-dir build/arm64/tests/libslic3r -C Release -R "[Calib]|[Arrange]" --output-on-failure`
- `ctest --test-dir build/arm64/tests/fff_print -C Release -R "calibration|flow" --output-on-failure`
- Manual batch calibration on a single nozzle and, where available, a two-nozzle profile.

## Historical Commit Review Notes

Use these notes to reconstruct the implementation during retrospective review. They are not a request to rewrite Git history.

| Commit | Purpose | Retrospective review action |
| --- | --- | --- |
| `5f66b4a61c` | Initial batch calibration implementation | Treat as an exploratory prototype; split its final diff by Chunks 1–5 rather than reviewing it as one unit. |
| `d00444f861` | Per-filament setup and domain documentation | Split model, placement, dialog, workflow, and tests; check whether the docs match the final implementation. |
| `68796f686e` | Build fix | Fold the missing include or build fix into the correct chunk. |
| `b31408190e` | Ignore rules | Review in Chunk 8. |
| `d413c4a810` | Assembly ownership fix | Review in Chunk 6; confirm the fix is covered by model tests and an ADR. |
| `5e2555b588` | Duplicate replacement fix | Fold into Chunk 6 and verify the final path has no duplicate or missing cleanup. |
| `509b827fc6` | Dialog spacing | Fold into Chunk 4. |
| `9d2992f2c2` | Silent 3MF loading | Review in Chunk 7. |
| `8a58dc36ae` | Issue documents | Review in Chunk 8. |

## Future Development Process

Every future batch-calibration change follows this process:

1. **Create a small local issue first.** Write the behavior, root cause, implementation checklist, test plan, and out-of-scope list to `.scratch/batch-calibration-review/issues/NN-short-name.md`.
2. **Record the design decision only when needed.** A new ADR is required when behavior is non-obvious or has a rejected alternative. Do not create ADRs for ordinary implementation details.
3. **Implement in vertical slices.** One commit should contain one behavior or one refactor, its directly related tests, and any required documentation update. Avoid mixing feature work, cleanup, and refactors.
4. **Keep commits under approximately 300 changed source lines.** If a change must be larger, split it by ownership boundary: model, placement, GUI, workflow, tests, docs.
5. **Do not commit generated or exploratory state.** Keep experiments in the working tree or an untracked scratch location; do not include them in the feature commit.
6. **Add tests with behavior.** Each behavior commit includes or updates the tests that fail without that behavior. Follow `tests/AGENTS.md` for suite placement and Catch2 conventions.
7. **Build before expanding scope.** After each slice, run a targeted build or syntax check before starting the next slice.
8. **Review each slice immediately.** Use the chunk format above: files, focus, acceptance, validation. A slice is complete only after the reviewer can reason about its behavior without reading the rest of the branch.
9. **Fix regressions in the owning slice.** Do not add a later patch that papers over an earlier design mistake; update the original boundary, tests, and documentation.
10. **Require a final cross-slice regression pass.** Run targeted tests and one manual workflow pass after all slices, focusing on state transitions and multi-nozzle behavior.
11. **Keep user-visible strings isolated.** New strings must be complete, translatable, and included in the same review slice as their behavior.
12. **Do not change Git state without explicit approval.** Branch creation, commits, pushes, and PR updates are separate user-approved operations.

## Recommended Next Step

Run Chunk 1 first. It establishes the domain and print-pipeline contract that every later chunk depends on. Record findings in this issue or a follow-up issue per chunk, then review the chunks sequentially.
