# MobilityDuck parity status — surface-level audit

Generated 2026-12-20. **Addressable scope** (every family, excluding PG-only helpers): 3748/4230 names covered (88.6%).

Of the 482 not covered, **482** name only value types MobilityDuck registers and are missing a registration of their own, and **0** are blocked on a value type the binding does not register at all — a type family it does not carry yet. The blocking types, and the sections behind them, are in appendix C.

**Out of scope** (PG-only — no DuckDB equivalent exists): 335 names skipped — 69 from PG-only sections (GiST/SPGiST opclasses, set/span/spanset index files, `019_geo_constructors.in.sql` PG geometric types, `999_oid_cache.in.sql`) plus 266 PG helper functions inside active sections (`*_in/_out/_recv/_send`, `*_transfn/_combinefn/_finalfn/_serialize/_deserialize`, `*_sel/_joinsel/_supportfn/_analyze`, `*_typmod_in/_typmod_out`).  Listed in appendix B; not counted in the headline.

**Methodology**: parsed `CREATE FUNCTION` and `CREATE TYPE` from `mobilitydb/sql/**/*.in.sql`, and `RegisterFunction(ScalarFunction("name",...))` plus `RegisterType("name", …)` (with the aggregate and table-function variants) from `MobilityDuck/src/**/*.cpp`.  An entry counts as covered when the binding registers its name AND registers every value type its signature names.  `CREATE TYPE x AS (…)` composites are the row shapes a set-returning function yields, which DuckDB expresses as a STRUCT rather than a registered type, so they do not gate coverage.  Both type sets are read from the two trees, so neither is a hand-kept list that can go stale.

**Caveats**:
- Matching stays name-level within a registered type set: a registered `before` is treated as covering `before(tstzspan, temporal)` as well as `before(temporal, temporal)`.  A per-overload audit is needed for the full picture.
- DuckDB rejects multi-character operator tokens (`<<#`, `|>>`, `<#>`, `|=|`, `~=`); equivalent named functions are registered. See `docs/DuckDB-Parity-Gaps.md` for the catalogue.

Regenerate with `python3 scripts/parity-audit.py --mdb ../MobilityDB --mduck . --out docs/parity-status.md`. The OUT_OF_SCOPE_SECTIONS / OUT_OF_SCOPE_NAME_SUFFIXES sets at the top of that script control bucketing.

## Coverage summary (addressable surface)

Per-section counts: `Addressable` = MDB names minus PG-only helpers (see appendix B).  `Blocked` counts the entries naming a value type the binding does not register (appendix C).  PG-only helper count shown in `OOS` column for transparency.

