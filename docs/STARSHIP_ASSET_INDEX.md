# Starship 3D: asset index and load conventions

This is the **documentation index** for the Asterion 3D display assets. The public repository does not host the Blender masters, model exports, release APK or reference images. Paths below describe the project layout to use when assembling the private asset pack, not a claim that the files are published here.

For dated Ship 28 photo evidence, material decisions and proportion checks, see [Ship 28 exterior visual research](SHIP28_VISUAL_RESEARCH.md).

## Load order

1. **Vehicle entry:** select one ship variant and one matching booster display. Select a single detail tier for each, never all their Blender collections at once.
2. **Body and flaps:** the ship visual root owns the hull, nose, and flap meshes. Keep these as named children rather than accumulating a second upper stage when toggling views.
3. **Interstage:** pick one variant's cosmetic collar and attach it to the visual stack anchor. The connector is art only: no copied internal hardware, timing, actuator, or other logic.
4. **Close trim:** mount at most one optional static trim overlay on High. Decorative line accents and sealed dots are not wiring routes or working systems. Low keeps only the body, broad markings and silhouette.
5. **Bell display:** use the matte, nonfunctional ornament in its own model-gallery entry. Do not mount the standalone ornament on the displayed stack as a second underbody mesh.
6. **Pad:** mount one tower, one visible concrete mount and one coastal apron per preset. Mechazilla-inspired catch towers are separate exterior-only variants. No operational catch or stage behaviour is defined by their meshes.

## Folder plan

| Folder | What goes in it | What not to put there |
|---|---|---|
| `art/starship/references/` | Source links, rights, shot date, variant, angle and which feature can be seen. Distinguish ground silhouette photos from closeups used for material. | Source photos without redistribution permission, exact machinery layouts, credentials. |
| `art/starship/ship28/blender/` | Packed authoring master; named collections for hull, tiled skin, forward flaps, aft flaps, materials and cameras. | Hidden duplicate meshes in the default viewport. |
| `art/starship/boosters/blender/` | Satin source and viewer; only one low/medium/high variant visible when opened. | Finished vehicle physics or control logic. |
| `art/starship/interstages/` | Separate unscaled original exterior ornaments; simple collar, open-looking graphic collar and cleaner later-style silhouette. High may include dark graphic recesses; Medium and Low use the same broad colour. | Realistic internal plenum, exhaust routing, operational plumbing or fitted real systems. |
| `art/starship/trim/` | Optionally mount solid covers, short disconnected decorative accents and stable marker silhouettes in the close tier. | Claimed real connector layout or detailed wire routing. |
| `art/starship/ornaments/` | Standalone decorative engine-bell Blender studies, independent of the stack. | Fabrication or internal files. |
| `art/starship/pads/` | Coast art, apron, stepped/squat mount, tower-style variants and two catch silhouettes. Keep originals and cheaper exports separate. | Survey maps, hidden site systems or motion design. |
| `art/material_library/` | Packed optional 2K source library, credits, and masked trials. Blender tooling only. | Generic square tiles on Ship 28, mirrored source-site photos, or full-size library in the APK. |
| `exports/starship/{ship,booster,interstage,trim,pads}/` | GLB build artifacts. Visual roots are Y-up, local origins match their art anchors, and the manifest records hash, tier, intended parent and exclusions. | Blender caches, test fixture images, proofs or licensing notes masquerading as mounted assets. |
| `proofs/starship/` | Wide ground camera, opposite side, nose close, aft close and one real imported view. Use same light and camera before/after. | A camera/lens change presented as a model fix. |

Use simple stable filenames, for example `ship28_upper_high.glb`, `booster10_exterior_medium.glb`, `interstage_graphic_collar_low.glb`, and `catch_tower_steel_high.glb`. Paths above are a migration plan; current playtest loaders still have their existing resource paths. Do not rename or move an existing asset in the game without updating its loader and testing the exact new path.

## What to compare next

- Build a fixed-lens visual proof from the [Ship 28 off-stack ground set](https://www.flickr.com/photos/193979408@N08/sets/72177720314926104/). Keep the darker tile side and brighter steel side in their proper roles.
- Check the apparent torso length and nose/shoulder transition separately. Do not stretch the whole ship based on one short-looking render. First rule out lens distortion, foreshortening and a cropped base. Where the view is obstructed, label the judgement unverified.
- Review the two forward flaps separately from the aft pair. Compare their contour and position at an equivalent visible angle. Keep another ship variant separate if the evidence shows its flaps belong to a different design.
- A single material-only change may fix a misleading bright aft edge. Confirm with an unlit outline first, then a fixed-light crop; save both. Keep close-up refinements out of the cheapest detail tier.
- Verify High imports retain visible heat shield tile colours and that medium/low variants do not share a mutable material override. Test exactly one mounted body per tier switch. Don't claim device performance without a phone test.

Status words: **reference** = source exists; **candidate** = isolated art; **approved** = inspected matched visuals and passed import; **shipped** = present in a named, signed build. Use them on every manifest entry. See [the full backlog](ASTERION_3D_BACKLOG.md) for the development and QA gates.
