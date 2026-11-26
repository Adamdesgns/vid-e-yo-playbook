---
name: promo-video-workflow
description: >-
  Use this when the user sends a product link or name and wants a launch/promo
  video.
---
# Promo video workflow

1. Fetch the product site and its key pages. Save the real logo, copy, brand colors, fonts, real app screens, desktop captures (2880x1800) and mobile captures (1170x2532). Use only real content and never invent numbers, reviews, clients or claims.
2. Look at the logo. A character with eyes gets eye moves. A plain logo or a photo of a person gets a Pop or scale-pop intro, and no eyes are ever added.
3. Write a ~30s storyboard of 6-8 shots at about 120 BPM, with cuts on beats.
4. Render 1920x1080 light-mode stills for every shot (HTML/CSS plus headless Chromium) and a contact sheet. Pin every screen to its source aspect ratio with object-fit. Phones show mobile content and laptops show desktop content. Measure the ratios.
5. View every still and fix anything clipped, overlapping or stretched. Show the user the contact sheet with any content-fit notes, then wait for approval. Never change the design without asking.
6. After approval, render the MP4 (H.264 yuv420p + AAC, faststart, about -14 LUFS, peak at or below -1 dBFS). Synthesize a fresh, clean, upbeat major-key track in code, never spooky or goofy. Use pops, word slams and smooth keynote moves.
7. Verify the file: check it with ffprobe, view frames from every shot and either side of each cut, check the aspect ratios during motion, check the beats, and run an independent video review. Fix any failures and never ship something that fails.
8. Deliver the MP4 with no watermark, credit line or bot end card.
