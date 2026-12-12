# Strict visual QA: Asterion 3D

The QA is intentionally picky. Passing GLB import or a clean silhouette does not prove photo fidelity, and neither proves phone performance.

## Run it

The existing project checks still work without Blender. Standalone from the project root (requires Blender 4.x plus Python with Pillow and NumPy):

    tools/run_asset_visual_qa.sh quick
    tools/run_asset_visual_qa.sh heavy

Heavy: each tier gets 8 full neutral angles, 4 elevated raking-light angles and 4 close views. All tiers use the high-detail tier's common camera framing. Save contact sheets, individual frames, Blender import diagnostics and machine-readable verdicts under the output directory. Defaults to the Ship 28 upper-stage and booster art families. Optional example: `ASTERION_VISUAL_FAMILIES=falcon tools/run_asset_visual_qa.sh heavy`.

For the existing QA runner add `ASTERION_VISUAL_QA=heavy` (optionally set `ASTERION_VISUAL_OUTPUT`). A release run should also set `ASTERION_VISUAL_REQUIRE_APPROVAL=1` and `ASTERION_VISUAL_REVIEW_DIR` to the directory with one JSON approval per family. Run `python3 tools/test_asset_visual_judge.py` for negative and positive fixtures. A failed numeric or import check exits nonzero in either mode; an unapproved review exits nonzero in strict mode.

## 1:1 visible-exterior target for High

Review the exact variant and configuration, not the family resemblance. For each required visible feature in scope, compare matched front/oblique/reverse shots where available: hull outline, flap outline, tile coverage boundaries, and separately visible markings or local patches. The reviewer must identify the source for each judgement, report contradictory views, and log unverified required features. No verified photo of a face means no 1:1 sign-off for it. This is a visual target, not a claim about internal parts or real-world engineering. Photo comparison does not excuse visible differences between render tiers at their intended viewing distances.

## Never mark a model accurate just because the script passes

- **Fail immediately:** missing frame, blank render, clipped full view, missing material/texture, full-view silhouette overlap below 92%, or a mean brightness difference above 27 out of 255 on the shared visible area. These are intentionally conservative art-regression thresholds, not measurements of a vehicle.
- **Requires review:** full-view overlap below 98%, mean brightness difference above 10/255, or missing evidence/approval. Flagged frames need a reason-specific signed-off review. A review cannot waive a hard failure.
- **Critic scores by tier:** exact-variant source evidence, silhouette/proportions, tiles and finish, close detail, distance/LOD, and raking-light artifacts. Score 0 = unsupported/broken, 1 = reject, 2 = hold for corrections, 3 = evidence-backed acceptable, 4 = excellent. Any score ≤1 rejects the tier; the high-detail exterior needs 4/4 in every category; budget tiers need at least 3 at their intended viewing distance and are not 1:1 close-up assets. Copy the exact asset SHA and cite the dated reference for the feature. Link but do not redistribute photographs.
- Explicitly inspect false bands, floaty parts, harsh steel-tile cuts, lost exterior cues, and shiny or dull finish changes at LOD boundaries. Check lights and camera before blaming geometry. Hold any real detail that cannot be seen on the exact variant.
- Orthographic captures are static; this suite does not certify smooth mobile LOD handoff, frame rate, Android rendering, or physical/engineering fidelity. On the target phone, separately record a continuous rotation and gentle zoom through the detail boundaries.

Approval JSON shape (per family, keys high/standard/low/very_low): each tier has `status` (pass/reject), `reviewer`, `input_sha256`, `references` (at least two distinct URLs and complementary angles for the same exact variant; objects with `url,date,variant,angle,visible,limits`), `scores` (the six keys in the Python judge, each with `score,evidence`), `unverified_required_features` (must be an explicitly empty list before approval), and optional `review_findings` mapping an exact automatic warning string to the reason it was accepted. Do not create empty approvals to silence this gate.

# First heavy run: 12 December 2026

128 static renders across the current game art: 2 families × 4 detail tiers × 16 views. Blender 4.3.2, Cycles CPU, 192 × 192 individual frames.

- **Ship 28 upper stage: FAIL.** Eight finish mismatches. Standard, Low and Very Low can change visibly from High around the metal-facing view, especially at 270° and in elevated grazing light. Worst mean change on overlapping visible pixels: 30.1/255; full silhouette overlap stayed at or above 96.99%. The captured differences argue for aligning the finishes before attempting a proportional tweak. See Upper contact sheets 02, 03 and 04.
- **Booster: REVIEW.** No hard automated failures. Small silhouette or brightness changes still require review; the lowest silhouette result was 97.67%. No evidence-backed 1:1 sign-off.
- **Strict visual approval: withheld.** Unknown or obscured features (e.g. the exact placement of the small aft-shoulder patch on Ship 28) were not signed off. Photos and a separate render comparison are needed; a numerical score alone is insufficient.
- **Harness tests:** 11 synthetic tests pass, including blank and clipped captures, pronounced tone change, stale approvals, unresolved detail, same-angle evidence, and near-miss High scoring.
- **Godot:** headless render-profile smoke test passed with isolated user data. It is not a GPU comparison or a phone test. No production models or APK were changed.

This public page documents the private QA runner and test findings. Private game artwork and builds are not published here. See the [Ship 28 visual research register](SHIP28_VISUAL_RESEARCH.md) for exact-variant evidence and unresolved features.
