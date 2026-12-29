# Last Work Report

## 結論

本輪在全 repository audit 規劃之後，進一步補查 Humanoit 的 App engine selection、Momentum body rig、Epic pose/deform pipeline 與 whole-body inverse-dynamics/support path，並將 source-level evidence 寫入 SOURCE_LOWER_LAYER_AUDIT.md §17。

這些工作仍屬 source analysis；Body/MHR、Rig/Pose、Dynamics 均標示 PARTIAL，沒有任何 Numanoit production implementation 開始。

## 查核基準

- Numanoit repo: https://github.com/einekuhmachtmuh/Numanoit
- 本輪 source-analysis 更新前 main HEAD：68d60f9c793a2ebf9347684961ba2a9b5d6a4315
- 本輪 source-analysis 更新前 tree：08be775d14997d25c730c976947edea994c0ee50
- Humanoit source pin：azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4
- Humanoit tree census: 3,097 entries, not truncated; full source audit still PARTIAL.

## New source findings

1. src/app/models.js has two distinct engine routes: Epic and Momentum. Do not unify their model data contracts by assumption.
2. Momentum src/body/rig.js uses 127-joint state, sparse parameter rows, 750 corrective features, 3,000 ReLU hidden values, 3×4 affine palette and up to 8 skin influences.
3. Epic src/posing/index.js contains hierarchical pose forward transforms, affine skin palette, sparse weighted deformation, corrective processing, foot-lock, arm-clearance, surface-relief and ground correction. src/posing/skin.js uses a separate 54,412-vertex / 342-bone / 243,038-entry shape-dependent skin table with 16 Float32 coefficients per entry.
4. Whole-body support audit composes bindBody, finite-difference body momentum, centred momentum, causal normal support, nonlinear sole pressure/CoP distribution, friction-cone traction, ankle mechanics and explicit residual reporting.
5. Several selected callers and tests were identified; the source audit is still incomplete and none of these tests was run.

## Important model-data restriction

tests/body/engine.test.mjs requires body/momentum.fmr, which is excluded under the no-MHR/private model asset rule. The Epic posing/skin-v1.bin is also a model-data dependency whose generation and redistribution provenance remain unresolved. Neither may be copied into Numanoit. Native validation must use Numanoit-owned synthetic/procedural datasets and independent oracles.

## Updated docs

- SOURCE_LOWER_LAYER_AUDIT.md: added §17 with engine separation, rig/pose scalar path, model data and support inverse-dynamics flow.
- SOURCE_DECOMPOSITION_PLAN.md: Body/MHR, Rig/Pose and Dynamics coverage updated to PARTIAL with remaining closure.
- WORK_STATUS.md: source-analysis baseline and coverage updated.
- WORK_LOG.md: appended this round.
- LAST_WORK_REPORT.md: refreshed handoff.

The global implementation-readiness hard gate remains active. No Numanoit production source/build/test code was added. No tests, UCRT64 build, Windows/D3D runtime, Blender round-trip, or 7-Zip invocation was performed.
