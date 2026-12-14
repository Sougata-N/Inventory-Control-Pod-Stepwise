# T1 readiness check: Neon via Context Flow

Run date: 2026-12-14. Source: Neon `neondb.public`, read through Context Flow only.
Integration: `happy-path` (provider neon, id `6b1d7dcef624f0875def4754`).

## Fresh sync
- `data-dictionary-20261214-1833`: syncId `f42839e2-ccf8-435d-86d0-f36b03cc481e`, asset `6b1fe8d6597e5de838247a74`, 411 rows, 49 tables, status succeeded.
- Dictionary `table_name` values are UPPERCASE; filter with `ilike`/`upper()`.

## Required items
| Item | Result |
|---|---|
| Integration | Present (neon, status synced) |
| fact_project_requirement | Present, HZL_DEMO_01 12 rows |
| fact_rop_change_history | Present, HZL_DEMO_01 151 rows |
| budget_consumption_pr | Present, HZL_DEMO_01 572 rows |
| fact_hzl_initiative | Present, HZL_DEMO_01 9 rows |
| test_case_labels | Present, 71 rows. Scoring only, never in public/ |
| dim_material obsolescence + insurance | `OBSOLETE_SINCE_DATE` (DATE), `INSURANCE_SPARE_FLAG` present; 12 materials carry an obsolete-since date |
| Class rows | inventory_classification and material_plant_classification, HZL_DEMO_01: ZSPR 55, ZSPN 37 |
| HZL_DEMO_01 ZSPR/ZSPN | Both present (dim_material: ZSPR 58, ZSPN 39 = 97 codes) |

All required items exist. Nothing blocks Ticket 1.

## Findings to carry into the build
- 97 codes in dim_material, 92 with HZL_DEMO_01 class rows; 5 codes (3 ZSPR, 2 ZSPN) have no class row. They are listed as no-stock codes and kept out of totals.
- Two plants and aggregate rows exist in several tables; filter `plant_id = 'HZL_DEMO_01'` and exclude HZL_DEMO_02 and ALL_PLANTS.
- Tables split into parts: fact_material_movement_part_001..003, fact_inventory_snapshot_part_001..004 (UNION ALL every part).
- Earlier syncs in this integration (reusable, not re-run): materials-20261212-1743 (97 rows), facts-bundle-20261212-1745 (16,519 rows), consumption-daily-20261212-1741 (118,951 rows).

## Repository
`main` held only a one-line README. Scaffolding is added on `feature/T1-data-layer`.

## Environment issue
The sandbox shell and `repo_checkout` failed with `fork: Resource temporarily unavailable`, so files here were committed through the GitHub API. The data build scripts have not been run yet.
