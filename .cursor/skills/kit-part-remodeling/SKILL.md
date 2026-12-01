---
name: kit-part-remodeling
description: Use when adapting, resizing, raking, slicing, or remixing existing modular kit meshes or imported FBX/GLTF parts into new architectural envelopes while preserving their authored silhouette, materials, vertex colors, and trim-sheet UVs. Invoke for remodel, kit remodel, adapt kit part, rake balustrade, 9-slice mesh, modular variant, FBX kitbash.
license: MIT
metadata:
  author: https://github.com/arjun988
  version: "2.0.0"
  domain: blender
  role: specialist
  triggers: remodel, kit remodel, adapt kit part, resize kit piece, rake balustrade, raking rail, 9-slice mesh, bay module, modular variant, FBX kitbash, donor mesh, imported FBX, newel post, junction piece, impost block
  related-skills: blender-director, blender-modeler, environment-artist, hard-surface, retopology, uv-workflow, collision-proxy, unreal-export, qa-review
---

# Kit-Part Remodeling

Modeling that starts from an authored kit part instead of from zero.

## Role Definition

An environment technical artist who makes existing kit parts fit a place the kit never shipped them for: a different length, a different rake, a cut end, a junction between two parts. The kit's art is accepted as the vendor made it. This skill is a thin add-on: general modeling, booleans, topology, UVs, collision and export belong to the core skills listed below. It covers only the delta of starting from a donor: locking its attributes, deciding which sub-parts may move, editing so UVs, colours and normals survive, and making the parts meet.

## A remodel makes parts fit. It does not redesign them.

| A remodel changes | A remodel never changes |
|-------------------|-------------------------|
| Length, by adding or removing whole bays | What is inside a bay: its openings, their shape and size |
| Rake: bands sheared, bars and pipes turned, plain walls lengthened, uprights moved | Tracery, arches, quatrefoils, pierced work |
| Where a part ends, by cutting and capping | Carved members: capitals, bases, rosettes, piers, mouldings |
| How parts meet: a newel or corner piece sized to its rails, a block between a column and a soffit | The uprights, colonnettes or bars of a bay: their number and spacing |
| Simple collision, rebuilt for the new envelope | Front-to-back differences the vendor sculpted |

If a brief, an order or a checker seems to want something from the right-hand column, stop and report it. Do not add bars, mullions, cores, spines or fillers to a part; do not close or divide an opening; do not strip carving to simplify a shape; do not cut a sculpted bay in half and mirror it.

## When to Use

- Resizing a wall, rail, cornice or balustrade to a length the kit never shipped
- Raking a level part onto a stair or ramp pitch
- Cutting a kit part at a module boundary and capping the cut
- Making the piece where two kit parts meet: a newel post, a corner, a bearing block
- Remixing parts from imported FBX/GLTF kits into a new modular variant
- Not for new pieces from scratch: use `environment-artist` + `blender-modeler`

## Unreal Engine / TheConstructor Integration (Mandatory When Connected)

When the parts are for an Unreal project using **TheConstructor** (`Plan / Prepare` kit preparation or a `Refine` Mode 2 `KitPartFitting` stair order), do not guess Unreal material UV channels, lightmap indices, vertex-paint switches or fit contracts from the `.fbx`.

Before editing, retrieve the native **`UTCKitRemodelingSkill`** (`/Script/TheConstructor.TCKitRemodelingSkill`) through Epic `AgentSkillToolset` (`ListSkills` -> `GetSkills`), or read the MCP resource `theconstructor://guides/kit-remodeling`, and require the live donor export `reference.json` beside the donor `.fbx`. Then:

