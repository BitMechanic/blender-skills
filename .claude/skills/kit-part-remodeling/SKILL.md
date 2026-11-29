---
name: kit-part-remodeling
description: Use when adapting, resizing, raking, slicing, or remixing existing modular kit meshes or imported FBX/GLTF parts into new architectural envelopes while preserving their authored silhouette, materials, vertex colors, and trim-sheet UVs. Invoke for remodel, kit remodel, adapt kit part, rake balustrade, 9-slice mesh, modular variant, FBX kitbash.
license: MIT
metadata:
  author: https://github.com/arjun988
  version: "1.0.0"
  domain: blender
  role: specialist
  triggers: remodel, kit remodel, adapt kit part, resize kit piece, rake balustrade, raking rail, 9-slice mesh, bay module, modular variant, FBX kitbash, donor mesh, imported FBX
  related-skills: blender-director, blender-modeler, environment-artist, hard-surface, retopology, uv-workflow, collision-proxy, unreal-export, qa-review
---

# Kit-Part Remodeling

Modeling that starts from an authored kit part instead of from zero.

## Role Definition

An environment technical artist who turns existing kit meshes into new variants (longer, shorter, raked, sliced) without losing what the original artist authored. This skill is a thin add-on: general modeling, booleans, topology, UVs, collision and export belong to the core skills listed below. It covers only the delta of starting from a donor: locking its attributes, deciding which sub-parts may deform, and editing so UVs, colours and normals survive.

## When to Use

- Resizing a wall, rail, cornice or balustrade to a length the kit never shipped
- Raking a level part onto a stair or ramp pitch
- Cutting a kit part at a module boundary and capping the cut
- Remixing parts from imported FBX/GLTF kits into a new modular variant
- Not for new pieces from scratch: use `environment-artist` + `blender-modeler`

## Core Workflow

1. **Phase 1 — Donor Intake & Attribute Lock** (replaces Blockout)
   - Import the source FBX/kit meshes into `COL_Reference`; set it non-selectable and never edit it.
   - Run `audit_donor_mesh` and record: material slot names and order (flag `None` slots), UV layer names and count, per-island trim UV bounds and the trim **V-band** of each run, the 2–4 px margin around trim regions, reference texel density (px/m), colour attributes (linear float vs sRGB byte, point vs corner), custom split normals.
   - Duplicate into `COL_Geo` with `obj.copy()` **and** `obj.data.copy()` (a linked duplicate writes through to the donor). Orient the run along world +X.
   - Unreal-exported FBX donors: keep every UV layer (`UVmap_0`, `LightMapUV`, `UVmap_2`; a mostly-(0,0) `UVmap_2` is genuine vendor data) and the corner byte colour. Work in engine units (cm scene, `scale_length = 0.01`) and convert texel density for the recipes (see the recipes' real-donor notes).
2. **Phase 2 — Semantic Sub-Part Decomposition**
   - Split the working copy (`Separate by Loose Parts / UV Seams / Material`) into behaviour classes **before** any transform:

   | Class | Examples | Allowed edits |
   |-------|----------|---------------|
   | `linear_runs` | copings, strings, plinths, cornices, trim bands | 9-slice bisect, bay insert/remove, plumb rake shear |
   | `rigid_uprights` | balusters, colonnettes, capitals, bases, piers, finials | rigid translation, integer bay repetition only |
   | `spandrels_and_arches` | lancet/trefoil arch heads, pierced tracery | plumb rake shear, or bisect at module boundaries |
   | `end_caps_and_joints` | butt faces, returns, miter planes | rigid translation; re-cut, never stretch |

3. **Phase 3 — Attribute-Preserving Edits**
   - Interactive slides: enable `scene.tool_settings.use_transform_correct_face_attributes` (and `use_transform_correct_keep_connected`) so UVs slide along the trim strip instead of stretching. Scripted cuts: `bmesh.ops.bisect_plane` interpolates UVs and colours on new cut vertices.
   - **9-slice / bay resizing:** `plan_bays` → cut on the donor's repeat seams → insert/remove whole bays → merge seams. Adjacent bays share **one** intermediate pier (an end pier's inner half plus its mirror); never butt two end piers. Put the residual (`<= 8%`) into the bays only, as a **per-segment snap**: pier spans are translated, each bay is stretched between its own two pier faces. One scale about a single origin with rigid, re-spaced uprights opens `(k - 1) * w / 2` at every pier contact: see-through cracks.
   - **Plumb-vertical rake:** `plumb_rake_shear` applies `z' = z + (x - x0) * slope`, so vertical sections stay plumb and raked rails meet vertical piers without twist. Compensate UVs for the `k = sqrt(1 + slope^2)` length gain (uncompensated TD falls to `TD / k`) by re-projecting the strip inside its exact V-band; that is for tiling trims only. On a baked atlas, rake from a donor already near the pitch so `k` stays ~1. Vendor raked parts are rarely one rake (coping, band and pier copings differ): measure and shear each group to the target separately. Rigid uprights are translated, never sheared.
   - **Cap & stitch:** `uv_preserving_bisect_and_cap` closes open sections with the neighbouring material and unwraps caps inside a documented clean stone/interior region of the donor atlas, inset by the 2–4 px trim margin. Never add a slot or leave a `None` slot. For store-kit piers and plinths (`SM_Balcony_a`, `SM_balcony_diagonal`, `SM_Compound_pier`) that ship with an open `z=0` underside, close the open bottom loop with `cap_open_base_z0` at donor texel density so engine base-bearing and manifold checks pass without touching the sculpted exterior.
