<!--
Copyright (c) 2026 Jurjen Stellingwerff
SPDX-License-Identifier: LGPL-3.0-or-later
-->

# glb — glTF 2.0 binary (.glb) reader and writer for loft

```sh
loft install glb
```

Exports a `Mesh` or `Scene` (from `mesh3d`) as a GLB 2.0 file
readable by Blender, three.js, gltf-validator, and any other
glTF 2.0 consumer — and reads a `.glb` file back into the same types,
whether this package or a modelling tool wrote it.

## Surface

- `save_glb(m: mesh3d::Mesh, path: text)` — write a single mesh as a
  GLB scene with one node + one mesh.
- `save_scene_glb(sc: mesh3d::Scene, path: text)` — write a full
  scene (multiple meshes, materials, node transforms, lights) as a
  GLB.  A scene's cameras are not written.
- `load_scene_glb(path: text, max_vertices = 4194304) -> GlbScene` — read a
  GLB into a `Scene`: its meshes, its materials, and one node for each
  primitive a node of the file draws, at that node's world transform.
  Primitives made of the same data are one mesh, whichever materials draw it.  `why` is `""` when
  the file was read; otherwise it names the first fault, and the scene
  is empty.
- `load_glb(path: text, max_vertices = 4194304) -> GlbMesh` — the same file baked into one
  `Mesh`: every drawn primitive at its world transform, for a model a
  program draws whole.
- `load_rig_glb(path: text, max_vertices = 4194304) -> GlbRig` — a skinned figure, its node
  tree kept: each node's own transform, each skin's joints and inverse
  bind matrices, and each vertex's four joints and weights.
- `pose_glb(rig, turns: vector<GlbTurn>, max_vertices = 4194304) -> GlbMesh` — the figure with
  its joints turned, as one `Mesh` like `load_glb`'s.  A `GlbTurn` names
  a joint, an axis in the scene's axes and degrees, turned by the
  right-hand rule about the joint's place in the pose; the joints under
  it turn with it.  No turns is the pose the file stands in.
- `joint_glb(rig, turns, joint: text) -> GlbPlace` — where a joint
  stands in that pose, to place the figure by it (hips on a seat).

Output format: glTF 2.0 binary spec, JSON chunk + BIN chunk, float32
positions + normals + UVs, indexed triangles, pbrMetallicRoughness
materials, and directional / point / spot lights through the
`KHR_lights_punctual` extension (a spot light with the extension's default
cone, as `mesh3d`'s `Light` carries none).

Input: the same container, with positions and normals as float32 and
texture coordinates as float32 or normalized u8 / u16; indices as u8,
u16 or u32; triangles, strips and fans; node matrices or
translation · rotation · scale, through any depth of children; skins,
with joints as u8 or u16 and weights as float32 or normalized u8 / u16,
through `load_rig_glb`.  A primitive without normals gets flat ones.
Left out: points and lines, animations (a pose is the turns a program
gives), morph targets, textures, vertex colours, cameras and lights.  Refused, with
`why` set: an external buffer (a `uri`), a sparse accessor, and any
accessor, view or index that reaches past what holds it.  Both stay in
glTF's axes, +y up.

**How much a reader keeps** is its last argument, `max_vertices`.  A file that
needs more is not read: the answer is empty and `why` names the need, the
limit and the argument.  Give a higher one for a large model of your own
(`load_scene_glb(path, max_vertices: 20000000)`), a lower one for files you do
not know.  Counted are the vertices kept — a shared mesh once in a scene, once
for each place it is drawn in `load_glb` and `pose_glb` — half of each
triangle where a mesh has more than two to a vertex, and a scene's nodes.

A guide: [docs/01-getting-started.loft](docs/01-getting-started.loft).

## The contracts a signature does not carry

The two writers return **nothing** — `save_glb(mesh, path)` and `save_scene_glb(scene, path)` are
statements, with no success value, no error and no null.  The only evidence a save happened is
the file, and the writer will happily produce a well-formed GLB container around a glTF no reader
will accept.  The two readers answer a value even for a file they cannot read: the fault is in
`why`.  Each row links to a test that runs in CI.

| contract | worked example |
|---|---|
| **The save answers nothing,** so the file is the only evidence: check it exists, is non-empty, and carries the `glTF` magic whose total-length field matches the real size.  A save truncates first, so writing one path twice replaces rather than appends. | [`@GLB-001`](tests/worked-examples.loft) |
| **`save_glb` writes one mesh and nothing else** — no material, no node transform, no camera, no light.  `save_scene_glb` is the door that carries them.  (Node transforms are compared to the identity by *exact* float equality, so a full-turn rotation still emits a `matrix`.) | [`@GLB-002`](tests/worked-examples.loft) |
| **A triangle index is copied into the file unchecked.**  The same out-of-range index that `mesh3d`'s `mesh_to_floats` silently skips is written verbatim here, so one defect fails two ways: a sheared GL buffer, or a structurally perfect GLB whose index 5 stands against an accessor declaring 3 vertices. | [`@GLB-003`](tests/worked-examples.loft) |
| **An empty mesh writes a valid container around an invalid glTF** — right magic, right chunk headers, matching total length, and accessors declaring `"count":0`, which glTF 2.0 forbids.  Validate before saving; nothing downstream will. | [`@GLB-004`](tests/worked-examples.loft) |
| **A read answers even when it fails:** check `why` before the scene.  A missing file, a cut-off file and an index past its vertices all answer an empty scene with `why` naming the path and the first fault; nothing is half-read.  A scene's node carries its WORLD transform, so the file's tree is gone and an instanced mesh has one node for each place it stands. | [`@GLB-010`](tests/worked-examples.loft) |
| **A mesh several nodes draw is ONE mesh:** changing it changes it everywhere it is drawn.  Add a copy to the scene and point the node at that to change one of them. | [`@GLB-013`](tests/worked-examples.loft) |
| **`load_glb` bakes in glTF's axes:** +y is up, so a program with +z up turns the mesh itself.  Baking a mirrored node swaps each triangle's corners, so the faces still point out. | [`@GLB-011`](tests/worked-examples.loft) |
| **A pose is turns about the joints, in the scene's axes, made from the root down:** an axis is a direction of the scene (glTF's, +y up, the figure facing +z), not of the joint, so "about +x" bends a knee the same way whatever the hip did; two turns of one joint are made in the order given.  A misspelt joint answers no figure and a `why`, never the figure unposed. | [`@GLB-012`](tests/worked-examples.loft) |

## Dependencies

- [`mesh3d`](https://github.com/loft-lang/loft-libs-assets/tree/main/mesh3d)
  — `Vertex` / `Mesh` / `Scene` / `Mat4` / `Vec3` types this package
  writes and reads.

The reader's tests run on three Khronos sample models, kept with their
licences in [tests/data/](tests/data/README.md).

## Headless usable

Pure-loft package — no native code, no OpenGL, no GPU.  Useful
for:

- Asset-processing pipelines (validate / convert / repack glb
  files without instantiating a renderer)
- Server-side mesh generation (multiplayer levels authored
  procedurally and shipped to clients)
- lavition's editor asset pipeline (import / inspect / export glb
  without holding a viewport open)

## Provenance

A standalone package, so a consumer that writes or reads `.glb` files does not need
`graphics`' OpenGL stack — see
[LAVITION.md](https://github.com/loft-lang/loft/blob/main/doc/claude/LAVITION.md).