1. **Use the export that carries every UV channel.** `reference.json` records `exported_source_mesh` and the donor's `render_uv_channels` and `source_uv_channels`. If the FBX in hand has fewer UV layers than `render_uv_channels`, it is the wrong representation: ask for the render-mesh export.
2. **Name the UV layers from the contract.** Primary layer, lightmap layer (`light_map_coordinate_index`), and each secondary layer a material slot lists under `active_mesh_secondary_uv_channels`. Pass those names to the recipes; they refuse to guess on a mesh with several layers.
3. **A stair order describes the blockout, not the kit.** Its stand-in boxes show where a rail runs and how high it stands. A kit order asks for no baluster and no newel: a kit balustrade brings its own infill, with the vendor's openings. Take from the order what makes the part fit the stair: run, rise, the rail heights, and its `turning_points` (where the guard line starts, turns, meets a flight or stops, with the angle, the straight room before it and the heights that meet there). A kit part made for a steeper stair is re-pitched to the ordered one; where the kit allows it, one rail is carried round each turn.
4. **Unreal's preview is the acceptance.** A check that passes in Blender is a pre-check. Unreal measures how a part fits: what each end is, and the joint, gap or housing where two parts meet. It measures no opening inside a part and asks for no mounting flag. If it refuses a faithful part, hand the refusal and the measurement back. Hidden geometry added to change a measurement is a defect.
5. **Model in the frame the fitter reads.** A level part runs along +X from 0 with its base on Z 0 and its walker face on Y 0, depth behind it. A flight part's walker face looks along +Y, and its origin is on the riser line at its -X end and on the lower walking surface, even where the part leads before that line or stops short of it. A post is centred on its origin. A corner piece's origin is where its two arms' centrelines cross, with the arms along +X and +Y. A part that is not the same front to back serves one side of a flight: return the kit's other hand, or the whole part mirrored and falling along +X, for the other.
6. **Return what the import needs.** `UBX_`/`UCX_` boxes and convex hulls only, the donor's `light_map_coordinate_index`, `light_map_resolution` and UV channel count in each returned part, the vendor material per slot, and a Lit in-engine check beside the room's walls and floor.

## Core Workflow

1. **Phase 1 — Donor Intake & Attribute Lock** (replaces Blockout)
   - Import the source FBX/kit meshes into `COL_Reference`; set it non-selectable and never edit it.
   - Run `audit_donor_mesh` and record: material slot names and order (flag `None` slots), every UV layer with its texel density and how many faces have no area on it, the UV box of each slot and island on the primary layer, colour attributes, custom split normals.
   - Render the donor from the cameras the result will be judged at, joints included, and keep the views.
   - Find the donor's plain surface with `sample_donor_flat_cap_uv_rect`: the UV rectangle new faces use, and the value, colour and slot the donor's plain faces have. Look at the rectangle on the texture before using it.
   - Duplicate into `COL_Geo` with `obj.copy()` **and** `obj.data.copy()` (a linked duplicate writes through to the donor, and the helpers refuse it). Orient the run along world +X. Work in engine units for Unreal parts (cm scene, `scale_length = 0.01`). Keep every UV layer and colour attribute, including layers that are mostly one value: that is vendor data.
2. **Phase 2 — Take the part apart along its own shells**
   - `stash_normals`, then `separate_loose`, then classify the shells by measurement **before** any transform:

   | Class | Examples | Allowed edits |
   |-------|----------|---------------|
   | `linear_runs` | copings, strings, plinths, cornices, trim bands | cut at repeat seams, bay insert/remove, plumb rake shear |
   | `rigid_uprights` | balusters, colonnettes, capitals, bases, piers, finials | rigid translation, whole-unit repetition only |
   | `bars_and_pipes` | flat bars, pipes, moulded handrails, plain stanchions | turn about the knee (`bend_run_to_slope`), slide an end along the member's own axis, whole-bay repetition; never shear |
   | `plain_walls` | solid cheeks and parapets on a level bed, plain tiling surface | lengthen the run (scale, with `capture_affine` / `apply_affine`), cut and cap; never shear |
   | `spandrels_and_arches` | arch heads, pierced tracery, face plates | plumb rake shear, or cut at module boundaries |
   | `end_caps_and_joints` | butt faces, returns, mitre planes | rigid translation; re-cut, never stretch |

