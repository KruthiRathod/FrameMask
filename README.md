# FrameMask v0.1.0

FrameMask measures actual decoded alpha-channel coverage, temporal differences and simple edge candidates. It never adds alpha to ordinary RGB/YUV footage, changes a matte, applies a key, removes a background, transforms source pixels or claims artistic QC.

## Use

Python 3.10+. For video, install FFmpeg and ffprobe (modern FFmpeg with showinfo, alphaextract, -noauto_conversion_filters and -fps_mode). For still images, optionally install Pillow; NumPy is optional acceleration. The Python fallback produces equivalent measurements.

From extracted source:

```sh
python -m framemask --version
python -m framemask image "/media/matte.png"
python -m framemask video "/media/composite.mov" --max-frames 120
python -m framemask sequence "/media/mattes" --pattern "*.png" --max-frames 100 --json "/reports/matte.json" --csv "/reports/matte.csv"
```

Windows example:

```powershell
py -m framemask video "D:\Shots\alpha.mov" --max-frames 120 --json "D:\Reports\alpha.json"
py -m framemask sequence "D:\Mattes" --pattern "*.png"
```

Optional installation: `python -m pip install ".[images,fast]"` (requires packages available). No runtime packages required for video or fallback still extraction.

- Default initial sample: 32 decoded frames, user-selectable from 1–10,000. Within a video, `--stream` selects the absolute non-cover-art video stream index; default first non-cover-art video stream. A count reaching the limit is not considered full-stream verification.
- `--edge-threshold` from greater than 0 to 1 (default 0.05 of full native alpha scale).
- `--timeout` is per FFmpeg/FFprobe invocation; default 120 seconds, max 3600 seconds. Still sequences are limited by selected frame count. Pixel cap 32 million per frame. Pure-Python processing can be slow for large footage.
- Reports are JSON to stdout plus optional JSON/CSV; output files must be new and outside a sequence's input directory. Existing destinations are never replaced. Parent folders must exist. CSV repeats inspection status and audit issues on each row and protects formula-like path cells.
- Exit 0: measured or no-alpha result. Exit 2: unverified/incomplete (including unsupported exact extraction or possible decoder-dropped alpha). Exit 1: fatal input/decode/output error. Exit 130: interrupted.

## How alpha is established

For videos, native decoder preflight inspects actual decoded frames via FFmpeg showinfo. FFprobe pixel-format descriptors must explicitly identify an alpha component and exact supported integer depth; no inference from a filename or blindly converting to RGBA. Then alphaextract runs with implicit conversion filters disabled, and the preflight/extraction frame sequence is compared. A supported stream/container alpha indication (pixel format or alpha_mode) with no decoder alpha is **unverified**, not a no-alpha verdict. A no-alpha result describes the decoded sample and available signals; it is not proof against every possible undocumented decoder loss. Native 8/9/10/12/14/16-bit integer alpha planes are supported when the decoder/extractor can expose the exact plane; floating, palette-based video and changing dimensions/depth are unverified rather than misrepresented.

Pillow can inspect supported single-frame PNG, WebP, JPEG, BMP and TIFF images. An explicit decoded alpha band is measured directly; intrinsic palette/color-key transparency metadata is materialized only when the decoder reports it. No alpha band or transparency metadata means no alpha as decoded, not a fabricated opaque plane. High-bit-depth PNG/TIFF uses native FFmpeg rather than a Pillow 8-bit downconversion. If Pillow is unavailable, FFmpeg handles supported stills; it may mark palette-based alpha unverified. Multi-frame stills are not automatically treated as single frames; use video analysis where supported. Not every codec or format is supported; decode failures are reported, not guessed.

Sequences use a single directory's supported still extensions, one basename glob, lexicographic filename order, capped to the selected count. There is no interpolation or relinking. Temporal comparison is only between immediately adjacent measured planes with equal dimensions and depth; gaps, no-alpha images and incompatible geometry break temporal comparison.

## Metrics

Per actual decoded alpha plane:

- Exact min/max samples, bit depth and full scale.
- Transparent (sample 0), opaque (sample full scale) and partial counts and fractions.
- Edge candidates: number of pixels whose right **or** bottom neighbor differs by at least the threshold, counted once per pixel; valid neighbors only.
- Temporal difference: number/fraction of differing alpha samples and mean absolute sample delta divided by full native alpha scale. First or incompatible frames have null temporal metrics.
- Aggregate counts and fractions are weighted by measured pixel counts.

A uniform opaque channel can genuinely exist; it is different from no alpha channel. These are descriptive numerical metrics, not an assessment of chroma spill, fringe quality, hair detail, premultiplication correctness, actor extraction, motion consistency, or production acceptance. A decoder-reported channel may not imply intentional transparency. No auto-correct or visual content scoring is implemented.

## Safety and limits

Trusted local regular files only; file protocol and common media demuxers are allowlisted. Symlinks/reparse points refused. Use current decoder tools and trusted files: this is not a hostile-file sandbox. Source identity and metadata are rechecked after inspection; temporary analysis is not a simultaneous filesystem snapshot. Source is read-only and output is no-clobber; hard-link publication where available, exclusive-write fallback may leave partial output on sudden interruption. No background scanning or uploading. No visual correction or image generation.

## Verification

```sh
python -m unittest discover -s tests -v
```

Synthetic alpha/no-alpha stills, real FFmpeg alpha/no-alpha and 10-bit video, exact coverage/edge/temporal metrics, intrinsic transparency, no-clobber and actual CLI entry points. Image/video tests skip when required tools unavailable. Windows/Linux CI configured; local Linux verification does not certify actual Windows/macOS or production footage.

Initial functional CLI. No GUI/installer. Copyright retained by project owner; no redistribution license is granted by repository visibility.
