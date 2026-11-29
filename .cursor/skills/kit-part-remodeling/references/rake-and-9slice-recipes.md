# Rake and 9-Slice Recipes

> Reference for: kit-part-remodeling
> Load when: auditing a donor kit part, cutting/capping a run, raking a balustrade or string, or cleaning material slots before engine export

Pure `bpy` / `bmesh` / `mathutils` (plus Blender's bundled `numpy`). No operators, no context overrides, so every function runs through `execute_blender_code` and in `blender --background`. Smoke-tested on Blender 5.2.2 LTS headless (`--factory-startup`). Written against the 4.1+ mesh API (`Mesh.corner_normals`, `color_attributes`, no `use_auto_smooth`); only 5.2.2 has been executed, so run the smoke checks once on any other version.

Conventions:
- The run axis is **world +X** and up is **world +Z**. Rotate the working copy first if the donor runs along Y.
- Every editing function refuses a multi-user mesh, so a working copy can never write through to the `COL_Reference` donor. Make the copy with `obj.copy()` **and** `obj.data.copy()`.
- "Texel density" (TD) is `tex_res * sqrt(uv_area / world_area)` per face, reported as the median, in px/m.
- Units: the recipes assume 1 scene unit = 1 m. In an Unreal-convention cm scene (`scale_length = 0.01`, 1 unit = 1 cm), pass `target_td = TD_px_per_m * 0.01` to recipe 2 and multiply its reported `td_px_per_m` by 100. Fail to and the caps come out 100× too small or are fitted down to the rect.

## Shared helpers

```python
import math
import re
import statistics
from collections import Counter

import bmesh
import bpy
import numpy as np
from bpy_extras import mesh_utils
from mathutils import Matrix, Vector


def _require_single_user(obj):
    if obj is None or obj.type != 'MESH':
        raise TypeError("expected a mesh object")
    if obj.data.users > 1:
        raise RuntimeError(
            f"{obj.name}: mesh '{obj.data.name}' has {obj.data.users} users; "
            "edit a single-user working copy, never the COL_Reference donor")


def _poly_area(points):
    """Newell area of a planar or near-planar 3D polygon."""
    n = Vector((0.0, 0.0, 0.0))
    for i, p in enumerate(points):
        n += p.cross(points[(i + 1) % len(points)])
    return 0.5 * n.length


def _uv_area(uvs):
    a = 0.0
    for i, (x1, y1) in enumerate(uvs):
        x2, y2 = uvs[(i + 1) % len(uvs)]
        a += x1 * y2 - x2 * y1
    return 0.5 * abs(a)


def _bbox2(uvs):
    us = [u for u, _ in uvs]
    vs = [v for _, v in uvs]
    return [min(us), min(vs), max(us), max(vs)]


def _merge_bbox(a, b):
    return b if a is None else [min(a[0], b[0]), min(a[1], b[1]), max(a[2], b[2]), max(a[3], b[3])]
```

## 1. `audit_donor_mesh` — record what must survive

Run on the donor in `COL_Reference` before duplicating, store the dict (e.g. as JSON in a text block or custom property), and re-run on the working copy at handoff to diff against it.

```python
def audit_donor_mesh(obj, tex_res=2048, max_islands=64):
    if obj is None or obj.type != 'MESH':
        raise TypeError("expected a mesh object")
    me = obj.data
    mw = obj.matrix_world
    corners = [mw @ Vector(c) for c in obj.bound_box]
    bmin = [min(c[i] for c in corners) for i in range(3)]
    bmax = [max(c[i] for c in corners) for i in range(3)]

    idx = [0] * len(me.polygons)
    me.polygons.foreach_get("material_index", idx)
    used = Counter(idx)
    slots = []
    for i, slot in enumerate(obj.material_slots):
        slots.append({"index": i, "name": slot.material.name if slot.material else None,
                      "link": slot.link, "faces": used.get(i, 0)})
    out_of_range = sorted(i for i in used if i >= max(1, len(obj.material_slots)))

    uv = me.uv_layers.active
    per_slot_uv, td = {}, []
    for p in me.polygons:
        pts = [mw @ me.vertices[v].co for v in p.vertices]
        area = _poly_area(pts)
        if uv is None:
            continue
        uvs = [tuple(uv.data[li].uv) for li in p.loop_indices]
        per_slot_uv[p.material_index] = _merge_bbox(per_slot_uv.get(p.material_index), _bbox2(uvs))
        if area > 1e-12:
            td.append(tex_res * math.sqrt(_uv_area(uvs) / area))

    islands = []
    if uv is not None:
        for faces in mesh_utils.mesh_linked_uv_islands(me)[:max_islands]:
            box = None
            for fi in faces:
                box = _merge_bbox(box, _bbox2([tuple(uv.data[li].uv) for li in me.polygons[fi].loop_indices]))
            islands.append({"faces": len(faces), "material_index": me.polygons[faces[0]].material_index,
                            "uv_bbox": [round(x, 6) for x in box]})

    return {
        "object": obj.name, "mesh": me.name, "mesh_users": me.users,
        "bounds_world": {"min": bmin, "max": bmax, "size": [b - a for a, b in zip(bmin, bmax)]},
        "counts": {"verts": len(me.vertices), "faces": len(me.polygons), "loops": len(me.loops)},
        "material_slots": slots,
        "none_slots": [s["index"] for s in slots if s["name"] is None],
        "unused_slots": [s["index"] for s in slots if s["faces"] == 0],
        "out_of_range_material_indices": out_of_range,
        "uv_layers": [{"name": l.name, "active": l.active, "active_render": l.active_render} for l in me.uv_layers],
        "per_slot_uv_bbox": {k: [round(x, 6) for x in v] for k, v in sorted(per_slot_uv.items())},
        "uv_islands": islands,
        "color_attributes": [{"name": a.name, "domain": a.domain, "data_type": a.data_type,
                              "encoding": "linear float" if a.data_type == 'FLOAT_COLOR' else "sRGB byte"}
                             for a in me.color_attributes],
        "custom_normals": me.has_custom_normals,
        "median_td_px_per_m": statistics.median(td) if td else None,
        "tex_res": tex_res,
    }
```

Read the report for: `none_slots` (Unreal shows these as a `WorldGridMaterial` slot), `out_of_range_material_indices`, the trim **V-band** of each run (`per_slot_uv_bbox` / `uv_islands`), the reference TD, whether colours are linear float or sRGB byte, and whether custom normals must be carried.

## 2. `uv_preserving_bisect_and_cap` — module-boundary cut

`bmesh.ops.bisect_plane` splits edges through BMesh's custom-data interpolation, so the new cut vertices get **interpolated UVs and corner/point colours** for free (verified: a linear colour ramp reads exactly linear at the cut). Caps are built with `triangle_fill`, which handles nested loops (pierced tracery, hollow sections) as holes. Caps take the material of the faces they close and are projected flat into `cap_uv_rect` — a clean stone/interior region of the donor's existing atlas — at the donor TD, inset by the 2–4 px margin.

```python
def uv_preserving_bisect_and_cap(obj, plane_co, plane_no, clear_inner=False, clear_outer=True,
                                 cap_uv_rect=(0.0, 0.0, 1.0, 1.0), tex_res=2048, margin_px=3,
                                 target_td=None, cap_material_index=None):
    """Cut obj by a world-space plane, delete one side, cap the hole inside cap_uv_rect.

    cap_uv_rect: (u0, v0, u1, v1) clean region of the donor atlas. target_td: px/m for the
    caps (pass the audited donor TD); None fits each cap to the rect. Only the active UV
    layer is written on caps; secondary layers (lightmap UVs) must be regenerated.
    """
    _require_single_user(obj)
    if clear_inner and clear_outer:
        raise ValueError("clear_inner and clear_outer together would delete everything")
    mw = obj.matrix_world
    imw = mw.inverted()
    n_world = Vector(plane_no).normalized()
    co_l = imw @ Vector(plane_co)
    no_l = (mw.to_3x3().transposed() @ n_world).normalized()   # plane normal into local space

    me = obj.data
    bm = bmesh.new()
    bm.from_mesh(me)
    res = bmesh.ops.bisect_plane(bm, geom=bm.verts[:] + bm.edges[:] + bm.faces[:], dist=1e-6,
                                 plane_co=co_l, plane_no=no_l, use_snap_center=False,
                                 clear_outer=clear_outer, clear_inner=clear_inner)
    cut_edges = [e for e in res["geom_cut"]
                 if isinstance(e, bmesh.types.BMEdge) and e.is_valid and e.is_boundary]
    report = {"cut_edges": len(cut_edges), "caps": []}
    if not cut_edges or not (clear_inner or clear_outer):
        bm.to_mesh(me); bm.free(); me.update()
        return report

    out_l = no_l if clear_outer else -no_l             # caps face the removed side
    filled = bmesh.ops.triangle_fill(bm, use_beauty=True, use_dissolve=False, edges=cut_edges, normal=out_l)
    caps = [f for f in filled["geom"] if isinstance(f, bmesh.types.BMFace)]
    cap_set = set(caps)
    for f in caps:
        f.normal_update()
        if f.normal.dot(out_l) < 0.0:
            f.normal_flip()

    # Connected cap regions; each takes the dominant material of the faces it closes.
    regions, seen = [], set()
    for f in caps:
        if f in seen:
            continue
        stack, region = [f], []
        seen.add(f)
        while stack:
            g = stack.pop(); region.append(g)
            for e in g.edges:
                for h in e.link_faces:
                    if h in cap_set and h not in seen:
                        seen.add(h); stack.append(h)
        regions.append(region)

    uv_l = bm.loops.layers.uv.active
    color_layers = list(bm.loops.layers.float_color.values()) + list(bm.loops.layers.color.values())
    up = Vector((0.0, 0.0, 1.0))
    tv = (up - up.dot(n_world) * n_world)
    tv = tv.normalized() if tv.length > 1e-6 else n_world.orthogonal().normalized()
    tu = tv.cross(n_world).normalized()
    u0, v0, u1, v1 = cap_uv_rect
    m = margin_px / float(tex_res)
    aw, ah = (u1 - u0) - 2 * m, (v1 - v0) - 2 * m
    if aw <= 0 or ah <= 0:
        raise ValueError("cap_uv_rect is smaller than twice the margin")

    for region in regions:
        if cap_material_index is not None:
            mat = cap_material_index
        else:
            near = Counter(h.material_index for g in region for e in g.edges
                           for h in e.link_faces if h not in cap_set)
            mat = near.most_common(1)[0][0] if near else 0
        loops = [l for g in region for l in g.loops]
        ab = {l: ((mw @ l.vert.co).dot(tu), (mw @ l.vert.co).dot(tv)) for l in loops}
        amin = min(a for a, _ in ab.values()); amax = max(a for a, _ in ab.values())
        bmin = min(b for _, b in ab.values()); bmax = max(b for _, b in ab.values())
        w, h = max(amax - amin, 1e-9), max(bmax - bmin, 1e-9)
        fit = min(aw / w, ah / h)
        s = fit if target_td is None else min(target_td / tex_res, fit)
        ou = u0 + m + (aw - w * s) * 0.5
        ov = v0 + m + (ah - h * s) * 0.5
        for g in region:
            g.material_index = mat
            for l in g.loops:
                if uv_l is not None:
                    a, b = ab[l]
                    l[uv_l].uv = (ou + (a - amin) * s, ov + (b - bmin) * s)
                donor = next((dl for dl in l.vert.link_loops if dl.face not in cap_set), None)
                if donor is not None:
                    for cl in color_layers:
                        l[cl] = donor[cl]           # carry AO / tint masks onto the cap
        report["caps"].append({"faces": len(region), "material_index": mat,
                               "td_px_per_m": s * tex_res,
                               "td_reduced_to_fit": target_td is not None and s < target_td / tex_res,
                               "uv_rect_used": [ou, ov, ou + w * s, ov + h * s]})
    bm.normal_update()
    bm.to_mesh(me)
    bm.free()
    me.update()
    report["secondary_uv_layers_need_regen"] = [l.name for l in me.uv_layers if not l.active]
    return report
```

**9-slice length change** = cut at the donor's repeat seams with this function (no clear), delete or duplicate whole bays, translate, then `Merge by Distance` (0.0001 m) at the seams. Only the residual from `plan_bays` is a scale, and only on `linear_runs`.

**Real-donor cap notes** (Unreal vendor kit, 2026-11-29):

- **Cut only closed sections.** An open run (SM_balcony_diagonal's stringer has no underside face) gives open polylines at the cut and no cap, silently. Close the run first: run this recipe on the run's own bottom plane, offset +0.3 mm. Then make the module cuts.
- **Touching loops.** Two cut loops that share a vertex can come back as one cap, or as only one of the two. Compare `len(report["caps"])` with the closed sections you expect.
- **Secondary UV layers.** Caps write only the active UV layer; cap corners on the other layers default to (0,0). Copy each cap corner's secondary UVs from a non-cap corner at the same vertex, as the recipe does for colours. Tag caps as new faces for the lightmap repack (section 6).
- **Slivers.** Near-coincident cut planes leave sliver faces (22 on one raked guard). Run `bmesh.ops.dissolve_degenerate(bm, dist=1e-4 * scene_units_per_m, edges=bm.edges[:])` before export.

**Residual placement (per-segment snap).** Do not scale runs about one origin while uprights stay rigid. A rigid pier of width `w` then loses `(k - 1) * w / 2` at each contact. Measured: 0.37 cm at an intermediate pier and 0.69–0.75 cm at end piers, as see-through cracks up to 108 cm tall that the opening test cannot see. Instead:

1. Translate each pier span rigidly.
2. Stretch each bay between its own two pier faces with `k_bay = (target - pier_total) / (assembled - pier_total)`, sliding along the group's rake: `x' = f(x)`, `z' = z + s_group * (f(x) - x)`. Raked lines stay straight at their donor slope, and every pier contact maps onto itself.
3. Set the pitch with recipe 3 (`slope = S_target - s_group`).
4. Translate rigid uprights by `f(centre) - centre` along the band's rake.

On the 2-bay guard this was `k_bay = 1.040` (4.0 % in the bays, TD drift <= 2.0 %).

Alternatively, put a small residual into **vertex-free strips** of a plain part: x-intervals no vertex falls in, such as a pier's outer margin. Only the faces spanning them stretch: 0.39 cm over four strips (5.01 cm) is 3.9 % on those faces and 0 elsewhere.

**Shared piers.** Repeated bays share one intermediate pier, built as `mirror(H) + H` from the end pier's inner half `H`. Never butt two end piers. Example: a 514 cm level run = `[end, bay, bay, shared, bay]` + mirror (3-2-3 bays).

```python
def plan_bays(target_len, bay_len, max_trim=0.08):
    """Whole-bay count for a run, plus the residual axial scale for linear runs only."""
    if target_len <= 0 or bay_len <= 0:
        raise ValueError("lengths must be positive")
    base = max(1, round(target_len / bay_len))
    n = min((c for c in (base - 1, base, base + 1) if c >= 1),
            key=lambda c: abs(target_len / (c * bay_len) - 1.0))
    scale = target_len / (n * bay_len)
    return {"bays": n, "residual_scale": scale, "trim_fraction": abs(scale - 1.0),
            "within_tolerance": abs(scale - 1.0) <= max_trim,
            "upright_pitch": bay_len * scale}        # uprights are respaced, never scaled
```

## 3. `plumb_rake_shear` — rake a linear run, keep uprights rigid

`z' = z + (x - x0) * slope` keeps every vertical cross-section plumb (x is untouched), so butt faces and caps stay vertical and meet piers without twist. Run length grows by `k = sqrt(1 + slope^2)`; uncompensated, along-run TD drops to `TD / k` (the carving stretches). With `compensate_u`, each face's UVs slide along that face's own `dUV/dx` gradient by `(x - x0) * (k - 1)`, so along-run TD and the plumb (vertical) TD both equal the donor and the strip stays inside its exact V-band. Faces whose normal is close to ±X (ends, caps) are translated rigidly and keep their UVs; keep them as separate UV islands (standard for trims).

Known compromise: on a vertical side face the band's thickness measured *perpendicular to the slope* shrinks by `1/k`, so area-based TD on side faces reads `sqrt(k)` higher while both directional densities match the donor. That is the price of plumb sections; if the carving must read perpendicular to the slope, re-model that run instead of shearing.

```python
def _uv_gradient_along_x(points, uvs):
    """dUV/dx (world) across one face, or None for faces nearly perpendicular to X."""
    n = Vector((0.0, 0.0, 0.0))
    for i, p in enumerate(points):
        n += p.cross(points[(i + 1) % len(points)])
    if n.length < 1e-12:
        return None
    n.normalize()
    d2 = 1.0 - n.x * n.x                            # |X projected onto the face plane|^2
    if d2 < 0.25:                                    # |n.x| > ~0.87: end/butt/cap face
        return None
    t1 = (points[1] - points[0]).normalized()
    t2 = n.cross(t1)
    A = np.array([[(p - points[0]).dot(t1), (p - points[0]).dot(t2), 1.0] for p in points])
    J = np.linalg.lstsq(A, np.array(uvs), rcond=None)[0]   # rows: d/da, d/db, offset
    g = (J[0] * t1.x + J[1] * t2.x) / d2
    return Vector((float(g[0]), float(g[1])))


def plumb_rake_shear(obj, x0, slope, compensate_u=True, u_span=None, rigid_objects=()):
    """Shear a linear_run object along world X; translate rigid_uprights without shearing.

    u_span: optional (u_lo, u_hi) the compensated strip must stay inside. Exceeding it is
    fine for a trim that tiles in U; otherwise change the bay count instead.
    Returns gaps the caller must resolve: rigid uprights leave half_width*|slope| at the
    downhill base and uphill top corners (cover with tenons, raked shoes or a deeper string).
    """
    _require_single_user(obj)
    if any(r is obj for r in rigid_objects):
        raise ValueError("an object cannot be both the sheared run and a rigid upright")
    k = math.sqrt(1.0 + slope * slope)
    mw = obj.matrix_world.copy()
    shear = Matrix(((1, 0, 0, 0), (0, 1, 0, 0), (slope, 0, 1, 0), (0, 0, 0, 1)))
    W = Matrix.Translation((x0, 0, 0)) @ shear @ Matrix.Translation((-x0, 0, 0))
    L = mw.inverted() @ W @ mw                       # the same shear in object space

    me = obj.data
    had_custom = me.has_custom_normals
    old_normals = [Vector(c.vector) for c in me.corner_normals] if had_custom else None

    bm = bmesh.new()
    bm.from_mesh(me)
    uv_l = bm.loops.layers.uv.active
    report = {"k": k, "pitch_deg": math.degrees(math.atan(slope)), "compensated_faces": 0,
              "rigid_faces": 0, "u_range_after": None, "u_overflow": False, "uprights": []}
    if compensate_u and uv_l is not None:
        u_lo, u_hi = math.inf, -math.inf
        for f in bm.faces:
            pts = [mw @ l.vert.co for l in f.loops]
            g = _uv_gradient_along_x(pts, [tuple(l[uv_l].uv) for l in f.loops])
            if g is None:
                report["rigid_faces"] += 1
                continue
            for l, p in zip(f.loops, pts):
                l[uv_l].uv = l[uv_l].uv + g * ((p.x - x0) * (k - 1.0))
                u_lo, u_hi = min(u_lo, l[uv_l].uv.x), max(u_hi, l[uv_l].uv.x)
            report["compensated_faces"] += 1
        if report["compensated_faces"]:
            report["u_range_after"] = [u_lo, u_hi]
            if u_span is not None:
                report["u_overflow"] = u_lo < u_span[0] - 1e-6 or u_hi > u_span[1] + 1e-6

    bm.transform(L)
    bm.normal_update()
    bm.to_mesh(me)
    bm.free()
    if had_custom:                                    # carry authored split normals: n' = L^-T n
        N = L.to_3x3().inverted().transposed()
        me.normals_split_custom_set([(N @ n).normalized() for n in old_normals])
    me.update()

    report["tangents_ok"] = None
    if me.uv_layers.active is not None and all(len(p.vertices) <= 4 for p in me.polygons):
        me.calc_tangents(uvmap=me.uv_layers.active.name)
        report["tangents_ok"] = True
        me.free_tangents()

    for r in rigid_objects:
        xs = [(r.matrix_world @ Vector(c)).x for c in r.bound_box]
        cx, hw = 0.5 * (min(xs) + max(xs)), 0.5 * (max(xs) - min(xs))
        dz = (cx - x0) * slope
        r.matrix_world = Matrix.Translation((0.0, 0.0, dz)) @ r.matrix_world
        report["uprights"].append({"object": r.name, "dz": dz, "contact_gap_m": hw * abs(slope)})
    return report
```

`calc_tangents` only accepts tris/quads; caps from recipe 2 are tris, but if a run carries ngons the report says `tangents_ok: None` — triangulate at export (Unreal recomputes MikkTSpace on import anyway).

**Real-donor rake notes** (SM_balcony_diagonal → 390 × 192.5 cm, 2026-11-29):

- **`compensate_u=True` is for tiling trims.** It slides UVs along the strip; on a baked atlas island it samples outside the island. Rake from a donor already near the target pitch and shear only the slope *difference*, so `k` stays about 1 (26.46° → 26.27°: TD drift <= 2 % with `compensate_u=False`).
- **Vendor raked parts are not one rake.** The coping top ran at 26.23°, the stringer band at 26.46°, and the pier copings at 25.82° and 25.95°. One shear keeps those differences, and repeated modules then step at every joint: 0.94 cm between coping and band modules, then 1.7 mm at the pier coping.
  - Measure each group's own slope by downward ray casts on its top surface.
  - Shear each group to the target about its joint with the run: `z += d * (x - x_joint)` keeps plumb faces plumb and the joint closed.
  - Move a group only downward into its neighbours (here a constant drop of `max((S_band - S_group) * x_donor)`, about 1 cm), so no joint opens.
- **Normals across topology changes.** The read-then-set carry above survives only topology-preserving edits. Before bisects and joins:
  1. Copy `corner_normals` into a FLOAT_VECTOR corner attribute; bmesh interpolates it like a UV.
  2. Transform it with each edit's `L^-T`.
  3. Write it back with `normals_split_custom_set`.

  Zero vectors on new cap corners fall back to face normals.

## 5. Proud Overlapping Newel Post (corner, departure and foot joins)

User-approved rule (29 Nov 2026) for fitting remodelled kit stairs: level and raked banisters meet in **one** shared square newel. The newel houses both rails, with no daylight gaps and no z-fighting.

- **Plan:** the newel is at least about **1.07×** the widest rail section it houses, at every height (about 1 cm a side).
- **Cap:** the newel cap stands **+5 to +6 cm** above the highest rail coping.

**Why both numbers.** A newel cut from the rail's own pier repeats the coping profile. On SM_Balcony_a the cap was ±13.39 against the coping's ±13.38–13.43, and the tops were 120.489 against 120.49–120.50. A rail overlapping it therefore shares faces (z-fight). A butt cut at the cap face instead leaves gaps against the ±9.16 shaft.

**Construction from a donor pier:**

1. Double the end pier: the pier plus its mirror about the pier's inner face.
2. Clip a 45° wedge (keep `y >= |x|`), rotate it 4×, and weld the mitres.
3. Panels wider than the narrowest shaft are sliced into fragments by the mitres. Delete those recesses first and fill them flush, mapping the fill with each panel's own back-wall UV affine.
4. **Widen** the post in plan about its axis by up to 7.5 %: plumb faces stay plumb, and texel drift stays <= 7.5 % on the top and 3.7 % on the sides.
5. **Lift** the cap by repeating a slice of its plain vertical sides. Pick a z-range crossed only by vertical edges, so the slice's loops match the cut loops exactly and its UVs are a copy (texel-exact). Give the slice its own lightmap unit.
6. Measured result on SM_Balcony_a: 30.47 → 32.75 cm square, cap lifted 5.5 cm to 125.99 cm, texel drift <= 6.7 %.

**Joins:**

- A stock level rail needs **no trim**: its end pier is the newel's own profile 7.5 % smaller, so it sits wholly inside.
- A raked rail whose end pier is wider than the newel shaft (±10.5 against ±9.85) is trimmed (recipe 2). It then seats 1 cm inside the narrowest neck, with its coping top below the newel top.
- Anything wider than the newel at its height (a ±15.5 raked stringer against a ±14.5 base and ±12.8 lower panel) **butts** on the newel face with a stepped cut. Trim full copies at each plane, keep each copy's height zone, and weld the seams. Leave the exposed step inside the newel.
- Single shared intermediate piers inside runs follow the same idea: one pier per joint, never two.

## 6. Lightmap (UV1) for repeated and mirrored units

Copies and mirrors carry identical lightmap charts, and unmodified overlap measured 5–79 %.

1. Tag faces with an integer unit.
2. Take each face's chart from the **donor's own lightmap layer**, and UV0 only for caps and new faces.
3. Offset unit `k` by `2k` in u, so identical charts cannot merge.
4. Run `bpy.ops.uv.pack_islands(udim_source='CLOSEST_UDIM', rotate=True, scale=True, merge_overlap=False, margin_method='FRACTION', margin=0.004, shape_method='CONCAVE')`.

Measured overlap after: 0–1.2 %.

## 7. Real-donor audit notes

- **TD:** match result faces to donor faces by identical UV0 triplets, and compare per-island area sums: `sqrt(sum A_donor / sum A_result)`. Bbox or material matching breaks on cut and mirrored parts. Mirrored faces (UV area sign flipped against the donor) are expected on mirrored units: count them, don't fail them. Count new degenerate UVs only on unmatched faces with real area (>= 1 mm²).
- **Openings (100 mm sphere):**
  - Project the infill along the depth axis and rasterise at 2 mm.
  - Take the largest clear circle from an exact EDT, and report the conservative upper bound (estimate + 0.484 cm), confirmed with BVH ring rays.
  - Validate with synthetic 9.5 cm and 10 cm controls, and use the unmodified donor as a positive control.
- **See-through slits:** the sphere test cannot see them. Map rays along the depth axis at 1 mm around every joint and compare with the donor. SM_balcony_diagonal itself has a native 0.3 × 29 cm slit at its top pier's inner face, which a remodel carries once per module.
- **Plumb:** classify edge tilt as vertical (<= 0.1°), near (0.1–1°) or taper (1–5°), using `atan2(hypot(dx, dy), dz)`, and compare counts with the donor. Sculpted donors have intentional tapers.
- **Unreal FBX donors:**
  - Unreal's v is flipped against Blender's; the importer and exporter handle it, so don't flip UVs by hand.
  - `ERROR: not enough data in this FBX layer` on import comes from short normal layers on `UCX_` hulls.
  - The colour attribute `Attribute` (BYTE_COLOR, CORNER) is all zeros: carry it and give new faces zeros.
  - Separate by Loose Parts works in `--background`.
- **Classify by measurement.** Pick a band by its longest run-axis extent, not its vertex count (a 16-vertex base was mistaken for the band). Cluster uprights by proximity (< 12 cm), not by rounding coordinates. Ignore face-size filters on long-triangle copings.
- **Sculpted walking surfaces** (rounded nosings, joints) cannot meet a 0.1 cm flatness check 0.2 cm inside the tread ends. Measure at several insets (0.2 / 2 / 4 cm and mid-tread) and report each.

## 4. `clean_material_slots` — no phantom slots in the FBX

Removes unused, `None` and duplicate slots and remaps `material_index` in one pass. A **used** `None` slot is a decision, not a cleanup: it raises unless you name the `fallback` material (or slot index) those faces should take.

```python
def clean_material_slots(obj, fallback=None):
    _require_single_user(obj)
    if any(s.link == 'OBJECT' for s in obj.material_slots):
        raise RuntimeError(f"{obj.name}: object-linked slots; relink to DATA before cleaning")
    me = obj.data
    mats = list(me.materials)
    if not mats:
        return {"before": [], "after": [], "remap": {}}
    idx = [0] * len(me.polygons)
    me.polygons.foreach_get("material_index", idx)
    used = Counter(idx)
    bad = sorted(i for i in used if i >= len(mats))
    if bad:
        raise ValueError(f"{obj.name}: faces use material indices {bad} beyond {len(mats)} slots")
    keep, remap = [], {}
    for i, mat in enumerate(mats):
        if used.get(i, 0) == 0:
            continue
        if mat is None:
            if fallback is None:
                raise ValueError(f"{obj.name}: slot {i} is None but used by {used[i]} faces; "
                                 "pass fallback=<Material or slot index>")
            mat = fallback if isinstance(fallback, bpy.types.Material) else mats[fallback]
            if mat is None:
                raise ValueError("fallback slot is itself None")
        if mat not in keep:
            keep.append(mat)
        remap[i] = keep.index(mat)
    before = [m.name if m else None for m in mats]
    me.materials.clear()
    for mat in keep:
        me.materials.append(mat)
    me.polygons.foreach_set("material_index", [remap[i] for i in idx])
    me.update()
    return {"before": before, "after": [m.name for m in keep], "remap": remap}
```

## 8. `cap_open_base_z0` — close open donor undersides for base bearing

Store-kit piers, plinths and balustrades (`SM_Balcony_a`, `SM_balcony_diagonal`, `SM_Compound_pier`) routinely ship with no `z = 0` underside face because the base sits on a floor. Engine base-bearing checks (`FootPatches` with downward `-Z` normals at `z = 0`) and manifold post checks fail on those open shells. Never replace the sculpted exterior with a box to fix it — close only the open bottom boundary loops in place at donor texel density.

```python
def cap_open_base_z0(obj, z_plane=0.0, z_tol=0.5, cap_uv_rect=(0.0, 0.0, 1.0, 1.0),
                     tex_res=2048, margin_px=3, target_td=None, cap_material_index=None,
                     snap_to_plane=True):
    """Cap open boundary loops lying on/near z = z_plane with downward (-Z) bearing faces.

    z_plane / z_tol are in scene units (cm in an Unreal-scale scene, m in a metre scene).
    Pass target_td in px per scene unit (TD_px_per_m * 0.01 in a cm scene), matching recipe 2.
    Copies secondary UV layers and corner colours from adjacent donor loops at each vertex.
    """
    _require_single_user(obj)
    mw = obj.matrix_world
    imw = mw.inverted()
    n_world = Vector((0.0, 0.0, -1.0))
    out_l = (mw.to_3x3().transposed() @ n_world).normalized()

    me = obj.data
    bm = bmesh.new()
    bm.from_mesh(me)

    base_edges = [
        e for e in bm.edges
        if e.is_boundary and all(abs((mw @ v.co).z - z_plane) <= z_tol for v in e.verts)
    ]
    report = {
        "z_plane": float(z_plane),
        "z_tol": float(z_tol),
        "base_edges_found": len(base_edges),
        "cap_faces_created": 0,
        "cap_area_scene": 0.0,
        "caps": [],
        "remaining_boundary_edges": sum(1 for e in bm.edges if e.is_boundary),
    }
    if not base_edges:
        bm.free()
        return report

    if snap_to_plane:
        for v in {v for e in base_edges for v in e.verts}:
            pw = mw @ v.co
            pw.z = z_plane
            v.co = imw @ pw

    filled = bmesh.ops.triangle_fill(bm, use_beauty=True, use_dissolve=False,
                                     edges=base_edges, normal=out_l)
    caps = [f for f in filled["geom"] if isinstance(f, bmesh.types.BMFace)]
    cap_set = set(caps)
    for f in caps:
        f.normal_update()
        if f.normal.dot(out_l) < 0.0:
            f.normal_flip()

    # Group connected cap regions so disjoint piers/bases unwrap independently.
    regions, seen = [], set()
    for f in caps:
        if f in seen:
            continue
        stack, region = [f], []
        seen.add(f)
        while stack:
            g = stack.pop()
            region.append(g)
            for e in g.edges:
                for h in e.link_faces:
                    if h in cap_set and h not in seen:
                        seen.add(h)
                        stack.append(h)
        regions.append(region)

    act_uv_name = me.uv_layers.active.name if me.uv_layers.active else None
    uv_l = bm.loops.layers.uv.get(act_uv_name) if act_uv_name else bm.loops.layers.uv.active
    sec_uvs = [l for nm, l in bm.loops.layers.uv.items() if l != uv_l]
    color_layers = list(bm.loops.layers.float_color.values()) + list(bm.loops.layers.color.values())
    new_layer = bm.faces.layers.int.get("rt_new")

    u0, v0, u1, v1 = cap_uv_rect
    m = margin_px / float(tex_res)
    aw, ah = (u1 - u0) - 2 * m, (v1 - v0) - 2 * m
    if aw <= 0 or ah <= 0:
        bm.free()
        raise ValueError("cap_uv_rect is smaller than twice the margin")

    total_area = 0.0
    for region in regions:
        if cap_material_index is not None:
            mat = cap_material_index
        else:
            near = Counter(h.material_index for g in region for e in g.edges
                           for h in e.link_faces if h not in cap_set)
            mat = near.most_common(1)[0][0] if near else 0
        loops = [l for g in region for l in g.loops]
        xy = {l: ((mw @ l.vert.co).x, (mw @ l.vert.co).y) for l in loops}
        xmin = min(x for x, _ in xy.values()); xmax = max(x for x, _ in xy.values())
        ymin = min(y for _, y in xy.values()); ymax = max(y for _, y in xy.values())
        w, h = max(xmax - xmin, 1e-9), max(ymax - ymin, 1e-9)
        fit = min(aw / w, ah / h)
        s = fit if target_td is None else min(target_td / tex_res, fit)
        ou = u0 + m + (aw - w * s) * 0.5
        ov = v0 + m + (ah - h * s) * 0.5
        reg_area = 0.0
        for g in region:
            g.material_index = mat
            if new_layer is not None:
                g[new_layer] = 1
            pts = [mw @ l.vert.co for l in g.loops]
            reg_area += _poly_area(pts)
            for l in g.loops:
                if uv_l is not None:
                    px, py = xy[l]
                    l[uv_l].uv = (ou + (px - xmin) * s, ov + (py - ymin) * s)
                donor = next((dl for dl in l.vert.link_loops if dl.face not in cap_set), None)
                if donor is not None:
                    for su in sec_uvs:
                        l[su].uv = donor[su].uv
                    for cl in color_layers:
                        l[cl] = donor[cl]
        total_area += reg_area
        report["caps"].append({
            "faces": len(region),
            "material_index": mat,
            "area_scene": reg_area,
            "td_px_per_scene_unit": s * tex_res,
            "td_reduced_to_fit": target_td is not None and s < target_td / tex_res,
        })

    bm.normal_update()
    report["cap_faces_created"] = len(caps)
    report["cap_area_scene"] = total_area
    report["remaining_boundary_edges"] = sum(1 for e in bm.edges if e.is_boundary)
    bm.to_mesh(me)
    bm.free()
    me.update()
    return report
```

## 9. `audit_donor_lineage` — Rule 11 strict donor-lineage gate

Machine check enforcing Rule 11 (zero procedural primitive substitution). Compares every triangulated face of the exported result against the donor mesh(es) in `COL_Reference` by preserved `UVmap_0` coordinates:
- **Exact donor triangles:** UV0 triplet matches a donor triangle (including both diagonal splits of donor quads, invariant to translation, rotation, mirroring, bay repetition and plumb rake shear).
- **Bisected donor sub-triangles:** UV0 vertices lie strictly inside a single donor triangle of the same material (barycentric `>= -1e-4`), share at least one donor UV vertex or lie on donor UV edges, and match the donor triangle's TD within `<= 15%`.
- **New/unmatched triangles:** bisect/boolean cut caps, tenon end-caps, and `z = 0` bearing caps.

A procedural `SolidBuilder` / `create_cube` substitution with planar box-projected UVs scores ~0% donor lineage and fails immediately.

```python
def _strip_mat_suffix(name):
    return re.sub(r"\.\d{3}$", "", name) if name else None


def _point_in_tri_2d(p, a, b, c, eps=1e-4):
    v0 = (c[0] - a[0], c[1] - a[1])
    v1 = (b[0] - a[0], b[1] - a[1])
    v2 = (p[0] - a[0], p[1] - a[1])
    d00 = v0[0] * v0[0] + v0[1] * v0[1]
    d01 = v0[0] * v1[0] + v0[1] * v1[1]
    d11 = v1[0] * v1[0] + v1[1] * v1[1]
    d20 = v2[0] * v0[0] + v2[1] * v0[1]
    d21 = v2[0] * v1[0] + v2[1] * v1[1]
    denom = d00 * d11 - d01 * d01
    if abs(denom) < 1e-14:
        return False
    u = (d11 * d20 - d01 * d21) / denom
    v = (d00 * d21 - d01 * d20) / denom
    return u >= -eps and v >= -eps and (u + v) <= 1.0 + eps


def _weighted_median(pairs):
    """Area-weighted median of [(value, weight), ...]."""
    clean = sorted((v, w) for v, w in pairs if w > 0.0 and math.isfinite(v))
    if not clean:
        return None
    half = 0.5 * sum(w for _, w in clean)
    acc = 0.0
    for v, w in clean:
        acc += w
        if acc >= half:
            return float(v)
    return float(clean[-1][0])


def audit_donor_lineage(res_obj, donor_objs, uv_layer=None, min_donor_ratio=0.70,
                        max_td_drift=0.08, uv_decimals=4):
    """Verify Rule 11 donor-mesh lineage of res_obj against one or more COL_Reference donors.

    Fails fast if donor_objs is empty, any UV layer is missing, unauthored material slots appear,
    donor surface area or triangle ratio falls below min_donor_ratio (default 0.70), or the
    area-weighted median TD drift on matched donor triangles exceeds max_td_drift (default 0.08).
    """
    if res_obj is None or res_obj.type != 'MESH':
        raise TypeError("res_obj must be a mesh object")
    if isinstance(donor_objs, bpy.types.Object):
        donors = [donor_objs]
    else:
        donors = [o for o in donor_objs if o is not None]
    if not donors:
        raise RuntimeError("Rule 11 violation: no donor mesh supplied in COL_Reference")

    res_me = res_obj.data
    layer_name = uv_layer or (res_me.uv_layers.active.name if res_me.uv_layers.active else "UVmap_0")
    if layer_name not in res_me.uv_layers:
        raise RuntimeError(f"{res_obj.name}: missing UV layer '{layer_name}'")

    donor_mats = set()
    donor_uv_layers = set()
    donor_tri_map = {}          # (mat, sorted_uv_triplet) -> (wa_scene, abs_uv_area)
    donor_uv_verts = {}         # mat -> set of rounded (u, v)
    donor_uv_tris = {}          # mat -> list of (bbox4, (a, b, c), wa_scene, abs_uv_area)

    for dobj in donors:
        if dobj.type != 'MESH' or len(dobj.data.polygons) == 0:
            raise RuntimeError(f"Rule 11 violation: donor '{dobj.name}' is not a valid mesh")
        dme = dobj.data
        if layer_name not in dme.uv_layers:
            raise RuntimeError(f"donor '{dobj.name}': missing UV layer '{layer_name}'")
        donor_uv_layers.update(l.name for l in dme.uv_layers)
        dmw = dobj.matrix_world
        dmats = [_strip_mat_suffix(m.name) if m else None for m in dme.materials]
        donor_mats.update(m for m in dmats if m is not None)
        duv = dme.uv_layers[layer_name].data
        dverts = [dmw @ v.co for v in dme.vertices]

        def _reg_tri(mat_nm, pts3, uvs3):
            wa = _poly_area(pts3)
            ua = _uv_area(uvs3)
            key = (mat_nm, tuple(sorted((round(u, uv_decimals), round(v, uv_decimals)) for u, v in uvs3)))
            if key not in donor_tri_map or (donor_tri_map[key][0] <= 1e-12 and wa > 1e-12):
                donor_tri_map[key] = (wa, ua)
            vset = donor_uv_verts.setdefault(mat_nm, set())
            for u, v in uvs3:
                vset.add((round(u, uv_decimals), round(v, uv_decimals)))
            if wa > 1e-12 and ua > 1e-12:
                donor_uv_tris.setdefault(mat_nm, []).append((_bbox2(uvs3), uvs3, wa, ua))

        dme.calc_loop_triangles()
        for lt in dme.loop_triangles:
            p = dme.polygons[lt.polygon_index]
            mat_nm = dmats[p.material_index] if p.material_index < len(dmats) else None
            pts3 = [dverts[vi] for vi in lt.vertices]
            uvs3 = [tuple(duv[li].uv) for li in lt.loops]
            _reg_tri(mat_nm, pts3, uvs3)
        # Also register the alternate diagonal split of donor quads (survives mirroring/retriangulation).
        for p in dme.polygons:
            if len(p.loop_indices) != 4:
                continue
            mat_nm = dmats[p.material_index] if p.material_index < len(dmats) else None
            lis = list(p.loop_indices)
            vis = [dme.loops[li].vertex_index for li in lis]
            pts4 = [dverts[vi] for vi in vis]
            uvs4 = [tuple(duv[li].uv) for li in lis]
            for i0, i1, i2 in ((0, 1, 2), (0, 2, 3), (0, 1, 3), (1, 2, 3)):
                _reg_tri(mat_nm, [pts4[i0], pts4[i1], pts4[i2]], [uvs4[i0], uvs4[i1], uvs4[i2]])

    # Build a spatial UV grid for fast bisected sub-triangle lookup (16x16 bins in [0, 1]).
    uv_grid = {}
    for mat_nm, tlist in donor_uv_tris.items():
        g = {}
        for item in tlist:
            b = item[0]
            ix0, iy0 = int(math.floor(b[0] * 16)), int(math.floor(b[1] * 16))
            ix1, iy1 = int(math.floor(b[2] * 16)), int(math.floor(b[3] * 16))
            for ix in range(ix0, ix1 + 1):
                for iy in range(iy0, iy1 + 1):
                    g.setdefault((ix, iy), []).append(item)
        uv_grid[mat_nm] = g

    rmw = res_obj.matrix_world
    rmats = [_strip_mat_suffix(m.name) if m else None for m in res_me.materials]
    ruv = res_me.uv_layers[layer_name].data
    rverts = [rmw @ v.co for v in res_me.vertices]
    res_me.calc_loop_triangles()

    total_tris = len(res_me.loop_triangles)
    total_area = 0.0
    exact_tris = 0
    exact_area = 0.0
    bisected_tris = 0
    bisected_area = 0.0
    new_tris = 0
    new_area = 0.0
    drifts = []

    for lt in res_me.loop_triangles:
        p = res_me.polygons[lt.polygon_index]
        mat_nm = rmats[p.material_index] if p.material_index < len(rmats) else None
        pts3 = [rverts[vi] for vi in lt.vertices]
        uvs3 = [tuple(ruv[li].uv) for li in lt.loops]
        wa = _poly_area(pts3)
        ua = _uv_area(uvs3)
        total_area += wa

        rkeys = tuple(sorted((round(u, uv_decimals), round(v, uv_decimals)) for u, v in uvs3))
        hit = donor_tri_map.get((mat_nm, rkeys))
        if hit is not None:
            exact_tris += 1
            exact_area += wa
            d_wa, d_ua = hit
            if wa > 1e-12 and d_wa > 1e-12 and ua > 1e-12 and d_ua > 1e-12:
                td_ratio = math.sqrt((ua / wa) / (d_ua / d_wa))
                drifts.append((abs(td_ratio - 1.0), wa))
            continue

        # Check bisected donor sub-triangle (all 3 UVs inside one donor tri, TD within 15%)
        # or Correct-Face-Attributes UV-slid donor face (>=1 exact donor UV vertex, centroid inside, TD within 2%).
        vset = donor_uv_verts.get(mat_nm, set())
        shared_uv_verts = sum(1 for k in rkeys if k in vset)
        matched_bisect = None
        if wa > 1e-12 and ua > 1e-12:
            g = uv_grid.get(mat_nm, {})
            cu = (uvs3[0][0] + uvs3[1][0] + uvs3[2][0]) / 3.0
            cv = (uvs3[0][1] + uvs3[1][1] + uvs3[2][1]) / 3.0
            cands = g.get((int(math.floor(cu * 16)), int(math.floor(cv * 16))), ())
            for b, duvs, d_wa, d_ua in cands:
                if ua <= d_ua * 1.05 and all(_point_in_tri_2d(pt, duvs[0], duvs[1], duvs[2]) for pt in uvs3):
                    td_ratio = math.sqrt((ua / wa) / (d_ua / d_wa))
                    if abs(td_ratio - 1.0) <= 0.15:
                        matched_bisect = abs(td_ratio - 1.0)
                        break
            if matched_bisect is None and shared_uv_verts >= 1:
                for b, duvs, d_wa, d_ua in cands:
                    if _point_in_tri_2d((cu, cv), duvs[0], duvs[1], duvs[2]):
                        td_ratio = math.sqrt((ua / wa) / (d_ua / d_wa))
                        if abs(td_ratio - 1.0) <= 0.02:
                            matched_bisect = abs(td_ratio - 1.0)
                            break

        if matched_bisect is not None:
            bisected_tris += 1
            bisected_area += wa
            drifts.append((matched_bisect, wa))
        else:
            new_tris += 1
            new_area += wa

    donor_tris = exact_tris + bisected_tris
    donor_area = exact_area + bisected_area
    donor_tri_ratio = donor_tris / max(total_tris, 1)
    donor_area_ratio = donor_area / max(total_area, 1e-12)
    median_td_drift = _weighted_median(drifts)
    drift_w_sum = sum(w for _, w in drifts)
    mean_td_drift = (sum(d * w for d, w in drifts) / drift_w_sum) if drift_w_sum > 0 else None

    unmatched_mats = sorted({m for m in rmats if m is None or m not in donor_mats})
    res_uv_names = {l.name for l in res_me.uv_layers}
    missing_uvs = sorted(donor_uv_layers - res_uv_names)

    passed = (
        total_tris > 0
        and donor_area_ratio >= min_donor_ratio
        and donor_tri_ratio >= min_donor_ratio
        and median_td_drift is not None
        and median_td_drift <= max_td_drift
        and not unmatched_mats
        and not missing_uvs
    )
    return {
        "object": res_obj.name,
        "donors": [d.name for d in donors],
        "uv_layer": layer_name,
        "passed": bool(passed),
        "total_tris": total_tris,
        "exact_donor_tris": exact_tris,
        "bisected_donor_tris": bisected_tris,
        "new_cap_tris": new_tris,
        "donor_tri_ratio": round(donor_tri_ratio, 4),
        "donor_area_ratio": round(donor_area_ratio, 4),
        "exact_tri_ratio": round(exact_tris / max(total_tris, 1), 4),
        "exact_area_ratio": round(exact_area / max(total_area, 1e-12), 4),
        "median_td_drift": round(median_td_drift, 5) if median_td_drift is not None else None,
        "mean_td_drift": round(mean_td_drift, 5) if mean_td_drift is not None else None,
        "unmatched_materials": unmatched_mats,
        "missing_uv_layers": missing_uvs,
        "thresholds": {"min_donor_ratio": min_donor_ratio, "max_td_drift": max_td_drift},
    }
```

## Verified behaviour (Blender 5.2.2 headless smoke test, 2026-11-29)

Synthetic bay: coping + plinth + 3 uprights, 2048 atlas at 512 px/m, two UV layers, a linear float corner colour and a byte point colour, donor slots `[Stone, None, Carved, Unused]`. 64 checks, 0 failures, 0 exceptions.

| Check | Result |
|-------|--------|
| Audit: `None` slot, unused slots, UV layers, colour encodings, median TD | all reported; TD 512 px/m |
| Bisect interpolates corner float colour and UV at the cut | exact to 1e-6 |
| Caps: material, UV inside rect + 3 px margin, TD | donor material, inside, 512 px/m |
| Hollow (pierced) section cap | ring area exact (hole kept open) |
| Rake 35°: coping/plinth pitch, plumb ends, upright lean | exact to 1e-6, `|n.z| < 1e-6`, 0.0° |
| Along-run and plumb TD after compensation | donor 512 px/m to 1e-5 relative (float32 UV storage) |
| Coping V-band after rake; all UVs | identical to donor; inside [0, 1] |
| Custom split normals after shear | match new face normals (< 1e-4) |
| `clean_material_slots`; multi-user mesh; used `None` slot | 0 `None`/unused slots; refused; raises |
| `plan_bays(2.5, 1.2)` / `(3.0, 1.2)` | 2 bays at 4.2 % / outside the 8 % tolerance |

Measure verticality with `atan2(hypot(dx, dy), dz)`, not `acos(dz / length)`: `mathutils` is float32 and `acos` near 1 reports ~0.004° on edges whose x/y are bit-identical.

Not covered by the smoke test: object rotation other than identity, runs along Y, and carved (non-box) donor topology — re-verify on the real donor with `audit_donor_mesh` before and after.

## Blender API gotchas hit here

| Gotcha | Fix |
|--------|-----|
| `bm.edges[i]` raises `outdated internal index table` | `bm.edges.ensure_lookup_table()` before indexing |
| `use_auto_smooth` / `calc_normals_split()` removed (4.1+) | normals are automatic; read `me.corner_normals`, write `normals_split_custom_set` |
| `mesh.vertex_colors` legacy | use `me.color_attributes` / `bm.loops.layers.float_color` and `.color` |
| `--python` script errors still exit 0 | put `--python-exit-code 1` **before** `--python script.py` (verified on 5.2.2: placed after, a failing script still exits 0) |