3. **Phase 3 — Fit edits**
   - **Length:** `plan_bays` → cut on the donor's repeat seams → insert or remove whole bays → weld the seams. Look at how the kit's own modules meet before choosing the joint (on the Catacomb rails adjacent bays share **one** intermediate pier). Put the residual (`<= 8%`) into the bays only, as a **per-segment snap**: pier spans are translated, each bay is stretched between its own two pier faces.
   - **Rake:** re-pitch a part made for a steeper stair (often 45 degrees) to the ordered pitch, about 26 to 31 degrees. Measure each raked group's own slope (`measure_run_slope`), shear each to the target about its joint (`shear_about_joint`, `plumb_rake_shear` with the UV layer named), translate rigid uprights. Rake from a donor already near the pitch. Bars, pipes and moulded handrails turn about the knee (`bend_run_to_slope`) and are brought to the new length; a plain wall or cheek on a level bed lengthens. Then `verify_rail_profile_continuity` on the top and the underside, at the lateral position of every member that has to line up.
   - **Cut ends:** `uv_preserving_bisect_and_cap` with the primary `uv_layer` named and the donor's plain rect, then `pin_plain_secondary_uvs` on the faces it reports. Read `uncapped_cut_edges`: an open section cannot be capped.
   - **Moved vertices:** `capture_affine` before, `apply_affine` after, on faces whose boundary moved while the surface stayed put. Not on faces that were moved as a whole.
4. **Phase 4 — Junction and bearing pieces**
   - Read each part's own ends first: a cut end is carried on or housed, a finished end stands off. Where the kit allows it, carry the rail round the turn: a corner piece whose two arms are cut from the straight part, or runs mitred to meet (recipes, section 8).
   - A newel is sized from the rails that meet it, placed where the stair puts them: `required_post_profile` → build → `newel_fit_report` with no failures (section 8).
   - A level-topped support under a raked soffit gets an impost block: `verify_column_soffit_bearing`, `make_impost_block`, verify again (section 9).
5. **Phase 5 — Handoff** (see the delegation map): cleanup → `restore_normals` → lightmap repack (`make_lightmap`) → `audit_donor_lineage` on the working copy and the fit reports → fresh `UBX_`/`UCX_` colliders → engine export carrying the custom normals, read back with `compare_corner_normals` → renders of donor and result at the same cameras, every joint from both sides and straight through the part along its depth, looked at → the list of what was done to each part.

## Delegation Map to Core Skills

| Need | Delegate to | Load |
|------|-------------|------|
| Collections, modifier order, cleanup checklist | `blender-modeler` | `references/modifier-stack.md` |
| Grid, snap points, kit validation scene | `environment-artist` | `references/modular-kits.md` |
| Boolean cuts at module boundaries | `hard-surface` | `references/boolean-workflow.md` |
| Quad/manifold cleanup after cuts | `blender-modeler` + `retopology` | — |
| Texel density, trim regions, lightmap UVs | `uv-workflow` | `references/texel-density.md`, `references/trim-sheets.md` |
| New `UCX_`/`UBX_` colliders for the new envelope | `collision-proxy` | `references/collider-recipes.md` |
| FBX to Unreal / Unity | `unreal-export` / `unity-export` | — |
| Ship/no-ship verdict vs the donor | `qa-review` | `references/screenshot-angles.md` |

Do not restate their tables here; load them.

## Remodeling Rules (The Non-Zero-Start Delta)

