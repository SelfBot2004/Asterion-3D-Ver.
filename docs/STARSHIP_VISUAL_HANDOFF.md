# Asterion Starship visual handoff

This is the master index for the exterior artwork pass. It describes how the civilian vehicles should read on screen, not how their real systems work. Do not use private reference images as textures, or commit private models, photos or APKs here.

## Evidence and art decisions

| Area | Use in the game | Keep out or hold |
| --- | --- | --- |
| Ship 28 hull and nose | Straight steel barrel flowing into a rounded point. Expose the outline under a flat material before editing; use soft reflections to show the curve. | No stretch on mixed-variant or poorly aligned photos. Do not infer shape from bright reflections. |
| Forward flaps | Broad clipped wedges with a long diagonal, blunt outer ends and nearly straight lower edges. In the oblique view the far flap should narrow naturally. | No rounded tabs or guessed hinge depth. Do not promote a shape change without a matched comparison. |
| Aft flaps | Taller panels, with a swept shoulder, a straight outer run and a flat end, legible against both finishes. | Don't interpret one dark edge as a recess or copy a tile patch whose position is uncertain. |
| Heat shield and surface finish | Coherent graphite face at distance, subtle tile marks near camera. Test under warm and cool grazing light. Optional, fictional localized wear sits on a separate material control, off by default. | No copied streaks or exact tile maps. The wider wear photo and its crop/annotated edit are one observation. No causal damage claim. |
| Booster exterior | Read as a continuous steel body; preserve the lighter skirt against the shaded base. Match the contrast under neutral daylight before grading the image. | No dimensions, unseen construction, or identity assigned from the crop or partially obscured configuration. |
| Raptor display artwork | Distinguish weathered olive-bronze, grey-green with sparse warm marks, and satin charcoal. Use abstract, nonfunctional surface relief for busy silver details and sparse bright fittings. Keep narrow bell highlights and dark recesses. | No fitting functions, component tracing, routing, engine configuration extraction or performance values. Display stands, ties and braces belong to props. |
| Hotstage exterior | Use the sealed cosmetic Charcoal Belt as the first presentation candidate; keep Satin Rims as the comparison. The collar should read as a single understated band. | No true openings, functional interfaces, operating animation or staging details. Keep the two existing detail tiers aligned. |
| Variant evidence | Prefer dated images with separate framing and a reliable variant ID. Label crops and lighting references separately. | Ship 24 and Ship 42 pictures are not Ship 28 evidence. Reposts, slides and renders do not settle uncertain features. |

Sources and earlier decisions: [Ship 28 photo provenance](SHIP28_VISUAL_RESEARCH.md), [Starship reference checklist](STARSHIP_EXTERIOR_ART_CHECKLIST.md), [Raptors and booster underside, including the 17-image register](RAPTOR_AND_BOOSTER_EXTERIOR_REFERENCES.md), [visual QA baseline](ASSET_VISUAL_QA.md). See the private handoff for the actual meshes. The weather control's off-state previously restored the test images pixel for pixel, and four cosmetic collar exports previously passed import. Neither result verifies a new model revision or a phone build.

## 01:50–02:00 UK: one parallel modelling pass

Take untouched copies of the private Blender candidates. Record the input revisions. Six non-overlapping lanes:

1. **Hull finish:** tune satin steel without changing the profile; compare under matched light.
2. **Flaps:** improve the visible material separation and test a matched silhouette. Keep geometry unchanged where photos are inconclusive.
3. **Tiles:** tune near detail against the full-ship view and test a slow orbit for shimmer.
4. **Booster skirt:** improve the neutral light-to-dark transition without copying internal layout.
5. **Engine display:** produce a material study with the three visible finish families on generic, nonfunctional display forms; do not reconstruct the hardware.
6. **Hotstage exterior:** check the existing sealed Charcoal Belt and Satin Rims under the same exposure in isolation and at full-stack distance. Only promote a clearly better finish.

Each lane works in a separate private candidate folder. Finish one small edit before starting another. Compare baseline versus candidate at the same camera and exposure; use front, side, and three-quarter if time allows. Check silhouette and material at portrait scale, then perform a high/low toggle where applicable. Log **pass**, **hold**, or **not run** (including Blender, engine-import and phone checks separately). Do not merge or modify a live build during the sprint. Stop at 02:00 UK and report verified candidates and any unfinished checks; never promote untested work just to meet the clock.

## How later passes run

Start from the next held item with verified new evidence or a reproducible visual fault. Assign independent assets, make a reversible edit, render both versions, and keep only a demonstrated improvement. Record a concrete reason to stop: no independent reference, no visible improvement, a regression, or an expired time box. This can be rerun; it is not an indefinite agent loop.
