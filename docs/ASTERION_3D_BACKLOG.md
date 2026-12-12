# Asterion 3D: development backlog

**Baseline:** signed Android ARM64 playtest 0.2.5, December 2026. This is the 3D project, not the 2D/2.5D Asterion. A check mark means the listed milestone has evidence; it does not imply the whole feature is finished. Priorities: **P0** before the next polished playtest; **P1** before calling the flight sandbox ready; **P2** expansion.

## Verified starting point

- [x] Signed portrait APK; linked arcade training phases, selectable live camera views, manual and height-assist controls, route guide, skip tutorial, saved-flight recovery, and optional activities. Linked phases are not continuous ascent-to-orbit.
- [x] Sea Dragon is playable in an ocean-start arcade scenario: tested Lift, water contact, splash and restart. Actual historical proposal never flew.
- [x] Static Starship Flight 3 high-detail asset has bevelled polygonal tile meshes and a second ground-photo finish pass. Low tiers are intentionally simpler. Neither gameplay accuracy nor exact real-world model fidelity is implied.
- [x] Coastal effect previews and two decorative gantry variants with pickup, stack, catch and demount animations. Previews do not take control of the player’s vehicle.
- [x] Solar catalogue: Sun, all 8 planets, 14 moons, 6 asteroids and Ceres. Eight credited planet maps, banded Saturn rings, a drag/pinch camera, atmosphere rim and three decorative distant galaxy patches. Those maps are not automatically accurate natural-colour renderings.
- [x] Neutron, Electron and Virgin Galactic VSS Unity are gallery exhibits. Falcon 9 has separate land-pad and droneship scenery previews.
- [ ] Install and test an actual A15. Signing, package validation and headless checks do not establish phone rendering or frame rate.

## P0: Make planets look like themselves, not colour-swapped spheres

