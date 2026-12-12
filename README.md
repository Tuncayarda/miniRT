# miniRT

*This project has been created as part of the 42 curriculum by tuaydin and abturan.*

A small ray tracer in C that renders spheres, planes and cylinders from a text scene file, with a camera you can fly around in real time.

![Camera moving through a room of spheres rendered by miniRT](docs/images/camera-flythrough.gif)

## Description

miniRT reads a `.rt` scene description, casts one ray per pixel into a 1289x720 window and shades the closest hit with ambient light, diffuse light, hard shadows and optional specular highlights. The whole frame is re-traced on every loop iteration, so camera moves and scene reloads show up immediately.

It is a two-person 42 project, written in about 2,000 lines of C on top of MiniLibX. There is no graphics API underneath: every intersection, normal and colour is computed by hand and written into the window's pixel buffer.

| | | |
|---|---|---|
| ![Checkered cylinder](docs/images/scene-checker-cylinder.png) | ![Two planes with a specular highlight](docs/images/scene-planes-specular.png) | ![Sphere lit by two lights](docs/images/scene-sphere-two-lights.png) |
| `scenes/basics/test_cylinder0.rt` | `scenes/basics/test_plane2.rt` | `scenes/basics/test_sphere3.rt` |

All images in this README are unedited captures of the program's window.

## Features

- Sphere, plane and capped cylinder intersections
- Ambient light plus any number of coloured point lights
- Lambert diffuse shading with hard shadows
- Optional Phong specular highlight per object (`spc:`)
- Optional procedural checker pattern per object (`che:`)
- Free camera: move, look around and change the field of view from the keyboard
- Scene reload with `R`, so a scene can be edited while the program is running
- All heap allocations go through a small tracker (`src/_gc`) that frees everything on exit or reload

## How it works

```mermaid
flowchart LR
    F[".rt file"] --> P["parser<br/>one handler per identifier"]
    P --> S["t_scene<br/>camera, lights, entities"]
    S --> G["generate_ray<br/>one ray per pixel"]
    G --> C["get_closest<br/>nearest hit over all entities"]
    C --> D["define_closest<br/>hit point, normal, material"]
    D --> M["checker / texture<br/>base colour"]
    M --> L["compute_diffuse<br/>shadow ray per light"]
    L --> X["compute_specular"]
    X --> I["put_pix<br/>image buffer"]
    I --> W["mlx_put_image_to_window"]
    K["key hook"] -->|move camera, reload| S
```

- **Camera rays.** The camera stores a forward, right and up vector plus the half-width and half-height of the view plane, derived from the field of view. `generate_ray` maps a pixel to a point on that plane and normalises the direction.
- **Intersections.** Spheres and the cylinder side are solved as quadratics (`solve_quadratic` returns the nearest non-negative root). A cylinder is stored as three entities: the side, limited to the span between its caps, and two discs (`ENT_CIRCLE`) created by the parser.
- **Normals.** Plane and disc normals are flipped to face the incoming ray, so both sides of a plane are lit.
- **Shading.** The final colour is `ambient + sum of diffuse + sum of specular`, clamped to 255 per channel. For each light, a shadow ray is cast from the hit point towards it; the light contributes only if nothing lies between the two. The object that was hit is skipped in that test, which avoids self-shadowing artefacts.
- **Background.** Rays that hit nothing return the ambient colour scaled by its ratio.

## Instructions

### Requirements

- Linux with X11, `cc` and `make`
- MiniLibX's dependencies. On Debian or Ubuntu:

```bash
sudo apt-get install gcc make xorg libxext-dev libbsd-dev zlib1g-dev
```

### Build

The three libraries under `libs/` (Libft, get_next_line, MiniLibX) are not part of the checkout, so fetch them once before building:

```bash
git clone https://github.com/Tuncayarda/miniRT.git
cd miniRT
make update_libs
make
```

Other targets: `make release` rebuilds with `-O3 -flto -march=native`, `make debug` rebuilds with AddressSanitizer.

### Run

```bash
./miniRT scenes/basics/test_cylinder0.rt
```

The room shown at the top of this page is `scenes/test0.rt`. The three scenes directly under `scenes/` are tab-separated and the parser only splits on spaces, so convert one before loading it:

