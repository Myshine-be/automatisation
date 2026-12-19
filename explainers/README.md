# Daily explainer videos → WhatDoYouDoNow channels

This folder is the hand-off between the video maker (ChatGPT) and the publisher (Claude).

## For the video maker: how to deliver a video

Put **one video per day** in `explainers/inbox/`, together with a metadata file that has the same name:

```
explainers/inbox/2026-12-15_how-to-use-airtags.mp4
explainers/inbox/2026-12-15_how-to-use-airtags.json
```

- **File name:** `YYYY-MM-DD_short-slug`. The date is the day the video should be posted. Use only lowercase letters, digits and hyphens.
- **Video:** MP4 (H.264 + AAC), vertical 1080x1920, 15 to 90 seconds, under 100 MB. Use spoken English for a US audience.
- **Metadata (`.json`):**

```json
{
  "title": "How To Find Lost Items With AirTags",
  "topic": "tech how-to",
  "summary": "One or two sentences about what the video explains.",
  "hook": "The first line people hear or see",
  "hashtags": ["airtag", "iphonetips", "howto"]
}
```

`title` and `summary` are required. Everything else is optional; Claude writes the captions per platform.

## For the publisher (Claude)

- Every day, take the oldest video in `inbox/` that is not yet in `posted.json`.
- Schedule it through Metricool (brand 8832947) on Instagram Reels, TikTok and YouTube Shorts. Also post to Facebook if a Facebook page is connected.
- Post time is 10:30 Europe/Brussels (04:30 US Eastern), one per day (Mo, 19/12/2026; was 22:00).
- The media URL is `https://raw.githubusercontent.com/Myshine-be/automatisation/main/explainers/inbox/<file>.mp4`.
- After scheduling, add an entry to `posted.json`: `{file, scheduled_for, networks, post_ids}`.
- Do not delete videos. The repo is public, so never put secrets or private data here.

## Channel watermark

Every new video must include the burned-in text `@dailyexplainedbyana` throughout, including the opening and ending. Use small readable semi-transparent white lettering with a subtle dark shadow. Keep it inside safe margins and clear of captions, titles, Canary, essential demonstration objects and platform interface regions. Verify the placement in beginning, middle and ending frames before delivery. Apply this to fallback videos too. Previously scheduled or posted videos do not need replacement for this change.

## Brand (from 18/12/2026)
Explainers are posted ONLY on the separate Metricool brand **Dailyexplainedbyana** (brand id 8917569), on whatever networks are connected there. They no longer go to the WhatDoYouDoNow brand (8832947), which is only for The Silent City.

## Ana voice delivery

Use the original Ana US voice from text-to-speech.online, keeping its natural pitch and timbre. For new videos aim for approximately 8% faster speech, conversational phrasing and shorter excessive pauses. Do not substitute Jenny, Aria or Michelle. Use pitch-preserving tempo adjustment if needed, retime captions and beak animation, and verify intelligibility. Keep previously published or scheduled videos unchanged.