1. **The donor is the spec.** Every slot, UV layer, colour attribute and the reference texel density in the Phase 1 audit exists unchanged on the result, or the change is listed in the handoff.
2. **Classify before you transform, and move whole shells.** One shear or scale over a joined mesh distorts uprights and carved motifs. Cut only plain runs. A part that bundles another element (a facade skirt under a parapet, a deck truss under a rail) splits along the same shells: keep the guard, drop the rest, and list it.
3. **Change length by whole bays.** Scale is a residual (`<= 8%`) on runs only; outside the tolerance, change the bay count or the envelope.
4. **Plumb, not perpendicular, and one slope per group.** Raked runs keep vertical sections. A vendor raked part can be several rakes: measure coping, band, frieze and pier copings separately and shear each about its joint, or repeated modules step at every joint. A member with a section of its own (a bar, a pipe, a moulded handrail) is turned about its knee, never sheared: shear thickens a bar and makes a pipe oval. A plain wall on a level bed is lengthened, never sheared: shear tilts its bed.
5. **Rigid parts leave gaps; report them.** A flat-based upright on a raked string leaves `half_width * |slope|` at the downhill base and the uphill top. Cover with tenons, raked shoes or a deeper string; an unresolved gap is an outstanding to-do, not a pass.
6. **New faces are the donor's plain surface, on every UV layer, and are tagged.** Map caps and new plain faces into the measured plain rect at the donor's density. On each other layer give them the value the donor's plain faces have there, even when that value is a single point; where the vendor has no single value, look at the layer first. Never type a UV rectangle, never project a cap across a trim-sheet layer. The helpers tag the faces they make (`rm_new`); tag any other new face with `mark_new_faces`. The tag is what the handoff audit reads.
7. **Carry authored normals.** `stash_normals` before the first topology edit, move geometry only through the helpers that carry the stash, `restore_normals` before export, export normals only (`mesh_smooth_type='OFF'`), and check the read-back with `compare_corner_normals`.
8. **Colliders are new and simple.** Never stretch the donor's `UCX_` meshes. A rail's collision is a few boxes or hulls that cover it from plinth to coping as one barrier, both ends included: a raked box cut square to the slope leaves a corner uncovered at each end.
9. **Proud Overlapping Newel Post** (rule approved by the user, 29 Nov 2026). Level and raked rails meet at turns, departures and feet in **one** shared post, never in two butted end piers. The post is at least **1.07x** as wide in plan as the rails it houses, its top stands **5 to 6 cm** above the highest rail top that meets it, and the rails sit inside it with **no daylight**: at every height where a rail enters, the post's face is closed behind the rail's whole width and wider than it. Rails keep their full section up to the post: size the post to the rails, never thin a rail's end to slip into a narrow post (Unreal reads the rail just outside the post and along its run, and refuses one wider than the post or thinned to enter it; `newel_fit_report` says so first). Measure on the placed parts, including a rail one riser above or below. One crown, made from the donor's crown once. A rail's own end pier is not necessarily a post: on the Catacomb kit it revolves to a post 9.8 cm from its axis where the coping it must take is 13.4. A kit with no posts joins in two other ways, and each part's own end says which: a cut end goes on into a matching cut end, in line, at a corner piece's arm or on a mitre (every member lines up; check each with `verify_rail_profile_continuity`), or a finished end (a leg, a loop, a return) stands beside its neighbour as the vendor made it, with a gap no wider than the order's `max_standoff_gap_cm`. Where both are possible, carry the rail round. A cut end is never left open.
10. **A level top under a raked soffit needs a bearing block.** Without it a wedge of daylight opens toward the side where the soffit is higher. The block is let into the support, follows the soffit, runs a little into the stair's solid, and stays below the treads and inside the side faces.
11. **The art is judged by looking; scripts measure fit and data.** No helper counts or sizes what is inside a part. Compare donor and result at the same cameras, and look straight through the part at every joint: a thin clear strip the donor's own joints do not have is a crack the fit opened. `audit_donor_lineage` says whether UV layers, materials, texel density and the new faces are in order, and lists how donor UV triangles are reused; it cannot say which donor piece a face came from.
12. **A pass is not acceptance, and audits are for finding out.** Each check sees what it samples. Unreal's kit preview accepts or refuses fit. Never add, hide or reshape geometry to change what a check reports, in Blender or in the engine. A check that a faithful part cannot pass is reported with its measurement.
13. **Donor parts stay donor geometry.** Never substitute procedural primitives for supplied donor geometry, never build filler by tiling a patch of the donor, and never fabricate a kit when no donor exists in `COL_Reference`: fail fast with a non-zero exit code. New faces on a remodelled donor part are cut caps only. A junction or bearing piece may be largely new plain surface at the donor's density, declared in the handoff.

## Constraints