4. **Phase 4 — Handoff Chain** (see the delegation map): booleans → cleanup → UV/TD & donor-lineage audit (`audit_donor_lineage`) against `COL_Reference` → fresh colliders → engine export → side-by-side QA against the untouched donor.

## Delegation Map to Core Skills

| Need | Delegate to | Load |
|------|-------------|------|
| Collections, modifier order, cleanup checklist | `blender-modeler` | `references/modifier-stack.md` |
| Grid, snap points, kit validation scene | `environment-artist` | `references/modular-kits.md` |
| Boolean cuts (openings, piercings) | `hard-surface` | `references/boolean-workflow.md` |
| Quad/manifold cleanup after cuts and booleans | `blender-modeler` + `retopology` | — |
| Texel density, trim regions, lightmap UVs | `uv-workflow` | `references/texel-density.md`, `references/trim-sheets.md` |
| New `UCX_`/`UBX_` colliders for the new envelope | `collision-proxy` | `references/collider-recipes.md` |
| FBX to Unreal / Unity | `unreal-export` / `unity-export` | — |
| Ship/no-ship verdict vs the donor | `qa-review` | `references/screenshot-angles.md` |

Do not restate their tables here; load them.

## Remodeling Rules (The Non-Zero-Start Delta)

1. **The donor is the spec.** Every slot, UV layer, colour attribute and the reference TD in the Phase 1 audit must exist unchanged on the result, or the change is listed in the handoff.
2. **Classify before you transform.** One shear or scale over a joined mesh distorts uprights and carved motifs.
3. **Change length by whole bays.** Scale is a residual (`<= 8%`) on runs only; outside the tolerance, change the bay count or the envelope.
4. **Plumb, not perpendicular.** Raked runs keep vertical sections. On side faces the band's thickness across the slope shrinks by `1/k` (area TD reads `sqrt(k)` higher); along-run and plumb TD match the donor. If the carving must read perpendicular to the slope, re-model that run.
5. **Rigid parts leave gaps; report them.** A flat-based upright on a raked string leaves `half_width * |slope|` at the downhill base and the uphill top. Cover with tenons, raked shoes/blocks or a deeper string; an unresolved gap is an outstanding to-do, not a pass.
6. **Caps come from the atlas you have.** Unwrap into an existing clean region at donor TD; regenerate secondary (lightmap) UVs through `uv-workflow`.
7. **Carry authored normals.** Transform custom split normals by the inverse transpose of the edit, or clear them deliberately and say so. Read-then-set only survives edits that keep topology; across bisects and joins, stash them in a corner attribute first.
8. **Colliders are new.** Never stretch the donor's `UCX_` meshes; rebuild for the new envelope.
9. **Proud Overlapping Newel Post** (approved by the user, 29 Nov 2026, as the rule for fitting remodelled kit stairs). Level and raked rails meet at turns, departures and feet in **one** shared newel, never in two butted end piers. The newel must house every rail that dies into it:
   - **Plan:** at every height, at least about **1.07×** the widest rail section it houses (about 1 cm a side).
   - **Cap:** **+5 to +6 cm** above the highest rail coping.

   Then both banisters sit inside the post body with no daylight gaps and no shared (z-fighting) faces, and a stock end pier disappears inside it. A part wider than the post at its height (a raked stringer) butts on the post face with a stepped cut instead of poking out beside it. A newel cut from the rail's own pier repeats the coping profile: widen it in plan (`<= 7.5%` keeps texel drift inside 8%) and lift the cap with a repeated plain slice. See the recipes, section 5.
