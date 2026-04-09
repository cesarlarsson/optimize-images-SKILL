---
name: optimize-images
description: Compress and resize JPG/PNG images in bulk. Use when you need to reduce image file sizes, optimize images for web, or resize large images in a directory.
argument-hint: [input_dir] [--output-dir DIR] [--jpg-quality 1-100] [--max-dimension PIXELS]
allowed-tools: Bash(python3 *) Bash(pip3 *)
---

Optimize (compress and/or resize) all JPG/PNG images in a directory.

## Arguments

Parse `$ARGUMENTS` for:
- **input_dir** (required, first positional): path to directory containing images
- `--output-dir DIR` (default: `./compressed_images`)
- `--jpg-quality N` (default: `85`, range 1–100)
- `--max-dimension N` (optional): max width or height in pixels; images larger than this are resized proportionally

## Steps

1. **Validate** that `input_dir` was provided. If not, show usage and stop.

2. **Ensure Pillow is available** by running:
   ```bash
   python3 -c "from PIL import Image" 2>/dev/null || pip3 install Pillow
   ```

3. **Run the optimization** with a self-contained Python script:
   ```bash
   python3 - <<'PYEOF'
   import sys, os
   from pathlib import Path
   from PIL import Image

   input_dir   = Path("<input_dir>")
   output_dir  = Path("<output_dir>")
   jpg_quality = <jpg_quality>
   max_dim     = <max_dimension_or_None>

   output_dir.mkdir(parents=True, exist_ok=True)
   extensions  = {".jpg", ".jpeg", ".png"}
   files       = [f for f in input_dir.iterdir() if f.suffix.lower() in extensions]

   if not files:
       print(f"No JPG/PNG images found in {input_dir}")
       sys.exit(0)

   ok, failed = 0, 0
   for f in files:
       try:
           img = Image.open(f)
           if img.mode in ("RGBA", "P") and f.suffix.lower() in (".jpg", ".jpeg"):
               img = img.convert("RGB")
           if max_dim:
               img.thumbnail((max_dim, max_dim), Image.LANCZOS)
           dest = output_dir / f.name
           save_kwargs = {}
           if f.suffix.lower() in (".jpg", ".jpeg"):
               save_kwargs = {"quality": jpg_quality, "optimize": True}
           img.save(dest, **save_kwargs)
           orig_kb  = f.stat().st_size / 1024
           new_kb   = dest.stat().st_size / 1024
           pct      = (1 - new_kb / orig_kb) * 100 if orig_kb else 0
           print(f"  {f.name}: {orig_kb:.0f}KB → {new_kb:.0f}KB ({pct:.0f}% smaller)")
           ok += 1
       except Exception as e:
           print(f"  ERROR {f.name}: {e}")
           failed += 1

   print(f"\nDone: {ok} optimized, {failed} failed → {output_dir}")
   PYEOF
   ```
   Replace the placeholders with the actual parsed values before running.

4. **Report** the summary printed by the script.
