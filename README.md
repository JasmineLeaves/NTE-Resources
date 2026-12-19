# NTE-Resources

Neverness to Everness (异环) merged resource snapshot exported via EbonCore-Dumper and imported in `MintServer/Resources`.

## Snapshot Summary

- Format: `EbonResources-v1` / `MintServerDumperImport-v1`
- Status: `complete_with_unresolved`
- Latest `build_sha256`: `6417e7c8dbfb69ffe097acbb42ff972a19f5b330e6c160a8e1782a903dcb35e3`
- Total merged resources: `30,546`
- Rows: `197,385`
- Unresolved references: `510,748`
- Merge policy: `later_capture_wins_by_object`

## Layout

- `data/`: merged per-object resource payloads (`.jsonl`)
- `Blueprints/`, `DataAssets/`, `DataTable/`, `Maps/`, `patchersdk/`: extracted structured assets
- `*.json`: derived catalog files (`Activities.json`, `CharacterAppearances.json`, `CharacterCultivationResources.json`, `CharacterExperienceRules.json`, `CurveTables.json`, `GachaCatalog.json`, `InventoryCatalog.json`, `LocalizationCatalog.json`, `OfflineCombatSupplement.json`, `StarterRoster.json`, `WorldEntities.json`)
- `dumper_import.json`: provenance of each merged capture and `build_sha256`
- `resource_manifest.jsonl`: full resource manifest
- `resource_state.json`: snapshot summary

> All files in this repository are below GitHub's 100 MB per-file limit.