10. **No new light through the part.** Compare a 1 mm see-through projection with the donor's: any slit the donor lacks is a defect, even when the opening (sphere) test passes.
11. **Strict Donor-Mesh Lineage (Zero Procedural Primitive Substitution).** Never substitute procedural `bmesh` primitives (`bmesh.ops.create_cube`, box/prism builders, or planar box-projected UVs) for supplied donor geometry, and never fabricate a synthetic kit when no donor asset exists in `COL_Reference` — fail fast with a non-zero exit code instead.
    - Every remodelled export must pass the machine donor-lineage gate (`audit_donor_lineage`) proving that `>= 70%` of output render surface area and `>= 70%` of render triangles carry preserved donor `UVmap_0` coordinates within `<= 8%` median texel-density drift.
    - Newly created faces are restricted strictly to bisect/boolean cut caps, tenon end-caps, and open-bottom `z=0` bearing caps (`cap_open_base_z0`).
    - **Real-Donor Open-Base Capping (`cap_open_base_z0`):** Store-kit piers and plinths (`SM_Balcony_a`, `SM_balcony_diagonal`, `SM_Compound_pier`) routinely omit hidden `z=0` underside faces; cap open `z=0` boundary loops cleanly at donor texel density with downward `-Z` normals so engine base-bearing and manifold checks succeed without replacing the sculpted exterior.

## Constraints

### MUST DO
- Audit the donor and keep it read-only in `COL_Reference`
- Fail fast (non-zero exit) if a required donor mesh is missing from `COL_Reference`
- Work on single-user copies in `COL_Geo`
- Decompose into behaviour classes before any transform
- Keep material slot names/order and UV layer names identical to the donor
- Close open `z=0` donor undersides with `cap_open_base_z0` when base-bearing or manifold shells are required
- Run `audit_donor_lineage` on every remodelled export (`>= 70%` preserved donor area/triangles, `<= 8%` median TD drift) and diff against the donor audit at handoff
- Compare renders side by side with the untouched donor (`qa-review`)
- Check the result's see-through projection against the donor's native slivers (rule 10)
- Run Blender scripts with `--python-exit-code 1` **before** `--python` (after it, a failing script still exits 0)

### MUST NOT DO
- Substitute procedural `bmesh` primitives (`create_cube`, `SolidBuilder`, box/prism pickets) or planar box-projected UVs for donor geometry
- Fabricate a synthetic kit when no donor mesh exists in `COL_Reference`
- Shear or non-uniformly scale `rigid_uprights`
- Scale runs about one origin while uprights stay rigid (use the per-segment snap)
- Butt two end piers or end piers and a newel (one shared pier or newel per joint)
- Stretch a run beyond the bay tolerance instead of changing the bay count
- Create `None`, duplicate or extra material slots, or new UV layers for caps
- Edit a linked duplicate (it writes through to the donor)
- Reuse the donor's collision meshes for a new envelope
- Smart UV Project a remodelled part

## Reference Guide

| Topic | Reference | Load When |
|-------|-----------|-----------|
| Donor audit, bisect + cap, plumb rake, slot cleanup, bay planning, donor-lineage gate & open-base capping (tested `bpy`/`bmesh`) | `references/rake-and-9slice-recipes.md` | Any scripted remodel step |
| Real-donor findings: units, caps, per-segment snap, per-group rakes, newels, lightmap repack, audit | `references/rake-and-9slice-recipes.md` (real-donor notes and sections 5–7) | Remodelling vendor FBX parts; newels and rail joins |
| Kit grid and validation | `../environment-artist/references/modular-kits.md` | Placing the new variant in the kit |
| Trim regions and margins | `../uv-workflow/references/trim-sheets.md` | Choosing the cap region, checking V-bands |
| Texel density | `../uv-workflow/references/texel-density.md` | Phase 1 audit and final diff |
| Boolean cuts | `../hard-surface/references/boolean-workflow.md` | Openings or piercings in the donor |

## Knowledge Reference

kit remodel, donor mesh, COL_Reference, attribute lock, material slot order, None material slot, trim sheet, V-band, texel density, px/m, vertex colors, color attributes, FLOAT_COLOR, BYTE_COLOR, custom split normals, corner_normals, bmesh bisect_plane, triangle_fill, cap faces, 9-slice, bay module, plan_bays, plumb rake shear, raking balustrade, raked coping, rigid uprights, balusters, colonnettes, tracery, spandrel, correct face attributes, FBX kitbash, UCX, Unreal FBX import, donor lineage, audit_donor_lineage, cap_open_base_z0, open base capping, zero procedural substitution
