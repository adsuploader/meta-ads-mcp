---
name: carousel-ads
description: Use when the user says "make a carousel", "build carousel ads from these images", "swipeable ad", "put these products in a carousel", "different headline or link on each card", or wants to change the card text of a live carousel.
---

# Carousel ads

A carousel shows 2 to 10 cards people swipe through, in the order you set. Each card is an image or video and can have its own headline, description and link.
Use a carousel when order matters (a story in steps) or each card points somewhere different (several products).

## Carousel, Multi Media or flexible?

| Need | Use |
| --- | --- |
| Swipe order you control, text and link per card | Carousel (this skill) |
| Text and link per asset, no swipe order | Multi Media (multi-media-ads skill) |
| One message for all assets, Meta picks the format | Flexible (multi-media-ads skill) |

## 1. Get the media

- Import or upload the cards first (launch-from-folder skill) and keep the `batchId`.
- Mixed images and videos in one carousel are fine.
- Placement sizes per card work too: upload `card1_4x5.jpg` and `card1_9x16.jpg` and the pair becomes one card that adapts to each placement.
- You cannot put a carousel, flexible or Multi Media ad inside a carousel, or use media from another ad account.

## 2. Plan the cards with the user

Write a short table before building: card number, file, headline, description, link, CTA.

- Card order in `cards` is the swipe order.
- A carousel takes one overall headline and one description. Several primary texts (`bodies`) are allowed.
- Several overall headlines or descriptions warn at preview and are refused at create. Use per-card text instead.
- When every card has a size pair, the carousel launches as a placement-variant carousel and uses only its first primary text. Preview warns `CAROUSEL_PRIMARY_TEXT_LIMITED`.

## 3. Build the request

Carousels sit on top of a normal launch body. Copy settings from a proven ad with `copyFromAd`, or use `adPresetId`.

```json
{
  "accountId": "act_123",
  "uploadId": "batch_abc",
  "copyFromAd": "120210000000000001",
  "campaign": { "id": "120210000000000100" },
  "adSet": { "name": "Carousel | best sellers" },
  "carousel": [{
    "name": "Best sellers",
    "cards": ["mug.jpg", "tote.jpg", "cap.jpg"],
    "headlines": ["Our best sellers"],
    "bodies": ["Three favourites, one swipe."],
    "descriptions": ["Free returns"],
    "cta": "SHOP_NOW",
    "link": "https://example.com/best-sellers",
    "urlTags": "utm_content=carousel_best_sellers",
    "cardTexts": [
      { "name": "mug.jpg", "headline": "The mug", "description": "Dishwasher safe", "link": "https://example.com/mug" },
      { "name": "tote.jpg", "headline": "The tote", "link": "https://example.com/tote" },
      { "name": "cap.jpg", "headline": "The cap", "link": "https://example.com/cap", "callToAction": "LEARN_MORE" }
    ]
  }],
  "options": { "status": "PAUSED" }
}
```

- `cards` takes 2 to 10 file names from the batch.
- `cardTexts` match cards by `name`. A blank card field falls back to the carousel's own text and link.
- Several carousels go in one request as several entries in `carousel`.
- CTAs are Meta enum values such as `SHOP_NOW` and `LEARN_MORE`, not labels.

## 4. Preview and check

1. `ads_preview` with the body. Create paused unless the user says otherwise.
2. Show each carousel's cards in order with their headline, description and link, plus the shared primary text, CTA, budget, destination and identity.
3. Read every warning. Fix refused multi-headline setups before create.
4. Check each card's link opens the right page on mobile.

## 5. Note, then create or queue

Write a note with the evidence and the expected effect, for example:

> Carousel of the 3 best sellers by purchases last 30 days (mug 41, tote 33, cap 27). Each card links to its own product page. Copies the settings of ad 120210000000000001. Expect a higher link CTR than the single-image ads in this ad set; review on Dec 12.

- `launch.mode: "approval"`: `ads_create` with the body plus `reason` and `runTitle`. Share the returned `url`.
- `launch.mode: "allowed"`: show `LAUNCH_GOES_LIVE` and the note, wait for a clear yes, then `ads_create`. Poll `ads_get_job { jobId, compact: true }` after `still_running`.
- To finish in the web app: `ads_save_build { accountId, name, notes, spec }` and share the link.

## 6. Change the text of a live carousel

Text and link edits keep the ad ID. Use `ads_edit_preview` with `set_creative`:

```json
{
  "accountId": "act_123",
  "runTitle": "Carousel card copy",
  "operations": [{
    "op": "set_creative", "level": "ad", "id": "120210000000000555",
    "primary_text": "Three favourites, one swipe. Free returns.",
    "cards": [{ "card": 2, "headline": "The tote, now in green", "description": "Back in stock" }],
    "reason": "Card 2 has the lowest CTR of the three (0.6% vs 1.4% avg, Nov 24 to 30). New headline names the restocked colour."
  }]
}
```

- Card numbers start at 1. Per-card `link` works on plain carousels only; placement-variant carousels refuse it.
- A single `headline` or `description` on a carousel is refused. Use `cards`.
- Show `ENGAGEMENT_RESET`: likes, comments and shares stay with the old post.
- To change a card's image or video, launch a new carousel instead.
- Follow the edit-live-campaigns skill for apply, review mode and undo.

Prelaunch checks: see the launch-like-my-best-ad skill, `references/prelaunch-qa.md`.
