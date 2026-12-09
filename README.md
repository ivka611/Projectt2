# OpenGL Solar System

A simple animated 3D solar system in C++ and OpenGL 3.3, rendered in wireframe.

- **Sun:** sphere
- **Planet:** cube orbiting the sun around the Y axis
- **Moons:** two pyramids orbiting the planet around the X and Z axes

## Requirements

Windows, a C++ compiler (e.g. Visual Studio), SDL2, GLEW, GLM

## Run

1. Place `vertex.vs` and `fragment.fs` in a `shaders/` folder in the working directory.
2. Link `SDL2.lib`, `SDL2main.lib`, `glew32.lib`, `opengl32.lib` and `glu32.lib`.
3. Build and run `201224011.cpp`.

## Controls

| Key | Action |
|-----|--------|
| Arrow keys | Move the system |
| Esc | Quit |

## Credits

`Shader.h` is based on the shader class from [LearnOpenGL](https://learnopengl.com).
