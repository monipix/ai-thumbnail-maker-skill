# Monipix: YouTube Thumbnail — Creator Recipes

## 1. A/B Test Two Tech Review Thumbnails
- Call `quote_thumbnail` with `niche: "tech"`, `composition: "product_hero"`, `model: "gpt-image-2"`, `count: 2`, `aspect_ratio: "16:9"`, `title_text: "WORTH IT?"`.
- After confirmation, call `create_thumbnail` and poll `get_thumbnail_status` respecting `pollAfterSeconds`.

## 2. Reference Face Reaction Thumbnail
- Upload the creator's headshot via `upload_thumbnail_reference`.
- Call `create_thumbnail` with `reference_image_url`, `niche: "vlog"`, `composition: "close_up_reaction"`, `model: "nano-banana-2-1"`.

## 3. Low-Credit Layout Draft
- Use `model: "seedream-5-5"`, `resolution: "1K"`, `count: 1` to validate framing and contrast before higher-resolution renders.
