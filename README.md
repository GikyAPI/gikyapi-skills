# Giky API — Generative Media Skills for AI Agents (`gikyapi-skills`)

**26 production-ready Agent Skills (`SKILL.md`)** for **Claude Code, Codex, Cursor, Gemini CLI, TypingMind, LobeHub, and OpenClaw/ClawHub** — powered by **[Giky API](https://gikyapi.com/?utm_source=github&utm_medium=gikyapi_skills)** (**103 live image, video, music, voice & 3D generation models** through one prepaid pay-as-you-go API and hosted MCP server `https://gikyapi.com/mcp`).

## 30-Second Free API Key Setup & Troubleshooting

1. Sign up free at **[gikyapi.com/register](https://gikyapi.com/register/?utm_source=github&utm_medium=gikyapi_skills)** (**20 free starter credits = `$0.20`**, no credit card required).
2. Open **Dashboard → API Keys**, create a `giky_...` key, and export `GIKY_API_KEY="giky_..."` (or authorize via OAuth when using the hosted MCP server).
3. **Troubleshooting**:
   - **Missing / HTTP 401 `GIKY_API_KEY`**: Verify `GIKY_API_KEY` is exported in your shell/MCP client config (do not leave placeholders like `YOUR_API_KEY`).
   - **HTTP 402 Insufficient Balance**: Free `$0.20` credits run Wan 3.0 480p (`$0.1786`), Nano Banana 3 (`$0.0286`), 3-Step E-Commerce Studio (`$0.14`), Suno V5 (`$0.0857`), and AI Voiceover TTS (`$0.0171`). Top up pay-as-you-go from `$5` (credits never expire) at [gikyapi.com/pricing](https://gikyapi.com/pricing/?utm_source=github&utm_medium=gikyapi_skills).

## Quick Install

```bash
# Install via Agent Skills CLI (RFC v0.2.0)
npx skills add https://gikyapi.com
# Or directly from this GitHub repository
npx skills add GikyAPI/gikyapi-skills
```

## Connect Giky API Hosted MCP Server

```bash
claude mcp add --transport http giky-api https://gikyapi.com/mcp
```

Or download the zero-dependency CLI & local Stdio MCP server:
```bash
curl -fsSLO https://gikyapi.com/cli/giky-cli.mjs
node giky-cli.mjs setup mcp --client all --mode hosted
```

## Included Skills (26 Total)

| Skill | Use Case | File |
| --- | --- | --- |
| `giky-api` | Core multimodal model discovery, schema inspection, cost estimation, and async execution via Giky API MCP/CLI/REST. | [`skills/giky-api/SKILL.md`](skills/giky-api/SKILL.md) |
| `giky-b2b-explainer-motion` | A B2B video editor needs a conceptual cutaway for a narrated workflow. Uses Giky API text-to-video with a live quote and an approval step. | [`skills/giky-b2b-explainer-motion/SKILL.md`](skills/giky-b2b-explainer-motion/SKILL.md) |
| `giky-brand-original-illustration` | A marketing team needs an original article illustration for an abstract concept. Uses Giky API text-to-image with a live quote and an approval step. | [`skills/giky-brand-original-illustration/SKILL.md`](skills/giky-brand-original-illustration/SKILL.md) |
| `giky-brand-template-adaptation` | A creative operations team needs to adapt a licensed campaign visual to a new placement. Uses Giky API image-to-image with a live quote and an approval step. | [`skills/giky-brand-template-adaptation/SKILL.md`](skills/giky-brand-template-adaptation/SKILL.md) |
| `giky-campaign-key-visual-parallax` | A brand editor needs restrained parallax from an approved key visual for an email or homepage teaser. Uses Giky API image-to-video with a live quote and an approval step. | [`skills/giky-campaign-key-visual-parallax/SKILL.md`](skills/giky-campaign-key-visual-parallax/SKILL.md) |
| `giky-catalog-detail-motion` | A merchandising editor needs a gentle movement shot of an approved texture or feature closeup. Uses Giky API image-to-video with a live quote and an approval step. | [`skills/giky-catalog-detail-motion/SKILL.md`](skills/giky-catalog-detail-motion/SKILL.md) |
| `giky-category-banner` | A retailer needs a visual that distinguishes a category on a collection page. Uses Giky API text-to-image with a live quote and an approval step. | [`skills/giky-category-banner/SKILL.md`](skills/giky-category-banner/SKILL.md) |
| `giky-event-motion-backdrop` | An event producer needs moving background footage for a stage or livestream overlay. Uses Giky API text-to-video with a live quote and an approval step. | [`skills/giky-event-motion-backdrop/SKILL.md`](skills/giky-event-motion-backdrop/SKILL.md) |
| `giky-game-store-atmosphere` | An indie studio needs an original mood clip while recording actual gameplay. Uses Giky API text-to-video with a live quote and an approval step. | [`skills/giky-game-store-atmosphere/SKILL.md`](skills/giky-game-store-atmosphere/SKILL.md) |
| `giky-landing-hero` | A product marketer needs a hero visual that leaves room for the page headline and CTA. Uses Giky API text-to-image with a live quote and an approval step. | [`skills/giky-landing-hero/SKILL.md`](skills/giky-landing-hero/SKILL.md) |
| `giky-listing-variants` | A merchandising team needs mockups for approved colorways before a photo shoot. Uses Giky API image-to-image with a live quote and an approval step. | [`skills/giky-listing-variants/SKILL.md`](skills/giky-listing-variants/SKILL.md) |
| `giky-marketplace-seasonal` | A marketplace seller needs a seasonal secondary image for an existing listing. Uses Giky API image-to-image with a live quote and an approval step. | [`skills/giky-marketplace-seasonal/SKILL.md`](skills/giky-marketplace-seasonal/SKILL.md) |
| `giky-paid-social-concepts` | A media buyer needs backgrounds for an A/B test across two paid-social angles. Uses Giky API text-to-image with a live quote and an approval step. | [`skills/giky-paid-social-concepts/SKILL.md`](skills/giky-paid-social-concepts/SKILL.md) |
| `giky-pdp-image-animation` | An ecommerce team needs a subtle movement test from an approved product photo. Uses Giky API image-to-video with a live quote and an approval step. | [`skills/giky-pdp-image-animation/SKILL.md`](skills/giky-pdp-image-animation/SKILL.md) |
| `giky-pitch-storyboard-keyframes` | An agency needs stills to present a proposed sequence before producing video. Uses Giky API text-to-image with a live quote and an approval step. | [`skills/giky-pitch-storyboard-keyframes/SKILL.md`](skills/giky-pitch-storyboard-keyframes/SKILL.md) |
| `giky-product-launch-reveal` | A launch lead needs a stylized teaser before the final product footage is ready. Uses Giky API text-to-video with a live quote and an approval step. | [`skills/giky-product-launch-reveal/SKILL.md`](skills/giky-product-launch-reveal/SKILL.md) |
| `giky-product-photo-prop-cleanup` | A product photographer needs a review copy with distracting props removed. Uses Giky API image-to-image with a live quote and an approval step. | [`skills/giky-product-photo-prop-cleanup/SKILL.md`](skills/giky-product-photo-prop-cleanup/SKILL.md) |
| `giky-real-estate-render-motion` | A property marketer needs movement from a client-approved architectural render. Uses Giky API image-to-video with a live quote and an approval step. | [`skills/giky-real-estate-render-motion/SKILL.md`](skills/giky-real-estate-render-motion/SKILL.md) |
| `giky-restaurant-social-loop` | A location marketer needs atmospheric footage for an event announcement. Uses Giky API text-to-video with a live quote and an approval step. | [`skills/giky-restaurant-social-loop/SKILL.md`](skills/giky-restaurant-social-loop/SKILL.md) |
| `giky-sku-lifestyle` | A merchant needs a PDP lifestyle hero using an approved packshot. Uses Giky API image-to-image with a live quote and an approval step. | [`skills/giky-sku-lifestyle/SKILL.md`](skills/giky-sku-lifestyle/SKILL.md) |
| `giky-social-static-to-motion` | A paid social team needs a motion version of an approved static concept. Uses Giky API image-to-video with a live quote and an approval step. | [`skills/giky-social-static-to-motion/SKILL.md`](skills/giky-social-static-to-motion/SKILL.md) |
| `giky-seedance-cinema-director` | Direct multi-shot cinematic AI videos with Seedance 2.5, Seedance 2.0 Fast, and Kling 4.0 via Giky API with exact cost estimation and budget fuses. | [`skills/giky-seedance-cinema-director/SKILL.md`](skills/giky-seedance-cinema-director/SKILL.md) |
| `giky-nano-banana-product-studio` | Create photorealistic e-commerce product shots, studio relighting, background swaps, and 4K upscales using Nano Banana 3, Seedream 5, and Magnific via Giky API. | [`skills/giky-nano-banana-product-studio/SKILL.md`](skills/giky-nano-banana-product-studio/SKILL.md) |
| `giky-ugc-avatar-dubbing-pipeline` | Build multilingual UGC ads with AI Talking Avatar, AI Lip Sync, AI Video Dubbing, and AI Video Subtitles through one Giky API key. | [`skills/giky-ugc-avatar-dubbing-pipeline/SKILL.md`](skills/giky-ugc-avatar-dubbing-pipeline/SKILL.md) |
| `giky-suno-udio-soundtrack-producer` | Compose commercial-ready background music, jingles, vocal-isolated stems, and foley SFX using Suno, Udio, and AI Sound Effects via Giky API. | [`skills/giky-suno-udio-soundtrack-producer/SKILL.md`](skills/giky-suno-udio-soundtrack-producer/SKILL.md) |
| `giky-3d-and-vector-brand-kit` | Generate editable SVG brand vectors, 3D product models, and virtual try-on previews with Giky API's specialized image-to-3D and vector endpoints. | [`skills/giky-3d-and-vector-brand-kit/SKILL.md`](skills/giky-3d-and-vector-brand-kit/SKILL.md) |

## Key Advantages for Agent Workflows

- **Zero-Spend Discovery**: Agents inspect `GET /api/catalog` and `get_model` for free before proposing a single paid task.
- **Explicit Cost Confirmation & `--max-usd` Budget Fuse**: Every skill enforces pre-submit price checks (`$1 = 100 credits`, starting from `$0.003429/image` and `$0.042858/sec`) and refuses surprise charges.
- **Idempotent Async Tasks**: Safe UUID `Idempotency-Key` retries + non-blocking polling + `$0.00` billing on failed tasks.

## Links

- Official Website: https://gikyapi.com/
- Live Model Catalog (103 models): https://gikyapi.com/models/
- Hosted MCP Server: https://gikyapi.com/mcp-server/
- MCP Server & CLI Repo: https://github.com/GikyAPI/gikyapi-mcp
- Support: support@gikyapi.com
