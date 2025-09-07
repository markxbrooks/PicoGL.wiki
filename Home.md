# 🦚 PicoGL Wiki

Welcome to the **PicoGL** project wiki!  
PicoGL is a lightweight, Pythonic wrapper around Modern (and some Legacy) OpenGL — designed to make GPU programming **simple, readable, and fun** without sacrificing low-level control.

![PicoGL Mascot](https://raw.githubusercontent.com/markxbrooks/PicoGL/refs/heads/main/PicoGL_Mascot_320.png)
*Peacock + goggles… geddit?*

---

## 📚 Quick Links
- [Getting Started](Getting-Started)
- [API Reference](https://markxbrooks.github.io/PicoGL/autoapi/index.html)
- [Examples Gallery](Examples)
- [Legacy Profile Notes](Legacy-Mode)
- [FAQ](FAQ)

---

## ✨ About PicoGL
PicoGL offers:
- **Modern OpenGL focus** – shader-based pipelines, VAOs, VBOs.
- **Pythonic design** – less boilerplate, clear abstractions.
- **Low-level access preserved** – call raw GL functions whenever needed.
- **Automatic resource cleanup** – manage buffers, shaders, and textures safely.
- **Cross-platform** – works anywhere Python + OpenGL run.

Use it for:
- Interactive visualisation
- Scientific simulation
- Game prototypes
- Teaching GPU programming

---

## 🚀 Installation
```bash
git clone https://github.com/markxbrooks/PicoGL.git
cd PicoGL
pip install .
```
For live editing during development:
```bash
pip install -e .
```

A PyPI release is planned.

---

## 📖 Documentation
Choose the format that fits your workflow:
- **HTML (Online):** [https://markxbrooks.github.io/PicoGL/](https://markxbrooks.github.io/PicoGL/)
- **PDF (Offline):** [picogl.pdf](https://github.com/markxbrooks/PicoGL/blob/main/doc/_build/latex/picogl.pdf)
- **Local Source:** browse the `docs/` directory inside the repo

---

## 🖥 Examples at a Glance

### 1. Minimal Cube
```python
from pathlib import Path
from examples.data.cube_data import g_vertex_buffer_data, g_color_buffer_data
from picogl.renderer import MeshData
from picogl.ui.backend.glut.window.object import RenderWindow

GLSL_DIR = Path(__file__).parent / "glsl" / "cube"

def main():
    mesh = MeshData.from_raw(vertices=g_vertex_buffer_data, colors=g_color_buffer_data)
    window = RenderWindow(width=800, height=600, title="Cube", data=mesh, glsl_dir=GLSL_DIR)
    window.initialize()
    window.run()

if __name__ == "__main__":
    main()
```
![Cube](https://raw.githubusercontent.com/markxbrooks/PicoGL/refs/heads/main/cube.png)

---

### 2. Textured Cube
```python
from pathlib import Path
from examples import g_vertex_buffer_data, g_uv_buffer_data
from picogl.renderer import MeshData
from picogl.ui.backend.glut.window.texture import TextureWindow

BASE_DIR = Path(__file__).resolve().parent
GLSL_DIR = BASE_DIR / "glsl" / "texture"

def main():
    data = MeshData.from_raw(vertices=g_vertex_buffer_data, uvs=g_uv_buffer_data)
    window = TextureWindow(width=800, height=600, title="Texture Demo",
                           data=data, base_dir=BASE_DIR, glsl_dir=GLSL_DIR)
    window.initialize()
    window.run()

if __name__ == "__main__":
    main()
```
![Texture](https://raw.githubusercontent.com/markxbrooks/PicoGL/refs/heads/main/texture.PNG)

---

### 3. Newell Teapot
```python
from pathlib import Path
from picogl.renderer import MeshData
from picogl.ui.backend.glut.window.object import RenderWindow
from picogl.utils.loader.object import ObjectLoader

GLSL_DIR = Path(__file__).parent / "glsl" / "teapot"

def main():
    obj = ObjectLoader("data/teapot.obj").to_array_style()
    mesh = MeshData.from_raw(vertices=obj.vertices, normals=obj.normals,
                             colors=[[1, 0, 0]] * (len(obj.vertices)//3))
    window = RenderWindow(width=800, height=600, title="Teapot",
                          glsl_dir=GLSL_DIR, data=mesh)
    window.initialize()
    window.run()

if __name__ == "__main__":
    main()
```
![Teapot](https://raw.githubusercontent.com/markxbrooks/PicoGL/refs/heads/main/newell_teapot.PNG)

---

## 🧩 Legacy Mode (Mac & Beyond)
macOS deprecates core OpenGL shaders. PicoGL includes **LegacyGLMesh** and **Vertex Buffer Groups** so you can still build respectable applications without modern shader stages. See the [Legacy-Mode](Legacy-Mode) page for tips.

---

## 🔗 Next Steps
- Check out the [Getting-Started](Getting-Started) guide.
- Browse the [Examples](Examples) for ready-to-run demos.
- Dive into the [API Reference](API-Reference) for class-by-class details.

