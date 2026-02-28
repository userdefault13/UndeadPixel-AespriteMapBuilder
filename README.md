# Aseprite Pixel Art Agent Guide

This workspace uses the `$aseprite-pixel-art` skill at:

- `/Users/juliuswong/.codex/skills/aseprite-pixel-art`

## What It Does

- Generates a structured pixel-art brief from a freeform request
- Converts ASCII layouts into tilemap files (`.csv` and `.tiled.json`)
- Exports Aseprite files to spritesheets + metadata via CLI

## Prerequisites

- Aseprite installed at `/Applications/Aseprite.app`
- `aseprite` available in shell `PATH`

Check:

```bash
/Users/juliuswong/.codex/skills/aseprite-pixel-art/scripts/aseprite_export.sh --check
```

## Quick Start

### 1) Build an art brief

```bash
python3 /Users/juliuswong/.codex/skills/aseprite-pixel-art/scripts/build_art_brief.py \
  --prompt "Create a 16x16 overworld grassland tileset with paths, water, trees, and cliffs" \
  --tile-size 16 \
  --palette-size 24 \
  --style "bright GBA-style" \
  --out /Users/juliuswong/pixel-art-demo/build/overworld-brief.json
```

### 2) Attach reference images (new step)

Create a folder and add style examples:

```bash
mkdir -p /Users/juliuswong/pixel-art-demo/references/images
```

Suggested files:

- `/Users/juliuswong/pixel-art-demo/references/images/palette_reference.png`
- `/Users/juliuswong/pixel-art-demo/references/images/tileset_shape_language.png`
- `/Users/juliuswong/pixel-art-demo/references/images/lighting_mood.png`

For each image, write one note in your brief/task text:

- influence area (`palette`, `silhouette`, `texture`, `layout`)
- priority (`high`, `medium`, `low`)
- what not to copy directly

### 3) Create an ASCII map + legend

Map file: `/Users/juliuswong/pixel-art-demo/maps/overworld01.txt`

```text
TTTTTTTT
T..~~..T
T..~~..T
T..==..T
T..==..T
T......T
T......T
TTTTTTTT
```

Legend file: `/Users/juliuswong/pixel-art-demo/maps/overworld01.legend.json`

```json
{
  "T": 1,
  ".": 2,
  "~": 3,
  "=": 4
}
```

### 4) Convert to tilemap outputs

```bash
python3 /Users/juliuswong/.codex/skills/aseprite-pixel-art/scripts/ascii_to_tilemap.py \
  --ascii /Users/juliuswong/pixel-art-demo/maps/overworld01.txt \
  --legend /Users/juliuswong/pixel-art-demo/maps/overworld01.legend.json \
  --tile-width 16 \
  --tile-height 16 \
  --out-prefix /Users/juliuswong/pixel-art-demo/build/overworld01
```

Outputs:

- `/Users/juliuswong/pixel-art-demo/build/overworld01.csv`
- `/Users/juliuswong/pixel-art-demo/build/overworld01.tiled.json`

## Optional: Initialize New Aseprite Files via Lua

Tileset canvas:

```bash
TILE_W=16 TILE_H=16 COLS=8 ROWS=8 OUT=./tileset.aseprite \
aseprite -b --script /Users/juliuswong/.codex/skills/aseprite-pixel-art/assets/lua/init_tileset.lua
```

Sprite canvas:

```bash
WIDTH=48 HEIGHT=48 OUT=./hero_idle.aseprite \
aseprite -b --script /Users/juliuswong/.codex/skills/aseprite-pixel-art/assets/lua/init_sprite.lua
```

## Optional: Export .aseprite to PNG + JSON

```bash
/Users/juliuswong/.codex/skills/aseprite-pixel-art/scripts/aseprite_export.sh ./hero_idle.aseprite ./build
```

## Prompt Examples

- `Use $aseprite-pixel-art to design a 16x16 cave tileset with walls, floor, lava, and props.`
- `Use $aseprite-pixel-art to make a 32x32 top-down town tileset and a sample 20x20 tilemap.`
- `Use $aseprite-pixel-art to create idle/walk/attack tags for a knight sprite and export spritesheet metadata.`