| Section | Addressable | Covered | Missing | Blocked | Coverage | OOS | MDB operators |
|---|---:|---:|---:|---:|---:|---:|---:|
| `cbuffer/200_cbuffer.in.sql` | 37 | 30 | 7 | 0 | 81% | 4 | 6 |
| `cbuffer/201_cbufferset.in.sql` | 44 | 41 | 3 | 0 | 93% | 4 | 23 |
| `cbuffer/202_tcbuffer.in.sql` | 91 | 90 | 1 | 0 | 99% | 5 | 6 |
| `cbuffer/204_tcbuffer_compops.in.sql` | 8 | 8 | 0 | 0 | 100% | 0 | 24 |
| `cbuffer/205_tcbuffer_spatialfuncs.in.sql` | 17 | 17 | 0 | 0 | 100% | 0 | 0 |
| `cbuffer/207_tcbuffer_boxops.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `cbuffer/208_tcbuffer_topops.in.sql` | 15 | 15 | 0 | 0 | 100% | 0 | 35 |
| `cbuffer/209_tcbuffer_posops.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 52 |
| `cbuffer/210_tcbuffer_distance.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 17 |
| `cbuffer/211_tcbuffer_aggfuncs.in.sql` | 11 | 1 | 10 | 0 | 9% | 0 | 0 |
| `cbuffer/212_tcbuffer_spatialrels.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 0 |
| `cbuffer/214_tcbuffer_tempspatialrels.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `cbuffer/217_tcbuffer_analytics.in.sql` | 4 | 4 | 0 | 0 | 100% | 0 | 0 |
| `cbuffer/222_tcbuffer_gist.in.sql` | 4 | 0 | 4 | 0 | 0% | 0 | 0 |
| `geo/049_geo_funcs.in.sql` | 46 | 30 | 16 | 0 | 65% | 0 | 0 |
| `geo/050_geoset.in.sql` | 54 | 50 | 4 | 0 | 93% | 9 | 46 |
| `geo/051_stbox.in.sql` | 85 | 82 | 3 | 0 | 96% | 6 | 65 |
| `geo/052_tgeo.in.sql` | 74 | 73 | 1 | 0 | 99% | 10 | 12 |
| `geo/052_tpoint.in.sql` | 75 | 74 | 1 | 0 | 99% | 8 | 12 |
| `geo/053_tgeo_inout.in.sql` | 21 | 21 | 0 | 0 | 100% | 0 | 0 |
| `geo/053_tpoint_inout.in.sql` | 36 | 21 | 15 | 0 | 58% | 0 | 0 |
| `geo/054_tgeo_compops.in.sql` | 8 | 8 | 0 | 0 | 100% | 1 | 48 |
| `geo/054_tpoint_compops.in.sql` | 8 | 8 | 0 | 0 | 100% | 0 | 48 |
| `geo/056_tgeo_spatialfuncs.in.sql` | 19 | 19 | 0 | 0 | 100% | 0 | 0 |
| `geo/056_tpoint_spatialfuncs.in.sql` | 35 | 34 | 1 | 0 | 97% | 0 | 0 |
| `geo/058_tgeo_tile.in.sql` | 5 | 5 | 0 | 0 | 100% | 0 | 0 |
| `geo/058_tpoint_tile.in.sql` | 11 | 11 | 0 | 0 | 100% | 0 | 0 |
| `geo/060_tgeo_boxops.in.sql` | 14 | 14 | 0 | 0 | 100% | 0 | 0 |
| `geo/060_tpoint_boxops.in.sql` | 14 | 14 | 0 | 0 | 100% | 0 | 0 |
| `geo/061_tgeo_topops.in.sql` | 7 | 7 | 0 | 0 | 100% | 0 | 70 |
| `geo/061_tpoint_topops.in.sql` | 7 | 7 | 0 | 0 | 100% | 0 | 70 |
| `geo/062_tgeo_posops.in.sql` | 16 | 16 | 0 | 0 | 100% | 0 | 92 |
| `geo/062_tpoint_posops.in.sql` | 16 | 16 | 0 | 0 | 100% | 0 | 92 |
| `geo/064_tgeo_distance.in.sql` | 6 | 4 | 2 | 0 | 67% | 0 | 16 |
| `geo/064_tpoint_distance.in.sql` | 6 | 4 | 2 | 0 | 67% | 0 | 21 |
| `geo/066_tpoint_similarity.in.sql` | 7 | 7 | 0 | 0 | 100% | 0 | 0 |
| `geo/068_tgeo_aggfuncs.in.sql` | 11 | 1 | 10 | 0 | 9% | 0 | 0 |
| `geo/068_tpoint_aggfuncs.in.sql` | 14 | 1 | 13 | 0 | 7% | 0 | 0 |
| `geo/070_tgeo_spatialrels.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 0 |
| `geo/070_tpoint_spatialrels.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 0 |
| `geo/071_tgeo_setset.in.sql` | 19 | 19 | 0 | 0 | 100% | 0 | 0 |
| `geo/071_tpoint_setset.in.sql` | 10 | 10 | 0 | 0 | 100% | 0 | 0 |
| `geo/072_tgeo_tempspatialrels.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `geo/072_tpoint_tempspatialrels.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `geo/076_tgeo_analytics.in.sql` | 14 | 14 | 0 | 0 | 100% | 0 | 0 |
| `geo/076_tpoint_analytics.in.sql` | 24 | 22 | 2 | 0 | 92% | 0 | 0 |
| `geo/078_tpoint_datagen.in.sql` | 1 | 0 | 1 | 0 | 0% | 0 | 0 |
| `geo/079_tgeo_deprecated.in.sql` | 13 | 11 | 2 | 0 | 85% | 0 | 0 |
| `h3/250_h3index.in.sql` | 18 | 17 | 1 | 0 | 94% | 4 | 6 |
| `h3/251_h3indexset.in.sql` | 37 | 34 | 3 | 0 | 92% | 4 | 20 |
| `h3/252_h3index_ops.in.sql` | 18 | 18 | 0 | 0 | 100% | 0 | 0 |
| `h3/253_th3index.in.sql` | 86 | 85 | 1 | 0 | 99% | 4 | 6 |
| `h3/254_th3index_compops.in.sql` | 8 | 8 | 0 | 0 | 100% | 0 | 26 |
| `h3/255_th3index_spatialfuncs.in.sql` | 7 | 6 | 1 | 0 | 86% | 0 | 0 |
| `h3/257_th3index_boxops.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `h3/258_th3index_topops.in.sql` | 9 | 9 | 0 | 0 | 100% | 0 | 35 |
| `h3/259_th3index_posops.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 52 |
| `h3/261_th3index_aggfuncs.in.sql` | 11 | 1 | 10 | 0 | 9% | 0 | 0 |
| `h3/262_th3index_spatialrels.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `h3/264_th3index_tempspatialrels.in.sql` | 2 | 2 | 0 | 0 | 100% | 0 | 0 |
| `h3/272_th3index_gist.in.sql` | 2 | 0 | 2 | 0 | 0% | 0 | 0 |
| `h3/280_th3index_inspection.in.sql` | 5 | 5 | 0 | 0 | 100% | 0 | 0 |
| `h3/281_th3index_hierarchy.in.sql` | 4 | 4 | 0 | 0 | 100% | 0 | 0 |
| `h3/283_th3index_edges.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `h3/284_th3index_vertices.in.sql` | 3 | 3 | 0 | 0 | 100% | 0 | 0 |
| `h3/285_th3index_traversal.in.sql` | 3 | 3 | 0 | 0 | 100% | 0 | 1 |
| `h3/286_th3index_metrics.in.sql` | 3 | 3 | 0 | 0 | 100% | 0 | 0 |
| `json/450_jsonbset.in.sql` | 33 | 30 | 3 | 0 | 91% | 4 | 20 |
| `json/451_jsonbset_jsonfuncs.in.sql` | 40 | 16 | 24 | 0 | 40% | 0 | 17 |
| `json/452_tjsonb.in.sql` | 81 | 78 | 3 | 0 | 96% | 4 | 6 |
| `json/453_jsonb_jsonfuncs.in.sql` | 46 | 36 | 10 | 0 | 78% | 0 | 0 |
| `json/454_tjsonb_jsonfuncs.in.sql` | 50 | 39 | 11 | 0 | 78% | 0 | 18 |
| `json/456_tjsonb_op.in.sql` | 5 | 5 | 0 | 0 | 100% | 0 | 9 |
| `json/458_tjsonb_compops.in.sql` | 8 | 8 | 0 | 0 | 100% | 0 | 28 |
| `json/459_tjsonb_boxops.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `json/460_tjsonb_topops.in.sql` | 7 | 7 | 0 | 0 | 100% | 0 | 25 |
| `json/462_tjsonb_posops.in.sql` | 4 | 4 | 0 | 0 | 100% | 0 | 20 |
| `json/464_tjsonb_aggfuncs.in.sql` | 11 | 1 | 10 | 0 | 9% | 0 | 0 |
| `json/466_tjsonb_gist.in.sql` | 2 | 0 | 2 | 0 | 0% | 0 | 0 |
| `npoint/300_npoint.in.sql` | 36 | 36 | 0 | 0 | 100% | 8 | 12 |
| `npoint/301_npointset.in.sql` | 41 | 38 | 3 | 0 | 93% | 4 | 23 |
| `npoint/302_tnpoint.in.sql` | 91 | 90 | 1 | 0 | 99% | 4 | 6 |
| `npoint/304_tnpoint_compops.in.sql` | 8 | 8 | 0 | 0 | 100% | 0 | 24 |
| `npoint/306_tnpoint_spatialfuncs.in.sql` | 11 | 11 | 0 | 0 | 100% | 0 | 0 |
| `npoint/307_tnpoint_boxops.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `npoint/308_tnpoint_topops.in.sql` | 9 | 9 | 0 | 0 | 100% | 0 | 35 |
| `npoint/309_tnpoint_posops.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 52 |
| `npoint/310_tnpoint_routeops.in.sql` | 4 | 4 | 0 | 0 | 100% | 0 | 20 |
| `npoint/311_tnpoint_gin.in.sql` | 3 | 0 | 3 | 0 | 0% | 0 | 0 |
| `npoint/312_tnpoint_distance.in.sql` | 3 | 3 | 0 | 0 | 100% | 0 | 12 |
| `npoint/314_tnpoint_aggfuncs.in.sql` | 13 | 1 | 12 | 0 | 8% | 0 | 0 |
| `npoint/320_tnpoint_spatialrels.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 0 |
| `npoint/322_tnpoint_gist.in.sql` | 4 | 0 | 4 | 0 | 0% | 0 | 0 |
| `npoint/322_tnpoint_tempspatialrels.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `npoint/324_tnpoint_deprecated.in.sql` | 2 | 2 | 0 | 0 | 100% | 0 | 0 |
| `pointcloud/399_pointcloud_schemas.in.sql` | 5 | 3 | 2 | 0 | 60% | 0 | 0 |
| `pointcloud/400_pcset.in.sql` | 58 | 50 | 8 | 0 | 86% | 8 | 52 |
| `pointcloud/410_tpcbox.in.sql` | 66 | 60 | 6 | 0 | 91% | 4 | 29 |
| `pointcloud/420_tpcpoint.in.sql` | 94 | 90 | 4 | 0 | 96% | 6 | 6 |
| `pointcloud/430_tpcpatch.in.sql` | 99 | 93 | 6 | 0 | 94% | 4 | 6 |
| `pointcloud/433_tpcpoint_compops.in.sql` | 8 | 8 | 0 | 0 | 100% | 0 | 22 |
| `pointcloud/434_tpcpatch_compops.in.sql` | 8 | 8 | 0 | 0 | 100% | 0 | 22 |
| `pointcloud/435_tpc_boxops.in.sql` | 12 | 6 | 6 | 0 | 50% | 0 | 0 |
| `pointcloud/436_tpc_topops.in.sql` | 7 | 7 | 0 | 0 | 100% | 0 | 70 |
| `pointcloud/437_tpc_posops.in.sql` | 16 | 16 | 0 | 0 | 100% | 0 | 128 |
| `pointcloud/438_tpc_distance.in.sql` | 4 | 1 | 3 | 0 | 25% | 0 | 7 |
| `pointcloud/439_tpc_gist.in.sql` | 7 | 0 | 7 | 0 | 0% | 0 | 0 |
| `pointcloud/440_tpc_spgist.in.sql` | 2 | 0 | 2 | 0 | 0% | 0 | 0 |
| `pointcloud/441_tpc_aggfuncs.in.sql` | 16 | 1 | 15 | 0 | 6% | 0 | 0 |
| `pointcloud/442_tpcpoint_spatialfuncs.in.sql` | 4 | 4 | 0 | 0 | 100% | 0 | 0 |
| `pointcloud/443_tpcpoint_spatialrels.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 0 |
| `pointcloud/444_tpcpoint_tempspatialrels.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `pointcloud/445_tpcpoint_analytics.in.sql` | 4 | 4 | 0 | 0 | 100% | 0 | 0 |
| `pointcloud/446_tpcpoint_tile.in.sql` | 5 | 5 | 0 | 0 | 100% | 0 | 0 |
| `pointcloud/447_tpcpoint_distance.in.sql` | 4 | 4 | 0 | 0 | 100% | 0 | 4 |
| `pointcloud/448_tpcpatch_tempspatialrels.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `pointcloud/449_tpcpatch_spatialrels.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 0 |
| `pose/100_pose.in.sql` | 41 | 35 | 6 | 0 | 85% | 4 | 6 |
| `pose/101_poseset.in.sql` | 44 | 41 | 3 | 0 | 93% | 4 | 23 |
| `pose/102_tpose.in.sql` | 102 | 99 | 3 | 0 | 97% | 5 | 6 |
| `pose/104_tpose_compops.in.sql` | 8 | 8 | 0 | 0 | 100% | 0 | 24 |
| `pose/105_tpose_spatialfuncs.in.sql` | 19 | 19 | 0 | 0 | 100% | 0 | 0 |
| `pose/107_tpose_boxops.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `pose/108_tpose_topops.in.sql` | 15 | 15 | 0 | 0 | 100% | 0 | 35 |
| `pose/109_tpose_posops.in.sql` | 16 | 16 | 0 | 0 | 100% | 0 | 64 |
| `pose/110_tpose_distance.in.sql` | 5 | 5 | 0 | 0 | 100% | 0 | 23 |
| `pose/111_tpose_aggfuncs.in.sql` | 11 | 1 | 10 | 0 | 9% | 0 | 0 |
| `pose/112_tpose_spatialrels.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 0 |
| `pose/114_tpose_tempspatialrels.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `pose/117_tpose_analytics.in.sql` | 4 | 4 | 0 | 0 | 100% | 0 | 0 |
| `pose/119_tpose_tile.in.sql` | 5 | 5 | 0 | 0 | 100% | 0 | 0 |
| `pose/120_geopose_frames.in.sql` | 4 | 0 | 4 | 0 | 0% | 0 | 0 |
| `pose/122_tpose_gist.in.sql` | 4 | 0 | 4 | 0 | 0% | 0 | 0 |
| `posechain/550_posechain.in.sql` | 37 | 31 | 6 | 0 | 84% | 4 | 6 |
| `posechain/551_posechainset.in.sql` | 44 | 41 | 3 | 0 | 93% | 4 | 23 |
| `posechain/552_tposechain.in.sql` | 93 | 92 | 1 | 0 | 99% | 5 | 6 |
| `posechain/554_tposechain_compops.in.sql` | 8 | 8 | 0 | 0 | 100% | 0 | 22 |
| `posechain/555_tposechain_spatialfuncs.in.sql` | 11 | 11 | 0 | 0 | 100% | 0 | 0 |
| `posechain/558_tposechain_topops.in.sql` | 15 | 15 | 0 | 0 | 100% | 0 | 35 |
| `posechain/559_tposechain_posops.in.sql` | 16 | 16 | 0 | 0 | 100% | 0 | 64 |
| `posechain/560_tposechain_distance.in.sql` | 5 | 5 | 0 | 0 | 100% | 0 | 23 |
| `posechain/561_tposechain_aggfuncs.in.sql` | 11 | 1 | 10 | 0 | 9% | 0 | 0 |
| `posechain/562_tposechain_spatialrels.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 0 |
| `posechain/564_tposechain_tempspatialrels.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `posechain/572_tposechain_gist.in.sql` | 4 | 0 | 4 | 0 | 0% | 0 | 0 |
| `quadbin/350_quadbin.in.sql` | 18 | 17 | 1 | 0 | 94% | 4 | 6 |
| `quadbin/351_quadbinset.in.sql` | 37 | 34 | 3 | 0 | 92% | 4 | 20 |
| `quadbin/352_quadbin_ops.in.sql` | 17 | 17 | 0 | 0 | 100% | 0 | 0 |
| `quadbin/353_tquadbin.in.sql` | 86 | 85 | 1 | 0 | 99% | 4 | 6 |
| `quadbin/354_tquadbin_compops.in.sql` | 8 | 8 | 0 | 0 | 100% | 0 | 26 |
| `quadbin/355_tquadbin_spatialfuncs.in.sql` | 13 | 12 | 1 | 0 | 92% | 0 | 1 |
| `quadbin/357_tquadbin_boxops.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `quadbin/358_tquadbin_topops.in.sql` | 9 | 9 | 0 | 0 | 100% | 0 | 35 |
| `quadbin/359_tquadbin_posops.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 52 |
| `quadbin/361_tquadbin_aggfuncs.in.sql` | 11 | 1 | 10 | 0 | 9% | 0 | 0 |
| `quadbin/362_tquadbin_spatialrels.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 0 |
| `quadbin/364_tquadbin_tempspatialrels.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `quadbin/372_tquadbin_gist.in.sql` | 2 | 0 | 2 | 0 | 0% | 0 | 0 |
| `raster/500_raster.in.sql` | 93 | 78 | 15 | 0 | 84% | 4 | 18 |
| `rgeo/150_trgeo.in.sql` | 98 | 97 | 1 | 0 | 99% | 5 | 6 |
| `rgeo/154_trgeo_compops.in.sql` | 8 | 8 | 0 | 0 | 100% | 0 | 22 |
| `rgeo/156_trgeo_spatialfuncs.in.sql` | 24 | 24 | 0 | 0 | 100% | 0 | 0 |
| `rgeo/158_trgeo_tile.in.sql` | 3 | 3 | 0 | 0 | 100% | 0 | 0 |
| `rgeo/160_trgeo_boxops.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 0 |
| `rgeo/161_trgeo_topops.in.sql` | 7 | 7 | 0 | 0 | 100% | 0 | 35 |
| `rgeo/162_trgeo_posops.in.sql` | 16 | 16 | 0 | 0 | 100% | 0 | 64 |
| `rgeo/164_trgeo_distance.in.sql` | 4 | 4 | 0 | 0 | 100% | 0 | 12 |
| `rgeo/168_trgeo_aggfuncs.in.sql` | 11 | 1 | 10 | 0 | 9% | 0 | 0 |
| `rgeo/170_trgeo_spatialrels.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 0 |
| `rgeo/172_trgeo_tempspatialrels.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `rgeo/173_trgeo_gist.in.sql` | 2 | 0 | 2 | 0 | 0% | 0 | 0 |
| `rgeo/175_trgeo_geom_clip.in.sql` | 2 | 0 | 2 | 0 | 0% | 0 | 0 |
| `s2cell/600_s2cell.in.sql` | 17 | 16 | 1 | 0 | 94% | 4 | 6 |
| `s2cell/601_s2cellset.in.sql` | 37 | 34 | 3 | 0 | 92% | 4 | 20 |
| `s2cell/602_s2cell_ops.in.sql` | 22 | 22 | 0 | 0 | 100% | 0 | 0 |
| `s2cell/603_ts2cell.in.sql` | 86 | 85 | 1 | 0 | 99% | 4 | 6 |
| `s2cell/604_ts2cell_compops.in.sql` | 8 | 8 | 0 | 0 | 100% | 0 | 26 |
| `s2cell/605_ts2cell_spatialfuncs.in.sql` | 13 | 12 | 1 | 0 | 92% | 0 | 1 |
| `s2cell/607_ts2cell_boxops.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `s2cell/608_ts2cell_topops.in.sql` | 9 | 9 | 0 | 0 | 100% | 0 | 35 |
| `s2cell/609_ts2cell_posops.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 52 |
| `s2cell/611_ts2cell_aggfuncs.in.sql` | 11 | 1 | 10 | 0 | 9% | 0 | 0 |
| `s2cell/612_ts2cell_spatialrels.in.sql` | 6 | 6 | 0 | 0 | 100% | 0 | 0 |
| `s2cell/614_ts2cell_tempspatialrels.in.sql` | 2 | 2 | 0 | 0 | 100% | 0 | 0 |
| `s2cell/622_ts2cell_gist.in.sql` | 2 | 0 | 2 | 0 | 0% | 0 | 0 |
| `temporal/001_set.in.sql` | 58 | 54 | 4 | 0 | 93% | 29 | 38 |
| `temporal/002_set_ops.in.sql` | 15 | 15 | 0 | 0 | 100% | 1 | 171 |
| `temporal/003_span.in.sql` | 55 | 54 | 1 | 0 | 98% | 22 | 30 |
| `temporal/005_span_ops.in.sql` | 16 | 16 | 0 | 0 | 100% | 0 | 160 |
| `temporal/007_spanset.in.sql` | 69 | 68 | 1 | 0 | 99% | 20 | 30 |
| `temporal/009_spanset_ops.in.sql` | 37 | 37 | 0 | 0 | 100% | 0 | 360 |
| `temporal/011_span_gist.in.sql` | 8 | 0 | 8 | 0 | 0% | 0 | 0 |
| `temporal/011_span_spgist.in.sql` | 12 | 0 | 12 | 0 | 0% | 0 | 0 |
| `temporal/012_spanset_gist.in.sql` | 2 | 0 | 2 | 0 | 0% | 0 | 0 |
| `temporal/012_spanset_spgist.in.sql` | 1 | 0 | 1 | 0 | 0% | 0 | 0 |
| `temporal/013_set_gist.in.sql` | 3 | 0 | 3 | 0 | 0% | 0 | 0 |
| `temporal/013_set_spgist.in.sql` | 7 | 0 | 7 | 0 | 0% | 0 | 0 |
| `temporal/015_span_aggfuncs.in.sql` | 8 | 0 | 8 | 0 | 0% | 2 | 0 |
| `temporal/021_tbox.in.sql` | 58 | 56 | 2 | 0 | 97% | 6 | 111 |
| `temporal/022_temporal.in.sql` | 120 | 117 | 3 | 0 | 98% | 18 | 30 |
| `temporal/023_temporal_inout.in.sql` | 24 | 24 | 0 | 0 | 100% | 0 | 0 |
| `temporal/025_temporal_tile.in.sql` | 16 | 16 | 0 | 0 | 100% | 0 | 0 |
| `temporal/026_tnumber_mathfuncs.in.sql` | 20 | 20 | 0 | 0 | 100% | 0 | 36 |
| `temporal/028_tbool_boolops.in.sql` | 4 | 4 | 0 | 0 | 100% | 0 | 7 |
| `temporal/029_ttext_textfuncs.in.sql` | 4 | 4 | 0 | 0 | 100% | 0 | 3 |
| `temporal/030_temporal_compops.in.sql` | 20 | 20 | 0 | 0 | 100% | 1 | 272 |
| `temporal/032_temporal_boxops.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 0 |
| `temporal/033_temporal_topops.in.sql` | 12 | 12 | 0 | 0 | 100% | 1 | 185 |
| `temporal/034_temporal_posops.in.sql` | 12 | 12 | 0 | 0 | 100% | 0 | 184 |
| `temporal/036_tnumber_distance.in.sql` | 2 | 2 | 0 | 0 | 100% | 0 | 37 |
| `temporal/038_temporal_similarity.in.sql` | 7 | 7 | 0 | 0 | 100% | 0 | 0 |
| `temporal/040_temporal_aggfuncs.in.sql` | 36 | 1 | 35 | 0 | 3% | 2 | 0 |
| `temporal/042_temporal_waggfuncs.in.sql` | 10 | 0 | 10 | 0 | 0% | 0 | 0 |
| `temporal/046_temporal_analytics.in.sql` | 8 | 6 | 2 | 0 | 75% | 0 | 0 |
| `temporal/048_temporal_deprecated.in.sql` | 4 | 2 | 2 | 0 | 50% | 0 | 0 |
| **TOTAL** | **4230** | **3748** | **482** | **0** | **89%** | **266** | — |

## Missing function names per section

Every value type these name is one MobilityDuck already registers, so each is a registration it can add as it stands.

### `cbuffer/200_cbuffer.in.sql` — 7 missing of 37 addressable (81% covered)

- `cbufferContains`
- `cbufferCovers`
- `cbufferDisjoint`
- `cbufferDwithin`
- `cbufferIntersects`
- `cbufferTouches`
- `point`

### `cbuffer/201_cbufferset.in.sql` — 3 missing of 44 addressable (93% covered)

- `setUnionFinal` (2 overloads)
- `setUnionTransition` (2 overloads)
- `unnest`

### `cbuffer/202_tcbuffer.in.sql` — 1 missing of 91 addressable (99% covered)

- `unnest`

### `cbuffer/211_tcbuffer_aggfuncs.in.sql` — 10 missing of 11 addressable (9% covered)

- `appendInstantTransition` (3 overloads)
- `appendSequenceFinal`
- `appendSequenceTransition`
- `extentTransition`
- `mergeFinal`
- `mergeTransition`
- `tCountFinal`
- `tCountTransition`
- `wCountFinal`
- `wCountTransition`

### `cbuffer/222_tcbuffer_gist.in.sql` — 4 missing of 4 addressable (0% covered)

- `cbufferset_gist_consistent`
- `cbufferset_gist_distance`
- `tcbuffer_gist_consistent`
- `tcbuffer_gist_distance`

### `geo/049_geo_funcs.in.sql` — 16 missing of 46 addressable (65% covered)

- `clusterDBSCAN`
- `clusterIntersecting`
- `clusterKMeans`
- `clusterWithin`
- `contains` (2 overloads)
- `covers` (2 overloads)
- `disjoint` (2 overloads)
- `dwithin` (2 overloads)
- `geoEquals`
- `intersects` (2 overloads)
- `isEmpty` (2 overloads)
- `makePoint` (2 overloads)
- `orderingEquals`
- `pointN`
- `relate` (2 overloads)
- `touches` (2 overloads)

### `geo/050_geoset.in.sql` — 4 missing of 54 addressable (93% covered)

- `setDistanceOpr` (6 overloads)
- `setUnionFinal` (4 overloads)
- `setUnionTransition` (4 overloads)
- `unnest` (2 overloads)

### `geo/051_stbox.in.sql` — 3 missing of 85 addressable (96% covered)

- `box2d`
- `extentCombine`
- `extentTransition`

### `geo/052_tgeo.in.sql` — 1 missing of 74 addressable (99% covered)

- `unnest` (2 overloads)

### `geo/052_tpoint.in.sql` — 1 missing of 75 addressable (99% covered)

- `unnest` (2 overloads)

### `geo/053_tpoint_inout.in.sql` — 15 missing of 36 addressable (58% covered)

- `asGeoJSON` (2 overloads)
- `geographyFromBinary`
- `geographyFromEWKB`
- `geographyFromEWKT`
- `geographyFromGeoJSON`
- `geographyFromHexEWKB`
- `geographyFromHexWKB`
- `geographyFromText`
- `geometryFromBinary`
- `geometryFromEWKB`
- `geometryFromEWKT`
- `geometryFromGeoJSON`
- `geometryFromHexEWKB`
- `geometryFromHexWKB`
- `geometryFromText`

### `geo/056_tpoint_spatialfuncs.in.sql` — 1 missing of 35 addressable (97% covered)

- `transformGK` (2 overloads)

### `geo/064_tgeo_distance.in.sql` — 2 missing of 6 addressable (67% covered)

- `nearestApproachDistanceOpr` (10 overloads)
- `tDistanceOpr` (6 overloads)

### `geo/064_tpoint_distance.in.sql` — 2 missing of 6 addressable (67% covered)

- `nearestApproachDistanceOpr` (15 overloads)
- `tDistanceOpr` (6 overloads)

### `geo/068_tgeo_aggfuncs.in.sql` — 10 missing of 11 addressable (9% covered)

- `appendInstantTransition` (6 overloads)
- `appendSequenceFinal` (2 overloads)
- `appendSequenceTransition` (2 overloads)
- `extentTransition` (2 overloads)
- `mergeFinal` (2 overloads)
- `mergeTransition` (2 overloads)
- `tCountFinal` (2 overloads)
- `tCountTransition` (2 overloads)
- `wCountFinal` (2 overloads)
- `wCountTransition` (2 overloads)

### `geo/068_tpoint_aggfuncs.in.sql` — 13 missing of 14 addressable (7% covered)

- `appendInstantTransition` (6 overloads)
- `appendSequenceFinal` (2 overloads)
- `appendSequenceTransition` (2 overloads)
- `extentTransition` (2 overloads)
- `mergeFinal` (2 overloads)
- `mergeTransition` (2 overloads)
- `tCentroidCombine`
- `tCentroidFinal`
- `tCentroidTransition`
- `tCountFinal` (2 overloads)
- `tCountTransition` (2 overloads)
- `wCountFinal` (2 overloads)
- `wCountTransition` (2 overloads)

### `geo/076_tpoint_analytics.in.sql` — 2 missing of 24 addressable (92% covered)

- `reachabilityFilterAggFinal` (2 overloads)
- `reachabilityFilterAggTransition` (2 overloads)

### `geo/078_tpoint_datagen.in.sql` — 1 missing of 1 addressable (0% covered)

- `createTrip`

### `geo/079_tgeo_deprecated.in.sql` — 2 missing of 13 addressable (85% covered)

- `create_trip`
- `transform_gk` (2 overloads)

### `h3/250_h3index.in.sql` — 1 missing of 18 addressable (94% covered)

- `h3indexFromBinary`

### `h3/251_h3indexset.in.sql` — 3 missing of 37 addressable (92% covered)

- `setUnionFinal` (2 overloads)
- `setUnionTransition` (2 overloads)
- `unnest`

### `h3/253_th3index.in.sql` — 1 missing of 86 addressable (99% covered)

- `unnest`

### `h3/255_th3index_spatialfuncs.in.sql` — 1 missing of 7 addressable (86% covered)

- `h3Split` (2 overloads)

### `h3/261_th3index_aggfuncs.in.sql` — 10 missing of 11 addressable (9% covered)

- `appendInstantTransition` (3 overloads)
- `appendSequenceFinal`
- `appendSequenceTransition`
- `extentTransition`
- `mergeFinal`
- `mergeTransition`
- `tCountFinal`
- `tCountTransition`
- `wCountFinal`
- `wCountTransition`

### `h3/272_th3index_gist.in.sql` — 2 missing of 2 addressable (0% covered)

- `h3indexset_gist_consistent`
- `th3index_gist_consistent`

### `json/450_jsonbset.in.sql` — 3 missing of 33 addressable (91% covered)

- `setUnionFinal` (2 overloads)
- `setUnionTransition` (2 overloads)
- `unnest`

### `json/451_jsonbset_jsonfuncs.in.sql` — 24 missing of 40 addressable (40% covered)

- `jsonbsetArrayElement`
- `jsonbsetArrayElementOpr`
- `jsonbsetArrayElementText`
- `jsonbsetArrayElementTextOpr`
- `jsonbsetExists`
- `jsonbsetExistsAll`
- `jsonbsetExistsAny`
- `jsonbsetExtractPathOpr`
- `jsonbsetExtractPathTextOpr`
- `jsonbsetObjectField`
- `jsonbsetObjectFieldOpr`
- `jsonbsetObjectFieldText`
- `jsonbsetObjectFieldTextOpr`
- `jsonbsetPathExists`
- `jsonbsetPathExistsOpr`
- `jsonbsetPathExistsTz`
- `jsonbsetPathMatch`
- `jsonbsetPathMatchOpr`
- `jsonbsetPathMatchTz`
- `jsonbsetPathQueryArray`
- `jsonbsetPathQueryArrayTz`
- `jsonbsetPathQueryFirst`
- `jsonbsetPathQueryFirstTz`
- `jsonbsetSetLax`

### `json/452_tjsonb.in.sql` — 3 missing of 81 addressable (96% covered)

- `jsonbFromText`
- `jsonpathFromText`
- `unnest`

### `json/453_jsonb_jsonfuncs.in.sql` — 10 missing of 46 addressable (78% covered)

- `jsonbPathExists`
- `jsonbPathExistsTz`
- `jsonbPathMatch`
- `jsonbPathMatchTz`
- `jsonbPathQuery`
- `jsonbPathQueryArray`
- `jsonbPathQueryArrayTz`
- `jsonbPathQueryFirst`
- `jsonbPathQueryFirstTz`
- `jsonbPathQueryTz`

### `json/454_tjsonb_jsonfuncs.in.sql` — 11 missing of 50 addressable (78% covered)

- `tjsonArrayElementOpr`
- `tjsonExtractPathOpr`
- `tjsonObjectFieldOpr`
- `tjsonbArrayElementOpr`
- `tjsonbArrayElementTextOpr`
- `tjsonbExtractPathOpr`
- `tjsonbExtractPathTextOpr`
- `tjsonbObjectFieldOpr`
- `tjsonbObjectFieldTextOpr`
- `tjsonbPathExistsOpr`
- `tjsonbPathMatchOpr`

### `json/464_tjsonb_aggfuncs.in.sql` — 10 missing of 11 addressable (9% covered)

- `appendInstantTransition` (3 overloads)
- `appendSequenceFinal`
- `appendSequenceTransition`
- `extentTransition`
- `mergeFinal`
- `mergeTransition`
- `tCountFinal`
- `tCountTransition`
- `wCountFinal`
- `wCountTransition`

### `json/466_tjsonb_gist.in.sql` — 2 missing of 2 addressable (0% covered)

- `tjsonb_gist_compress`
- `tjsonb_gist_consistent`

### `npoint/301_npointset.in.sql` — 3 missing of 41 addressable (93% covered)

- `setUnionFinal` (2 overloads)
- `setUnionTransition` (2 overloads)
- `unnest`

### `npoint/302_tnpoint.in.sql` — 1 missing of 91 addressable (99% covered)

- `unnest`

### `npoint/311_tnpoint_gin.in.sql` — 3 missing of 3 addressable (0% covered)

- `tnpoint_gin_extract_query`
- `tnpoint_gin_extract_value`
- `tnpoint_gin_triconsistent`

### `npoint/314_tnpoint_aggfuncs.in.sql` — 12 missing of 13 addressable (8% covered)

- `appendInstantTransition` (3 overloads)
- `appendSequenceFinal`
- `appendSequenceTransition`
- `extentTransition`
- `mergeFinal`
- `mergeTransition`
- `tCentroidFinal`
- `tCentroidTransition`
- `tCountFinal`
- `tCountTransition`
- `wCountFinal`
- `wCountTransition`

### `npoint/322_tnpoint_gist.in.sql` — 4 missing of 4 addressable (0% covered)

- `npointset_gist_consistent`
- `npointset_gist_distance`
- `tnpoint_gist_consistent`
- `tnpoint_gist_distance`

### `pointcloud/399_pointcloud_schemas.in.sql` — 2 missing of 5 addressable (60% covered)

- `pointCloudFormatsInsert`
- `pointCloudFormatsSync`

### `pointcloud/400_pcset.in.sql` — 8 missing of 58 addressable (86% covered)

- `pcpatchFromBinary`
- `pcpatchFromHexWKB`
- `pcpointFromBinary`
- `pcpointFromHexWKB`
- `pointN`
- `setUnionFinal` (4 overloads)
- `setUnionTransition` (4 overloads)
- `unnest` (2 overloads)

### `pointcloud/410_tpcbox.in.sql` — 6 missing of 66 addressable (91% covered)

- `tpcboxT`
- `tpcboxUnion`
- `tpcboxX`
- `tpcboxXT`
- `tpcboxZ`
- `tpcboxZT`

### `pointcloud/420_tpcpoint.in.sql` — 4 missing of 94 addressable (96% covered)

- `atTpcbox`
- `minusTpcbox`
- `pcpoint` (3 overloads)
- `unnest`

### `pointcloud/430_tpcpatch.in.sql` — 6 missing of 99 addressable (94% covered)

- `atTpcbox`
- `atTpcboxFine`
- `minusTpcbox`
- `minusTpcboxFine`
- `pcpatch` (2 overloads)
- `unnest`

### `pointcloud/435_tpc_boxops.in.sql` — 6 missing of 12 addressable (50% covered)

- `mergeEachNTpcboxes` (2 overloads)
- `mergeNTpcboxes` (2 overloads)
- `mergeQueryTpcboxes` (2 overloads)
- `splitEachNTpcboxes` (2 overloads)
- `splitNTpcboxes` (2 overloads)
- `tpcboxes` (2 overloads)

### `pointcloud/438_tpc_distance.in.sql` — 3 missing of 4 addressable (25% covered)

- `tpcbox_gist_distance`
- `tpcpatch_gist_distance`
- `tpcpoint_gist_distance`

### `pointcloud/439_tpc_gist.in.sql` — 7 missing of 7 addressable (0% covered)

- `tpc_gist_compress`
- `tpcbox_gist_consistent`
- `tpcbox_gist_penalty`
- `tpcbox_gist_picksplit`
- `tpcbox_gist_same`
- `tpcbox_gist_sortsupport`
- `tpcbox_gist_union`

### `pointcloud/440_tpc_spgist.in.sql` — 2 missing of 2 addressable (0% covered)

- `tpc_spgist_compress`
- `tpcbox_spgist_compress`

### `pointcloud/441_tpc_aggfuncs.in.sql` — 15 missing of 16 addressable (6% covered)

- `appendInstantTransition` (6 overloads)
- `appendSequenceFinal` (2 overloads)
- `appendSequenceTransition` (2 overloads)
- `extentCombine`
- `extentTransition` (3 overloads)
- `mergeFinal` (2 overloads)
- `mergeTransition` (2 overloads)
- `tCountFinal` (2 overloads)
- `tCountTransition` (2 overloads)
- `tDensityFinal`
- `tDensityTransition`
- `tNumPointsFinal`
- `tNumPointsTransition`
- `wCountFinal` (2 overloads)
- `wCountTransition` (2 overloads)

### `pose/100_pose.in.sql` — 6 missing of 41 addressable (85% covered)

- `geodpose` (3 overloads)
- `point`
- `poseFromGeoPose`
- `poseNormalize`
- `quaternion`
- `ypr`

### `pose/101_poseset.in.sql` — 3 missing of 44 addressable (93% covered)

- `setUnionFinal` (2 overloads)
- `setUnionTransition` (2 overloads)
- `unnest`

### `pose/102_tpose.in.sql` — 3 missing of 102 addressable (97% covered)

- `asGeoPoseStreamElement`
- `tposeFromGeoPose`
- `unnest`

### `pose/111_tpose_aggfuncs.in.sql` — 10 missing of 11 addressable (9% covered)

- `appendInstantTransition` (3 overloads)
- `appendSequenceFinal`
- `appendSequenceTransition`
- `extentTransition`
- `mergeFinal`
- `mergeTransition`
- `tCountFinal`
- `tCountTransition`
- `wCountFinal`
- `wCountTransition`

### `pose/120_geopose_frames.in.sql` — 4 missing of 4 addressable (0% covered)

- `geoPoseFrameIsGeographic`
- `geoPoseFrameName`
- `geoPoseFrameSRID`
- `geoPoseFrames`

### `pose/122_tpose_gist.in.sql` — 4 missing of 4 addressable (0% covered)

- `poseset_gist_consistent`
- `poseset_gist_distance`
- `tpose_gist_consistent`
- `tpose_gist_distance`

### `posechain/550_posechain.in.sql` — 6 missing of 37 addressable (84% covered)

- `appendPose`
- `endPose`
- `point`
- `poseN`
- `poses`
- `startPose`

### `posechain/551_posechainset.in.sql` — 3 missing of 44 addressable (93% covered)

- `setUnionFinal` (2 overloads)
- `setUnionTransition` (2 overloads)
- `unnest`

### `posechain/552_tposechain.in.sql` — 1 missing of 93 addressable (99% covered)

- `unnest`

### `posechain/561_tposechain_aggfuncs.in.sql` — 10 missing of 11 addressable (9% covered)

- `appendInstantTransition` (4 overloads)
- `appendSequenceFinal`
- `appendSequenceTransition`
- `extentTransition`
- `mergeFinal`
- `mergeTransition`
- `tCountFinal`
- `tCountTransition`
- `wCountFinal`
- `wCountTransition`

### `posechain/572_tposechain_gist.in.sql` — 4 missing of 4 addressable (0% covered)

- `posechainset_gist_consistent`
- `posechainset_gist_distance`
- `tposechain_gist_consistent`
- `tposechain_gist_distance`

### `quadbin/350_quadbin.in.sql` — 1 missing of 18 addressable (94% covered)

- `quadbinFromBinary`

### `quadbin/351_quadbinset.in.sql` — 3 missing of 37 addressable (92% covered)

- `setUnionFinal` (2 overloads)
- `setUnionTransition` (2 overloads)
- `unnest`

### `quadbin/353_tquadbin.in.sql` — 1 missing of 86 addressable (99% covered)

- `unnest`

### `quadbin/355_tquadbin_spatialfuncs.in.sql` — 1 missing of 13 addressable (92% covered)

- `quadbinSplit` (2 overloads)

### `quadbin/361_tquadbin_aggfuncs.in.sql` — 10 missing of 11 addressable (9% covered)

- `appendInstantTransition` (3 overloads)
- `appendSequenceFinal`
- `appendSequenceTransition`
- `extentTransition`
- `mergeFinal`
- `mergeTransition`
- `tCountFinal`
- `tCountTransition`
- `wCountFinal`
- `wCountTransition`

### `quadbin/372_tquadbin_gist.in.sql` — 2 missing of 2 addressable (0% covered)

- `quadbinset_gist_consistent`
- `tquadbin_gist_consistent`

### `raster/500_raster.in.sql` — 15 missing of 93 addressable (84% covered)

- `rasterUnionCombine`
- `rasterUnionDeserialize`
- `rasterUnionFinal` (4 overloads)
- `rasterUnionSerialize`
- `rasterUnionTransition` (4 overloads)
- `sameAlignmentCombine`
- `sameAlignmentDeserialize`
- `sameAlignmentFinal`
- `sameAlignmentSerialize`
- `sameAlignmentTransition`
- `summaryStatsAggCombine`
- `summaryStatsAggDeserialize`
- `summaryStatsAggFinal` (2 overloads)
- `summaryStatsAggSerialize`
- `summaryStatsAggTransition` (2 overloads)

### `rgeo/150_trgeo.in.sql` — 1 missing of 98 addressable (99% covered)

- `unnest`

### `rgeo/168_trgeo_aggfuncs.in.sql` — 10 missing of 11 addressable (9% covered)

- `appendInstantTransition` (3 overloads)
- `appendSequenceFinal`
- `appendSequenceTransition`
- `extentTransition`
- `mergeFinal`
- `mergeTransition`
- `tCountFinal`
- `tCountTransition`
- `wCountFinal`
- `wCountTransition`

### `rgeo/173_trgeo_gist.in.sql` — 2 missing of 2 addressable (0% covered)

- `trgeometry_gist_consistent`
- `trgeometry_gist_distance`

### `rgeo/175_trgeo_geom_clip.in.sql` — 2 missing of 2 addressable (0% covered)

- `_trgeometry_geom_clip_polygon`
- `_trgeometry_geom_clip_polygon_posed`

### `s2cell/600_s2cell.in.sql` — 1 missing of 17 addressable (94% covered)

- `s2cellFromBinary`

### `s2cell/601_s2cellset.in.sql` — 3 missing of 37 addressable (92% covered)

- `setUnionFinal` (2 overloads)
- `setUnionTransition` (2 overloads)
- `unnest`

### `s2cell/603_ts2cell.in.sql` — 1 missing of 86 addressable (99% covered)

- `unnest`

### `s2cell/605_ts2cell_spatialfuncs.in.sql` — 1 missing of 13 addressable (92% covered)

- `s2Split` (2 overloads)

### `s2cell/611_ts2cell_aggfuncs.in.sql` — 10 missing of 11 addressable (9% covered)

- `appendInstantTransition` (3 overloads)
- `appendSequenceFinal`
- `appendSequenceTransition`
- `extentTransition`
- `mergeFinal`
- `mergeTransition`
- `tCountFinal`
- `tCountTransition`
- `wCountFinal`
- `wCountTransition`

### `s2cell/622_ts2cell_gist.in.sql` — 2 missing of 2 addressable (0% covered)

- `s2cellset_gist_consistent`
- `ts2cell_gist_consistent`

### `temporal/001_set.in.sql` — 4 missing of 58 addressable (93% covered)

- `setUnionCombine`
- `setUnionFinal` (12 overloads)
- `setUnionTransition` (12 overloads)
- `unnest` (6 overloads)

### `temporal/003_span.in.sql` — 1 missing of 55 addressable (98% covered)

- `range` (4 overloads)

### `temporal/007_spanset.in.sql` — 1 missing of 69 addressable (99% covered)

- `multirange` (4 overloads)

### `temporal/011_span_gist.in.sql` — 8 missing of 8 addressable (0% covered)

- `span_gist_consistent` (5 overloads)
- `span_gist_distance` (5 overloads)
- `span_gist_fetch`
- `span_gist_penalty`
- `span_gist_picksplit`
- `span_gist_same` (5 overloads)
- `span_gist_sortsupport`
- `span_gist_union`

### `temporal/011_span_spgist.in.sql` — 12 missing of 12 addressable (0% covered)

- `bigintspan_spgist_config`
- `datespan_spgist_config`
- `floatspan_spgist_config`
- `intspan_spgist_config`
- `span_kdtree_choose`
- `span_kdtree_inner_consistent`
- `span_kdtree_picksplit`
- `span_quadtree_choose`
- `span_quadtree_inner_consistent`
- `span_quadtree_picksplit`
- `span_spgist_leaf_consistent`
- `tstzspan_spgist_config`

### `temporal/012_spanset_gist.in.sql` — 2 missing of 2 addressable (0% covered)

- `span_gist_consistent` (5 overloads)
- `spanset_gist_compress`

### `temporal/012_spanset_spgist.in.sql` — 1 missing of 1 addressable (0% covered)

- `spanset_spgist_compress`

### `temporal/013_set_gist.in.sql` — 3 missing of 3 addressable (0% covered)

- `set_gist_compress`
- `span_gist_consistent` (5 overloads)
- `span_gist_distance` (5 overloads)

### `temporal/013_set_spgist.in.sql` — 7 missing of 7 addressable (0% covered)

- `bigintset_spgist_config`
- `floatset_spgist_config`
- `intset_spgist_config`
- `set_gin_extract_query` (3 overloads)
- `set_gin_extract_value` (3 overloads)
- `set_gin_triconsistent` (3 overloads)
- `set_spgist_compress`

### `temporal/015_span_aggfuncs.in.sql` — 8 missing of 8 addressable (0% covered)

- `extentCombine` (5 overloads)
- `extentTransition` (20 overloads)
- `spanUnionCombine`
- `spanUnionFinal` (5 overloads)
- `spanUnionTransition` (5 overloads)
- `spansetUnionCombine`
- `spansetUnionFinal` (5 overloads)
- `spansetUnionTransition` (5 overloads)

### `temporal/021_tbox.in.sql` — 2 missing of 58 addressable (97% covered)

- `extentCombine`
- `extentTransition`

### `temporal/022_temporal.in.sql` — 3 missing of 120 addressable (98% covered)

- `mobilitydbFullVersion`
- `mobilitydbVersion`
- `unnest` (5 overloads)

### `temporal/040_temporal_aggfuncs.in.sql` — 35 missing of 36 addressable (3% covered)

- `appendInstantTransition` (15 overloads)
- `appendSequenceFinal` (5 overloads)
- `appendSequenceTransition` (5 overloads)
- `extentTransition` (5 overloads)
- `mergeCombine`
- `mergeFinal` (5 overloads)
- `mergeTransition` (5 overloads)
- `tAndCombine`
- `tAndFinal`
- `tAndTransition`
- `tAvgCombine`
- `tAvgFinal` (3 overloads)
- `tAvgTransition` (3 overloads)
- `tCountCombine`
- `tCountFinal` (9 overloads)
- `tCountTransition` (9 overloads)
- `tDensityCombine`
- `tMaxCombine`
- `tMaxFinal` (4 overloads)
- `tMaxTransition` (4 overloads)
- `tMinCombine`
- `tMinFinal` (4 overloads)
- `tMinTransition` (4 overloads)
- `tNumPointsCombine`
- `tOrCombine`
- `tOrFinal`
- `tOrTransition`
- `tSumCombine`
- `tSumFinal` (3 overloads)
- `tSumTransition` (3 overloads)
- `wAvgCombine`
- `wCountCombine`
- `wMaxCombine`
- `wMinCombine`
- `wSumCombine`

### `temporal/042_temporal_waggfuncs.in.sql` — 10 missing of 10 addressable (0% covered)

- `wAvgFinal` (3 overloads)
- `wAvgTransition` (3 overloads)
- `wCountFinal` (3 overloads)
- `wCountTransition` (3 overloads)
- `wMaxFinal` (3 overloads)
- `wMaxTransition` (3 overloads)
- `wMinFinal` (3 overloads)
- `wMinTransition` (3 overloads)
- `wSumFinal` (3 overloads)
- `wSumTransition` (3 overloads)

### `temporal/046_temporal_analytics.in.sql` — 2 missing of 8 addressable (75% covered)

- `reachabilityFilterAggFinal`
- `reachabilityFilterAggTransition`

### `temporal/048_temporal_deprecated.in.sql` — 2 missing of 4 addressable (50% covered)

- `mobilitydb_full_version`
- `mobilitydb_version`

## Appendix B — Out of scope (PG-only, no DuckDB equivalent)

These entries are PG-specific helpers — index opclasses, aggregate transition/combine/final/serialize callbacks, planner hooks (`_sel`, `_joinsel`, `_supportfn`, `_analyze`), text/binary I/O helpers (`_in`, `_out`, `_recv`, `_send`), type modifier helpers, the `999_oid_cache` PG catalog hook, and PG geometric type constructors (`019_geo_constructors`).  None of them have DuckDB equivalents and they should not be implemented; listed here only for completeness.

### Whole sections excluded

| Section | Names |
|---|---:|
| `geo/073_tgeo_gist.in.sql` | 16 |
| `geo/073_tpoint_gist.in.sql` | 5 |
| `geo/074_tgeo_spgist.in.sql` | 10 |
| `temporal/019_geo_constructors.in.sql` | 7 |
| `temporal/043_temporal_gist.in.sql` | 20 |
| `temporal/044_temporal_spgist.in.sql` | 10 |
| `temporal/999_oid_cache.in.sql` | 1 |

### PG helpers inside active sections

| Section | PG helpers |
|---|---:|
| `cbuffer/200_cbuffer.in.sql` | 4 |
| `cbuffer/201_cbufferset.in.sql` | 4 |
| `cbuffer/202_tcbuffer.in.sql` | 5 |
| `geo/050_geoset.in.sql` | 9 |
| `geo/051_stbox.in.sql` | 6 |
| `geo/052_tgeo.in.sql` | 10 |
| `geo/052_tpoint.in.sql` | 8 |
| `geo/054_tgeo_compops.in.sql` | 1 |
| `h3/250_h3index.in.sql` | 4 |
| `h3/251_h3indexset.in.sql` | 4 |
| `h3/253_th3index.in.sql` | 4 |
| `json/450_jsonbset.in.sql` | 4 |
| `json/452_tjsonb.in.sql` | 4 |
| `npoint/300_npoint.in.sql` | 8 |
| `npoint/301_npointset.in.sql` | 4 |
| `npoint/302_tnpoint.in.sql` | 4 |
| `pointcloud/400_pcset.in.sql` | 8 |
| `pointcloud/410_tpcbox.in.sql` | 4 |
| `pointcloud/420_tpcpoint.in.sql` | 6 |
| `pointcloud/430_tpcpatch.in.sql` | 4 |
| `pose/100_pose.in.sql` | 4 |
| `pose/101_poseset.in.sql` | 4 |
| `pose/102_tpose.in.sql` | 5 |
| `posechain/550_posechain.in.sql` | 4 |
| `posechain/551_posechainset.in.sql` | 4 |
| `posechain/552_tposechain.in.sql` | 5 |
| `quadbin/350_quadbin.in.sql` | 4 |
| `quadbin/351_quadbinset.in.sql` | 4 |
| `quadbin/353_tquadbin.in.sql` | 4 |
| `raster/500_raster.in.sql` | 4 |
| `rgeo/150_trgeo.in.sql` | 5 |
| `s2cell/600_s2cell.in.sql` | 4 |
| `s2cell/601_s2cellset.in.sql` | 4 |
| `s2cell/603_ts2cell.in.sql` | 4 |
| `temporal/001_set.in.sql` | 29 |
| `temporal/002_set_ops.in.sql` | 1 |
| `temporal/003_span.in.sql` | 22 |
| `temporal/007_spanset.in.sql` | 20 |
| `temporal/015_span_aggfuncs.in.sql` | 2 |
| `temporal/021_tbox.in.sql` | 6 |
| `temporal/022_temporal.in.sql` | 18 |
| `temporal/030_temporal_compops.in.sql` | 1 |
| `temporal/033_temporal_topops.in.sql` | 1 |
| `temporal/040_temporal_aggfuncs.in.sql` | 2 |

