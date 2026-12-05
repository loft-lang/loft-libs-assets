# Sample models the reader is tested on

Three binary glTF files from the Khronos glTF sample models
(<https://github.com/KhronosGroup/glTF-Sample-Assets>), copied unchanged.  They are not
covered by this package's licence; each keeps its own.

| File | What it checks | Author | Licence |
|---|---|---|---|
| `Box.glb` | a node with a matrix over a child drawing one mesh; a named material; normals and positions sharing one strided buffer view | Cesium | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `BoxVertexColors.glb` | a mesh with no material (glTF's default), vertex colours the reader leaves out | Marco Hutter | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| `RiggedFigure.glb` | a low-detail human figure with a skin: read in its bind pose by `load_glb`, posed by its joints through `load_rig_glb` | Cesium | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

SHA-256:

```
ed52f7192b8311d700ac0ce80644e3852cd01537e4d62241b9acba023da3d54e  Box.glb
9c48227f33b0ba2fbcf23b98ebf60d1c8ae0c6e6c5281e0aa3cc58affee10382  BoxVertexColors.glb
d6be85417d3e256861ee733eea6916093a7af7c79c16366181fd8abcaeb38cf5  RiggedFigure.glb
```