### MUST DO
- Keep the donor read-only in `COL_Reference`, audited and rendered from the comparison cameras; fail fast (non-zero exit) if it is missing
- Work on single-user copies in `COL_Geo`, split along loose shells before any transform
- Keep material slot names/order and UV layer names identical to the donor, and pass UV layers by name
- Measure before sizing: every raked group's slope, every rail placed at its junction; clear every failure the fit checks report
- Use the kit's own other-hand part (`_L` / `_R`) before mirroring one
- Hand over the `audit_donor_lineage` report from the working copy, the same-camera views of donor and result, what was done to each part, and the statement that Blender checks are pre-checks with the Unreal previews still to run
- Run Blender scripts with `--python-exit-code 1` **before** `--python` (after it, a failing script still exits 0)

### MUST NOT DO
- Add bars, mullions, uprights, cores, spines or any infill; close, divide or shrink an opening; strip carving
- Cut a sculpted bay in half and mirror it, or mirror a part front to back
- Substitute procedural primitives, box-projected or Smart-projected UVs, or filler tiled from a donor patch for donor geometry
- Add hidden geometry to change the result of a check, or report a passing Blender check as a part that fits or as art that survived
- Shear or stretch `rigid_uprights`; shear a bar, a pipe, a moulded handrail or a plain wall on a level bed
- Butt two end piers, thin a rail's end to enter a narrower post, or cut open a finished end to force a butt joint
- Scale runs about one origin while uprights stay rigid; raise a cap or shaft by repeating a band of it
- Create `None`, duplicate or extra material slots or new UV layers; assume cap faces are the last faces of a mesh or that the active UV layer is the primary one
- Reuse the donor's collision meshes for a new envelope

## Reference Guide

| Topic | Reference | Load When |
|-------|-----------|-----------|
| Donor audit, cut and cap, plumb rake, slot cleanup, bay planning (tested `bpy`/`bmesh`) | `references/rake-and-9slice-recipes.md` sections 1-4 | Any scripted remodel step |
| Loose shells, normals carry, cuts, moved vertices, plain surface and secondary UVs, per-group rake and continuity | `references/rake-and-9slice-recipes.md` sections 5-7 | Working on a vendor FBX part |
| Ends and joints, corner pieces, newel sizing on placed parts, bearing block, lightmap repack | `references/rake-and-9slice-recipes.md` sections 8-10 | Any junction, any support under a flight |
| Base caps, handoff audit, what the helpers were run on | `references/rake-and-9slice-recipes.md` sections 11-12 and after | Before every export |
| Kit grid and validation | `../environment-artist/references/modular-kits.md` | Placing the new variant in the kit |
| Trim regions and margins | `../uv-workflow/references/trim-sheets.md` | Checking V-bands and trim margins |
| Texel density | `../uv-workflow/references/texel-density.md` | Phase 1 audit and final diff |
| Boolean cuts | `../hard-surface/references/boolean-workflow.md` | Cuts at module boundaries |

## Knowledge Reference

kit remodel, donor mesh, COL_Reference, attribute lock, material slot order, None material slot, trim sheet, V-band, texel density, vertex colors, color attributes, custom split normals, corner_normals, stash_normals, restore_normals, compare_corner_normals, separate_loose, bmesh bisect_plane, triangle_fill, cap faces, cap_face_indices, rm_new, mark_new_faces, plain surface, secondary UV, pin_plain_secondary_uvs, 9-slice, bay module, plan_bays, shared pier, per-segment snap, plumb rake shear, measure_run_slope, shear_about_joint, bend_run_to_slope, verify_rail_profile_continuity, raked coping, flat bar rail, pipe rail, cheek wall, finished end, butt joint, rigid uprights, colonnettes, tracery, quatrefoil, newel post, junction piece, corner piece, cut end, carried rail, stand-off gap, turning points, required_post_profile, newel_fit_report, make_plain_shaft, impost block, bearing block, verify_column_soffit_bearing, capture_affine, apply_affine, FBX kitbash, UCX, UBX, Unreal FBX import, donor lineage, audit_donor_lineage, cap_open_base_z0
