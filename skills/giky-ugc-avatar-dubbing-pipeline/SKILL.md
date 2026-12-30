---
name: giky-ugc-avatar-dubbing-pipeline
description: Build multilingual UGC ads with AI Talking Avatar, AI Lip Sync, AI Video Dubbing, and AI Video Subtitles through one Giky API key.
---

# Multilingual UGC Avatar, Lip-Sync & Dubbing Pipeline (Giky API)

Produce localized creator ads across markets using **[Giky API](https://gikyapi.com/)**'s unified media endpoints (`ai-talking-avatar`, `ai-lip-sync`, `ai-video-dubbing`, `ai-video-subtitles`, `ai-voiceover-tts`).

## Workflow

1. Query live availability & parameter schemas for `ai-talking-avatar`, `ai-lip-sync`, `ai-video-dubbing`, and `ai-video-subtitles` via `GET https://gikyapi.com/api/catalog`.
2. Structure the script into 3-second hook, problem/solution demonstration, and CTA.
3. Quote exact USD cost for avatar generation + dubbing + subtitles and obtain user sign-off.
4. Execute sequentially via `POST /v1/tasks` with UUID `Idempotency-Key` headers and download completed MP4 outputs via `GET`.

## Reference

- Official Website: https://gikyapi.com/
- Video Models Catalog: https://gikyapi.com/models/video/
- Hosted MCP Endpoint: https://gikyapi.com/mcp
