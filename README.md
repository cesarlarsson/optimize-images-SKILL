# optimize-images Skill

Bulk compression and resizing of JPG/PNG images. Automatically installs [ImgZ](https://github.com/cesarlarsson/ImgZ) if not present.

## Usage

```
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

---

## Setup by tool

Each AI coding tool has its own location for skills/rules. Pick yours:

### Claude Code

Skills can be installed **globally** (available in all projects) or **per project**.

**Global** — available everywhere:
```bash
git clone https://github.com/cesarlarsson/optimize-images-skill ~/.claude/skills/optimize-images
```

**Per project** — add to your repo:
```
your-project/
└── .claude/
    └── skills/
        └── optimize-images/
            └── SKILL.md
```

Then invoke with `/optimize-images ./images` inside Claude Code.

---

### Cursor

Cursor uses `.mdc` rule files. Create the following file in your project:

```
your-project/
└── .cursor/
    └── rules/
        └── optimize-images.mdc
```

Contents of `optimize-images.mdc`:

```markdown
---
description: Compress and resize JPG/PNG images in bulk using ImgZ.
globs:
alwaysApply: false
---

When the user asks to optimize, compress, or resize images in a directory:

1. Check if `imgz` is installed (`which imgz`). If not, run:
   `pip3 install git+https://github.com/cesarlarsson/ImgZ.git`

2. Run: `imgz <input_dir> [--output-dir DIR] [--jpg-quality N] [--max-dimension N]`

3. Report the output.
```

Then ask Cursor: *"optimize images in ./photos"*

---

### GitHub Copilot

Copilot reads instructions from `.github/copilot-instructions.md` in your repo:

```
your-project/
└── .github/
    └── copilot-instructions.md
```

Add this block to `copilot-instructions.md`:

```markdown
## Image optimization

When asked to optimize, compress, or resize images:

1. Check if `imgz` is installed (`which imgz`). If not, install it:
   `pip3 install git+https://github.com/cesarlarsson/ImgZ.git`

2. Run: `imgz <input_dir> [--output-dir DIR] [--jpg-quality N] [--max-dimension N]`
   - Default output dir: `./compressed_images`
   - Default quality: `85`

3. Report per-file size reduction.
```

---

### Windsurf

Windsurf reads `.windsurfrules` at the root of your project:

```
your-project/
└── .windsurfrules
```

Add this block to `.windsurfrules`:

```markdown
## Image optimization

When asked to optimize, compress, or resize images:

1. Check if `imgz` is installed (`which imgz`). If not, install it:
   `pip3 install git+https://github.com/cesarlarsson/ImgZ.git`

2. Run: `imgz <input_dir> [--output-dir DIR] [--jpg-quality N] [--max-dimension N]`
   - Default output dir: `./compressed_images`
   - Default quality: `85`

3. Report per-file size reduction.
```

---

## Requirements

- Python 3
- ImgZ (auto-installed by the skill when needed)
