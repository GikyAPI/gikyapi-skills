---
name: giky-suno-udio-soundtrack-producer
description: Compose commercial-ready background music, jingles, vocal-isolated stems, and foley SFX using Suno, Udio, and AI Sound Effects via Giky API.
---

# Suno, Udio & Foley Audio Producer (Giky API)

Generate custom soundtracks, ad jingles, voiceovers, and video foley using **[Giky API](https://gikyapi.com/)** (`udio` from `$0.003215/track`, `suno` v4.5/v5 at `$0.085715/track`, `ai-sound-effects`, `ai-vocal-isolator`, `ai-voiceover-tts`).

## Workflow

1. Inspect `udio`, `suno`, and `ai-sound-effects` schemas via `get_model` / `GET https://gikyapi.com/api/catalog`.
2. Define BPM, genre, instrumentation, vocal/instrumental flag, and target duration.
3. Present exact track pricing from the live catalog and request approval before calling `create_task`.
4. Poll `GET /v1/tasks/{id}` and download the resulting MP3/WAV track.

## Reference

- Official Website: https://gikyapi.com/
- Music & Audio Models: https://gikyapi.com/models/music/
