# Rake and 9-Slice Recipes

> Reference for: kit-part-remodeling
> Load when: auditing a donor kit part, cutting or capping a run, changing a rail's length or rake, sizing a newel or a support block, or checking a remodel before export

`bpy` / `bmesh` / `mathutils` plus Blender's bundled `numpy`. Every fenced `python` block is plain Python that runs through `execute_blender_code` and in `blender --background`: exec the blocks of this file in order to load every helper. Two helpers call operators (`join_objects`, `make_lightmap`) and need their objects in the active view layer. Executed on Blender 5.2.2 LTS headless (`--factory-startup`), written against the 4.1+ mesh API (`Mesh.corner_normals`, `color_attributes`, no `use_auto_smooth`); run the checks once on any other version.

These recipes make a kit part fit: a different length, a different rake, a cut and capped end, a junction piece of the right size. None of them changes what is inside a bay. Openings, tracery and carved members stay as the vendor made them; the number of bays changes only by whole bays.

Conventions:
- The run axis is **world +X** and up is **world +Z**. Rotate the working copy first if the donor runs along Y.
- Every editing function refuses a multi-user mesh, so a working copy can never write through to the `COL_Reference` donor. Make the copy with `obj.copy()` **and** `obj.data.copy()`.
- "Texel density" (TD) is `tex_res * sqrt(uv_area / world_area)` per face, in **px per scene unit**: px per cm in an Unreal-convention scene (`scale_length = 0.01`, 1 unit = 1 cm), where a 270 px/m donor reads 2.7. `donor_uv_per_unit` (section 6) is the same density with no texture size in it; recipe 2 wants `target_td = donor_uv_per_unit(...) * tex_res`. A density 100x off makes caps 100x too small or fits them down to the rect.
- UV layers are chosen by name. A function that writes UVs raises on a mesh with several UV layers unless it is told which one, and raises on a name the mesh does not have. Blender's active layer is never used.
- A check in this file measures what it names, on the meshes it is given. A pass is not acceptance. Unreal's kit preview accepts or refuses a part, and the art is judged by looking at donor and result side by side.

## Shared helpers

```python
import math
import re
import statistics
from collections import Counter

import bmesh
import bpy
import numpy as np
from mathutils import Matrix, Vector

CN = "rm_cn"          # stashed corner normals: FLOAT_VECTOR, CORNER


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


def _uv_layer_name(me, uv_layer):
    """The UV layer to write on, by name. A mesh with several layers must be told which one."""
    names = [l.name for l in me.uv_layers]
    if uv_layer is not None:
        if uv_layer not in names:
            raise ValueError(f"UV layer '{uv_layer}' not found; the mesh has {names}")
        return uv_layer
    if len(names) > 1:
        raise ValueError(f"name the UV layer (uv_layer=...); the mesh has {names}")
    return names[0] if names else None


def _uv_islands(me, uv, faces=None):
    """Polygon indices grouped into UV islands on one layer's data, largest first: faces that share a
    vertex at the same UV. `faces` limits the grouping to those polygons."""
    polys = [me.polygons[i] for i in faces] if faces is not None else list(me.polygons)
    parent = {p.index: p.index for p in polys}

    def find(i):
        while parent[i] != i:
            parent[i] = parent[parent[i]]
            i = parent[i]
        return i
    seen = {}
    for p in polys:
        for li, vi in zip(p.loop_indices, p.vertices):
            u, v = uv[li].uv
            first = seen.setdefault((vi, round(u, 5), round(v, 5)), p.index)
            if first != p.index:
                parent[find(p.index)] = find(first)
    groups = {}
    for p in polys:
        groups.setdefault(find(p.index), []).append(p.index)
    return sorted(groups.values(), key=len, reverse=True)


def _bary_in_tri(p, a, b, c, eps=1e-4):
    """None when 2D point p is outside triangle abc, else its distance to the nearest edge in
    barycentric units."""
    v0 = (c[0] - a[0], c[1] - a[1])
    v1 = (b[0] - a[0], b[1] - a[1])
    v2 = (p[0] - a[0], p[1] - a[1])
    d00, d01, d11 = v0[0] * v0[0] + v0[1] * v0[1], v0[0] * v1[0] + v0[1] * v1[1], v1[0] * v1[0] + v1[1] * v1[1]
    d20, d21 = v2[0] * v0[0] + v2[1] * v0[1], v2[0] * v1[0] + v2[1] * v1[1]
    den = d00 * d11 - d01 * d01
    if abs(den) < 1e-14:
        return None
    u = (d11 * d20 - d01 * d21) / den
    v = (d00 * d21 - d01 * d20) / den
    if u < -eps or v < -eps or u + v > 1.0 + eps:
        return None
    return min(u, v, 1.0 - u - v)


def _weighted_median(pairs):
    clean = sorted((v, w) for v, w in pairs if w > 0.0 and math.isfinite(v))
    if not clean:
        return None
    half, acc = 0.5 * sum(w for _, w in clean), 0.0
    for v, w in clean:
        acc += w
        if acc >= half:
            return float(v)
    return float(clean[-1][0])


def _cn_get(me):
    buf = np.empty(len(me.loops) * 3, dtype=np.float32)
    me.attributes[CN].data.foreach_get("vector", buf)
    return buf.reshape(-1, 3).astype(np.float64)


def _cn_set(me, v):
    me.attributes[CN].data.foreach_set("vector", np.ascontiguousarray(v, dtype=np.float32).ravel())


def _cn_transform(me, N):
    """Carry the stashed corner normals (section 5) through a linear edit whose normal matrix, the
    inverse transpose of the edit, is N. Corners with no stashed normal stay zero."""
    if CN in me.attributes:
        v = _cn_get(me) @ np.array(N).T
        v /= np.maximum(np.linalg.norm(v, axis=1), 1e-12)[:, None]
        _cn_set(me, v)
```

## 1. `audit_donor_mesh` — record what must survive

Run on the donor in `COL_Reference` before duplicating, store the dict (e.g. as JSON in a text block or custom property), and re-run on the working copy at handoff to diff against it.

```python
def audit_donor_mesh(obj, tex_res=2048, max_islands=64, uv_layer=None):
    """What the mesh carries. Texel density is reported for every UV layer; the per-slot UV boxes and
    the island list are for `uv_layer`, by default the first layer (UV channel 0 of an Unreal export).
    Blender's active layer changes nothing here."""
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

    names = [l.name for l in me.uv_layers]
    if uv_layer is not None and uv_layer not in names:
        raise ValueError(f"UV layer '{uv_layer}' not found; the mesh has {names}")
    measured = uv_layer or (names[0] if names else None)
    areas = [_poly_area([mw @ me.vertices[v].co for v in p.vertices]) for p in me.polygons]
    layers = []
    for l in me.uv_layers:
        td, flat = [], 0
        for p, area in zip(me.polygons, areas):
            if area <= 1e-12:
                continue
            ua = _uv_area([tuple(l.data[li].uv) for li in p.loop_indices])
            if ua > 1e-12:
                td.append(tex_res * math.sqrt(ua / area))
            else:
                flat += 1
        layers.append({"name": l.name, "active": l.active, "active_render": l.active_render,
                       "median_td_px_per_unit": statistics.median(td) if td else None,
                       "faces_with_no_uv_area": flat})

    per_slot_uv, islands = {}, []
    if measured is not None:
        uv = me.uv_layers[measured].data
        for p in me.polygons:
            uvs = [tuple(uv[li].uv) for li in p.loop_indices]
            per_slot_uv[p.material_index] = _merge_bbox(per_slot_uv.get(p.material_index), _bbox2(uvs))
        for faces in _uv_islands(me, uv)[:max_islands]:
            box = None
            for fi in faces:
                box = _merge_bbox(box, _bbox2([tuple(uv[li].uv) for li in me.polygons[fi].loop_indices]))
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
        "uv_layers": layers,
        "measured_uv_layer": measured,
        "per_slot_uv_bbox": {k: [round(x, 6) for x in v] for k, v in sorted(per_slot_uv.items())},
        "uv_islands": islands,
        "color_attributes": [{"name": a.name, "domain": a.domain, "data_type": a.data_type,
                              "encoding": "linear float" if a.data_type == 'FLOAT_COLOR' else "sRGB byte"}
                             for a in me.color_attributes],
        "custom_normals": me.has_custom_normals,
        "median_td_px_per_unit": next((l["median_td_px_per_unit"] for l in layers if l["name"] == measured), None),
        "tex_res": tex_res,
    }
```

Read the report for: `none_slots` (empty slots: the Unreal return import checks slot names against the return and refuses a `WorldGridMaterial` slot), `out_of_range_material_indices`, each UV layer's density and how many faces have no area on it, the UV box of each slot and of the 64 largest islands on the measured layer (where a run is one island on a trim sheet, its box gives that run's **V-band**), whether colours are stored as float or byte, and whether custom normals must be carried. The stored type of a colour does not say what the material does with it: that is in the Unreal donor contract.

## 2. `uv_preserving_bisect_and_cap` — module-boundary cut

`bmesh.ops.bisect_plane` splits edges through BMesh's custom-data interpolation, so the new cut vertices get **interpolated UVs and corner/point colours** for free (run: a linear colour ramp reads exactly linear at the cut). Caps are built with `triangle_fill`, which handles nested loops (pierced tracery, hollow sections) as holes. Caps take the material of the faces they close and are projected flat into `cap_uv_rect`, a plain region of the donor's own atlas found by measurement (section 6), at the donor's density, inset by the 2–4 px margin.

```python
def _cap_rect(cap_uv_rect, tex_res, margin_px):
    """(u0, v0, usable width, usable height, margin) of a cap rect; raises if the margin eats it."""
    u0, v0, u1, v1 = cap_uv_rect
    m = margin_px / float(tex_res)
    aw, ah = (u1 - u0) - 2 * m, (v1 - v0) - 2 * m
    if aw <= 0 or ah <= 0:
        raise ValueError("cap_uv_rect is smaller than twice the margin")
    return u0, v0, aw, ah, m


def _map_caps(bm, mw, caps, tu, tv, uv_name, rect, tex_res, target_td, cap_material_index):
    """Finish freshly filled cap faces: the `rm_new` tag, the material of the faces each region
    closes, UVs on the named layer inside the cap rect (projected on world axes tu, tv), and corner
    colours carried from the donor loop at each vertex. Every other UV layer is left at (0, 0) for
    pin_plain_secondary_uvs. One row per connected cap region comes back."""
    new_l = bm.faces.layers.int["rm_new"]
    uv_l = bm.loops.layers.uv[uv_name] if uv_name else None
    other_uvs = [l for nm, l in bm.loops.layers.uv.items() if nm != uv_name]
    color_layers = list(bm.loops.layers.float_color.values()) + list(bm.loops.layers.color.values())
    u0, v0, aw, ah, m = rect
    cap_set = set(caps)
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
    rows = []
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
        area = 0.0
        for g in region:
            g.material_index = mat
            g[new_l] = 1                                # new faces, for the lightmap repack and the handoff audit
            area += _poly_area([mw @ l.vert.co for l in g.loops])
            for l in g.loops:
                if uv_l is not None:
                    a, b = ab[l]
                    l[uv_l].uv = (ou + (a - amin) * s, ov + (b - bmin) * s)
                for o in other_uvs:
                    l[o].uv = (0.0, 0.0)
                donor = next((dl for dl in l.vert.link_loops if dl.face not in cap_set), None)
                if donor is not None:
                    for cl in color_layers:
                        l[cl] = donor[cl]               # carry AO / tint masks onto the cap
        rows.append({"faces": len(region), "material_index": mat, "area": area,
                     "td_px_per_unit": s * tex_res,
                     "td_reduced_to_fit": target_td is not None and s < target_td / tex_res,
                     "uv_rect_used": [ou, ov, ou + w * s, ov + h * s]})
    return rows


def uv_preserving_bisect_and_cap(obj, plane_co, plane_no, clear_inner=False, clear_outer=True,
                                 cap_uv_rect=(0.0, 0.0, 1.0, 1.0), tex_res=2048, margin_px=3,
                                 target_td=None, cap_material_index=None, uv_layer=None):
    """Cut obj by a world-space plane, delete one side, cap the hole inside cap_uv_rect.

    cap_uv_rect: (u0, v0, u1, v1) plain region of the donor atlas (section 6 finds it). The caps'
    polygon indices come back as report["cap_face_indices"]: they are NOT the last faces of the
    mesh, because BMesh reuses the slots of the faces the cut removed. target_td: px per scene unit
    for the caps (donor_uv_per_unit(...) * tex_res); None fits each cap to the rect. uv_layer names
    the layer the caps are mapped on: required when the mesh has several. The other layers are left
    at (0, 0) on caps: pin them with pin_plain_secondary_uvs (section 6). A cut through an open
    section cannot be capped: report["uncapped_cut_edges"] counts the cut edges left open.
    """
    _require_single_user(obj)
    if clear_inner and clear_outer:
        raise ValueError("clear_inner and clear_outer together would delete everything")
    me = obj.data
    capping = clear_inner or clear_outer
    uv_name = _uv_layer_name(me, uv_layer) if (capping or uv_layer is not None) else None
    rect = _cap_rect(cap_uv_rect, tex_res, margin_px)
    mw = obj.matrix_world
    imw = mw.inverted()
    n_world = Vector(plane_no).normalized()
    co_l = imw @ Vector(plane_co)
    no_l = (mw.to_3x3().transposed() @ n_world).normalized()   # plane normal into local space

    bm = bmesh.new()
    bm.from_mesh(me)
    if bm.faces.layers.int.get("rm_new") is None:
        bm.faces.layers.int.new("rm_new")
    res = bmesh.ops.bisect_plane(bm, geom=bm.verts[:] + bm.edges[:] + bm.faces[:], dist=1e-6,
                                 plane_co=co_l, plane_no=no_l, use_snap_center=False,
                                 clear_outer=clear_outer, clear_inner=clear_inner)
    cut_edges = [e for e in res["geom_cut"]
                 if isinstance(e, bmesh.types.BMEdge) and e.is_valid and e.is_boundary]
    report = {"cut_edges": len(cut_edges), "caps": [], "cap_face_indices": [], "uncapped_cut_edges": 0,
              "cap_uv_layer": uv_name}
    if cut_edges and capping:
        out_l = no_l if clear_outer else -no_l             # caps face the removed side
        filled = bmesh.ops.triangle_fill(bm, use_beauty=True, use_dissolve=False, edges=cut_edges, normal=out_l)
        caps = [f for f in filled["geom"] if isinstance(f, bmesh.types.BMFace)]
        for f in caps:
            f.normal_update()
            if f.normal.dot(out_l) < 0.0:
                f.normal_flip()
        up = Vector((0.0, 0.0, 1.0))
        tv = (up - up.dot(n_world) * n_world)
        tv = tv.normalized() if tv.length > 1e-6 else n_world.orthogonal().normalized()
        tu = tv.cross(n_world).normalized()
        report["caps"] = _map_caps(bm, mw, caps, tu, tv, uv_name, rect, tex_res, target_td, cap_material_index)
        report["uncapped_cut_edges"] = sum(1 for e in cut_edges if e.is_valid and e.is_boundary)
        report["uv_layers_left_at_zero"] = [l.name for l in me.uv_layers if l.name != uv_name]
        bm.normal_update()
        bm.faces.index_update()
        report["cap_face_indices"] = sorted(f.index for f in caps)
    bm.to_mesh(me)
    bm.free()
    me.update()
    return report
```

