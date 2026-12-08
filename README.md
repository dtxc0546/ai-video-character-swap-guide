# AI Video Character Swap & Motion Transfer Workflow Guide

A practical reference for creators, editors, and indie developers working with **video-to-video character swap**, **outfit swap**, **product replacement**, and **motion transfer** models (such as **Kling 4.0 Flash** and **Wan 3.0**).

> Looking for a ready-to-use browser studio with pre-rendered HD 720p previews and one-time credit packs (no monthly subscription)? Try **[MotionSwap](https://motionswap.org/)**.

---

## 1. Choosing the Right Video Remix Mode

| Mode | What Changes | What Stays Locked | Best For | Try Online |
| --- | --- | --- | --- | --- |
| **Character / Body Swap** | Full performer (face, hair, build, outfit) | Choreography, camera movement, lighting, background | UGC ad reshoots, persona swaps | [Body Swap AI](https://motionswap.org/body-swap-ai) |
| **Product & Object Swap** | Held bottle, gadget, or prop | Actor, hand grip, finger occlusion, camera | E-commerce video ads, packshots | [MotionSwap Studio](https://motionswap.org/) |
| **Outfit Swap** | Clothing, outerwear, fabrics | Performer's face, hair, body motion, location | Fashion reels, lookbooks, virtual try-on | [Outfit Swap AI](https://motionswap.org/outfit-swap-ai) |
| **Scene & World Swap** | Entire background + ambient relighting | Performer, expressions, outfit, camera rhythm | Studio-to-location swaps, travel backdrops | [MotionSwap Studio](https://motionswap.org/) |
| **Motion Transfer** | Stylized 3D, anime, or mascot avatar | Skeleton posture, dance steps, hand rhythm | Virtual influencers, dance trends | [AI Motion Transfer](https://motionswap.org/motion-transfer) |
| **Face Swap** | Facial identity & expressions only | Hair, outfit, body posture, scene | Talking-head localization, close-ups | [MotionSwap Studio](https://motionswap.org/) |

---

## 2. Driving Video & Reference Image Specs (Best Practices)

Clean inputs dramatically reduce flicker and failed renders:

- **Driving clip length:** `3–15 seconds` (`5s` clips render fastest and maintain the cleanest limb continuity).
- **Format:** Standard `MP4 (H.264)` or `MOV`, under `50 MB`.
- **Framing:** Single clearly visible performer, steady camera (tripod/gimbal), minimal foreground occlusion.
- **Reference image (`JPG / PNG / WebP`, `< 10 MB`):**
  - **Character Swap:** Front-facing full-body or 3/4 portrait with clear lighting.
  - **Outfit Swap:** **Garment-only flat-lay photo** (no person or face in frame so the model keeps the original performer's identity).
  - **Motion Transfer:** Full-body character sheet in a relaxed A-pose (arms slightly away from the torso).
  - **Product Swap:** Clean front-facing packshot on a solid white background, no hands or reflections.

Don't have a driving clip ready? Browse hosted 5-second clips on **[MotionSwap Video Swap Templates](https://motionswap.org/templates)**.

---

## 3. Quick FFmpeg Commands to Prep Driving Clips

Trim a long video to a clean 5-second 720p H.264 MP4 with `faststart` (for instant web upload & metadata probing):

```bash
ffmpeg -ss 00:00:02 -t 5 -i input.mov \
  -vf "scale=-2:720" \
  -c:v libx264 -preset medium -crf 20 -pix_fmt yuv420p \
  -movflags +faststart \
  -an driving-clip-5s.mp4
```

Extract a clean `640x360` poster frame at `t=2.0s`:

```bash
ffmpeg -ss 2.0 -i driving-clip-5s.mp4 \
  -frames:v 1 -vf "scale=640:360:force_original_aspect_ratio=increase,crop=640:360" \
  -q:v 4 poster.jpg
```

---

## 4. Workflow Comparisons & Pricing Notes

- **[Higgsfield Genjutsu Alternatives Compared](https://motionswap.org/higgsfield-genjutsu-alternative)** — Side-by-side look at MotionSwap, Viggle AI, Kling Motion Control, Pika/PixVerse, DomoAI, and Openjutsu (ComfyUI).
- **[Kling Motion Control vs. Higgsfield Genjutsu](https://motionswap.org/kling-motion-control-vs-higgsfield-genjutsu)** — When to use performance retargeting vs. in-scene video replacement.
- **[MotionSwap Pricing & Credits](https://motionswap.org/pricing)** — Pay-as-you-go one-time credit packs (`$9.99 / 80 credits`, `$19.99 / 180 credits`, `$39.99 / 400 credits`), no monthly subscription, automatic credit refunds on failed renders, and 72-hour auto-deletion for private uploaded clips.

---

## License

Guide & FFmpeg snippets released under MIT License. MotionSwap is an independent web studio (`motionswap.org`) and is not affiliated with Higgsfield AI.
