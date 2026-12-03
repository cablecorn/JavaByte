# JavaByte

A 3D game engine built entirely in Java using **LWJGL 3** (OpenGL, GLFW) with hand-written vector and matrix math. It loads 3D models with multiple textures, renders them with GLSL shaders, and has first-person and third-person cameras. It was built by a three-person team as a semester project, and it is meant to be reused for other game ideas.

**Status:** Completed November 2026.

## Features

- [x] Window creation and OpenGL context setup (GLFW), with resizing and a fullscreen toggle
- [x] Input handling (keyboard, mouse buttons, mouse position, and scroll)
- [x] GLSL shader pipeline (load, compile, link, and set uniforms)
- [x] Hand-written Vector2f, Vector3f, and Matrix4f (transform, view, and projection)
- [x] Texture loading and mapping
- [x] 3D model loading with Assimp (glTF), with multiple meshes and a separate texture for each material
- [x] Blending, so glass and other see-through meshes draw correctly
- [x] First-person and third-person cameras
- [x] GameObject class for position, rotation, scale, and meshes
- [x] Demo: Squirrel Collecting Acorns (a mini-game built on the engine)

## Tech Stack

| Purpose | Library |
|---|---|
| Windowing / Input | [LWJGL 3](https://www.lwjgl.org/) 3.4.3 (GLFW) |
| Rendering | LWJGL 3 (OpenGL) |
| Model loading | LWJGL 3 (Assimp) |
| Texture loading | Slick-Util (`TextureLoader`) |
| Math (vectors/matrices) | Hand-written; [JOML](https://github.com/JOML-CI/JOML) planned |
| Build | Gradle |
| Language | Java 21 |
| IDE | Eclipse |

## How It Works

The engine has four main parts.

**1. Graphics pipeline.** `Mesh` uploads vertex data to the GPU using a VAO, one buffer for each attribute (position and texture coordinate), and an index buffer. `Shader` loads the GLSL files, compiles them, links them into a program, and sends uniforms. `Renderer` binds the shader, sends the model, view, and projection matrices, and draws every mesh in a `GameObject`. Glass meshes are drawn in a second pass with blending on and depth writing off.

**2. Math pipeline.** `Vector2f` and `Vector3f` hold positions, directions, and texture coordinates. `Matrix4f` builds the model matrix (`transform`), the view matrix (`view`), and the projection matrix (`projection`). The matrices are uploaded to the shader as uniforms.

**3. Texture pipeline.** `ModelLoader` reads a model file with Assimp and builds one `Mesh` for each mesh in the file. It finds each mesh's texture from its material. `Material` loads the image and returns the texture ID, and `Mesh` scales its UV coordinates to match the loaded texture.

**4. Update loop pipeline.** `Main` runs on its own thread. It calls `init()` once, then repeats `update()` (poll events, move the camera) and `render()` (draw the frame and swap buffers) until the window closes. `Input` records keyboard and mouse state from GLFW callbacks so the rest of the code can read it.

## Project Structure

```
src/
├── main/
│   └── Main.java              # Entry point and game loop
└── engine/
    ├── graphics/              # Material, Mesh, Renderer, Shader, Vertex
    ├── io/                    # Input, ModelLoader, Window
    ├── maths/                 # Matrix4f, Vector2f, Vector3f
    ├── object/                # Camera, GameObject
    └── utils/                 # FileUtils (loads resource files as text)
resources/
├── models/                    # Model files (glTF and others)
├── shaders/                   # mainVertex.glsl, mainFragment.glsl
└── textures/                  # Texture images
```

## Controls

| Input | Action |
|---|---|
| W / A / S / D | Move the camera (first person) |
| Space / Left Shift | Move up / down |
| Mouse | Look around |
| Left click | Lock and hide the cursor |
| F11 | Toggle fullscreen |
| Escape | Exit |

The third-person camera orbits the object when you drag with the left mouse button and zooms when you drag with the right mouse button. To use it, switch the camera line in `Main.update()`.

## Getting Started

### Prerequisites

- JDK 21 or newer
- Windows (the current development environment for the team)
- A graphics card that supports OpenGL 4.6 (the shaders use `#version 460 core`)
- The Slick-Util jar added to your build path. Gradle does not download it, so add it by hand.

### Build and Run

```bash
git clone https://github.com/cablecorn/JavaByte.git
cd JavaByte
.\gradlew run
```

Gradle downloads LWJGL, Assimp, and the native libraries for you. Run the program from the project root, because the model path (`resources/models/model.gltf`) is relative to the working directory.

## Team

Three-person semester project team: Farran Ahmed, Caleb, and CJ Gezley.

## License
Third-Party Licenses 
LWJGL (Lightweight Java Game Library): licensed under the BSD 3-Clause license, which is free to use, modify, and redistribute as long as the license text is included. Full text: https://www.lwjgl.org/license
Other libraries and assets: JOML, Assimp, and Slick-Util each have their own licenses, so check them before redistributing this project. The 3D models and textures keep the licenses of their original creators, so credit them as required.