**9-slice length change** = cut at the donor's repeat seams with this function (no clear), delete or duplicate whole bays, translate, then `Merge by Distance` at the seams (0.0001 m, which is 0.01 in a cm scene). Only the residual from `plan_bays` is a scale, and only on `linear_runs`.

**Real-donor cap notes** (Unreal vendor kit, 2026-11-29):

- **An open section cannot be capped.** An open run (`SM_balcony_diagonal`'s stringer has no underside face) gives open polylines at the cut and no cap: `uncapped_cut_edges` counts them. Cut where the section is closed, or close the run first if the cut end will be seen (section 11).
- **Count the caps.** Compare `len(report["caps"])` with the closed sections you expect: on the first remodel two cut loops that shared a vertex came back as one cap.
- **Secondary UV layers.** Caps write one UV layer; cap corners on the other layers are left at (0, 0). Give them the donor's plain value with `pin_plain_secondary_uvs` (section 6). Do not project the cap across such a layer, and do not copy whatever value a neighbouring corner has: where the neighbour is ornamented, that puts the cap on the ornament band. The caps are already tagged `rm_new`.
- **Slivers.** Near-coincident cut planes leave sliver faces (22 on one raked guard of the first remodel). Run `bmesh.ops.dissolve_degenerate(bm, dist=1e-4 * scene_units_per_m, edges=bm.edges[:])` before export.

**Residual placement (per-segment snap).** Do not scale runs about one origin while uprights stay rigid. A rigid pier of width `w` then loses `(k - 1) * w / 2` at each contact. Recorded on the first remodel: 0.37 cm at an intermediate pier and 0.69–0.75 cm at end piers, as see-through cracks up to 108 cm tall. Instead:

1. Translate each pier span rigidly.
2. Stretch each bay between its own two pier faces with `k_bay = (target - pier_total) / (assembled - pier_total)`, sliding along the group's rake: `x' = f(x)`, `z' = z + s_group * (f(x) - x)`. Raked lines stay straight at their donor slope, and every pier contact maps onto itself.
3. Set the pitch with recipe 3 (`slope = S_target - s_group`).
4. Translate rigid uprights by `f(centre) - centre` along the band's rake.

On the 2-bay guard this was `k_bay = 1.040` (4.0 % in the bays, TD drift <= 2.0 %).

Alternatively, put a small residual into **vertex-free strips** of a plain part: x-intervals no vertex falls in, such as a pier's outer margin. Only the faces spanning them stretch: 0.39 cm over four strips (5.01 cm) lengthens those faces 7.8 % (about 3.7 % lower area-based texel density on them) and nothing elsewhere.

**Shared piers.** On the Catacomb rails repeated bays share one intermediate pier, built as `mirror(H) + H` from the end pier's inner half `H`; two end piers are never butted. Example: a 514 cm level run = `[end, bay, bay, shared, bay]` + mirror (3-2-3 bays). On another kit, look at how its own modules meet before choosing the joint.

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

`z' = z + (x - x0) * slope` keeps every vertical cross-section plumb (x is untouched), so butt faces and caps stay vertical and meet piers without twist. Run length grows by `k = sqrt(1 + slope^2)` from a level donor, and by `k = sqrt(1 + s1^2) / sqrt(1 + s0^2)` from a donor already raked at `s0` to `s1` (pass `slope_from=s0`); uncompensated, along-run TD drops to `TD / k` (the carving stretches). With `compensate_u`, each face's UVs slide along that face's own `dUV/dx` gradient by `(x - x0) * (k - 1)`, so along-run TD and the plumb (vertical) TD both equal the donor. The strip keeps its band across the run and lengthens along it: in U on a trim whose U follows the run, which is what `u_span` checks. Faces whose normal is close to ±X (ends, caps) are translated rigidly and keep their UVs; keep them as separate UV islands (standard for trims).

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


def plumb_rake_shear(obj, x0, slope, compensate_u=True, u_span=None, rigid_objects=(), uv_layer=None,
                     slope_from=0.0):
    """Shear a linear_run object along world X; translate rigid_uprights without shearing.

    slope is the change of slope: the target minus the run's own. slope_from is the run's own slope
    before the shear (0 for a level donor); the run then grows in length by
    k = sqrt(1 + (slope_from + slope)^2) / sqrt(1 + slope_from^2), which is what compensate_u uses.
    uv_layer names the layer compensate_u slides: required when the mesh has several.
    u_span: optional (u_lo, u_hi) the compensated strip must stay inside. Exceeding it is
    fine for a trim that tiles in U; otherwise change the bay count instead.
    Custom normals and stashed normals (section 5) are both carried.
    Returns gaps the caller must resolve: rigid uprights leave half_width*|slope| at the
    downhill base and uphill top corners (cover with tenons, raked shoes or a deeper string).
    """
    _require_single_user(obj)
    if any(r is obj for r in rigid_objects):
        raise ValueError("an object cannot be both the sheared run and a rigid upright")
    me = obj.data
    uv_name = None
    if compensate_u or uv_layer is not None or len(me.uv_layers) == 1:
        uv_name = _uv_layer_name(me, uv_layer)
    k = math.sqrt(1.0 + (slope_from + slope) ** 2) / math.sqrt(1.0 + slope_from * slope_from)
    mw = obj.matrix_world.copy()
    shear = Matrix(((1, 0, 0, 0), (0, 1, 0, 0), (slope, 0, 1, 0), (0, 0, 0, 1)))
    W = Matrix.Translation((x0, 0, 0)) @ shear @ Matrix.Translation((-x0, 0, 0))
    L = mw.inverted() @ W @ mw                       # the same shear in object space

    had_custom = me.has_custom_normals
    old_normals = [Vector(c.vector) for c in me.corner_normals] if had_custom else None

    bm = bmesh.new()
    bm.from_mesh(me)
    uv_l = bm.loops.layers.uv[uv_name] if uv_name else None
    report = {"k": k, "pitch_deg": math.degrees(math.atan(slope_from + slope)), "uv_layer": uv_name,
              "compensated_faces": 0, "rigid_faces": 0, "u_range_after": None, "u_overflow": False,
              "uprights": []}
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
    N = L.to_3x3().inverted().transposed()            # normals go with the inverse transpose
    if had_custom:
        me.normals_split_custom_set([(N @ n).normalized() for n in old_normals])
    _cn_transform(me, N)                              # the stash too, or restore_normals undoes the rake
    me.update()

    report["tangents_ok"] = None
    if uv_name and all(len(p.vertices) <= 4 for p in me.polygons):
        me.calc_tangents(uvmap=uv_name)
        report["tangents_ok"] = True
        me.free_tangents()

    for r in rigid_objects:
        xs = [(r.matrix_world @ Vector(c)).x for c in r.bound_box]
        cx, hw = 0.5 * (min(xs) + max(xs)), 0.5 * (max(xs) - min(xs))
        dz = (cx - x0) * slope
        r.matrix_world = Matrix.Translation((0.0, 0.0, dz)) @ r.matrix_world
        report["uprights"].append({"object": r.name, "dz": dz, "contact_gap": hw * abs(slope)})
    return report
```

`calc_tangents` only accepts tris/quads; caps from recipe 2 are tris, but if a run carries ngons the report says `tangents_ok: None`: triangulate at export.

**Real-donor rake notes** (SM_balcony_diagonal → 390 × 192.5 cm, 2026-11-29):

- **`compensate_u=True` is for tiling trims.** It slides UVs along the strip; on a baked atlas island it samples outside the island. Rake from a donor already near the target pitch and shear only the slope *difference*, so `k` stays about 1 (26.46° → 26.27°: TD drift <= 2 % with `compensate_u=False`).
- **This vendor raked part is not one rake.** Section 7 measures each group and shears each about its own joint.
- **Normals across topology changes.** The read-then-set carry above survives only topology-preserving edits. Before bisects and joins use `stash_normals`, and `restore_normals` before export (section 5). This function carries both.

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

## 5. Working on a real donor: loose parts, normals, cuts, moved vertices

The vendor parts measured here are several loose shells (a frame, face plates, tracery inserts, colonnettes), carry authored split normals, and some are open underneath. Take them apart along those shells and move the shells; do not slice a carved bay in half and mirror it. A part that bundles another element (a facade skirt under a parapet, a deck truss under a rail) splits along the same shells: keep the guard, drop the rest and name it in the handoff (measured: `SM_Block1_Middle_Top_Rail` is 7 shells, and the 2 below the deck are the facade). Before mirroring a handed part, look for the kit's own other hand (`_L` / `_R`): the Brutalist left-hand stair sides are exact mirrors of the right-hand ones, to 0.001. These helpers were used to build the first Catacomb remodel (29 Nov 2026) and are the ones the rules refer to.

`join_objects` and the lightmap pack in section 10 call operators, so their objects must be linked into the active view layer. Both run in `blender --background`.

```python
from mathutils.bvhtree import BVHTree


def world_tris(objs):
    """(N, 3, 3) float64 world-space triangles of one object or a list of objects."""
    if isinstance(objs, bpy.types.Object):
        objs = [objs]
    out = []
    for o in objs:
        me = o.data
        me.calc_loop_triangles()
        co = np.empty(len(me.vertices) * 3, dtype=np.float64)
        me.vertices.foreach_get("co", co)
        co = co.reshape(-1, 3)
        m = np.array(o.matrix_world)
        co = co @ m[:3, :3].T + m[:3, 3]
        idx = np.empty(len(me.loop_triangles) * 3, dtype=np.int64)
        me.loop_triangles.foreach_get("vertices", idx)
        out.append(co[idx.reshape(-1, 3)])
    return np.concatenate(out) if out else np.zeros((0, 3, 3))


def bvh_of(objs):
    t = world_tris(objs)
    verts = [tuple(p) for p in t.reshape(-1, 3)]
    polys = [(3 * i, 3 * i + 1, 3 * i + 2) for i in range(len(t))]
    return BVHTree.FromPolygons(verts, polys, epsilon=0.0)


def bounds_of(objs):
    p = world_tris(objs).reshape(-1, 3)
    return Vector(p.min(axis=0)), Vector(p.max(axis=0))


def separate_loose(obj, collection=None):
    """Split a single-user working copy into one object per loose shell and remove the copy.

    No operators. UV layers, colours, generic attributes and materials ride along. Returns the new
    objects, largest first. Cost is parts x faces, which is fine for donors (6-20 shells)."""
    _require_single_user(obj)
    me = obj.data
    bm = bmesh.new()
    bm.from_mesh(me)
    tag = bm.faces.layers.int.new("rm_part")
    seen, n_parts = set(), 0
    for f0 in bm.faces:
        if f0 in seen:
            continue
        stack = [f0]
        seen.add(f0)
        while stack:
            f = stack.pop()
            f[tag] = n_parts
            for v in f.verts:
                for g in v.link_faces:
                    if g not in seen:
                        seen.add(g)
                        stack.append(g)
        n_parts += 1
    coll = collection or obj.users_collection[0]
    parts = []
    for k in range(n_parts):
        b2 = bm.copy()
        t2 = b2.faces.layers.int["rm_part"]
        bmesh.ops.delete(b2, geom=[f for f in b2.faces if f[t2] != k], context="FACES")
        bmesh.ops.delete(b2, geom=[v for v in b2.verts if not v.link_faces], context="VERTS")
        b2.faces.layers.int.remove(t2)
        m2 = bpy.data.meshes.new(f"{obj.name}_part{k:02d}")
        b2.to_mesh(m2)
        b2.free()
        for mat in me.materials:
            m2.materials.append(mat)
        o2 = bpy.data.objects.new(m2.name, m2)
        o2.matrix_world = obj.matrix_world.copy()
        coll.objects.link(o2)
        parts.append(o2)
    bm.free()
    bpy.data.objects.remove(obj)
    parts.sort(key=lambda o: -len(o.data.polygons))
    return parts


def join_objects(objs, name):
    """Join objects into the first one (operator; objects must be in the active view layer)."""
    objs = [o for o in objs if o is not None]
    _require_single_user(objs[0])
    bpy.ops.object.select_all(action="DESELECT")
    for o in objs:
        o.hide_set(False)
        o.select_set(True)
    bpy.context.view_layer.objects.active = objs[0]
    bpy.ops.object.join()
    out = bpy.context.view_layer.objects.active
    out.name = name
    out.data.name = name
    return out


def stash_normals(obj):
    """Copy the corner normals into a corner attribute, so they survive bisects, deletes and joins.

    Call once on the working copy before any topology edit. Every later move must go through a
    helper of this file that carries the stash (`xform`, `translate`, `mirror_x`, `shear_about_joint`,
    `plumb_rake_shear`, `bend_run_to_slope`), and `restore_normals` writes it back just before export.
    Moving vertices any other way leaves the stash at the old orientation."""
    _require_single_user(obj)
    me = obj.data
    buf = np.empty(len(me.loops) * 3, dtype=np.float32)
    me.corner_normals.foreach_get("vector", buf)
    if CN in me.attributes:
        me.attributes.remove(me.attributes[CN])
    me.attributes.new(CN, "FLOAT_VECTOR", "CORNER").data.foreach_set("vector", buf)


def restore_normals(obj):
    """Write the stash back as custom split normals. Corners with no stashed normal (new caps and
    fills) take their face normal. Returns how many corners fell back."""
    _require_single_user(obj)
    me = obj.data
    if CN not in me.attributes:
        return 0
    v = _cn_get(me)
    fn = np.empty(len(me.polygons) * 3, dtype=np.float64)
    me.polygons.foreach_get("normal", fn)
    fn = fn.reshape(-1, 3)
    totals = np.empty(len(me.polygons), dtype=np.int64)
    me.polygons.foreach_get("loop_total", totals)
    face_of_loop = np.repeat(np.arange(len(me.polygons)), totals)
    bad = np.linalg.norm(v, axis=1) < 0.5
    v[bad] = fn[face_of_loop[bad]]
    v /= np.maximum(np.linalg.norm(v, axis=1), 1e-12)[:, None]
    me.attributes.remove(me.attributes[CN])
    me.normals_split_custom_set([tuple(x) for x in v])
    me.update()
    return int(bad.sum())


def compare_corner_normals(a, b, decimals=3):
    """Angles in degrees between the corner normals of two meshes that should be the same surface,
    in the same scene units: the working mesh and the same mesh read back from its FBX, or a mesh
    before and after an edit that should not touch normals. Corners are paired by the position of
    the corner and of its face's centre. Returns how many paired and the largest and median angle."""
    def table(o):
        me = o.data
        mw = o.matrix_world
        rot = mw.inverted_safe().transposed().to_3x3()
        out = {}
        for p in me.polygons:
            c = mw @ p.center
            for li, vi in zip(p.loop_indices, p.vertices):
                v = mw @ me.vertices[vi].co
                out[tuple(round(x, decimals) for x in (*v, *c))] = (rot @ me.corner_normals[li].vector).normalized()
        return out
    ta, tb = table(a), table(b)
    ang = sorted(math.degrees(ta[k].angle(tb[k], 0.0)) for k in ta if k in tb)
    return {"corners_a": len(ta), "corners_b": len(tb), "paired": len(ang),
            "max_deg": ang[-1] if ang else None, "median_deg": ang[len(ang) // 2] if ang else None}


def xform(obj, M):
    """Apply a 4x4 world-space transform to the mesh data, carrying the stashed normals
    (inverse transpose) and flipping winding for mirrors."""
    _require_single_user(obj)
    me = obj.data
    mw = obj.matrix_world
    L4 = mw.inverted() @ Matrix(M) @ mw
    me.transform(L4)
    L = L4.to_3x3()
    _cn_transform(me, L.inverted().transposed())
    if L.determinant() < 0:
        me.flip_normals()
    me.update()


def translate(obj, d):
    xform(obj, Matrix.Translation(Vector(d)))


def mirror_x(obj, about_x=0.0):
    xform(obj, Matrix.Translation((about_x, 0, 0)) @ Matrix.Diagonal((-1, 1, 1, 1))
          @ Matrix.Translation((-about_x, 0, 0)))


def cut_split(obj, axis, value):
    """Cut by the world plane coord[axis] = value and return (below, above) objects with the cut
    sections left open. Re-join matching sections, or cap them with recipe 2."""
    _require_single_user(obj)
    me = obj.data
    mw = obj.matrix_world
    no_w = Vector((0, 0, 0))
    no_w[axis] = 1.0
    co_w = Vector((0, 0, 0))
    co_w[axis] = value
    bm = bmesh.new()
    bm.from_mesh(me)
    res = bmesh.ops.bisect_plane(bm, geom=bm.verts[:] + bm.edges[:] + bm.faces[:], dist=1e-5,
                                 plane_co=mw.inverted() @ co_w,
                                 plane_no=(mw.to_3x3().transposed() @ no_w).normalized(),
                                 use_snap_center=False, clear_outer=False, clear_inner=False)
    bmesh.ops.split_edges(bm, edges=[e for e in res["geom_cut"] if isinstance(e, bmesh.types.BMEdge)])
    out = []
    for side in (-1, 1):
        b2 = bm.copy()
        kill = [f for f in b2.faces if ((mw @ f.calc_center_median())[axis] - value) * side < 0]
        bmesh.ops.delete(b2, geom=kill, context="FACES")
        bmesh.ops.delete(b2, geom=[v for v in b2.verts if not v.link_faces], context="VERTS")
        if not b2.faces:
            b2.free()
            out.append(None)
            continue
        m2 = bpy.data.meshes.new(obj.name + ("_lo" if side < 0 else "_hi"))
        b2.to_mesh(m2)
        b2.free()
        for mat in me.materials:
            m2.materials.append(mat)
        o2 = bpy.data.objects.new(m2.name, m2)
        o2.matrix_world = mw.copy()
        obj.users_collection[0].objects.link(o2)
        out.append(o2)
    bm.free()
    return out[0], out[1]


def capture_affine(obj, layer):
    """Per-face map from world position to UV on `layer`, taken from the current geometry."""
    me = obj.data
    mw = np.array(obj.matrix_world)
    co = np.empty(len(me.vertices) * 3, dtype=np.float64)
    me.vertices.foreach_get("co", co)
    co = co.reshape(-1, 3) @ mw[:3, :3].T + mw[:3, 3]
    uv = np.empty(len(me.loops) * 2, dtype=np.float64)
    me.uv_layers[layer].data.foreach_get("uv", uv)
    uv = uv.reshape(-1, 2)
    maps = []
    for p in me.polygons:
        li = list(p.loop_indices)
        vi = [me.loops[i].vertex_index for i in li]
        p0, e1, e2 = co[vi[0]], co[vi[1]] - co[vi[0]], co[vi[2]] - co[vi[0]]
        n = np.cross(e1, e2)
        if np.linalg.norm(n) < 1e-12:
            maps.append(None)
            continue
        B = np.column_stack([e1, e2, n])
        T = np.column_stack([uv[li[1]] - uv[li[0]], uv[li[2]] - uv[li[0]], np.zeros(2)])
        maps.append((p0.copy(), uv[li[0]].copy(), T @ np.linalg.inv(B)))
    return maps


def apply_affine(obj, layer, maps, faces=None):
    """Re-evaluate UVs from `capture_affine` at the current vertex positions: the texture stays put
    in the world while the face boundary moves. Use it on faces whose boundary was moved while the
    surface stayed where it was (a plain margin lengthened, a tread edge re-laid), so nothing
    stretches. Do not use it on faces that were moved as a whole: their texture has to travel with
    them, and re-evaluating slides it (run: a 10 unit move shifted U by 0.5). Pass `faces` to limit
    it to the faces that were stretched. Topology must be unchanged since the capture."""
    _require_single_user(obj)
    me = obj.data
    mw = np.array(obj.matrix_world)
    co = np.empty(len(me.vertices) * 3, dtype=np.float64)
    me.vertices.foreach_get("co", co)
    co = co.reshape(-1, 3) @ mw[:3, :3].T + mw[:3, 3]
    uv = np.empty(len(me.loops) * 2, dtype=np.float64)
    me.uv_layers[layer].data.foreach_get("uv", uv)
    uv = uv.reshape(-1, 2)
    for p in me.polygons:
        if faces is not None and p.index not in faces:
            continue
        m = maps[p.index]
        if m is None:
            continue
        p0, t0, J = m
        for li in p.loop_indices:
            uv[li] = t0 + J @ (co[me.loops[li].vertex_index] - p0)
    me.uv_layers[layer].data.foreach_set("uv", np.ascontiguousarray(uv, dtype=np.float32).ravel())
    me.update()
```

Order of work on a balustrade: `stash_normals` on the working copy, `separate_loose`, classify the shells by measurement (longest run-axis extent picks a band; uprights cluster by centre within about 12 cm), move whole shells with `translate` / `xform`, cut only plain runs with `cut_split`, `join_objects`, weld the seams, then `restore_normals`.

## 6. Plain stone for new faces: the cap region and the secondary UV channels

New faces (cut caps, a soffit that closes an open string, the plain shaft of a junction piece) are mapped to the donor's own plain surface. `sample_donor_flat_cap_uv_rect` finds a candidate by measurement: a rectangle of UV space covered by flat, high faces, which on a rail is the coping top. That is a likely place for plain surface, not proof of it: look at the rectangle on the texture. Never type a UV rectangle by hand: on a baked atlas a guessed rectangle can land on carving, dirt or another part's shading.

The same faces say what the donor does on its other UV channels. The Catacomb kit keeps plain stone at a single point of its trim-sheet channel and spreads only the ornamented bands. Measured on its balustrades: 1,942 of the 2,487 faces of `SM_Balcony_a` sit at exactly (0, 0) on `UVmap_2`, and 1,270 of the 1,539 faces of `SM_balcony_diagonal` have no area there and sit within 0.002 of (0.5647, 0.7637); only the remaining faces have area there. New plain faces therefore take that same value. Projecting a cap across such a channel sweeps it over the ornament bands, which a Blender preview of the first UV channel does not show (recorded on the earlier remodels as striped stone in the engine).

```python
def _commonest_uv_point(values, tol=2e-3):
    """The UV point with the most of `values` within tol of it, and the share of them that is. Points
    are counted in cells of 0.001, neighbours included, so a point spread by a storage step is not
    split between two cells."""
    cells = Counter((int(round(u * 1000.0)), int(round(v * 1000.0))) for u, v in values)
    reach = int(round(tol * 1000.0))

    def near(c):
        return sum(cells.get((c[0] + i, c[1] + j), 0) for i in range(-reach, reach + 1) for j in range(-reach, reach + 1))
    best = max(cells, key=lambda c: (near(c), cells[c], c))
    pts = [(u, v) for u, v in values
           if abs(int(round(u * 1000.0)) - best[0]) <= reach and abs(int(round(v * 1000.0)) - best[1]) <= reach]
    return ((round(sum(u for u, _ in pts) / len(pts), 5), round(sum(v for _, v in pts) / len(pts), 5)),
            len(pts) / len(values))


def sample_donor_flat_cap_uv_rect(donor, uv_layer, face_filter=None, inset=0.2):
    """A UV rectangle on the donor's plain surface, and what the donor's plain faces carry elsewhere.

    Default faces: upward flat faces (world normal z > 0.99) in the top 3 % of the part's height,
    which is the coping top of a rail. Pass face_filter(polygon, world_centre, world_normal) for
    other parts, e.g. `lambda p, c, n: n.z > 0.85` on a raked coping shell. A flat, high face is
    only a likely place for plain surface: look at the rect on the texture before using it.

    The rect lies inside ONE UV island of the picked faces (the one with the most UV area) and is
    covered by those faces: it starts as the island's UV box inset by `inset` and is inset further
    until every sample point of it lies on a picked face. It raises when no such rectangle exists.

    plain_values[layer]["value"] is where the vendor keeps plain surface on another UV layer: the
    commonest point among faces parked there, when at least a fifth of the part's faces are parked;
    otherwise the commonest corner value on the picked faces. A face is parked when it has no UV area
    and all its corners lie within 0.002 of one point (a half float steps 0.0005 between 0.5 and 1).
    A face whose corners lie on a line across the layer has no area either, but is not parked; a small
    face that is really mapped has area. "share" is how much of that group lies within 0.002 of the
    value: near 1.0 means the vendor is consistent. Under that, the layer has no single plain value:
    look at it before pinning anything.
    plain_colors[attribute] is the commonest colour on the picked faces, with its share.
    material_index is the slot most of the picked faces use."""
    me = donor.data
    mw = donor.matrix_world
    nrm = mw.inverted_safe().transposed().to_3x3()           # normals go with the inverse transpose
    zs = [(mw @ v.co).z for v in me.vertices]
    z_lo, z_hi = min(zs), max(zs)
    picked = []
    for p in me.polygons:
        c = mw @ p.center
        n = (nrm @ p.normal).normalized()
        ok = face_filter(p, c, n) if face_filter else (n.z > 0.99 and c.z > z_hi - 0.03 * (z_hi - z_lo))
        if ok:
            picked.append(p)
    if not picked:
        raise RuntimeError(f"{donor.name}: no plain faces found for the cap region; pass face_filter")
    uv = me.uv_layers[uv_layer].data

    def corners(p):
        return [tuple(uv[li].uv) for li in p.loop_indices]
    island = max(_uv_islands(me, uv, [p.index for p in picked]),
                 key=lambda faces: sum(_uv_area(corners(me.polygons[i])) for i in faces))
    tris = []
    for i in island:
        c = corners(me.polygons[i])
        tris += [(c[0], c[k], c[k + 1]) for k in range(1, len(c) - 1)]
    us = [u for t in tris for u, _ in t]
    vs = [v for t in tris for _, v in t]
    u0, u1, v0, v1 = min(us), max(us), min(vs), max(vs)
    rect = None
    for ins in sorted({inset, 0.3, 0.4, 0.45}):
        if ins < inset:
            continue
        cand = (u0 + (u1 - u0) * ins, v0 + (v1 - v0) * ins, u1 - (u1 - u0) * ins, v1 - (v1 - v0) * ins)
        pts = [(cand[0] + (cand[2] - cand[0]) * a / 4.0, cand[1] + (cand[3] - cand[1]) * b / 4.0)
               for a in range(5) for b in range(5)]
        if all(any(_bary_in_tri(q, *t) is not None for t in tris) for q in pts):
            rect = cand
            break
    if rect is None:
        raise RuntimeError(f"{donor.name}: the picked faces do not cover a rectangle of UV space on "
                           f"'{uv_layer}'; pass a face_filter that picks one flat region")

    plain = {}
    for layer in me.uv_layers:
        if layer.name == uv_layer:
            continue
        data = layer.data
        parked = []
        for p in me.polygons:
            c = [tuple(data[li].uv) for li in p.loop_indices]
            if _uv_area(c) <= 1e-12 and all(abs(u - c[0][0]) <= 2e-3 and abs(v - c[0][1]) <= 2e-3 for u, v in c):
                parked.append(c[0])
        source = "parked" if len(parked) >= 0.2 * len(me.polygons) else "picked"
        value, share = _commonest_uv_point(parked if source == "parked" else
                                           [tuple(data[li].uv) for p in picked for li in p.loop_indices])
        plain[layer.name] = {"value": value, "source": source, "parked_faces": len(parked), "share": share}
    colors = {}
    for ca in me.color_attributes:
        if ca.domain == 'CORNER':
            vals = [tuple(round(x, 4) for x in ca.data[li].color) for p in picked for li in p.loop_indices]
        else:
            vals = [tuple(round(x, 4) for x in ca.data[vi].color) for p in picked for vi in p.vertices]
        value, count = Counter(vals).most_common(1)[0]
        colors[ca.name] = {"value": value, "share": count / len(vals)}
    return {"rect": rect, "uv_box": (u0, v0, u1, v1), "faces": len(picked), "island_faces": len(island),
            "world_area": sum(_poly_area([mw @ me.vertices[v].co for v in p.vertices]) for p in picked),
            "plain_values": plain, "plain_colors": colors,
            "material_index": Counter(p.material_index for p in picked).most_common(1)[0][0]}


def donor_uv_per_unit(donor, uv_layer):
    """The donor's texel density as UV per scene unit: the area-weighted median of
    sqrt(uv_area / world_area) over its faces. No texture size and no unit conversion involved.
    Recipe 2 wants target_td = donor_uv_per_unit(...) * tex_res."""
    me = donor.data
    mw = donor.matrix_world
    uv = me.uv_layers[uv_layer].data
    rows = []
    for p in me.polygons:
        wa = _poly_area([mw @ me.vertices[v].co for v in p.vertices])
        ua = _uv_area([tuple(uv[li].uv) for li in p.loop_indices])
        if wa > 1e-12 and ua > 1e-12:
            rows.append((math.sqrt(ua / wa), wa))
    value = _weighted_median(rows)
    if value is None:
        raise RuntimeError(f"{donor.name}: no faces with UV area on '{uv_layer}'")
    return value


def pin_plain_secondary_uvs(obj, face_indices, plain_values, skip=()):
    """Give new plain faces the donor's plain-stone value on every other UV layer.

    plain_values is `sample_donor_flat_cap_uv_rect(...)["plain_values"]`. Layers named in `skip`
    (the lightmap layer, which section 10 repacks) are left alone. Returns corners written.
    It writes the value it is given on every layer listed: read each layer's "share" first and leave
    out a layer on which the vendor has no single plain value."""
    _require_single_user(obj)
    me = obj.data
    faces = set(face_indices)
    n = 0
    for name, info in plain_values.items():
        if name in skip or name not in me.uv_layers:
            continue
        data = me.uv_layers[name].data
        for p in me.polygons:
            if p.index in faces:
                for li in p.loop_indices:
                    data[li].uv = info["value"]
                    n += 1
    me.update()
    return n
```

Use `rect` as `cap_uv_rect` in recipe 2 with `uv_layer` set to the primary layer and `target_td = donor_uv_per_unit(donor, primary) * tex_res`, then pin the faces in `report["cap_face_indices"]`. Do not assume the caps are the last faces of the mesh: they are not (see recipe 2). When `plain_values[layer]["share"]` is well under 1 the vendor has no single plain-stone value on that layer: look at the layer before pinning, and keep new faces inside the patch the plain faces cover.

A cap larger than the plain-stone rect is fitted down to it and reported as `td_reduced_to_fit`. Read that flag: a large cap at half the donor's density can show, depending on the material and the view. Cut the part where its section is small, or accept it only where the cap is hidden.

A secondary layer that is missing on a donor whose Unreal contract reports real secondary UVs means the wrong representation was exported (measured: the source-model export of these Nanite meshes carried one UV channel, the render-mesh export three). Re-export the render mesh; do not invent the channel. A layer that is all one value can also be the vendor's own data: compare with the contract.

## 7. Raked runs: one slope per group, and a continuity check

A vendor raked rail is not always one rake. Measured on `SM_balcony_diagonal`: coping top 26.23 deg, string band 26.46 deg, pier copings 25.82 deg and 25.95 deg. Shear everything by one number and repeated modules step at every joint (0.94 cm between coping and band, then 1.7 mm at the pier coping). Measure each group, shear each to the flight's pitch about its own joint, then check the finished part.

```python
def measure_run_slope(objs, x_from, x_to, y=0.0, side="top", samples=9):
    """Slope and intercept of a run's top (rays down) or underside (rays up) between two stations."""
    bvh = bvh_of(objs)
    lo, hi = bounds_of(objs)
    xs, zs = [], []
    for x in np.linspace(x_from, x_to, samples):
        if side == "top":
            hit = bvh.ray_cast(Vector((float(x), y, hi.z + 100.0)), Vector((0, 0, -1)), 1e6)
        else:
            hit = bvh.ray_cast(Vector((float(x), y, lo.z - 100.0)), Vector((0, 0, 1)), 1e6)
        if hit[0] is not None:
            xs.append(float(x))
            zs.append(hit[0].z)
    if len(xs) < 3:
        raise RuntimeError("measure_run_slope: fewer than three hits; check y and the station range")
    slope, intercept = np.polyfit(xs, zs, 1)
    return {"slope": float(slope), "intercept": float(intercept), "pitch_deg": math.degrees(math.atan(slope)),
            "samples": len(xs), "max_residual": float(np.max(np.abs(np.array(zs) - (slope * np.array(xs) + intercept))))}


def shear_about_joint(obj, x_joint, d_slope):
    """z += d_slope * (x - x_joint): changes this group's rake, keeps plumb faces plumb and the
    joint at x_joint where it is. Carries stashed normals."""
    xform(obj, Matrix(((1, 0, 0, 0), (0, 1, 0, 0), (d_slope, 0, 1, -d_slope * x_joint), (0, 0, 0, 1))))


def bend_run_to_slope(obj, x_fixed, x_full, slope_from, slope_to, pivot_z=None):
    """Turn the raked leg of a bar, a pipe or any member with a section of its own to a new pitch
    by rotating it about its knee, so the section keeps its shape. (A shear does not: it makes a
    round pipe oval and a flat bar thicker.)

    The run is along world X. Vertices at x_fixed and beyond it, away from x_full, stay where they
    are: put x_fixed on the first ring of the level leg. Vertices at x_full and beyond it turn by
    the whole angle: put x_full on the last ring of the raked leg. Rings between the two turn part
    of the way, which re-forms the elbow. For a straight member with no elbow set x_full a hair to
    the raked side of x_fixed. slope_from is the leg's own measured slope (measure_run_slope).
    Carries stashed normals. Afterwards re-cut the leg's far end and re-seat the uprights under it."""
    _require_single_user(obj)
    if abs(x_full - x_fixed) < 1e-9:
        raise ValueError("bend_run_to_slope: x_full must differ from x_fixed; it says which side turns")
    me = obj.data
    mw = np.array(obj.matrix_world)
    A, inv = mw[:3, :3], np.linalg.inv(mw[:3, :3])
    co = np.empty(len(me.vertices) * 3, dtype=np.float64)
    me.vertices.foreach_get("co", co)
    w = co.reshape(-1, 3) @ A.T + mw[:3, 3]
    if pivot_z is None:
        near = np.abs(w[:, 0] - x_fixed) <= max(1.0, abs(x_full - x_fixed))
        pivot_z = float(0.5 * (w[near, 2].min() + w[near, 2].max())) if near.any() else float(w[:, 2].mean())
    angle = math.atan(slope_to) - math.atan(slope_from)
    t = np.clip((w[:, 0] - x_fixed) / (x_full - x_fixed), 0.0, 1.0)
    c, s = np.cos(angle * t), np.sin(angle * t)
    dx, dz = w[:, 0] - x_fixed, w[:, 2] - pivot_z
    w[:, 0] = x_fixed + dx * c - dz * s
    w[:, 2] = pivot_z + dx * s + dz * c
    me.vertices.foreach_set("co", ((w - mw[:3, 3]) @ inv.T).ravel())
    if CN in me.attributes:
        li = np.empty(len(me.loops), dtype=np.int64)
        me.loops.foreach_get("vertex_index", li)
        n = _cn_get(me) @ inv                     # object-space normals as world-space rows
        cl, sl = c[li], s[li]
        nx, nz = n[:, 0].copy(), n[:, 2].copy()
        n[:, 0] = nx * cl - nz * sl
        n[:, 2] = nx * sl + nz * cl
        n = n @ A
        n /= np.maximum(np.linalg.norm(n, axis=1), 1e-12)[:, None]
        _cn_set(me, n)
    me.update()
    return {"angle_deg": math.degrees(angle), "pivot": [float(x_fixed), pivot_z],
            "vertices_turned_fully": int((t >= 1.0).sum()), "vertices_blended": int(((t > 0.0) & (t < 1.0)).sum()),
            "vertices_fixed": int((t <= 0.0).sum())}


def verify_rail_profile_continuity(objs, x_from, x_to, ys=(0.0,), side="top", step=0.25, max_step=0.05):
    """Walk the coping top (or the soffit, side="bottom") along the run and report steps and gaps.

    A step is a change between neighbouring surface samples, after the fitted slope is removed,
    larger than max_step (scene units; 0.05 cm in a cm scene). Repeated modules on the wrong slope
    show up as one step per joint. A station with no surface under it is a gap: a missing piece or
    two parts that do not meet. Both fail. Each row is one line along the run at lateral position y:
    pass the position of every member that has to line up (each bar, the coping, the curb). Run it on
    the top and on the underside of every raked part, and on level rails assembled from modules.
    It sees only those lines: a joint can still be open beside them."""
    bvh = bvh_of(objs)
    lo, hi = bounds_of(objs)
    rows = []
    for y in ys:
        xs = np.arange(x_from, x_to, step)
        zs = np.full(len(xs), np.nan)
        for i, x in enumerate(xs):
            if side == "top":
                hit = bvh.ray_cast(Vector((float(x), y, hi.z + 100.0)), Vector((0, 0, -1)), 1e6)
            else:
                hit = bvh.ray_cast(Vector((float(x), y, lo.z - 100.0)), Vector((0, 0, 1)), 1e6)
            if hit[0] is not None:
                zs[i] = hit[0].z
        ok = ~np.isnan(zs)
        if ok.sum() < 3:
            rows.append({"y": y, "samples": int(ok.sum()), "passed": False, "reason": "no surface"})
            continue
        gaps, i = [], 0
        while i < len(xs):
            if ok[i]:
                i += 1
                continue
            j = i
            while j + 1 < len(xs) and not ok[j + 1]:
                j += 1
            gaps.append((round(float(xs[i]), 2), round(float(xs[j]), 2)))
            i = j + 1
        hx, hz = xs[ok], zs[ok]
        a, b = np.polyfit(hx, hz, 1)
        d = np.diff(hz) - a * np.diff(hx)                 # between neighbouring hits, also across a gap
        big = np.nonzero(np.abs(d) > max_step)[0]
        res = hz - (a * hx + b)
        rows.append({"y": y, "samples": int(ok.sum()), "slope": float(a), "pitch_deg": math.degrees(math.atan(a)),
                     "max_step": float(np.abs(d).max()) if len(d) else 0.0,
                     "steps": [(round(float(hx[i]), 2), round(float(d[i]), 4)) for i in big][:20],
                     "no_surface": gaps[:20], "stations_with_no_surface": int((~ok).sum()),
                     "residual": [float(res.min()), float(res.max())],
                     "passed": len(big) == 0 and not gaps})
    return {"side": side, "max_step_allowed": max_step, "rows": rows, "passed": all(r["passed"] for r in rows)}
```

Method for a raked rail: split the frame at the piers' inner faces (`cut_split`), measure the coping, band, frieze and each pier coping with `measure_run_slope`, place repeated modules along each group's own slope, `shear_about_joint` each pier coping onto the run's slope about its joint, then set the pitch with recipe 3 using `slope = target - group_slope` per group. On that rail each group was moved only downward into its neighbours, so no joint opened; after any move, check every joint it touches. `verify_rail_profile_continuity` on the result must pass on the top and on the underside.

Steps the donor itself has (a pier cap that stands above the coping) are the donor's design: run the check on the donor first and compare. The default `max_step` suits parts modelled flush. Where a kit's own modules do not meet flush, butt two donor modules, measure, and pass that as `max_step` (measured on the Brutalist deck rail: 0.11 at one bar and 0.17 at the curb top between two vendor modules).

**Re-pitch to the stair.** A vendor raked part is usually made for one pitch, often 45 degrees. It is taken to the ordered pitch, about 26 to 31 degrees, and brought to the ordered length by its straight legs: the stair is not steepened to suit it.

**Bands shear, bars turn.** `plumb_rake_shear` and `shear_about_joint` suit members whose section is read plumb: copings, strings, plinths, the raked top of a wall. A member with a section of its own (a flat bar, a pipe, a moulded handrail) is turned with `bend_run_to_slope`. Measured on a 45 degree vendor rail taken to 26.3 degrees: sheared, a 4.83 flat bar came out 6.13 thick (27 % more) and a round 7.52 pipe became a 9.55 x 7.52 oval; turned, the bar measured 4.86 and the pipe 7.52 x 7.52, the level leg did not move, and the top through the knee was about as smooth as the donor's (largest second difference 0.07 against 0.06). Uprights under a turned leg stay plumb: move each to its new station and slide its top end along its own axis to the rail, with `capture_affine` / `apply_affine`.

**A plain wall on a level bed lengthens.** A solid cheek or parapet whose top is raked and whose bed is level (it stands on the floor or on the course below) is re-pitched by scaling its run, not by shearing. A shear tilts the bed (measured: bed slope 0 became -0.51). `capture_affine` before and `apply_affine` after, so the surface shows more of its tiling texture instead of stretching it (measured: texel density 3.98, 2.88 when only stretched, 3.97 after re-evaluation). This is for plain surfaces on a tiling material only. A carved or atlas-mapped member keeps the whole-bay rule.

## 8. Junction pieces: newel posts and corners

A junction piece is where two parts of the kit meet: a level rail and a flight rail at a newel, two level rails at a corner. Where a kit ships no piece of the size a stair needs (the Catacomb `BALCONY` folder holds straight, raked, broken and tower rails and no post), it is made, and it is sized from the rails it takes, by measurement on the placed parts.

**The rule (Proud Overlapping Newel Post, approved by the user 29 Nov 2026).** Level and raked rails meet at turns, departures and feet in one shared post, never in two butted end piers. The post is at least 1.07 times as wide in plan as the rails it houses, its top stands 5 to 6 cm above the highest rail top that meets it, and the rails sit inside it with no daylight. The rails keep their full section right up to the post.

The same joint in measurements, beside what Unreal's kit fitting refuses. Lengths are scene units (cm).

| | The rule | Unreal refuses when |
|---|---|---|
| Plan | post at least 1.07 x the rail's depth, measured across the rail: just under 1 each side of a rail 26.8 deep | the post is under 1.07 x the rail part's whole depth (`guard_newel_not_proud_in_plan`). That is the widest point of the rail part anywhere along its length, not only its end |
| Cap | post top 5 to 6 above the highest rail contact | under 5 above the highest point of any rail inside the post's face (`guard_newel_cap_too_low`). It has no upper limit: 6 is the rule's |
| No daylight | at every height where the rail enters, the post's face is closed behind the rail's whole width and stands wider than it on each side, read 1.5 to 3 outside the face and along the run; every member the rail carries along its run goes at least 1 inside the face, and nothing of it comes within 1 of the post's axis | `guard_rail_not_housed_in_newel`, `guard_rail_insufficient_socket_embed`, `guard_rail_crosses_newel_centreline`, `guard_rail_protrudes_from_newel_shaft`, `guard_newel_receiving_face_open` |
| Base | the post stands on a flat face | no flat downward face at its base over 40 % of each plan size (`guard_newel_base_bearing_missing`) |

**What went wrong three times (measured, Catacomb kit, 29-30 Nov 2026).** The balustrade's own end pier was revolved into a square post. That pier is a buttress applied to the face of a continuous rail, not a post: the post built from it stood 9.8 from its axis where the coping it had to take is 13.4, so the first remodel's rail stood proud of its post on both sides. The next two remodels kept the narrow post and cut the rail ends down to thin tenons, which Unreal's housing check accepted at the time; the coping then stopped short of the post with a bare slab between them. Unreal now reads the rail outside the post and refuses that. Size the post to the rails. Do not thin a rail to fit a post.

**Method.**
1. Place the rails where the stair puts them: each rail's end where it will stand at the junction, at its own height. At a stepped junction one rail arrives a riser above or below the other.
2. `required_post_profile(arrivals, centre, half_along)`, with the post's intended axis and half-size, says what a post there must be: the half-width needed at each height, the plan size needed, and the range its top must fall in. Read it before modelling: it shows which heights need the full width (wherever a coping, a string or a pier base enters) and which can stay slender.
3. Choose the post's tiers to cover that profile. Use the donor's own base and crown where they are wide enough. Where no donor member is wide enough, the post gets a plain shaft at the needed width (`make_plain_shaft`), mapped to the donor's plain surface at the donor's density. Ornament belongs where no rail arrives: below the lowest rail, above the highest coping, and on faces no rail meets. Whatever stands where a rail enters has to be as wide as the rail there.
4. One crown, made from the donor's crown once. Do not raise a cap by repeating a band of it, and do not stack slices of a plinth.
5. `newel_fit_report(post, arrivals)` on the finished post with the rails in place. Clear every failure before export. Then Unreal's preview accepts or refuses the junction: this report samples heights 0.25 apart along one direction per rail, and Unreal measures the imported meshes exactly.

The report also compares each rail's width where it enters with its typical depth along its run (the median of nine sections, so one wide detail part-way along does not count). An end under nine tenths of that is reported as a thinned rail. If the donor's own end is that narrow, say so with `"vendor_end": True` on that arrival: it quiets this report and nothing else. Unreal measures the part as it is, and refuses a run that is wider than the post or stops short of it behind a narrow end (`guard_rail_protrudes_from_newel_shaft`, `guard_rail_insufficient_socket_embed`); such a part is better carried on by a corner piece, or stood off as the vendor finished it.

A stock end pier that is part of a rail may run into the post only if the post covers it at every height; otherwise cut the rail at the pier's inner face and let the run section meet the post.

**Every joint is a pair of ends.** Unreal measures what each end of a part is, from its render mesh, and the pair that meets decides the joint. Nothing is declared. Read your parts' ends the same way:
- *A cut end*: the rail's section reaches a flat end plane, square or mitred, open or capped.
- *A finished end*: the part closes itself. Its rail turns down into a leg or a loop, is rounded, stops more than 5 before a base that runs on, ends as a capped bar within 30 of its support, or ends in an upright of its own (a leg, or a newel wider than the rail or proud of it). The capped bar is the one finished end that may also be carried on or housed, as a cut end is.
- *A receiving face*: a side of a post, or the outer face of a part's own end upright.

| The ends that meet | The joint | Unreal holds |
|---|---|---|
| cut to cut | carried on: module to module, at a corner piece's arm, or on a mitre | the two sections agree within 0.20 (`guard_end_profiles_do_not_match`) |
| cut into a post | housed | the proud newel rule above |
| finished beside finished | stood off | the gap between the two parts at rail height is no more than the order's `max_standoff_gap_cm`, and they do not touch |
| cut on a finished end's own upright | butted | the faces meet |

A cut end is never left open (`guard_cut_end_dangling`), except against a wall. A finished end is left as the vendor finished it; do not cut it open to force a joint. **Where the kit allows both, carry one rail round the turn**: that is what an order asks for by default (`default_turn_style`).

Check a cut-to-cut joint with `verify_rail_profile_continuity` at each member's lateral position (each bar, the curb), on the top and on the underside. Measured: two vendor deck modules step 0.11 at one bar and 0.17 at the curb top, inside the limit; a vendor corner leg against a vendor straight module steps 0.13 at the bars and 1.6 at the curb top, so that corner meets the straight only once its curb has the straight's section; a stair rail with one bar put in line with a deck rail with two bars fails at every bar position, so those two families cannot meet.

**A corner piece** is an L of rail, made from the kit's own corner or from two straight ends mitred at the corner, with the infill left as it is. Both arms end in square cuts of the straight part's section. Put its origin where the two arms' centrelines cross, its base on Z 0, and the arms along +X and +Y. Where a flight meets a landing's edge the stairwell lies inside the angle of the arms and people walk outside it; at a landing's own outer corner (`landing_corner` in the order), where two level rails meet, people walk inside it. Unreal turns the piece to fit and never mirrors it, so a piece with unequal arms or sections needs its other hand as a second part. How long the arm on the flight's side may be follows from where the flight part is cut: a flight's rail hangs beside its flight and a level rail stands on the landing, so `flight arm + how far the cut stands past the riser line - half the level rail's depth` is how far the level rail stands in from the landing's edge, and must come out between 0 and the order's `passage_margin_cm` (`guard_corner_off_landing_edge`). The other arm is as long as the kit's corner makes it, on the landing.

Where the line runs straight on from a flight on to a landing's side edge (a turn of 0 in the order), the flight's rail hangs outside the edge and the level rail stands inside it, so the two are not in one line. Finished ends stand off there; a cut rail is not carried across and a post has nothing to stand on, and that side keeps the blockout's stand-ins.

A part may carry a knee (a flight rail with its level return) or a corner inside it. Cut such a part on its straight legs only.

```python
def _plane_segments(tris, axis, value):
    """Segments where triangles (N, 3, 3) cross the plane coord[axis] = value, as (M, 2, 3). The plane
    is nudged by 1.3e-4 so it never passes exactly through a row of vertices."""
    d = tris[:, :, axis] - (value + 1.3e-4)
    nxt = np.roll(d, -1, axis=1)
    cross = (d * nxt) < 0.0
    sel = np.nonzero(cross.sum(axis=1) == 2)[0]
    if not len(sel):
        return np.zeros((0, 2, 3))
    t, dd, nn, cc = tris[sel], d[sel], nxt[sel], cross[sel]
    w = np.where(cc, dd / np.where(cc, dd - nn, 1.0), 0.0)
    pts = t + (np.roll(t, -1, axis=1) - t) * w[:, :, None]
    two = np.argsort(~cc, axis=1, kind="stable")[:, :2]
    return pts[np.arange(len(sel))[:, None], two]


def _keep_below(seg, axis, limit):
    """The part of each segment (M, 2, 3) with coord[axis] <= limit."""
    if not len(seg):
        return seg
    a, b = seg[:, 0], seg[:, 1]
    ca, cb = a[:, axis] - limit, b[:, axis] - limit
    keep = (ca <= 0.0) | (cb <= 0.0)
    a, b, ca, cb = a[keep], b[keep], ca[keep], cb[keep]
    mixed = (ca > 0.0) != (cb > 0.0)
    w = np.where(mixed, ca / np.where(mixed, ca - cb, 1.0), 0.0)
    m = a + (b - a) * w[:, None]
    return np.stack([np.where((ca > 0.0)[:, None], m, a), np.where((cb > 0.0)[:, None], m, b)], axis=1)


def _points_below(tris, axis, limit):
    """Corner points of the parts of triangles with coord[axis] <= limit: enough to take extents."""
    c = tris[:, :, axis] - limit
    n = np.roll(c, -1, axis=1)
    cross = (c * n) < 0.0
    w = (c[cross] / (c[cross] - n[cross]))[:, None]
    cut = tris[cross] + (np.roll(tris, -1, axis=1)[cross] - tris[cross]) * w
    return np.concatenate([tris[c <= 0.0], cut])


def _junction_frame(tris, centre, base_z, toward):
    """World triangles as (s, t, z): s from the post's axis toward the rail, t across, z above the base."""
    p = tris - np.array([centre[0], centre[1], base_z])
    return np.stack([p[..., 0] * toward[0] + p[..., 1] * toward[1],
                     -p[..., 0] * toward[1] + p[..., 1] * toward[0], p[..., 2]], axis=-1)


def _arrival(a, centre):
    """(rail object or objects, unit direction from the post's axis toward the rail, name, whether
    the caller says a narrow end is the vendor's own)."""
    if not isinstance(a, dict):
        a = {"rail": a}
    old = [k for k in ("station_x", "top_at_post", "slope") if k in a]
    if old:
        raise ValueError(f"arrival keys {old} are no longer read: place each rail where it will stand and "
                         "pass {'rail': object}, with 'direction' if it does not arrive along a world axis")
    rail = a["rail"]
    if "direction" in a:
        d = np.array(a["direction"], dtype=float)
    else:
        lo, hi = bounds_of(rail)
        v = (0.5 * (lo.x + hi.x) - centre[0], 0.5 * (lo.y + hi.y) - centre[1])
        d = np.array([math.copysign(1.0, v[0]), 0.0] if abs(v[0]) >= abs(v[1]) else [0.0, math.copysign(1.0, v[1])])
    name = rail.name if isinstance(rail, bpy.types.Object) else "+".join(o.name for o in rail)
    return rail, d / np.linalg.norm(d), name, bool(a.get("vendor_end", False))


def _rail_at_post(rail, centre, base_z, toward, half_along, z_step):
    """What a placed rail brings to a post face standing half_along from the post's axis toward it.

    Heights are above base_z. The part of the rail inside the face is what the post has to house: its
    highest point is the contact height, and `rows` gives, at heights z_step apart, its interval
    across the rail (t) and its deepest point (s_min). `depth` is the rail's depth overall, which is
    what Unreal's plan ratio uses; `run_depth` is its typical depth along its run (the median of nine
    sections), which a single wide detail does not move. `face_z` and `outer_z` are the rail's height
    range on the face plane and 2 outside it."""
    f = _junction_frame(world_tris(rail), centre, base_z, toward)
    out = {"depth": float(np.ptp(f[..., 1])), "reaches": False, "below_base": False,
           "gap": float(f[..., 0].min() - half_along)}
    far = float(f[..., 0].max())
    depths = [float(np.ptp(seg[..., 1])) for seg in
              (_plane_segments(f, 0, half_along + (far - half_along) * k / 10.0) for k in range(1, 10)) if len(seg)]
    out["run_depth"] = float(np.median(depths)) if depths else out["depth"]
    wide = f[f[:, :, 0].min(axis=1) <= half_along + 2.5]
    near = wide[wide[:, :, 0].min(axis=1) <= half_along + 0.05]
    inside = _points_below(near, 0, half_along + 0.05) if len(near) else np.zeros((0, 3))
    out["below_base"] = bool(len(inside)) and not (inside[:, 2] >= -0.1).any()
    inside = inside[inside[:, 2] >= -0.1]
    if not len(inside):
        return out

    def z_range(s):
        seg = _plane_segments(wide, 0, s)
        return (float(seg[..., 2].min()), float(seg[..., 2].max())) if len(seg) else None
    top, low = float(inside[:, 2].max()), max(0.0, float(inside[:, 2].min()))
    heights = np.arange(low + 0.5 * z_step, top, z_step)
    rows = []
    for z in (heights if len(heights) else [0.5 * (low + top)]):
        seg = _keep_below(_plane_segments(near, 2, float(z)), 0, half_along + 0.05)
        if len(seg):
            p = seg.reshape(-1, 3)
            rows.append({"z": float(z), "t_lo": float(p[:, 1].min()), "t_hi": float(p[:, 1].max()),
                         "s_min": float(p[:, 0].min())})
    out.update(reaches=True, contact_top=top, rows=rows, face_z=z_range(half_along), outer_z=z_range(half_along + 2.0))
    return out


def required_post_profile(arrivals, centre, half_along, base_z=0.0, proud=1.07, cap_range=(5.0, 6.0),
                          inside=0.04, z_step=1.0):
    """What a post must be to take these rails, read before it is modelled.

    arrivals   the rails, placed where the stair puts them: objects, or dicts {"rail": object,
               "direction": (dx, dy) from the post's axis toward the rail, "vendor_end": bool}.
               Without a direction a rail is taken to arrive along the world axis its bulk lies on.
               "vendor_end": True says a rail end narrower than the rail is the donor's own
               (newel_fit_report otherwise reports it as a thinned rail).
    centre     (x, y) of the post's axis; half_along its intended half-size toward each rail;
               base_z the level it stands on.
    Returns "rows" of {"z" above base_z, "required_half_width"}: the half-width, from the axis across
    the rail, that covers every rail entering at that height with `inside` to spare (one figure per
    height, for a square or round post); "min_plan_across": `proud` x the deepest rail part;
    "highest_contact" and "post_top_range": where the cap rule puts the post's top."""
    need, top, plan = {}, -math.inf, 0.0
    for a in arrivals:
        rail, d, name, _ = _arrival(a, centre)
        r = _rail_at_post(rail, centre, base_z, d, half_along, z_step)
        if not r["reaches"]:
            raise RuntimeError(f"{name} does not reach a post face {half_along} from the axis above base_z "
                               f"(its nearest point is {r['gap']:.2f} from that face)")
        top = max(top, r["contact_top"])
        plan = max(plan, proud * r["depth"])
        for row in r["rows"]:
            k = int(math.floor(row["z"] / z_step))
            need[k] = max(need.get(k, 0.0), abs(row["t_lo"]) + inside, abs(row["t_hi"]) + inside)
    if not need:
        raise ValueError("required_post_profile: no arrivals")
    return {"rows": [{"z": (k + 0.5) * z_step, "required_half_width": need[k]} for k in sorted(need)],
            "min_plan_across": plan, "highest_contact": top,
            "post_top_range": [top + cap_range[0], top + cap_range[1]], "z_step": z_step}


def newel_fit_report(post, arrivals, proud=1.07, cap_range=(5.0, 6.0), min_embed=1.0, clear_of_axis=1.0,
                     inside=0.04, z_step=0.25, tol=0.05):
    """Does this post take these rails? Post and rails are measured where they stand.

    arrivals as in required_post_profile. For each rail: the plan ratio against the rail part's whole
    depth; the highest point of the rail inside the post's face; and, at heights z_step apart where
    the rail is inside the post's footprint, rays from the rail's side at the rail's edges (`inside`
    beyond them) and across its width, which must all meet the post, with the rail's end at least
    min_embed inside the deepest of those hits where the rail crosses the face, and clear_of_axis
    short of the post's axis. For the post: a flat downward base face, and its top within cap_range
    above the highest rail contact.

    "passed" means none of those failed on the sampled heights. It is a pre-check of what Unreal
    measures (the failure texts name Unreal's refusal codes), not Unreal's verdict: the kit preview
    accepts or refuses the junction."""
    if not arrivals:
        raise ValueError("newel_fit_report: no arrivals; a post is checked against the rails that meet it")
    pt = world_tris(post)
    lo, hi = pt.reshape(-1, 3).min(axis=0), pt.reshape(-1, 3).max(axis=0)
    centre, base_z, height = (float(0.5 * (lo[0] + hi[0])), float(0.5 * (lo[1] + hi[1]))), float(lo[2]), float(hi[2] - lo[2])
    bvh = bvh_of(post)
    out = {"post": post.name, "height": round(height, 3), "arrivals": [], "failures": []}
    flat = pt[(np.abs(pt[:, :, 2] - lo[2]) <= 0.1).all(axis=1)]
    if len(flat):
        n = np.cross(flat[:, 1] - flat[:, 0], flat[:, 2] - flat[:, 0])
        flat = flat[n[:, 2] < -0.99 * np.maximum(np.linalg.norm(n, axis=1), 1e-12)]
    span = np.ptp(flat.reshape(-1, 3)[:, :2], axis=0) if len(flat) else np.zeros(2)
    out["base_face_span"] = [round(float(span[0]), 3), round(float(span[1]), 3)]
    if span[0] < 0.4 * (hi[0] - lo[0]) or span[1] < 0.4 * (hi[1] - lo[1]):
        out["failures"].append("no flat downward face at the base over 40 % of the post's plan size "
                               "(guard_newel_base_bearing_missing)")
    tops = []
    for a in arrivals:
        rail, d, name, vendor_end = _arrival(a, centre)
        f = _junction_frame(pt, centre, base_z, d)
        half_along, across = float(f[..., 0].max()), float(np.ptp(f[..., 1]))
        r = _rail_at_post(rail, centre, base_z, d, half_along, z_step)
        row = {"rail": name, "direction": [float(d[0]), float(d[1])], "post_across": round(across, 3),
               "rail_depth_overall": round(r["depth"], 3), "failures": []}
        out["arrivals"].append(row)
        if not r["reaches"]:
            row["failures"].append("the rail is below the post's base (guard_rail_not_housed_in_newel)" if r["below_base"] else
                                   "the rail stops %.2f short of the post (guard_rail_not_housed_in_newel)" % r["gap"])
            continue
        tops.append(r["contact_top"])
        row["highest_contact"] = round(r["contact_top"], 3)
        row["plan_ratio"] = round(across / max(r["depth"], 1e-9), 4)
        if across < proud * r["depth"] - 0.01:
            row["failures"].append("post %.2f across, rail part %.2f deep: needs %.2f (guard_newel_not_proud_in_plan)"
                                   % (across, r["depth"], proud * r["depth"]))
        # where the rail crosses the face it must be fully entered; a raked rail's sloped top and
        # underside leave the face over slope x min_embed of height, which is geometry, not a short rail
        body = None
        if r["face_z"]:
            b0, b1 = r["face_z"]
            if r["outer_z"] and r["outer_z"][0] < b0 - 0.05:
                b0 += 0.5 * (b0 - r["outer_z"][0]) * min_embed + tol
            if r["outer_z"] and r["outer_z"][1] > b1 + 0.05:
                b1 -= 0.5 * (r["outer_z"][1] - b1) * min_embed + tol
            body = (b0, b1)
        else:
            row["failures"].append("the rail does not cross the post's face: it lies wholly inside the post's footprint")
        perp, start = (-d[1], d[0]), half_along + 50.0
        width, embed, deepest, checked = 0.0, math.inf, math.inf, 0
        uncovered, shallow, past, above = [], [], [], []
        for h in r["rows"]:
            z = h["z"]
            if z >= height:
                above.append(z)
                continue
            checked += 1
            width = max(width, h["t_hi"] - h["t_lo"])
            deepest = min(deepest, h["s_min"])
            if h["s_min"] < clear_of_axis - tol:
                past.append(z)
            face = math.inf
            for t in [h["t_lo"] - inside] + list(np.linspace(h["t_lo"], h["t_hi"], 7)) + [h["t_hi"] + inside]:
                o = Vector((centre[0] + d[0] * start + perp[0] * t, centre[1] + d[1] * start + perp[1] * t,
                            base_z + z + 1.3e-4))
                hit = bvh.ray_cast(o, Vector((-d[0], -d[1], 0.0)), 1e5)[0]
                if hit is None:
                    face = None
                    break
                face = min(face, (hit.x - centre[0]) * d[0] + (hit.y - centre[1]) * d[1])
            if face is None:
                uncovered.append(z)
            elif body and body[0] <= z <= body[1]:
                embed = min(embed, face - h["s_min"])
                if face - h["s_min"] < min_embed - tol:
                    shallow.append(z)
        narrow = bool(checked and width < 0.9 * r["run_depth"])
        row.update(rail_width_at_post=round(width, 3), rail_depth_along_run=round(r["run_depth"], 3),
                   end_narrower_than_rail=narrow, vendor_end=vendor_end,
                   heights_checked=checked, least_embed=round(float(embed), 3) if math.isfinite(embed) else None,
                   deepest_from_axis=round(float(deepest), 3) if math.isfinite(deepest) else None)
        if not checked:
            row["failures"].append("no part of the rail is inside the post below the post's top")
        if narrow and not vendor_end:
            row["failures"].append("the rail is %.2f wide where it enters and %.2f deep along its run: a rail thinned to "
                                   "enter a post is a defect, and Unreal refuses it (guard_rail_protrudes_from_newel_shaft, "
                                   "guard_rail_insufficient_socket_embed). If the donor's own end is this narrow, pass "
                                   "'vendor_end': True to quiet this report; Unreal measures the part as it is" % (width, r["run_depth"]))
        if above:
            row["failures"].append("the rail stands above the post's top over %.2f of height" % (len(above) * z_step))
        if uncovered:
            row["failures"].append("the post does not cover the rail's width at %d sampled heights (first at %.2f): the rail "
                                   "stands outside the post there or is flush with it "
                                   "(guard_rail_protrudes_from_newel_shaft)" % (len(uncovered), uncovered[0]))
        if shallow:
            row["failures"].append("the rail's end is under %g inside the post's surface at %d sampled heights (least %.2f, "
                                   "first at %.2f): an open or recessed face, or a rail that stops short "
                                   "(guard_rail_insufficient_socket_embed, guard_newel_receiving_face_open)"
                                   % (min_embed, len(shallow), embed, shallow[0]))
        if past:
            row["failures"].append("the rail runs to %.2f from the post's axis; it must stop %g short "
                                   "(guard_rail_crosses_newel_centreline)" % (deepest, clear_of_axis))
    if tops:
        cap = height - max(tops)
        out["post_top_above_highest_contact"] = round(cap, 3)
        if cap < cap_range[0] - 0.01:
            out["failures"].append("post top %.2f above the highest rail contact: under %g (guard_newel_cap_too_low)"
                                   % (cap, cap_range[0]))
        elif cap > cap_range[1] + 0.01:
            out["failures"].append("post top %.2f above the highest rail contact: over the rule's %g (Unreal does not "
                                   "refuse this)" % (cap, cap_range[1]))
    for row in out["arrivals"]:
        row["passed"] = not row["failures"]
    out["passed"] = not out["failures"] and all(row["passed"] for row in out["arrivals"])
    return out


def _dress_plain_mesh(me, template, cap):
    """Materials, slot and colours for a mesh made of new plain faces: the template's materials, the
    slot the donor's plain faces use, and their colour on every colour attribute the template has."""
    for mat in template.data.materials:
        me.materials.append(mat)
    me.polygons.foreach_set("material_index", [int(cap.get("material_index", 0))] * len(me.polygons))
    for ca in template.data.color_attributes:
        a = me.color_attributes.get(ca.name) or me.color_attributes.new(ca.name, ca.data_type, ca.domain)
        value = cap.get("plain_colors", {}).get(ca.name, {}).get("value")
        if value is not None:
            a.data.foreach_set("color", list(value) * len(a.data))


def make_plain_shaft(name, half_width, z0, z1, template, uv_layer, cap, uv_per_unit, collection=None):
    """A plain four-sided shaft for the height band of a junction piece no donor member is wide
    enough for. Sides only: the tiers above and below close it. A post that is all plain shaft is
    closed with cap_open_base_z0 at its base and, with facing_up=True, at its top.

    template     an object whose materials, UV layer names and colour attributes the shaft copies
    cap          sample_donor_flat_cap_uv_rect(...) of the donor: the plain-surface UV rect, the plain
                 value of every other UV layer, and the slot and colours of the donor's plain faces
    uv_per_unit  donor texel density as UV per scene unit: TD_px_per_m * metres_per_unit / texture_px
    Each side is tiled so no tile is larger than the plain-stone rect at that density, so the stone is
    never stretched; a tile repeats the same plain stone. Faces are tagged `rm_new` for section 10."""
    u0, v0, u1, v1 = cap["rect"]
    tile_a, tile_b = (u1 - u0) / uv_per_unit, (v1 - v0) / uv_per_unit     # scene units the rect covers
    width, height = 2.0 * half_width, z1 - z0
    upright = tile_b >= tile_a                                            # rect's long side runs up the shaft
    span_w, span_h = (tile_a, tile_b) if upright else (tile_b, tile_a)
    nx, nz = max(1, math.ceil(width / span_w - 1e-9)), max(1, math.ceil(height / span_h - 1e-9))
    bm = bmesh.new()
    uv_l = bm.loops.layers.uv.new(uv_layer)
    others = {}
    for l in template.data.uv_layers:
        if l.name != uv_layer:
            others[l.name] = bm.loops.layers.uv.new(l.name)
    new_l = bm.faces.layers.int.new("rm_new")
    for q in range(4):
        rot = Matrix.Rotation(math.radians(90.0 * q), 3, "Z")
        for ix in range(nx):
            for iz in range(nz):
                a0, a1 = -half_width + width * ix / nx, -half_width + width * (ix + 1) / nx
                b0, b1 = z0 + height * iz / nz, z0 + height * (iz + 1) / nz
                corners = [(a0, b0), (a1, b0), (a1, b1), (a0, b1)]
                face = bm.faces.new([bm.verts.new(rot @ Vector((half_width, a, b))) for a, b in corners])
                face[new_l] = 1
                for loop, (a, b) in zip(face.loops, corners):
                    da, db = (a - a0) * uv_per_unit, (b - b0) * uv_per_unit
                    loop[uv_l].uv = (u0 + da, v0 + db) if upright else (u0 + db, v0 + da)
                    for nm, lay in others.items():
                        if nm in cap["plain_values"]:
                            loop[lay].uv = cap["plain_values"][nm]["value"]
    bmesh.ops.remove_doubles(bm, verts=bm.verts[:], dist=1e-5)
    bm.normal_update()
    me = bpy.data.meshes.new(name)
    bm.to_mesh(me)
    bm.free()
    _dress_plain_mesh(me, template, cap)
    if CN in template.data.attributes:
        me.attributes.new(CN, "FLOAT_VECTOR", "CORNER")                    # zeros: restore falls back to face normals
    obj = bpy.data.objects.new(name, me)
    (collection or template.users_collection[0]).objects.link(obj)
    return obj


def revolve_wedge_to_post(elevation, name):
    """Make a four-sided tier from one face of a donor member.

    `elevation` is a working copy placed with the post's axis on world Z, showing toward +Y the face
    that every side of the tier should show, and reaching at least as far in |x| as it does in y.
    It is clipped to the 45-degree wedge y >= |x|, copied at 90, 180 and 270 degrees and welded on
    the mitres. The tier's half-width at each height is the elevation's depth in y at that height."""
    _require_single_user(elevation)
    me = elevation.data
    mw = elevation.matrix_world
    bm = bmesh.new()
    bm.from_mesh(me)
    for normal in ((1, -1, 0), (-1, -1, 0)):
        bmesh.ops.bisect_plane(bm, geom=bm.verts[:] + bm.edges[:] + bm.faces[:], dist=1e-5,
                               plane_co=mw.inverted() @ Vector((0, 0, 0)),
                               plane_no=(mw.to_3x3().transposed() @ Vector(normal)).normalized(),
                               use_snap_center=False, clear_outer=True, clear_inner=False)
    bm.to_mesh(me)
    bm.free()
    me.update()
    quads = [elevation]
    for k in (1, 2, 3):
        c = elevation.copy()
        c.data = elevation.data.copy()
        elevation.users_collection[0].objects.link(c)
        xform(c, Matrix.Rotation(math.radians(90.0 * k), 4, "Z"))
        quads.append(c)
    post = join_objects(quads, name)
    bm = bmesh.new()
    bm.from_mesh(post.data)
    imw = post.matrix_world
    seam = [v for v in bm.verts if abs(abs((imw @ v.co).x) - abs((imw @ v.co).y)) < 0.02]
    before = len(bm.verts)
    bmesh.ops.remove_doubles(bm, verts=seam, dist=0.01)
    welded = before - len(bm.verts)
    open_edges = sum(1 for e in bm.edges if e.is_boundary)
    bm.to_mesh(post.data)
    bm.free()
    post.data.update()
    return post, {"mitre_verts_welded": welded, "open_boundary_edges": open_edges}
```

`revolve_wedge_to_post` is how a donor base or crown becomes four-sided. Use it on members that are wide enough in y for the tier they make; recessed panels wider than the tier are cut by the mitres and must be dealt with first. It does not make a post wider than its donor member: that is what the plain shaft is for.

## 9. A support under a raked soffit: the impost block

A column or pier has a level top. The underside of a flight slopes. Raise a column until it touches the soffit and it touches along one edge only; a wedge of daylight opens toward the side where the soffit is higher. Stonework closes that wedge with an impost (bearing) block: a block that sits on the capital, follows the soffit, and runs a little way into the solid of the stair so no seam shows. It must stay inside the stair: below the walking surface and inside the side faces.

```python
def verify_column_soffit_bearing(support, stair, impost=None, footprint=None, cover=2.0, gap_tol=0.1, n=9, inset=1.0):
    """How a level-topped support meets the underside of the stair above it.

    support   the column or pier (object or objects), without any impost block
    stair     the stair object or objects it carries
    impost    the bearing block on top of the support, if there is one
    footprint (xmin, xmax, ymin, ymax) of the bearing area; default is the bounding rectangle of the
              support's own top 0.5 scene units
    Samples the bearing area `inset` inside the footprint (make_impost_block insets its block by 0.5,
    so the default 1.0 samples inside the block and not along its side faces).
    Two contacts are measured separately, each by rays against one part at a time: the support's top
    to the underside of the block (support_to_block_gap), and the block's top, or the support's top
    where there is no block, to the stair's underside (max_gap, and which way it opens). Also how far
    the bearing runs into the stair and the least stone left under the walking surface. Passes when
    neither gap exceeds gap_tol, the cover is at least `cover`, and every sample is under the stair.
    It samples the bearing area from above and below only: side faces of a block that stand out of
    the stair's cheeks or risers are not seen by it. Look at the block in the stair."""
    own = [support] if isinstance(support, bpy.types.Object) else list(support)
    blocks = [impost] if isinstance(impost, bpy.types.Object) else list(impost or ())
    s_lo, s_hi = bounds_of(own)
    t_lo, t_hi = bounds_of(stair)
    if footprint is None:
        p = world_tris(own).reshape(-1, 3)
        top = p[p[:, 2] > s_hi.z - 0.5]
        footprint = (float(top[:, 0].min()), float(top[:, 0].max()), float(top[:, 1].min()), float(top[:, 1].max()))
    sup, st = bvh_of(own), bvh_of(stair)
    blk = bvh_of(blocks) if blocks else None
    floor, sky = min(s_lo.z, t_lo.z) - 10.0, max(s_hi.z, t_hi.z) + 1000.0
    up, down = Vector((0, 0, 1)), Vector((0, 0, -1))
    x0, x1, y0, y1 = footprint
    rows, seats, covers, outside, off_top, no_block = [], [], [], 0, 0, 0
    for x in np.linspace(x0 + inset, x1 - inset, n):
        for y in np.linspace(y0 + inset, y1 - inset, n):
            x, y = float(x), float(y)
            top_hit = sup.ray_cast(Vector((x, y, sky)), down, 1e6)[0]
            if top_hit is None:
                off_top += 1
                continue
            under = st.ray_cast(Vector((x, y, floor)), up, 1e6)[0]
            walk = st.ray_cast(Vector((x, y, sky)), down, 1e6)[0]
            if under is None or walk is None:
                outside += 1
                continue
            bearing = top_hit.z
            if blk is not None:
                b_lo = blk.ray_cast(Vector((x, y, floor)), up, 1e6)[0]
                b_hi = blk.ray_cast(Vector((x, y, sky)), down, 1e6)[0]
                if b_lo is None or b_hi is None:
                    no_block += 1
                else:
                    seats.append(b_lo.z - top_hit.z)
                    bearing = b_hi.z
            rows.append((x, y, under.z - bearing))
            covers.append(walk.z - bearing)
    if not rows:
        return {"passed": False, "reason": "the support is not under the stair", "outside_stair_plan": outside}
    g = np.array(rows)
    A = np.column_stack([g[:, 0], g[:, 1], np.ones(len(g))])
    bx, by, _ = np.linalg.lstsq(A, g[:, 2], rcond=None)[0]
    max_gap = float(g[:, 2].max())
    seat = float(max(seats)) if seats else None
    return {"footprint": [float(v) for v in footprint], "samples": len(rows), "outside_stair_plan": outside,
            "samples_off_the_support_top": off_top, "samples_with_no_block": no_block,
            "support_to_block_gap": seat,
            "max_gap": max_gap, "gap_samples": int((g[:, 2] > gap_tol).sum()),
            "gap_grows_toward": [round(float(bx), 4), round(float(by), 4)],
            "max_run_into_stair": float(max(0.0, -g[:, 2].min())), "min_cover_to_walking_surface": float(min(covers)),
            "passed": bool(max_gap <= gap_tol and (seat is None or seat <= gap_tol)
                           and min(covers) >= cover and outside == 0)}


def make_impost_block(name, support, stair, template, uv_layer, cap, uv_per_unit, footprint=None,
                      sink=1.5, inset=0.5, seat=0.5, collection=None):
    """A bearing block on a level-topped support, following the soffit above and sunk `sink` into it.

    Bottom: `seat` below the lowest point of the support's top under the block, so the block is let
    into the support and no seam shows where that top is not flat. Top: the stair's underside at each
    corner plus `sink`, so the block runs into the stair's solid and leaves no seam. Sides are mapped to the donor's plain stone
    (see make_plain_shaft for template, cap and uv_per_unit); a side larger than the plain-stone rect
    is fitted down to it and reported. Run verify_column_soffit_bearing(support, stair, impost=block)
    afterwards: a block that is taller than the stair's waist comes out through the treads."""
    st = bvh_of(stair)
    s_lo, s_hi = bounds_of(support)
    t_lo, _ = bounds_of(stair)
    if footprint is None:
        p = world_tris(support).reshape(-1, 3)
        top = p[p[:, 2] > s_hi.z - 0.5]
        footprint = (float(top[:, 0].min()), float(top[:, 0].max()), float(top[:, 1].min()), float(top[:, 1].max()))
    x0, x1, y0, y1 = footprint[0] + inset, footprint[1] - inset, footprint[2] + inset, footprint[3] - inset
    sup = bvh_of(support)
    seats = [h.z for h in (sup.ray_cast(Vector((float(x), float(y), s_hi.z + 1000.0)), Vector((0, 0, -1)), 1e6)[0]
                           for x in np.linspace(x0, x1, 5) for y in np.linspace(y0, y1, 5)) if h is not None]
    zb = (min(seats) if seats else s_hi.z) - seat
    corners = [(x0, y0), (x1, y0), (x1, y1), (x0, y1)]
    tops = []
    for x, y in corners:
        hit = st.ray_cast(Vector((x, y, min(s_lo.z, t_lo.z) - 10.0)), Vector((0, 0, 1)), 1e6)[0]
        if hit is None:
            raise RuntimeError(f"make_impost_block: corner ({x:.1f}, {y:.1f}) is not under the stair")
        tops.append(max(hit.z + sink, zb + 0.01))
    bm = bmesh.new()
    uv_l = bm.loops.layers.uv.new(uv_layer)
    others = {l.name: bm.loops.layers.uv.new(l.name) for l in template.data.uv_layers if l.name != uv_layer}
    new_l = bm.faces.layers.int.new("rm_new")
    vb = [bm.verts.new((x, y, zb)) for x, y in corners]
    vt = [bm.verts.new((x, y, z)) for (x, y), z in zip(corners, tops)]
    faces = [bm.faces.new((vb[3], vb[2], vb[1], vb[0])), bm.faces.new((vt[0], vt[1], vt[2], vt[3]))]
    for i in range(4):
        j = (i + 1) % 4
        faces.append(bm.faces.new((vb[i], vb[j], vt[j], vt[i])))
    bm.normal_update()
    u0, v0, u1, v1 = cap["rect"]
    reduced = []
    for f in faces:
        f[new_l] = 1
        n = f.normal
        tu = Vector((-n.y, n.x, 0.0)).normalized() if abs(n.z) < 0.9 else Vector((1, 0, 0))
        tv = n.cross(tu).normalized() if abs(n.z) < 0.9 else Vector((0, 1, 0))
        ab = [(l.vert.co.dot(tu), l.vert.co.dot(tv)) for l in f.loops]
        a0, b0 = min(a for a, _ in ab), min(b for _, b in ab)
        w, h = max(a for a, _ in ab) - a0, max(b for _, b in ab) - b0
        long_rect = (v1 - v0) > (u1 - u0)
        swap = (h > w) != long_rect
        fw, fh = (h, w) if swap else (w, h)
        s = min(uv_per_unit, (u1 - u0) / max(fw, 1e-9), (v1 - v0) / max(fh, 1e-9))
        if s < uv_per_unit * 0.999:
            reduced.append(round(s / uv_per_unit, 3))
        for l, (a, b) in zip(f.loops, ab):
            da, db = (a - a0) * s, (b - b0) * s
            l[uv_l].uv = (u0 + db, v0 + da) if swap else (u0 + da, v0 + db)
            for nm, lay in others.items():
                if nm in cap["plain_values"]:
                    l[lay].uv = cap["plain_values"][nm]["value"]
    me = bpy.data.meshes.new(name)
    bm.to_mesh(me)
    bm.free()
    _dress_plain_mesh(me, template, cap)
    obj = bpy.data.objects.new(name, me)
    (collection or template.users_collection[0]).objects.link(obj)
    return obj, {"footprint": [x0, x1, y0, y1], "bottom_z": float(zb), "top_z": [float(z) for z in tops],
                 "height": [float(z - zb) for z in tops], "texel_density_fraction_where_reduced": reduced}
```

Give the block a moulded profile if the kit has one for capitals or corbels; the plain block above is the minimum that closes the gap. Its simple collision is a box or a convex hull that stays inside the stair's own collision.

## 10. Lightmap channel for repeated and mirrored units

Copies and mirrors of a unit carry identical lightmap charts (on the first Catacomb remodel the overlap before repacking measured 5-79 %). Repack only the donor's lightmap layer (the index Unreal reports as `light_map_coordinate_index`); leave every shader UV layer alone.

```python
def set_unit(obj, k):
    """Tag every face with an assembly-unit id (face attribute `rm_unit`): copies and mirror halves of
    the same donor unit get different ids so their identical charts are kept apart."""
    _require_single_user(obj)
    me = obj.data
    a = me.attributes.get("rm_unit") or me.attributes.new("rm_unit", "INT", "FACE")
    a.data.foreach_set("value", np.full(len(me.polygons), k, dtype=np.int32))


def mark_new_faces(obj, indices=None):
    """Tag faces that did not come from the donor: face attribute `rm_new`. The helpers of this file
    that make faces tag them already; use this for faces made any other way. indices=None tags every
    face of the object."""
    _require_single_user(obj)
    me = obj.data
    a = me.attributes.get("rm_new") or me.attributes.new("rm_new", "INT", "FACE")
    v = np.zeros(len(me.polygons), dtype=np.int32)
    a.data.foreach_get("value", v)
    if indices is None:
        v[:] = 1
    else:
        v[list(indices)] = 1
    a.data.foreach_set("value", v)


def make_lightmap(obj, primary, lightmap, margin=0.004):
    """Repack the lightmap layer without overlap (operator; the object must be in the view layer).

    Donor faces keep the donor's own lightmap charts; faces tagged `rm_new` take their chart from the
    primary layer. Units tagged with `rm_unit` are offset before packing so identical charts cannot
    merge. Removes the `rm_unit` tag. The `rm_new` tag stays: it is the record of which faces are new
    that the handoff audit reads (section 12). Which layer is active and which is the render layer are
    left as they were."""
    _require_single_user(obj)
    me = obj.data
    n = len(me.loops)
    uv = np.empty(n * 2, dtype=np.float64)
    me.uv_layers[lightmap].data.foreach_get("uv", uv)
    uv = uv.reshape(-1, 2)
    totals = np.empty(len(me.polygons), dtype=np.int64)
    me.polygons.foreach_get("loop_total", totals)
    face_of_loop = np.repeat(np.arange(len(me.polygons)), totals)
    if "rm_new" in me.attributes:
        new = np.empty(len(me.polygons), dtype=np.int32)
        me.attributes["rm_new"].data.foreach_get("value", new)
        prim = np.empty(n * 2, dtype=np.float64)
        me.uv_layers[primary].data.foreach_get("uv", prim)
        sel = new[face_of_loop] == 1
        uv[sel] = prim.reshape(-1, 2)[sel]
    if "rm_unit" in me.attributes:
        units = np.empty(len(me.polygons), dtype=np.int32)
        me.attributes["rm_unit"].data.foreach_get("value", units)
        uv[:, 0] += units[face_of_loop] * 2.0
    me.uv_layers[lightmap].data.foreach_set("uv", np.ascontiguousarray(uv, dtype=np.float32).ravel())
    active = me.uv_layers.active.name
    render = next((l.name for l in me.uv_layers if l.active_render), None)
    me.uv_layers.active = me.uv_layers[lightmap]
    bpy.ops.object.select_all(action="DESELECT")
    obj.hide_set(False)
    obj.select_set(True)
    bpy.context.view_layer.objects.active = obj
    bpy.ops.object.mode_set(mode="EDIT")
    bpy.ops.mesh.select_all(action="SELECT")
    bpy.ops.uv.select_all(action="SELECT")
    bpy.ops.uv.pack_islands(udim_source="CLOSEST_UDIM", rotate=True, scale=True, merge_overlap=False,
                            margin_method="FRACTION", margin=margin, shape_method="CONCAVE")
    bpy.ops.object.mode_set(mode="OBJECT")
    me.uv_layers.active = me.uv_layers[active]
    for layer in me.uv_layers:
        layer.active_render = layer.name == render
    if "rm_unit" in me.attributes:
        me.attributes.remove(me.attributes["rm_unit"])
```

Measured overlap after packing on the first Catacomb remodel: 0-1.2 %.

## 11. `cap_open_base_z0` - close an open underside

Some vendor rails, piers and plinths ship with no underside face (measured on the Catacomb balustrades). Close it only when the underside will be seen, or when the part needs a real face there to sit on (a newel or a support that bears on a landing: Unreal refuses a newel with no flat base face). It is a hidden face. Do not add it, or any other hidden geometry, to change the result of an engine measurement: report the measurement instead. Never replace the sculpted exterior with a box to get a closed base. Pass `uv_layer` by name, and pin the cap's other UV layers afterwards (section 6).

```python
def cap_open_base_z0(obj, z_plane=0.0, z_tol=0.5, cap_uv_rect=(0.0, 0.0, 1.0, 1.0),
                     tex_res=2048, margin_px=3, target_td=None, cap_material_index=None,
                     snap_to_plane=True, uv_layer=None, facing_up=False):
    """Cap open boundary loops lying on/near z = z_plane with bearing faces that face down, or up
    with facing_up=True (the open top of a plain shaft).

    z_plane / z_tol are in scene units. target_td is px per scene unit, as in recipe 2. uv_layer
    names the layer the caps are mapped on: required when the mesh has several. As in recipe 2 the
    caps are tagged `rm_new`, take corner colours from the faces they close, and are left at (0, 0)
    on every other UV layer: pin those with pin_plain_secondary_uvs (section 6).
    """
    _require_single_user(obj)
    me = obj.data
    uv_name = _uv_layer_name(me, uv_layer)
    rect = _cap_rect(cap_uv_rect, tex_res, margin_px)
    mw = obj.matrix_world
    imw = mw.inverted()
    n_world = Vector((0.0, 0.0, 1.0 if facing_up else -1.0))
    out_l = (mw.to_3x3().transposed() @ n_world).normalized()

    bm = bmesh.new()
    bm.from_mesh(me)
    if bm.faces.layers.int.get("rm_new") is None:
        bm.faces.layers.int.new("rm_new")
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
        "cap_face_indices": [],
        "cap_uv_layer": uv_name,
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
    for f in caps:
        f.normal_update()
        if f.normal.dot(out_l) < 0.0:
            f.normal_flip()
    report["caps"] = _map_caps(bm, mw, caps, Vector((1.0, 0.0, 0.0)), Vector((0.0, 1.0, 0.0)), uv_name, rect,
                               tex_res, target_td, cap_material_index)
    bm.normal_update()
    bm.faces.index_update()
    report["cap_face_indices"] = sorted(f.index for f in caps)
    report["cap_faces_created"] = len(caps)
    report["cap_area_scene"] = sum(c["area"] for c in report["caps"])
    report["remaining_boundary_edges"] = sum(1 for e in bm.edges if e.is_boundary)
    report["uv_layers_left_at_zero"] = [l.name for l in me.uv_layers if l.name != uv_name]
    bm.to_mesh(me)
    bm.free()
    me.update()
    return report
```

## 12. Handoff audit: what the result still shares with the donor

A remodel changes how a kit part fits, not what it is. Whether the art survived is judged by looking: donor and result side by side at the same camera, every joint from both sides, and around every joint a look straight through the part along its depth (an orthographic view against a bright backdrop, or rays on a 1 mm grid a few centimetres either side of the joint) compared with the donor's own joints. A thin clear strip the donor does not have is a crack the fit opened. No helper here measures what is inside a part: the vendor's openings, their number in a bay, and their sizes are the vendor's design, and a count of them cannot tell a kept bay from a filled one.

What a script can measure is what the result still shares with the donor's data, and `audit_donor_lineage` does that. It reads the `rm_new` face tag, which every helper that makes faces sets (cut caps, base caps, plain shafts, impost blocks; `mark_new_faces` for faces made any other way): the tag is the record of which faces are new.

- **Checked.** Every donor UV layer is still there by name. No material the donor lacks. No NaN UVs. Donor surface (untagged faces): where a face carries a primary UV triangle that occurs on the donor, its texel density is the donor's; no more of the surface is without UV area, or outside the donor's own density range, than on the donor; each secondary layer still has UV area on about as much of the surface. New surface (tagged faces): has UV area, is at the donor's density, and sits on the donor's plain value on each secondary layer where the vendor is consistent about it.
- **Not seen.** Texel density is measured by area. A face reshaped at the same area (stretched one way and squashed the other, or a sliver carrying a square's UVs) passes, and so does a face whose UV corners were swapped. Where detail landed on a secondary layer is not compared, only how much of the surface has area there.
- **Listed, not judged** (`uv_triplets`). How much of the untagged surface carries a donor UV triangle exactly, how much is a cut piece of one, how much is neither, and the most repeated triangles. Vendor atlases reuse islands and repeated bays share triangles, so this cannot say which donor piece a face came from, whether a piece was kept or dropped, or tell a repeated bay from filler built out of donor patches. Read it for surprises, then look.

List what was done to each part in the handoff: bays added or removed, shells dropped and why, cuts, rakes with their slopes, new faces. That list and the side-by-side views are what a reviewer checks the art against.

```python
def _strip_mat_suffix(name):
    return re.sub(r"\.\d{3}$", "", name) if name else None


def audit_donor_lineage(res_obj, donor_objs, uv_layer=None, secondary_uv_layers=None, lightmap_layer=None,
                        plain_values=None, max_td_drift=0.08, uv_decimals=4):
    """What the result still shares with the donor: UV layers, materials, texel density, the other
    UV channels, and whether the faces tagged `rm_new` are plain donor surface. See the text above
    for what is checked and what is only listed. It does not certify preserved art.

    uv_layer            the primary shader UV layer. Default: the donor's FIRST UV layer, never
                        Blender's active layer.
    secondary_uv_layers the shader's other UV layers, by name, from the Unreal donor contract. Default:
                        every donor layer except the primary and the lightmap that has UV area on at
                        least 5 % of the donor's surface.
    lightmap_layer      name of the lightmap layer (repacked, so not compared). Default: a layer whose
                        name contains "light".
    plain_values        sample_donor_flat_cap_uv_rect(...)["plain_values"]. When given, faces tagged new
                        must carry the donor's plain value on each secondary layer where the vendor is
                        consistent about it (share >= 0.9).
    Run it on the working copy, where the `rm_new` tag still is. On a mesh read back from an FBX
    there is no tag: every face is then measured as donor surface and the new-face checks do not run
    (`new_faces.tagged` is 0)."""
    if res_obj is None or res_obj.type != 'MESH':
        raise TypeError("res_obj must be a mesh object")
    donors = [donor_objs] if isinstance(donor_objs, bpy.types.Object) else [o for o in donor_objs if o is not None]
    if not donors:
        raise RuntimeError("no donor mesh supplied from COL_Reference")
    for d in donors:
        if d.type != 'MESH' or not d.data.polygons or not d.data.uv_layers:
            raise RuntimeError(f"donor '{d.name}' is not a mesh with UVs")
    res_me = res_obj.data
    primary = uv_layer or donors[0].data.uv_layers[0].name
    donor_layers = []
    for d in donors:
        if primary not in d.data.uv_layers:
            raise RuntimeError(f"donor '{d.name}': missing primary UV layer '{primary}'")
        donor_layers += [l.name for l in d.data.uv_layers if l.name not in donor_layers]
    if primary not in res_me.uv_layers:
        raise RuntimeError(f"{res_obj.name}: missing primary UV layer '{primary}'")
    if lightmap_layer is None:
        lightmap_layer = next((n for n in donor_layers if "light" in n.lower()), None)
    others = [n for n in donor_layers if n not in (primary, lightmap_layer)]
    sc = getattr(bpy.context, "scene", None)
    unit = float(sc.unit_settings.scale_length) if sc and sc.unit_settings.scale_length > 0 else 1.0
    min_real = 1.0e-6 / (unit * unit)                    # 1 mm^2 in scene units

    def key_of(mat, uvs):
        return (mat, tuple(sorted((round(u, uv_decimals), round(v, uv_decimals)) for u, v in uvs)))

    def triangles(obj, layers):
        """(material, world area, primary uvs, {layer: uvs}, polygon index) per triangle of real size."""
        me = obj.data
        mw = obj.matrix_world
        mats = [_strip_mat_suffix(m.name) if m else None for m in me.materials]
        verts = [mw @ v.co for v in me.vertices]
        uv = me.uv_layers[primary].data
        sec = {n: me.uv_layers[n].data for n in layers if n in me.uv_layers}
        me.calc_loop_triangles()
        for lt in me.loop_triangles:
            wa = _poly_area([verts[i] for i in lt.vertices])
            if wa <= min_real:
                continue
            mi = me.polygons[lt.polygon_index].material_index
            yield (mats[mi] if mi < len(mats) else None, wa, [tuple(uv[i].uv) for i in lt.loops],
                   {n: [tuple(s[i].uv) for i in lt.loops] for n, s in sec.items()}, lt.polygon_index)

    # ---- the donor
    d_area = d_flat = 0.0
    d_tds, d_keys, d_alt, grid, d_mats = [], {}, set(), {}, set()
    d_sec = {n: 0.0 for n in others}
    for d in donors:
        for mat, wa, uvs, sec, _ in triangles(d, others):
            d_mats.add(mat)
            d_area += wa
            for n, s in sec.items():
                if _uv_area(s) > 1e-12:
                    d_sec[n] += wa
            ua = _uv_area(uvs)
            if ua <= 1e-12:
                d_flat += wa
                continue
            td = math.sqrt(ua / wa)
            d_tds.append((td, wa))
            row = d_keys.setdefault(key_of(mat, uvs), [0.0, []])
            row[0] += wa
            if len(row[1]) < 16:
                row[1].append(td)
            b = _bbox2(uvs)
            for ix in range(int(math.floor(b[0] * 16)), int(math.floor(b[2] * 16)) + 1):
                for iy in range(int(math.floor(b[1] * 16)), int(math.floor(b[3] * 16)) + 1):
                    grid.setdefault((mat, ix, iy), []).append((uvs, ua, td))
        me = d.data                                        # both diagonals of every quad, so a
        mats = [_strip_mat_suffix(m.name) if m else None for m in me.materials]   # re-triangulated copy still matches
        uvl = me.uv_layers[primary].data
        for p in me.polygons:
            if len(p.loop_indices) == 4:
                c = [tuple(uvl[li].uv) for li in p.loop_indices]
                m_ = mats[p.material_index] if p.material_index < len(mats) else None
                d_alt.update(key_of(m_, [c[i], c[j], c[k]]) for i, j, k in ((0, 1, 2), (0, 2, 3), (0, 1, 3), (1, 2, 3)))
    if not d_tds:
        raise RuntimeError(f"the donor has no faces with UV area on '{primary}'")
    d_med = _weighted_median(d_tds)
    ordered = sorted(t for t, _ in d_tds)
    td_lo, td_hi = 0.4 * ordered[int(0.02 * (len(ordered) - 1))], 2.5 * ordered[int(0.98 * (len(ordered) - 1))]
    d_out = sum(w for t, w in d_tds if t < td_lo or t > td_hi)
    tracked = list(secondary_uv_layers) if secondary_uv_layers is not None else \
        [n for n in others if d_sec[n] >= 0.05 * d_area]
    tracked = [n for n in tracked if n != primary]

    def off_plain(sec):
        if not plain_values:
            return []
        bad = []
        for n, s in sec.items():
            pv = plain_values.get(n)
            if pv and pv.get("share", 0.0) >= 0.9 and any(abs(u - pv["value"][0]) > 2e-3 or abs(v - pv["value"][1]) > 2e-3
                                                           for u, v in s):
                bad.append(n)
        return bad

    # ---- the result
    new = np.zeros(len(res_me.polygons), dtype=np.int32)
    if "rm_new" in res_me.attributes:
        res_me.attributes["rm_new"].data.foreach_get("value", new)
    r_area = r_flat = r_out = exact = cut = other = n_area = 0.0
    r_sec = {n: 0.0 for n in tracked}
    drifts, other_tds, new_tds, used = [], [], [], {}
    nan = n_flat = n_tris = 0
    n_off = {n: 0 for n in tracked}
    other_off = {n: 0 for n in tracked}
    r_mats = set()
    for mat, wa, uvs, sec, pi in triangles(res_obj, tracked):
        r_mats.add(mat)
        if any(not math.isfinite(x) for pts in [uvs] + list(sec.values()) for pt in pts for x in pt):
            nan += 1
            continue
        ua = _uv_area(uvs)
        td = math.sqrt(ua / wa) if ua > 1e-12 else None
        if new[pi]:
            n_tris += 1
            n_area += wa
            if td is None:
                n_flat += 1
            else:
                new_tds.append((td, wa))
            for n in off_plain(sec):
                n_off[n] += 1
            continue
        r_area += wa
        for n, s in sec.items():
            if _uv_area(s) > 1e-12:
                r_sec[n] += wa
        if td is None:
            r_flat += wa
            continue
        if td < td_lo or td > td_hi:
            r_out += wa
        k = key_of(mat, uvs)
        if k in d_keys:
            exact += wa
            used[k] = used.get(k, 0.0) + wa
            drifts.append((min(abs(td / t - 1.0) for t in d_keys[k][1]), wa))
        elif k in d_alt:
            exact += wa
        else:
            cu, cv = sum(u for u, _ in uvs) / 3.0, sum(v for _, v in uvs) / 3.0
            for duv, dua, dtd in grid.get((mat, int(math.floor(cu * 16)), int(math.floor(cv * 16))), ()):
                if ua > dua * 1.05:
                    continue
                edge = [_bary_in_tri(q, *duv) for q in uvs]
                if any(e is None for e in edge) or min(edge) > 2e-3:
                    continue                             # outside, or wholly interior to the donor triangle
                if abs(td / dtd - 1.0) <= 0.15:
                    cut += wa
                    break
            else:
                other += wa
                other_tds.append((td, wa))
                for n in off_plain(sec):
                    other_off[n] += 1

    # ---- what failed
    res_layers = {l.name for l in res_me.uv_layers}
    missing = sorted(set(donor_layers) - res_layers)
    strange = sorted((m for m in r_mats if m is None or m not in d_mats), key=str)
    total = r_area + n_area
    drift = _weighted_median(drifts)
    other_ratio = (_weighted_median(other_tds) / d_med) if other_tds else None
    new_ratio = (_weighted_median(new_tds) / d_med) if new_tds else None
    share = lambda a, b: a / b if b > 0.0 else 0.0
    sec_rows = {n: {"donor_share": round(share(d_sec.get(n, 0.0), d_area), 4), "result_share": round(share(r_sec[n], r_area), 4)}
                for n in tracked}
    failures = []
    if total <= 0.0:
        failures.append("empty result")
    if missing:
        failures.append(f"a donor UV layer is missing: {missing}")
    if strange:
        failures.append(f"a material the donor does not have: {strange}")
    if nan:
        failures.append("NaN UVs")
    if drift is not None and drift > max_td_drift:
        failures.append("texel density drifted on faces that carry donor UV triangles")
    if share(r_flat, r_area) > share(d_flat, d_area) + 0.005:
        failures.append("more surface with no primary UV area than on the donor")
    if share(r_out, r_area) > share(d_out, d_area) + 0.02:
        failures.append("more stretched or squashed surface than on the donor")
    for n, row in sec_rows.items():
        if n not in res_layers or r_area <= 0.0:
            continue                                     # missing is reported above; a part that is all new has none to lose
        if row["donor_share"] >= 0.05 and row["result_share"] < 0.5 * row["donor_share"]:
            failures.append(f"UV layer '{n}' lost its area on most of the surface that used it")
    if other_ratio is not None and share(other, r_area) >= 0.01 and abs(other_ratio - 1.0) > 0.15:
        failures.append("surface with no donor UV triangle is not at the donor's texel density: stretched, or new "
                        "faces that were not tagged")
    if n_flat:
        failures.append("new faces with no primary UV area")
    if new_ratio is not None and abs(new_ratio - 1.0) > 0.15:
        failures.append("new faces are not at the donor's texel density")
    if any(n_off.values()):
        failures.append("new faces off the donor's plain value on a secondary UV layer")
    most = sorted(((used[k] / d_keys[k][0], d_keys[k][0], k[0]) for k in used), key=lambda row: -row[0])[:5]
    return {
        "object": res_obj.name, "donors": [d.name for d in donors], "uv_layer": primary,
        "passed": not failures, "failures": failures,
        "area_times_donor": round(share(total, d_area), 3),
        "donor_surface": {"area_share": round(share(r_area, total), 4),
                          "median_td_drift_on_donor_triangles": round(drift, 5) if drift is not None else None,
                          "no_uv_area_share": [round(share(r_flat, r_area), 4), round(share(d_flat, d_area), 4)],
                          "outside_donor_td_range_share": [round(share(r_out, r_area), 4), round(share(d_out, d_area), 4)]},
        "secondary_uv_layers": sec_rows, "lightmap_layer": lightmap_layer,
        "missing_uv_layers": missing, "unmatched_materials": strange, "nan_uv_triangles": nan,
        "new_faces": {"tagged": n_tris, "area_share": round(share(n_area, total), 4),
                      "td_vs_donor_median": round(new_ratio, 4) if new_ratio is not None else None,
                      "no_uv_area": n_flat, "off_plain_value": n_off},
        "uv_triplets": {
            "note": "listed, not judged: shared and repeated UV triangles cannot say which donor piece a face came from",
            "exact_share": round(share(exact, r_area), 4), "cut_piece_share": round(share(cut, r_area), 4),
            "no_donor_triangle_share": round(share(other, r_area), 4),
            "no_donor_triangle_td_vs_donor_median": round(other_ratio, 4) if other_ratio is not None else None,
            "no_donor_triangle_off_plain_value": other_off,
            "most_repeated": [{"times": round(t, 1), "donor_area": round(a, 2), "material": m} for t, a, m in most]},
        "thresholds": {"max_td_drift": max_td_drift, "min_real_area_scene": min_real},
    }
```

Read the report, not only `passed`: `failures` says why, `new_faces.tagged` says whether the new-face checks ran at all, and `uv_triplets` is for the reviewer.

## Real-donor audit notes

- **Lengthened plain members:** a face re-mapped with `apply_affine` no longer carries a donor UV triangle. The audit lists it under `uv_triplets.no_donor_triangle_share` and holds it to the donor's density (measured on a concrete cheek lengthened 2.03 times: 0.9998 of the donor's). The same wall stretched with its UVs left alone fails on drift.
- **Mirrored units:** a mirror flips the winding of each face's UV triangle. That is expected on a mirrored unit and is not a defect.
- **Slits the donor has:** `SM_balcony_diagonal` has a 0.3 x 29 cm slit at its top pier's inner face (recorded in the first remodel's summary). A remodel carries it once per module: compare thin clear strips with the donor before calling one a crack.
- **Plumb:** classify edge tilt as vertical (<= 0.1 deg), near (0.1-1 deg) or taper (1-5 deg) with `atan2(hypot(dx, dy), dz)`, not `acos(dz / length)`: `mathutils` is float32 and `acos` near 1 reads up to 0.01 deg on exactly vertical edges. Compare counts with the donor. Sculpted donors have intentional tapers.
- **Unreal FBX donors:**
  - Unreal's v is flipped against Blender's; the importer and exporter handle it, so don't flip UVs by hand.
  - `ERROR: not enough data in this FBX layer` on import of the Catacomb parts came from short normal layers on their `UCX_` hulls. On another file, find out which layer before dismissing it.
  - A corner byte colour attribute that is all zeros is stored data: carry it. What new faces should hold there depends on the material: take the donor's plain faces' value (`plain_colors`, section 6).
  - The source model of a Nanite mesh can carry fewer UV channels than its render mesh (measured: one channel against three). Use the export the Unreal donor contract says carries every channel.
- **Classify by measurement.** Pick a band by its longest run-axis extent, not its vertex count (a 16-vertex base was mistaken for the band). On the Catacomb rails uprights clustered by centre within about 12 cm; measure the spacing on another kit.
- **Sculpted walking surfaces** (rounded nosings, joints) can fail a 0.1 cm flatness check taken 0.2 cm inside the tread ends. Measure at several insets (0.2 / 2 / 4 cm and mid-tread) and report each.
- **Export.** Run `restore_normals`, then export with `mesh_smooth_type='OFF'` (normals only). To confirm the normals survived, read the FBX back and run `compare_corner_normals(working, read_back)`: it pairs corners by position and gives the largest angle between them. The share of corners that differ from their flat face normal only shows that custom normals exist, not that they are the right ones.

## What these helpers were run on, and what that does not show

Blender 5.2.2 LTS, headless, `--factory-startup`, 30 Nov 2026. Every public helper in this file was loaded by exec'ing its code blocks and run on vendor meshes exported from Unreal, and on small built controls where the right answer is known in advance:

- a carved stone kit on a baked atlas with a trim-sheet detail channel: the Catacomb balustrades `SM_Balcony_a` and `SM_balcony_diagonal`, and the exported parts of three earlier remodels of them;
- a kit with no posts, with bar and pipe rails on tiling materials and 45 degree flights: `BrutalistLevelKit`;
- controls that must pass and controls that must fail, for the checks that return a verdict: a housed rail and post against the same pair with daylight, a rail past the axis, a rail offset sideways, a recessed or missing receiving face, a neck where the rail enters, a cap too low and too high; a rail with a piece missing; a block floating above its support; a donor repeated, a UV layer wiped, a secondary layer collapsed;
- recipes 1-4 also on a built bay (coping, plinth, three uprights, two UV layers, float and byte colours, an empty slot).

The scripts and their results are kept with the TCStairHost project's evidence, under `Saved/Evidence/StairModes_2026-11-29/fable_review_fixes`.

What that does not show:

- Nothing here was imported into Unreal or looked at in a Lit view. Fit is accepted by Unreal's kit preview; texture and shading by looking at the part in the engine beside the vendor's.
- `newel_fit_report` samples heights 0.25 apart and one direction per rail. `verify_rail_profile_continuity` sees the lines it is given. `verify_column_soffit_bearing` sees the bearing area from above and below. `audit_donor_lineage` compares shares and medians. Each can pass a part that is wrong somewhere it does not look.
- Runs are along world X. Recipes 1-4 were run on unrotated objects only.
- `revolve_wedge_to_post` was run on the Catacomb end pier only. The seam between tiles of a plain shaft is plain surface repeated, and has to be judged in the engine.
- Figures quoted in this file are what was measured on the named mesh. They are not properties of vendor kits in general.

## Blender API gotchas hit here

| Gotcha | Fix |
|--------|-----|
| `bm.edges[i]` raises `outdated internal index table` | `bm.edges.ensure_lookup_table()` before indexing |
| `use_auto_smooth` / `calc_normals_split()` removed (4.1+) | normals are automatic; read `me.corner_normals`, write `normals_split_custom_set` |
| `mesh.vertex_colors` legacy | use `me.color_attributes` / `bm.loops.layers.float_color` and `.color` |
| `--python` script errors still exit 0 | put `--python-exit-code 1` **before** `--python script.py` (verified on 5.2.2: placed after, a failing script still exits 0) |
