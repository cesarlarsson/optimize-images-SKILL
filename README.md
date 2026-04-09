# optimize-images — Claude Code Skill

A global Claude Code skill for bulk compression and resizing of JPG/PNG images. No extra tools needed — just Python 3 and Pillow (auto-installed if missing).

## Installation

```bash
git clone https://github.com/cesarlarsson/optimize-images-skill ~/.claude/skills/optimize-images
```

That's it. The skill is now available in all your projects.

## Usage

```bash
/optimize-images <input_dir> [--output-dir DIR] [--jpg-quality 1-100] [--max-dimension PIXELS]
```

### Examples

```bash
# Basic compression with defaults (quality 85, no resize)
/optimize-images ./images

# Optimize for web: resize to max 1200px and quality 75
/optimize-images ./images --output-dir ./web --jpg-quality 75 --max-dimension 1200

# Custom output directory
/optimize-images ./photos --output-dir ./compressed
```

### Options

| Option | Default | Description |
|--------|---------|-------------|
| `input_dir` | required | Directory containing images to process |
| `--output-dir` | `./compressed_images` | Where to save optimized images |
| `--jpg-quality` | `85` | JPEG compression quality (1–100) |
| `--max-dimension` | none | Max width or height in pixels (aspect ratio preserved) |

## What it does

- Processes all `.jpg`, `.jpeg`, and `.png` files in the input directory
- Resizes images proportionally if they exceed `--max-dimension`
- Compresses JPEGs with the specified quality setting
- Shows per-file size reduction (e.g. `photo.jpg: 2400KB → 320KB (87% smaller)`)
- Leaves originals untouched

## Requirements

- Python 3
- Pillow (auto-installed via `pip3` if not present)
