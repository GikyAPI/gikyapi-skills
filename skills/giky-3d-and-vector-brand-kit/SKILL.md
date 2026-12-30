---
name: giky-3d-and-vector-brand-kit
description: Generate editable SVG brand vectors, 3D product models, and virtual try-on previews with Giky API's specialized image-to-3D and vector endpoints.
---

# 3D Asset, Vector SVG & Virtual Try-On Kit (Giky API)

Create production brand assets via **[Giky API](https://gikyapi.com/)** (`ai-vector-svg`, `ai-text-to-3d`, `image-to-3d-model`, `ai-virtual-try-on`, `midjourney`, `adobe-firefly`).

## Workflow

1. Call `get_model` on `ai-vector-svg`, `ai-text-to-3d`, `image-to-3d-model`, or `ai-virtual-try-on` to inspect live parameters and pricing.
2. Validate local input images (if using image-to-3D or virtual try-on) and upload via `POST /v1/uploads` when needed.
3. Confirm total USD cost with the user and run with a strict `--max-usd` cap.

## Reference

- Official Website: https://gikyapi.com/
- Full Catalog: https://gikyapi.com/models/
