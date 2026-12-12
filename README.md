# NTE-Resources

Neverness to Everness (异环) merged resource snapshot exported via EbonCore-Dumper and imported in `MintServer/Resources`.

## Snapshot Summary

- Format: `EbonResources-v1` / `MintServerDumperImport-v1`
- Status: `complete_with_unresolved`
- Latest `build_sha256`: `8cc26492f4d76a8cf4761eb8b13f853582b5feb02b86eeaca692a48c1f640657`
- Total merged resources: `32,657`
- Rows: `189,126`
- Unresolved references: `535,932`
- Merge policy: `later_capture_wins_by_object`

## Layout

- `data/`: merged per-object resource payloads (`.jsonl`)
- `Blueprints/`, `DataAssets/`, `DataTable/`, `Maps/`, `patchersdk/`: extracted structured assets
- `*.json`: derived catalog files (`Activities.json`, `CharacterAppearances.json`, `CharacterCultivationResources.json`, `CharacterExperienceRules.json`, `CurveTables.json`, `GachaCatalog.json`, `InventoryCatalog.json`, `LocalizationCatalog.json`, `OfflineCombatSupplement.json`, `StarterRoster.json`, `WorldEntities.json`)
- `dumper_import.json`: provenance of each merged capture and `build_sha256`
- `resource_manifest.jsonl`: full resource manifest
- `resource_state.json`: snapshot summary

> All files in this repository are below GitHub's 100 MB per-file limit.
