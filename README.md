# Cub3d

A real-time first-person **3D raycasting engine** inspired by *Wolfenstein 3D*, implemented from scratch in **C** with **MiniLibX** (42 School graphics project).

## Features

- **DDA Raycasting Engine** (`src/raycasting.c`, `src/calc.c`) — Casts rays per vertical screen column to compute perpendicular wall distances without fisheye distortion.
- **Directional Wall Texturing** (`src/texture.c`, `src/init_img_wall.c`) — Renders distinct `.xpm` textures for North, South, East, and West wall faces along with custom floor and ceiling RGB colors.
- **Strict `.cub` Map Parser & Validator** (`src/main_parser.c`, `src/flood_fill.c`, `src/check_valid_map.c`) — Validates texture paths, RGB ranges, player spawn orientation (`N`/`S`/`E`/`W`), and map enclosure via flood-fill.
- **Minimap & Smooth Controls** (`src/minimap.c`, `src/movement.c`, `src/handle_keys.c`) — Real-time 2D minimap overlay, WASD movement with collision checks, and left/right camera rotation.

## Requirements

- Linux with X11 development libraries (`libx11-dev`, `libxext-dev`, `libbsd-dev`)
- `cc` / `gcc` and `make`

## Build & Run

```bash
# Build MiniLibX and cub3D
make

# Launch with a .cub scene file
./cub3D maps/default.cub
```

## Controls

| Key | Action |
| :--- | :--- |
| `W` / `A` / `S` / `D` | Move forward / strafe left / backward / strafe right |
| `←` / `→` | Rotate camera left / right |
| `ESC` | Exit cleanly |

## Project Structure

```text
Cub3d/
├── Makefile
├── include/         # Header files
├── src/             # Raycasting, parsing, flood-fill, textures, minimap, movement
├── minilibx-linux/  # MiniLibX graphics library
├── external/        # Helper libraries
├── maps/            # Valid & error-handling .cub test maps
└── textures/        # Wall .xpm texture assets
```
