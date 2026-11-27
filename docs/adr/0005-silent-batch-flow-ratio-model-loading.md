# Batch Flow Ratio loads bundled 3MFs silently

Bundled Batch Flow Ratio assets are geometry-only 3MFs, so the normal `add_model` path treats them like CAD imports and opens the geometry-import dialog. We gave Batch Flow Ratio a dedicated silent model-loading call that uses `LoadStrategy::Silence`, keeps the normal model snapshot and publication behavior, applies saved geometry-import options without showing a dialog, and does not override the batch project name or title.

We deliberately did not change geometry-only 3MF classification, bundled asset contents, or general import preferences. A manual geometry-only 3MF import should still show the dialog, and other calibration workflows should keep their current loading behavior.
