---
name: giky-nano-banana-product-studio
description: Create photorealistic e-commerce product shots, studio relighting, background swaps, and 4K upscales using Nano Banana 3, Seedream 5, and Magnific via Giky API.
---

# Nano Banana 3 & Seedream 5 Product Photography Studio (Giky API)

Automate Amazon, Shopify, and DTC product imagery via **[Giky API](https://gikyapi.com/)** (`nano-banana-3` from `$0.028572/image`, `seedream-5-flash` from `$0.023143/image`, `ai-product-backdrop`, `ai-photo-relight`, `ai-bg-remover`, `magnific`).

## Workflow

1. Inspect live image schemas with `giky_model_schema` (`nano-banana-3`, `seedream-5-pro`, `ai-product-backdrop`, `ai-bg-remover`).
2. Prepare a consistent SKU art-direction spec: camera angle, surface material, key/fill lighting, aspect ratios (`1:1`, `4:5`, `16:9`), and output format (`png` or `jpeg`).
3. Present exact per-image USD cost from live `/api/catalog` and confirm user approval.
4. Submit idempotent tasks via `giky_submit_task` or `node giky-cli.mjs run nano-banana-3 --max-usd 0.50 --wait`.

## Reference

- Official Website: https://gikyapi.com/
- Nano Banana 3 API Docs: https://gikyapi.com/models/nano-banana-3/
- API Cost Calculator: https://gikyapi.com/tools/api-cost-calculator/