Use [NASA’s planet pages](https://science.nasa.gov/solar-system/planets/) for physical categories and observable appearance. Keep a per-body ledger: source link, mission/instrument, observation wavelength, visible-light versus enhanced colour, licence, edits, map orientation and gaps. Use the existing [JPL map collection](https://space.jpl.nasa.gov/tmaps/) where appropriate, reading its caveats. Credit every map, including derivative textures. Prefer colour-appropriate photographs over exaggerated contrast. Where a source is incomplete, label the recreated part.

| Body | Exterior and atmosphere acceptance check |
|---|---|
| Mercury | Cratered, muted rocky surface. Use a MESSENGER-derived map with the colour treatment marked. No luminous atmospheric haze: NASA describes an extremely thin exosphere. |
| Venus | Default orbital view shows a cloud-covered disk and soft limb. Put the Magellan radar mosaic behind an explicitly labelled **Radar surface** toggle. It is not what a visible-light camera sees from orbit. |
| Earth | Natural-looking land and ocean colour, separate cloud layer, blue scattering at the limb and a clean terminator. Cloud motion is decorative, not live weather. Don't tint space or ocean with the whole shell. |
| Mars | Distinct volcanic plains, darker markings and season-aware polar cap artwork. Subtle dusty limb; not an Earth-blue atmosphere. Label any dust-storm preset or enhanced colour. |
| Jupiter | Bands and large storms in the cloud tops, not a solid terrain skin. Use a dated, credited composite; representative, not real-time. Check pole placement, band orientation and a plausible cloud-limb transition. |
| Saturn | Muted cloud bands and a separately shaded ring plane. Make ring gaps and viewer-dependent angle readable; check both faces, ring order and the ring shadow where the graphics budget allows. |
| Uranus | Restrained blue-green tones and low contrast, with obvious axial tilt in the wider view. Do not copy Neptune’s darker legacy image palette. Include faint rings only if readable and properly sourced. |
| Neptune | Naturalistic subdued blue, a few justified cloud details, and restrained limb. Label historical false-colour assets if offered as an optional preset. |
| Sun; moons; small bodies | Keep the Sun luminous; don't use a planet day/night terminator. Give prominent moons distinctive surfaces and non-round bodies individual silhouettes. Show airless bodies without glow. Titan can use an opaque haze; Ceres remains a dwarf planet. |

- [ ] Do a side-by-side at identical camera, light and exposure for each body. Inspect nightside, limb, poles and date seam before calling the texture complete.
- [ ] Use a cheap per-body limb pass (Fresnel-style) and directional illumination; only add extra cloud/atmosphere layers where justified. Benchmark per preset; never turn an atmosphere shell into a physical atmosphere or a second planetary map.
- [ ] Keep far stars and galaxies as background art, not selectable objects or destinations. Test 360° seam continuity and a restrained contrast. Label any compressed display scales; preserve a distinct Earth view and avoid implying the catalogue is a navigable solar-system flight.
- [ ] Expand verified image maps and distinct shape art to the Moon, Galilean moons, Titan, Enceladus, Triton, Phobos/Deimos, and selected asteroids first. Do not invent survey geometry or describe a representative texture as a measured map.

## P0: Smooth whole-game level of detail (LOD)

- [ ] Use projected screen size from camera-to-object distance, lens/FOV and actual viewport, not zoom alone. Include flight away from camera, range changes on broadcast cuts, drag, pinch and a full orbit around objects. Preserve stable near/far variants across cameras and avoid remounting multiple models on a single marginal frame.
- [ ] Keep threshold hysteresis and a limited reevaluation cadence. Reuse cached meshes and materials. Keep physical transforms, collisions and simulated off-screen parts completely independent from which render meshes or effects are visible.
- [ ] **Low:** silhouette, broad colour bands/markings, primary movement and readable cues. Bake or omit micro-detail. No individual tiles, tiny decorative poles, hoses, fasteners, fine normal detail or expensive particles. **Medium:** essential exterior divisions and markings. **High:** close-up edges, bevels, trim and selective weathering where references justify them.
- [ ] Preserve the same texture family, UV landmarks, mipmap chain and broad material response across tiers. Prefer a single map with mipmaps to swapping colour maps at a distance threshold. Limit geometric transition points to sizes where the differences are already hard to see; use a dither transition only if it works cleanly on the phone renderer and wins a budget test.
- [ ] Cover trainer, gallery, flight/orbit displays, launch/recovery sites, effects, Earth, planet viewer and ring/backdrop artwork. Keep nearby interaction targets visible. Distant parts may render simply, or stop rendering if not in view; on return show the appropriate tier without dropping physics or creating a one-frame hole.
- [ ] Add slow in/out crossings, fast fly-bys, FOV cuts, repeated reversals, 360° pan, surface map persistence, hidden physics and scene unload/leak tests. Headless checks can validate state only. Compare frame captures looking for flicker, dark-to-light pops, seam jumps and silhouette loss.

## P1: Concrete flight, sites and vehicle goals

- [ ] Finish the civilian sandbox loop: choose vehicle, site, weather and landing option; show approximate in-game forecast; launch, fly, stage where applicable, enter or return, deploy/dock/land, and restart. No challenges, required campaign or narrator. Weather is picked before launch. Show which phases are playable and which are skipped; don't call a scene cut seamless.
- [ ] Keep manual commands available alongside assist, with clear takeover and failure feedback. Make fast-forward return to 1× near close contact; test pause, restart, cancelled inputs, pinch, phone back and three-button safe area. Retain optional skippable tutorial, portrait-readable telemetry and replay-free live Broadcast camera with timeline at the bottom.
- [ ] Build civilian variants as shared art plus differences, not full duplicate installs. Prioritize Starship/Falcon variants, Starhopper and Falcon 1, Sea Dragon, Shuttle/ISS/Hubble, Saturn heritage, Rocket Lab Electron and Neutron, and Virgin Galactic VSS Unity. “Gallery” and “Fly” are separate acceptance checks. Use original or rights-checked exterior art only; no operational weapon functionality or exact real-flight controls.
- [ ] Falcon launch scenes: LC-39A, SLC-40 and SLC-4E. Study public daylight aerials for coastline, horizon, visible apron, hangar and tower silhouettes. Keep labels, source/era, and layout review separate for each. Show land and deck recovery separately; use the source register to distinguish contemporary LZ-40 and LZ-4 from historical LZ-1, Falcon-family LZ-2, and unflown proposals. Include the three distinct named droneship appearances, not fixed live ocean coordinates. Add clearly labelled game practice pads separately.
- [ ] Other launch-site scenery: Boca Chica and Kennedy, then separately labelled UK and Australia sites/fictional sites as appropriate. Make pad/mount/tower styles selectable only where implemented. Model visible deluge, towers and catch arms as exterior scenery; polish the two gantry demonstrations without pretending they recover the actual player craft.
- [ ] Visual finish: compare ground-level images of the same vehicle and variant. Use backed-off views to judge shape; close photos to judge surface, flap roots, panels, trim and weathering. Exclude heavily angled/midflight views for proportion work. Keep unsupported sides and occluded features labelled as artistic, and do not add guesses about real functional hardware. Keep engines/flaps as separate visual modules with art-only motion.
- [ ] Improve shared FX: exhaust, pale cryo vapour, small control cue, reentry glow, local panels/fragments, burst/collapse, moving ocean, spray, expanding foam and wake. Art events only, not reconstructed real failure behaviour. Provide reduced flash/motion options, fixed pools, and profile caps. Confirm each resets cleanly and hidden screens stop simulating optional FX.

## QA, mobile and delivery

- [ ] Keep headless regressions for save fallback, linked flight phases, hidden-body collisions, manual+assist input, gallery import, FX caps, ocean restart and render profiles. Validate each new flyable exhibit on the primary controls, not only gallery import. Record failure cases, not just passes.
- [ ] Android release gate: verify portrait, cutout and three-button insets, arm64 signature and upgrade preserving local data, offline startup, memory after repeated scene loads and a full ocean launch/landing. Do a warm repeated run on the Galaxy A15, Battery/Balanced/Detail at matched conditions; record p50/p95/p99, frame misses, thermal drift and memory. Aim for a stable 30 FPS, not an unverified claim.
- [ ] Core download plus optional art packs. Keep fully installed footprint under 2.5 GB and preferably much smaller. Record measured on-device installed size separately from compressed APK size. Prefer compressed shared textures over repeating whole high-detail asset families.
- [ ] Every task should have an evidence link, a named blocker or a clearly dated result. Keep completion percentages tied to release gates. Don't convert passing headless tests into handset evidence.

## After the backlog: ongoing asset improvement loop

1. Pick one visible mismatch that a player can actually notice, starting with the highest-use craft/site/body. Save what is wrong and ground it in appropriate references before editing.
2. Improve one coherent asset at a time. Put fine work in close-up tiers only. For Low, remove a costly feature unless it still matters to silhouette, colour, broad marking or reading an action.
3. Re-render the same angle, focal length, light and distance before/after, plus one far camera and one 360° pass. Compare accuracy, silhouette, seams, texture continuity and glare. Do not count a lighting change as a geometry fix.
4. Check the new visual cost and the relevant regression. On the phone, inspect close, far and the crossing between tiers. Keep only the change that improves the view without breaking frame pacing, readability or rights constraints.
5. Log the edit, sources, measured result and anything still unverified. Rotate to the next highest-impact mismatch. If two consecutive passes lack a visible win or evidence is missing, stop that asset, log why and switch instead of spinning. Repeat in bounded passes while work remains; this is not a promise of unattended infinite runs.