```bash
tr '\t' ' ' < scenes/test0.rt > room.rt
./miniRT room.rt
```

### Controls

| Key | Action |
|---|---|
| `W` / `C` | Move forward / backward |
| `A` / `D` | Strafe left / right |
| `Z` / `X` | Move down / up |
| Arrow keys | Look around, 5 degrees per press |
| `K` / `L` | Narrow / widen the field of view by 5 degrees |
| `R` | Reload the scene file |
| `Esc` or window close button | Quit |

## Scene format

One element per line, fields separated by spaces, vectors and colours written as comma-separated triples without spaces. Lines starting with `#` are ignored.

| Identifier | Fields |
|---|---|
| `A` | ratio, colour |
| `C` | position, direction, field of view in degrees |
| `L` | position, brightness ratio, colour |
| `sp` | centre, diameter, colour |
| `pl` | point on the plane, normal, colour |
| `cy` | centre, axis, diameter, height, colour |

`L` may appear more than once. Objects accept optional material fields after the colour:

| Field | Meaning |
|---|---|
| `spc:strength,shininess` | Specular highlight, for example `spc:0.5,32` |
| `che:scale,R,G,B` | Checker pattern alternating between the object colour and `R,G,B` |

Example (`scenes/basics/test_cylinder0.rt`):

```
A 0.15 255,255,255
L 4,10,-10 0.5 255,255,255
C 0,0,0 0,-0.3,-1 60

cy 0,-5,-10 0,1,0 2 5 100,255,100 che:12,0,0,0
```

## Project structure

```
inc/                 scene and skybox structs, window size
src/parser/          one file per scene element, material fields
src/entities/        object structs, growable entity and light arrays
src/render/          ray generation, intersections, shading
src/mlx_interface/   window, pixel buffer, key handling
src/vector/          3D vector helpers
src/color/           colour add, scale, modulate
src/_gc/             allocation tracker
scenes/              sample scenes
```

## Known limitations

- **Linux only in practice.** The Makefile has a macOS branch, but the code calls `mlx_destroy_display`, which only exists in the Linux MiniLibX, so the macOS build does not compile.
- **Tabs are not accepted as separators.** `scenes/test0.rt`, `test1.rt` and `test2.rt` use tabs and load as an empty black scene unless converted as shown above.
- **`S` does not move the camera on Linux.** The key code for backward movement is mapped to `C`.
- **Textures and skybox are not usable from this repository.** The parser recognises `tex:path.xpm` on objects and an `SB` skybox line, but no `.xpm` files are included, so `scenes/basics/test_sphere0.rt` exits with `sphere: texture open failed`. A `bum:` field is parsed and ignored.
- **No cone.** `scenes/basics/test_cone0.rt` uses a `co` element that the parser does not handle; it renders an empty background.
- **Minimal input validation.** Unknown identifiers are skipped silently and malformed lines can crash the program.
- **Renderer scope.** One primary ray per pixel on a single thread: no reflections, refraction, soft shadows or anti-aliasing.

## Resources

### Documentation & References
- [Ray Tracing in One Weekend](https://raytracing.github.io/) — foundational ray tracing walkthrough
- [Scratchapixel](https://www.scratchapixel.com/) — theory and math for rendering
- [MiniLibX Documentation](https://harm-smits.github.io/42docs/libs/minilibx) — windowing and image routines
- [PBRT book](https://www.pbrt.org/) — deeper rendering reference (for future extensions)
- [Basic ray tracing walkthrough](https://gregorycernera.medium.com/an-explanation-of-basic-ray-tracing-313373c852ac)
- [Ray–cylinder intersection discussion](https://stackoverflow.com/questions/73866852/ray-cylinder-intersection-formula)
- [Phong specular reflection overview](https://www.geeksforgeeks.org/computer-graphics/phong-model-specular-reflection-in-computer-graphics/)

### AI Usage
AI assistance was used to:
- Brainstorm and review intersection/math logic (spheres, planes, cylinders)
- Suggest fixes for vector/matrix edge cases and shading bugs
- Draft documentation snippets and organize build/run instructions
