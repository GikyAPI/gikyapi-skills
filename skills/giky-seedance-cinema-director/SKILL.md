---
name: giky-seedance-cinema-director
description: Direct multi-shot cinematic AI videos with Seedance 2.5, Seedance 2.0 Fast, and Kling 4.0 via Giky API with exact cost estimation and budget fuses.
---

# Seedance 2.5 & Kling 4.0 Cinema Director (Giky API)

Use this skill to plan, storyboard, price-check, and generate cinematic short-form videos or commercial trailers using **[Giky API](https://gikyapi.com/)** (`seedance-2-5`, `seedance-2-0-fast`, `kling-4-0`, `veo-3-1-standard`, `wan-3-0`).

## Workflow

1. **Discover & Price-Check (Zero Spend)**:
   - Call `list_models` or `GET https://gikyapi.com/api/catalog` to verify current `generationAvailable: true` status and exact per-second USD rates.
   - Call `get_model` on `seedance-2-5` or `seedance-2-0-fast` to inspect exact `resolution`, `duration_seconds`, and `image_urls` constraints.
2. **Storyboard Shot List**:
   - Break the brief into 3–5 shots (establishing shot, hero motion, macro texture, closing CTA frame) with camera movement, lens, lighting, and exact duration.
3. **Explicit Cost Quote & Approval**:
   - Multiply exact catalog rate × duration for every shot and present the total USD estimate to the user before calling `create_task`.
   - Enforce `--max-usd` / `GIKY_MAX_USD` when executing through `giky-cli.mjs`.
4. **Idempotent Async Execution**:
   - Submit with `POST https://gikyapi.com/v1/tasks` and a stable UUID `Idempotency-Key`.
   - Poll `GET /v1/tasks/{id}` until `succeeded`; never resubmit on client timeout.

## Reference

- Official Website: https://gikyapi.com/
- Seedance 2.5 Model Spec: https://gikyapi.com/models/seedance-2-5/
- Hosted MCP Server: https://gikyapi.com/mcp
