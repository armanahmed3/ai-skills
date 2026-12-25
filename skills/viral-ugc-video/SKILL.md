---
name: viral-ugc-video
description: Generate a viral short-form UGC/product video package — hooks, a timed 30-second script with shot list, AI video generation prompts per shot, captions, CTA and a posting checklist. Use when the user says "make a UGC video", "viral video", "product video ad", "TikTok/Reels/Shorts ad", "video script", "AI video prompt", or wants a short-form ad for a product, app or service.
---

# Viral UGC Video

Turn one product into a ready-to-shoot (or ready-to-generate) 30-second UGC ad:
hook options, a timed script, a shot list, copy-paste AI video prompts for every
shot, on-screen captions, a CTA, and a posting checklist. Works for filming on a
phone, hiring a creator, or generating with AI video tools (Google Flow/Veo, Runway,
Kling, Pika, CapCut).

## When to use

- "Make a viral UGC video for my product"
- A product/app/service needs a TikTok, Reels or Shorts ad
- The user has a product photo/link and wants hooks + script + prompts
- A brand wants creator-style ads without a shoot day
- An existing ad is flat and needs a stronger first 3 seconds

Do not use for: long-form YouTube scripts (>90s), brand films, or anything needing
medical/financial outcome claims the product cannot prove.

## Inputs

Ask only for what is missing; never block on all of them. Defaults in brackets.

1. **Product** — name, what it does, price if it should appear on screen
2. **Audience** — who buys it, their #1 pain in their own words
3. **Platform** — TikTok / Instagram Reels / YouTube Shorts [all three, 9:16]
4. **Proof** — real reviews, ratings, sold-out/restock, demo-able result [none = demo only]
5. **Offer + CTA** — discount, free trial, link in bio, comment keyword [link in bio]
6. **Face/voice** — creator on camera, hands-only, or AI presenter [hands + voiceover]
7. **Reference** — product photo/logo that must stay exact, if generating with AI

## Workflow

1. **Find the pain angle first.** Write the buyer's problem in one sentence as they
   would say it ("my makeup never fully comes off at night"). Every hook must hit
   that sentence. If the user gave proof (reviews, sell-outs), the angle may use it;
   never invent proof.
2. **Write 5 hooks, rank them.** Each hook ≤ 12 words, spoken in the first 3 seconds,
   one of: pain call-out, "sold out twice so I tried it", mistake/myth, before/after
   tease, "things I wish I knew", direct demo ("watch this melt"). Mark the winner
   and say why in one line.
3. **Build the 30-second timed script** in 5 beats:
   - 0–3s Hook (face/product in frame immediately, no logo intro)
   - 3–10s Problem shown, not told
   - 10–20s Demo — the product doing the one thing, close-up
   - 20–26s Result + one proof line (real only)
   - 26–30s CTA — one action only
   Dialogue is written exactly as spoken, short sentences, natural UGC tone.
4. **Shot list per beat:** shot size, camera movement, what hands/face do, product
   position, lighting, background. Vertical 9:16, product never covered, label readable.
5. **AI video prompt per shot** (copy-paste ready), each containing: subject/presenter
   lock (same face/outfit every shot), action, environment, lighting, camera move,
   exact dialogue in quotes, duration, and a negative prompt (no warped hands, no
   extra fingers, no changing label/logo, no subtitles burned in, no cartoon look).
   If a product photo is supplied: "preserve the exact product, label text and logo
   from the reference image; only background and camera change."
6. **Captions + on-screen text:** burned-in caption lines per beat (≤ 6 words each),
   hook text overlay for silent viewers, end-card text with product + CTA.
7. **Posting checklist:** cover frame (hook text readable as thumbnail), caption with
   keyword first line, 3–5 hashtags (niche + problem + product type), pin a comment
   question, reply to first comments within 1 hour, AI-content label on if AI-generated,
   post time for the audience's timezone.
8. **One-variable iteration note:** if it flops, change only the hook first, repost
   after 48h; then thumbnail text; then CTA. Never change everything at once.

## Output format

```
## Angle
<one-sentence pain angle>

## Hooks (ranked)
1. <winner> — why
2–5. ...

## 30s script + shot list
| Time | Dialogue (exact) | Shot | On-screen text |
...

## AI video prompts (copy-paste)
Shot 1: <prompt>  Negative: <negative prompt>
...

## Captions & posting
Caption: ...  Hashtags: ...  Cover text: ...  Checklist: ...
```

## Quality checks

- [ ] Hook lands in ≤ 3 seconds and names the pain or the demo
- [ ] Product visible in the first frame; label readable in the demo beat
- [ ] Dialogue sounds like a person, not an ad read; total spoken words ≈ 65–80
- [ ] Every claim traces to user-supplied proof or a visible demo
- [ ] One CTA only; price/offer matches what the user gave
- [ ] AI prompts lock presenter + product across shots; negatives included
- [ ] Captions work with sound off

## Guardrails

- **No invented claims, results, reviews, sales numbers or before/after outcomes.**
  If proof was not supplied, the script demos — it does not promise.
- No medical, weight-loss, income or cure claims; no fake urgency ("only 2 left")
  unless the user confirms it is true.
- Preserve the real product, label and logo exactly when generating; never redesign
  packaging or invent a brand for a real product.
- Disclose AI generation where the platform requires it (AI label on TikTok/Reels).
- Do not imitate a real named creator's face/voice without their consent.
- Prices, discounts and links come from the user only.

## Example invocation

> Use viral-ugc-video: product is "Oh So Cherry" cleansing balm, Rs 2,380,
> audience women 22–35 who wear makeup daily, pain: makeup never fully comes off,
> proof: 4.78 stars, 533 reviews, keeps selling out. Platform: TikTok + Reels.
> Hands-only + voiceover. CTA: link in bio.

## Example output (abridged)

**Angle:** "My makeup never fully comes off at night — until this balm melted it in one pass."

**Hooks (ranked)**
1. "Sold out twice, so I finally tried Oh So Cherry." — real sell-out proof + curiosity
2. "Your cleanser is leaving half your makeup on."
3. "Watch a full face of makeup melt in 10 seconds."
4. "I stopped double-cleansing. Here's why."
5. "POV: the balm everyone keeps restocking."

| Time | Dialogue | Shot | On-screen text |
|---|---|---|---|
| 0–3s | "Sold out twice, so I finally tried it." | Jar held to camera, label readable | Sold out twice?! |
| 3–10s | "My makeup never fully came off at night." | Cotton pad with leftover makeup | Still dirty after washing |
| 10–20s | "One scoop. It melts everything — even mascara." | Close-up: balm melt, massage, rinse | One scoop. One pass. |
| 20–26s | "Clean skin, no tight feeling. 533 reviews, 4.78 stars." | Bare skin close-up, jar beside | 4.78★ · 533 reviews |
| 26–30s | "Link in bio before it sells out again." | Jar tap, point down | Link in bio |

**AI prompt — Shot 3 (demo):** "Vertical 9:16 close-up, woman's hands scooping pink
cleansing balm from a labelled jar (preserve exact jar, label text and logo from
reference), balm melting on skin, makeup dissolving, bright bathroom window light,
slow push-in camera, photorealistic, 6 seconds. Dialogue (voiceover): "One scoop.
It melts everything — even mascara." Negative: warped hands, extra fingers, changed
label, blurry text, cartoon, subtitles."

**Posting:** Caption starts "the cleansing balm that keeps selling out 👀" ·
#cleansingbalm #makeupremoval #skincareroutine #ugc · cover text "Sold out twice?!"
· pin comment "Double cleanse or one balm?" · AI label on if generated.
