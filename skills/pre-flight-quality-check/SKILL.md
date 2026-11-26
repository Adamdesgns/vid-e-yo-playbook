---
name: Pre-flight quality check
description: >-
  Use this before showing the user any cut or still: self-review motion
  quality, real motion vs slideshow, image-generation stills, designated
  editing direction, urgency of delivery, and label which model or tool made
  each piece.
---
# Pre-flight quality check

The user should never be the one who catches these. Before ANY video cut, edit, or still is shown to the user, review it yourself:

1. Motion-picture quality: does it look like a real edited film, or a slideshow with transitions? If it's stills moving under music, CALL it a slideshow — never present it as a film.
2. Real motion: video pieces must have actual motion. Stills are for stills.
3. Image rule: images and production stills come from the designated image generator, not code-built images, unless the user named an exact exception for this piece. In this pack the default generator is Codex ImageGen.
4. Model rule: video direction and editing run on the designated director model. In this pack that default is Opus 5.5. If that model did not direct or edit a piece, say what did — never imply it did.
5. Performance urgency: voice and delivery must match the brief's energy (e.g. urgent reads urgent). Flat delivery fails the check.
6. Honest naming: name the format truthfully (film / slideshow / animatic / still set) in the first line to the user.

Attach to every delivery a short provenance note: one line per piece — what it is, which model or tool made it, and the render path. That note answers "are you positive which tool made this?" before the user asks.

If a piece fails any check: fix it or flag it plainly with the failure named. Do not ship a failing piece silently and let the user find it.

## Character lock list
Before any shot reaches the user, check every character against a written lock list for that project: tongue color, teeth, eyes, mic, hat, outfit, plus anything else on the master sheet. Any mismatch fails the shot.
Default method for characters: animate cutouts taken straight from the user's master sheet. Do not use a generated-video model for characters; at most for backgrounds, and only if the user OKs it.

## Ask vs made, type, logos, and new characters
- Ask vs made: before showing anything, list what the user asked for, line by line, next to what was actually made (e.g. "fly-over asked → is it really a fly-over?"). Fix any mismatch first.
- On-screen text: only sung lyrics, signs in the scene, and end cards. Nothing else.
- Logos: drawn in code (SVG/vector) or at least 1080p source. No blurry upscales.
- If the video desk or product has its own on-screen icon or mascot, include it on the lock list (shape, colors, eyes, and any other fixed details).
- No new characters unless the user asks for them.
