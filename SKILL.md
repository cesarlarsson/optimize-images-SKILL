---
name: optimize-images
description: Compress and resize JPG/PNG images in bulk using ImgZ. Use when you need to reduce image file sizes, optimize images for web, or resize large images in a directory.
argument-hint: [input_dir] [--output-dir DIR] [--jpg-quality 1-100] [--max-dimension PIXELS]
allowed-tools: Bash(imgz *) Bash(pip3 *) Bash(which *)
---

Optimize (compress and/or resize) all JPG/PNG images in a directory using the ImgZ CLI.

## Arguments

Parse `$ARGUMENTS` for:
- **input_dir** (required, first positional): path to directory containing images
- `--output-dir DIR` (default: `./compressed_images`)
- `--jpg-quality N` (default: `85`, range 1–100)
- `--max-dimension N` (optional): max width or height in pixels

## Steps

1. **Validate** that `input_dir` was provided. If not, print usage and stop:
   ```
   Usage: /optimize-images <input_dir> [--output-dir DIR] [--jpg-quality 1-100] [--max-dimension PIXELS]
   ```

2. **Check imgz is installed**:
   ```bash
   which imgz
   ```
   If not found, print the following and stop:
   ```
   imgz is not installed. Install it with:

     pip install git+https://github.com/cesarlarsson/ImgZ.git

   Then retry: /optimize-images <input_dir>
   ```

3. **Build and run the imgz command** using the parsed arguments:
   ```bash
   imgz <input_dir> [--output-dir DIR] [--jpg-quality N] [--max-dimension N]
   ```
   Only include optional flags that were explicitly provided by the user.

4. **Report** the output from imgz as-is.
