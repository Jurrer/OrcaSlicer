# Batch Flow Ratio geometry-import dialog suppression

## Status

Status: ready-for-agent

## What to build

- Batch Flow Ratio calibration must add each bundled calibration 3MF without showing the 3MF geometry import options dialog.
- After configuration and validation, the workflow should proceed directly to the plate with calibration assemblies arranged and ready for slicing.
- Normal user imports of geometry-only 3MF files must continue showing the existing import options dialog.
- Other calibration workflows must keep their current model-loading behavior.

## Root cause

- The flow-ratio assets under `resources/calib/filament_flow` contain only 3D model content plus a thumbnail; they have no Orca project metadata.
- `is_geometry_only_3mf()` therefore classifies them as CAD/geometry-only 3MFs.
- `Plater::priv::load_files` shows the geometry import options dialog for those files unless `LoadStrategy::Silence` is set.
- `Plater::calib_batch_flowrate` loads assets through normal `Plater::add_model`, which does not request silence, so the unexpected dialog appears.

## Implementation

- [ ] Add a public single-path `Plater::load_batch_calibration_model` that uses `LoadStrategy::LoadModel | LoadStrategy::Silence`.
- [ ] Keep the public interactive `add_model` signature and behavior unchanged.
- [ ] Call the silent path only from `Plater::calib_batch_flowrate`.
- [ ] Preserve `add_model`'s pre-load `TakeSnapshot` and `Import Object: <filename>` undo label.
- [ ] Do not update the project name or project filename from the calibration asset; preserve the batch project name and title established by `begin_batch_calibration_project`.
- [ ] Restore the previous internal `m_3mf_path` after loading; `load_files` otherwise records the bundled calibration asset path.
- [ ] Apply saved geometry-import options while suppressing the interactive dialog.
- [ ] Preserve existing failure handling: return the current “Failed to load the Flow Ratio calibration model.” error if loading fails.
- [ ] Return boolean success/failure from the silent path; the caller owns the user-facing error.
- [ ] Avoid refactoring unrelated calibration loading calls in this ticket.

## Testing

- [ ] Build the OrcaSlicer target successfully.
- [ ] Run Batch Flow Ratio calibration with one filament and confirm no geometry-import dialog appears and the plate contains the prepared assembly.
- [ ] Run a multi-filament batch and confirm each assembly is created and arranged without dialogs.
- [ ] Import a geometry-only 3MF manually and confirm the geometry-import dialog still appears.
- [ ] Run another calibration that loads a bundled model and confirm its behavior is unchanged.

## Out of scope

- Changing the geometry-only 3MF classification logic.
- Modifying bundled calibration asset contents.
- Changing the dialog preferences or default import options.
- Generalizing silence behavior to all imports.

See ADR-0005 and the `Silent Model Load` glossary entry.
