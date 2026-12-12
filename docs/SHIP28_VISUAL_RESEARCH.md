# Ship 28 exterior art: tile coverage and proportions

Research pass: 12 December 2026. Scope: the existing **Ship 28** visual model for Asterion 3D. Do not transfer source observations between Ship 28, Ship 42, Starhopper, or any booster. This note documents game-art decisions, not a dimensional model or engineering reference. This public repo holds notes and links only, not the private assets or source photo files.

## Photo register

| Source | What the frame supports | Where it stops |
| --- | --- | --- |
| [19 Feb 2024, ground oblique 53540383444](https://www.flickr.com/photos/193979408@N08/53540383444/) | Pale metal against a dark tiled field; broad, stepped edge and darker shoulder toward the nose. Useful for comparing the forward silhouette. | At this angle an exposed edge looks wider or narrower as the side rolls away. Not an opposite-side reference or a scale reference. |
| [19 Feb 2024, darker tile angle 53540061931](https://www.flickr.com/photos/193979408@N08/53540061931/) | Dark field stays grouped; individual tile outlines read up close. Useful together with a brighter view to distinguish finish from a shadow. | Dark exposure hides some seams; one dark patch cannot establish covered or uncovered metal. |
| [19 Feb 2024, aft angle 53540480595](https://www.flickr.com/photos/193979408@N08/53540480595/) and [second aft angle 53540236863](https://www.flickr.com/photos/193979408@N08/53540236863/) | A near-facing dark strip and local triangular patch show individual tile shapes; the body edge steps into exposed bright metal. | No reliable tile grain on the less visible face. Foreground transport equipment and shadow interrupt the lower edge; do not infer underside shapes from it. |
| [19 Feb 2024, wider ground view 53540240808](https://www.flickr.com/photos/193979408@N08/53540240808/) | Useful for reading the dark field as a whole and checking the narrow body silhouette. | Upper contrast and foreground overlap make it unsuitable for locating an exact forward tile edge. |
| [SpaceX February rollout photograph](https://cdn.mos.cms.futurecdn.net/PPVYGKBRLsnMRvK642SRb8.jpg) and [SpaceX stacking photograph](https://cdn.mos.cms.futurecdn.net/hDwVeapsuHDKem5eojwb5m.jpg) | Two operator images for checking relative visual bulk: forward flaps read smaller than aft flaps. The rollout helps because the exterior is not blended with a booster. | Night glare obscures tips in the rollout; the stacked view is more steeply angled and has structure in the way. Both are appearance references, not measurement views. |

## Tile placement and texture decisions

- **Broad read: keep.** The dated views support a tightly grouped charcoal field on one side, visible hex-like outlines in close-up, and a stepped transition onto pale steel. At distance the dark side reads as a single area, rather than isolated dots.
- **Nose and shoulder: use only evidence visible in multiple views.** Images show a dark rounded tip against the bright-facing side and a less ruler-straight transition around the shoulder than in the current model. They do not establish an exact wrapped outline, its depth, or symmetry on the unseen side. Keep any paint-only interpretation reversible and label it separately from confirmed coverage.
- **Flaps and aft edge: don’t mirror unknowns.** Preserve the contrast between the exposed-metal and dark faces. Don’t extend a strip observed on a single face onto its reverse or around the underside. Don’t add missing tiles, chip patterns or an exact root line from low-contrast patches.
- **Horizontal stripe: not a verified bare-metal gap.** The model can render a more conspicuous straight band than the photos consistently show. Correct how the existing surface reads at distance before changing its physical-looking boundaries. Preserve the close-up detail; don’t tint pale steel as part of the test.

## Proportions and the underbody

- Compare the full silhouette first, then nose and flap shapes as separate questions. A low ground shot can shrink the visible nose or alter flap span through foreshortening. Judge direction of change only when two useful views agree; keep camera distance, angle, framing and lighting identical in model A/Bs.
- Keep the already-reviewed angular forward-flap candidate; the visible aft flap should still read fuller. There is no verified evidence here to stretch the hull, scale the nose or bulk up the flaps. Do not treat more dramatic framing as evidence of a geometry correction.
- **Visible engine scale: held.** Neither of the dated aft views shows a continuous identifiable outline beneath the body. This is a visibility limit, not evidence that a bell protrudes or does not. Leave the in-game underbody unchanged rather than fit parts using shadows, borrow details from another build, or infer a real arrangement.

## Review and promotion rules

1. Require an exact-variant source and record its date, angle, useful feature and obstruction. A repost without reliable provenance does not decide a change.
2. Use paired near and wide model renders under fixed lighting. Check the silhouette separately so a material change cannot silently change the appearance of the outline.
3. Preserve the previous asset. Keep tests private and separate from the default until they improve the intended view without degrading the close-up.
4. Reject any result that adds detail only because it looks convincing. Mark uncertainty in the register; request complementary views instead of filling in blocked areas.
5. A Blender preview is not proof of engine integration, phone performance or a new APK.
