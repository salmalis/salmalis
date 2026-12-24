# DESIGN.md — SALMALIS Lab

## Direction
- **Character:** surveyed, exact, field-tested
- **World:** Topographic survey & mobile LiDAR telemetry on warm mineral paper (`#f7f6f2`) in light mode and night-scan asphalt (`#0b0e14`) in dark mode, with UBC cobalt (`#0055B7` light / `#5eb5f0` dark) used sparingly.
- **Moments:**
  1. Asymmetric hero pairing editorial serif display typography (`Newsreader`) with the full-richness rainbow-elevation 3D LiDAR highway point-cloud scan (`images/projects/lidar-segmentation.jpg`) inside an obsidian specimen frame.
  2. Scannable monograph bibliography rows and side-by-side instrumentation spec sheets (`RIEGL VMY-1` and `Teledyne FLIR Ladybug5+`).
- **Signature:** Quiet 1px 9%–10% hairlines and `tabular-nums` `IBM Plex Mono` survey coordinates (`49.94° N, 119.40° W · EME 2205`).

## Palette Tokens
- Light: bg `#f7f6f2`, card `#ffffff`, raised `#efede7`, text `#11161d`, secondary `#434c58`, muted `#5f6977`, accent `#0055B7`, hairline `rgba(17, 22, 29, 0.09)`
- Dark: bg `#0b0e14`, card `#121721`, raised `#1a2130`, text `#eef2f7`, secondary `#a7b1c2`, muted `#7d899d`, accent `#5eb5f0`, hairline `rgba(238, 242, 247, 0.10)`

## Typography
- Display headlines: `Newsreader` (400, tight tracking `-0.02em` to `-0.03em`)
- Interface & body: `IBM Plex Sans` (400 / 500 / 600, sentence case everywhere, left-aligned, max 65–72ch measure)
- Metadata, coordinates, DOIs, counts: `IBM Plex Mono` (400, `tabular-nums`, 12px)

## Rules
- No decorative icons on `h1` headings or floating icon badges on member portraits.
- No `text-transform: uppercase` nav links or wide-tracked labels.
- No `text-align: justify` prose.
- No `fallback.svg` gray placeholder boxes on publications without images.
- No pill soup (`999px` radii) for metadata tags; use `5px` radius mono chips.
- No bouncy hover lifts (`translateY` / `scale`) on cards; quiet hairline/surface shifts with `cubic-bezier(0.22, 1, 0.36, 1)`.
- Respects `PRODUCT.md` and `DESIGN.md` exclusion in `_config.yaml`.
