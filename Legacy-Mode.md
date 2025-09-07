# PicoGL Legacy Mode

PicoGL provides an optional **Legacy Mode** for situations where modern shader-based OpenGL is unavailable or overkill. This is particularly useful on macOS (where the modern profile is deprecated) or for rapid prototyping without writing GLSL shaders.

---

## 💡 What is Legacy Mode?

Legacy Mode wraps core features from the **fixed-function pipeline** and **Vertex Array Object** style rendering. It allows you to:

* Quickly draw simple geometry (triangles, cubes, quads) without writing shaders.
* Use colors, textures, and transformations in a familiar OpenGL 1.x/2.x way.
* Seamlessly mix with Modern Mode when you’re ready for shader-driven rendering.

Legacy Mode isn’t a full replacement for modern OpenGL — it’s a convenience layer for:

* Educational demos
* Quick data visualization
* Environments where modern GL contexts are limited or unavailable

---

## 🔧 Enabling Legacy Mode

Legacy Mode enabled when you use the Renderer classes generall **`LegacyRenderer`** or **`LegacyGLRenderer`** or ** `LegacyQtObjectRenderer` classes instead of the modern equivalents.

```python
from picogl.renderer import MeshData
from picogl.legacy import LegacyGLMesh

# Build mesh data (vertices, colors, etc.)
mesh_data = MeshData.from_raw(
    vertices=[
        [-1.0, -1.0, 0.0],
        [ 1.0, -1.0, 0.0],
        [ 0.0,  1.0, 0.0]
    ],
    colors=[
        [1.0, 0.0, 0.0],
        [0.0, 1.0, 0.0],
        [0.0, 0.0, 1.0]
    ]
)

# Upload data into a legacy-friendly mesh
legacy_mesh = LegacyGLMesh.from_mesh_data(mesh=mesh_data)
legacy_mesh.upload()
```

---

## 🚀 Drawing with Legacy Mode

Rendering becomes as simple as:

```python
if legacy_mesh is not None:
    legacy_mesh.draw()
```

No shaders, no uniforms — just direct drawing.

---

## 📄 Example: Legacy Cube

```python
from picogl.renderer import MeshData
from picogl.legacy import LegacyGLMesh

class LegacyCubeRenderer:
    def __init__(self, vertices, colors, indices):
        self.vertices = vertices
        self.colors = colors
        self.indices = indices
        self.gl_mesh_data = None
        self._initialized = False

    def initialize(self):
        if self._initialized:
            return
        mesh_data = MeshData.from_raw(
            vertices=self.vertices,
            colors=self.colors,
            indices=self.indices
        )
        self.gl_mesh_data = LegacyGLMesh.from_mesh_data(mesh=mesh_data)
        self.gl_mesh_data.upload()
        self._initialized = True

    def draw(self):
        if self.gl_mesh_data:
            self.gl_mesh_data.draw()
```

![Legacy Cube](rotating_cube.gif)

---

## ⚙️ Migrating Legacy to Modern

Legacy Mode meshes can be easily migrated to shader-based pipelines. Use it for testing and development (e.g. on a Mac), then graduate geometry to modern rendering as you add GLSL shaders.

```python
# Pseudocode for mixed-mode rendering:
modern_renderer.render()
legacy_mesh.draw()
```

---

## 📝 Notes & Caveats

* Legacy Mode bypasses shader customization; advanced lighting, PBR, and post-processing require Modern Mode.
* Performance is generally lower than VAO + shader pipelines for complex scenes.
* Not guaranteed to be supported on all future platforms; use for prototyping or legacy contexts.

---

## ✅ When to Use Legacy Mode

* Teaching OpenGL concepts step-by-step.
* Rapidly sketching geometry without a shader boilerplate.
* Debugging vertex data before investing in full shader pipelines.
* Working on macOS or older hardware where the modern core profile is unreliable.

---

Legacy Mode is **optional** and designed to help you get pixels on screen quickly. For production-quality rendering, we recommend Modern Mode.

Return to **[[PicoGL Home](https://github.com/markxbrooks/PicoGL/wiki/Home)](Home)** | Explore **[[Modern Mode](https://github.com/markxbrooks/PicoGL/wiki/Modern-Mode)](Modern-Mode)**