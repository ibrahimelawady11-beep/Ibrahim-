# AI Film Production

Reusable methodology for producing AI video of any kind: character series, ads,
music clips, explainers, short films. Built from the Everygen three-mistakes
method (grey character sheet, location sheet, directed shots), current video
model research, and open-source editing practice (verified 2026-12-13).
Tool names, limits and prices change every few months: keep the principles
fixed and re-verify tool numbers inside the product before each production.

## Core principle: the model has no memory

Every generation rebuilds the scene from zero. Consistency never comes from a
longer description; it comes from three locked layers made before any shot:
a character sheet, a location sheet, and physical directing language in every
prompt. Vague adjectives (`cinematic, epic, beautiful lighting, 8K, HDR`)
render nothing measurable. Replace them with facts: shot size, lens in mm,
f-stop, light source and direction, one film stock, one grade.

## 1. Build the continuity bible before generating

Four sheets per project, made as stills first:

- **Character sheet** per character (below).
- **Wardrobe sheet** per outfit, including which side accessories sit on.
- **Location sheet** per place (below).
- **Look sheet**: aspect ratio, lens kit, film stock, grade, grain, fps,
  time of day, light direction.

Plus frozen text blocks pasted verbatim into every prompt; only action and
camera change between shots:

```text
IDENTITY LOCK (35-55 words): [name/age/build], [face shape, eyes, brows,
nose, mouth], [hair colour/texture/length/style], [skin tone], [2-3
distinguishing marks with side], [signature accessory].
Do not change face, hair, marks or proportions.

LOCATION LOCK: [place], [3-5 anchor objects with positions],
[palette/materials], [light source] from camera [left/right], [time of day].
Do not move anchors.

LOOK LOCK: [aspect], [lens kit], [film stock + grade], [grain], [fps].
```

### Character sheet: 3-4 large grey panels, one job per panel

A cluttered sheet on white (many small faces, expressions, gestures, colour
swatches, labels) hurts consistency: each small face is a slightly different
person, so the model receives conflicting references and each panel gets too
few pixels. Use 3-4 large panels on seamless neutral mid-grey
(`#b0b0b0` to `#808080`), even soft frontal studio light, no text:

- Panel 1: straight-on face close-up, above hair to upper chest, eyes into
  lens, calm expression.
- Panel 2: true 90-degree profile close-up at the same scale (a three-quarter
  view does not give the same geometry).
- Panel 3: front outfit view, base of neck to below shoes, **head outside
  the frame** — a small face in a full-body panel conflicts with the close-up.
  Describe the crop physically: "The top edge of the frame cuts across the
  neck; the collar is the topmost thing visible."
- Panel 4: rear outfit view, same crop and stance.

Rules: grey, not white (white pushes a bright catalogue look and swallows
light clothing edges; a busy or dramatic background gets copied into later
shots). No expression grid in the identity sheet; make a separate reference
when a scene needs a specific expression or gesture. One fixed outfit per
sheet, described fully (fabric, colour, collar, closures, fit, shoes); a new
outfit means editing the approved sheet and re-checking it. A hand-held prop
gets its own sheet. Pick one legal face and stop exploring; never chain
references from the last generated image, errors compound — always return to
the approved sheet.

```text
Character reference sheet, 4 equal vertical panels in one row, thin gutters,
seamless neutral mid-grey background (#b0b0b0) in all panels, even soft
frontal studio light, no text, no labels, no watermark.
IDENTITY: [face, eyes, brows, nose, mouth, skin, hairline, hair, marks].
Same person in every panel. Do not beautify or stylize.
CLOTHING: [each garment: fabric, colour, collar, closures, fit, shoes].
PANEL 1: straight-on face close-up, above hair to upper chest, eyes into
lens, calm expression. PANEL 2: true 90-degree profile close-up, same scale.
PANEL 3: front outfit view, base of neck to below shoes, head outside frame.
PANEL 4: rear outfit view, same crop and stance, head outside frame.
```

### Location sheet: treat the place as a character

Describing a room in words gets reinterpreted every shot; a location sheet
is a record of facts that do not change. Minimum four elements, empty of
people where possible:

1. Wide establishing view: full geography, walls, furniture, scale.
2. Second angle ~90 degrees away, so reverse and over-the-shoulder shots
   know what is behind the camera.
3. Close-up of one landmark the viewer would notice moving. Cap the place at
   3-5 anchor objects total.
4. One light-direction line repeated verbatim, e.g. `warm lamp light from
   camera left`. Eyes catch shadow direction before furniture count.

One sheet per distinct place, not per scene. Do not regenerate it mid-scene,
but do upgrade the reference with the best real frame you generated. Start
each shot from the reference angle matching the shot list. Reference-slot
budget: location first, character second, prop last — a drifting room ruins
every shot inside it.

## 2. Storyboard and animatic before video

- Generate a still keyframe for every shot first (start frame, plus end frame
  for complex motion, transformations or match cuts). Three to five still
  alternatives cost far less than fixing one video.
- Assemble an animatic: stills on real timings with temporary voiceover and
  music. Approve rhythm and shot durations before generating motion.
- Test the hardest shot first (two faces together, hand holding a product,
  a turn, a big camera move). If it fails, re-split the shot before spending
  the budget on the rest.
- Keep generated clips short even when the tool allows 30s: 3-6s per shot,
  8-10s for stable dialogue. Long clips drift in face, hands and wardrobe,
  and failures cost more.

## 3. Direct every shot physically

Shot formula:

```text
[Shot size + angle] + [Subject + wardrobe] + [One clear action] +
[Setting + atmosphere] + [One camera movement + speed] +
[Lens + aperture/DOF + lighting] + [Film stock / grade] + [Aspect, fps]
```

One action and one camera move per clip. Pan + zoom + orbit in five seconds
produces distortion. Always give speed and a spatial anchor.

Shot sizes: EWS (environment, tiny figure), WS/FS (full body + setting),
MWS/cowboy (mid-thigh up), MS (waist up), MCU (chest up), CU (face fills
frame), ECU (one detail). Angles: eye level, low, high, over-the-shoulder,
Dutch tilt, top-down. Shot size is not zoom.

Lenses (focal length sets background compression, shot size sets framing):
14-24mm architecture/establishing, 24-35mm master and walk-and-talk,
35-50mm natural dialogue, 50-85mm portrait, 85-135mm beauty/emotion,
100mm macro detail. `f/1.4-f/2.8` shallow DOF and bokeh, `f/4-f/5.6`
balanced, `f/8-f/16` deep focus.

Camera moves models execute: slow dolly push-in/out, truck/tracking,
pan/tilt, pedestal, crane, slow orbit 15-180 degrees, handheld follow with
subtle float, whip pan, rack focus, static locked-off. Add speed
(`slow, steady, at walking speed`) and what stays fixed: `keep subject
anchored, consistent identity, wardrobe and light direction throughout`.
Meaning: push-in intimacy/threat, pull-out isolation/reveal, tracking
momentum, orbit awe, crane-up triumph, handheld realism/anxiety.

Lighting: name source, direction and quality, never mood alone.

```text
soft key light from camera left at 45 degrees, dim fill from camera right
at one-third key intensity, thin warm rim light on hair and shoulder
separating subject from dark background, visible falloff
```

Key defines shape, fill sets shadow depth (2:1 gentle, ~4:1 dramatic,
8:1+ noir), rim separates subject from background. Ready phrases:
golden hour `warm low sun from camera right, long soft shadows, gentle
lens haze, cool shadow tones`; blue hour `cool twilight ambient, faint warm
practicals`; neon `magenta neon key from camera right, cyan bounce from wet
pavement, hard shadow edges`; practical `single warm table lamp 3000K as
key, cool 5600K window spill behind, deep falloff into corners`.

Film stock: one stock + one grade + one texture, and describe the physical
effect in 2-3 traits (models know effects better than LUT names):

```text
Kodak Portra 400 emulation, warm flattering skin tones, soft contrast,
fine grain, softly rolled-off highlights
Kodak Vision3 500T, slightly cool shadows, teal-and-orange grade,
warm skin against deep teal shadows
shot on 16mm film, coarse grain, slightly soft, muted vintage colour
anamorphic lenses, oval bokeh, horizontal blue flares, 2.39:1
```

Fix aspect ratio from the start (`9:16` reels/TikTok, `16:9` YouTube,
`2.39:1` anamorphic, `4:5` feed) and `24fps` for cinematic motion. Never
ask the video model to render Arabic text, logos or exact typography:
generate clean space and add text in the edit.

Full shot template:

```text
Medium close-up, eye level, 50mm prime, f/2.8, shallow depth of field.
[IDENTITY LOCK verbatim] [one action] in [LOCATION LOCK verbatim].
Slow dolly push-in at walking speed, subject stays centred.
Soft key from camera left, dim fill from right, warm rim on hair.
Kodak Vision3 500T look, teal-and-orange grade, fine 35mm grain,
rolled-off highlights. 9:16 vertical, 24fps. No text, no watermark.
Maintain consistent identity, wardrobe, light direction and spatial
continuity throughout the shot.
```

## 4. Generate: image-to-video by default

Strength order for identity: one long take > built-in character references
(Elements/Ingredients/References) > first+last frame chaining > extend from
last frame > repeated text description alone.

- Image-to-video is the production default: the approved still decides
  identity, wardrobe, place and framing; the video prompt describes **motion
  and camera only**, never re-describes appearance. Fixing a still is cheaper
  than re-rolling video. Text-to-video is for exploration or one-off shots.
- One reference image = one job (face, outfit, place or prop). Match reference
  crop to shot size: face close-up for close shots, full body for wide.
- Reference weight: raise it when the face drifts, lower it when the
  reference pose/background gets copied into every shot.
- A seed fixes starting noise, not identity across scenes. Use the same file
  and seed as a helper layer, never as the solution.
- Chain shots with the last accepted frame as the next start frame, or
  multi-keyframes where supported. Do not rely on the prompt alone.
- Repair before regenerating: local/inpainting edit of the clip first, full
  re-roll last. Avoid long close-ups of two interacting hands; cut to an
  insert. Face-restore can change identity — use lightly and compare with
  the sheet. Upscale never fixes a deformed hand.
- Keep a production log per shot: model, references, prompt, seed, attempts,
  rejection reasons. This turns luck into a repeatable process.

### Tool choice by content (verify current limits/prices before use)

- Fixed character / series: Kling (saved Elements, multi-keyframes, local
  edit) as default engine; Seedance for the most complex multi-reference
  scenes; Vidu as economical reference option.
- Ad / product hero shots: Seedance or Kling with strict first/last frames;
  Veo Fast for quick social versions with good native audio; Luma when
  HDR/EXR and grading control matter more than audio.
- Music clip: Kling/Seedance for scenes and movement, cut on the beat in
  the edit; Runway Act-Two or Wan Animate to transfer a real performance to
  a character; Pika for short effects/transitions, not as sole engine.
- Explainer: motion graphics, screen recording and clear captions first;
  cheap draft models (Veo Lite, MiniMax H3-Lite) for illustrative inserts.
- Drafts cheap, finals strong: draft on a lite model, finish on the strong
  one; this cuts average cost 30-50%.
- Open/local models: Wan 2.2 is the cleanest commercial licence
  (Apache-2.0); LTX for native audio and LoRA training under its revenue
  cap; HunyuanVideo and MiniMax open weights carry territory restrictions —
  check country of operation and publication. "Open" never means
  licence-free; check code licence, weights licence and voice licence
  separately.

Budget rule: accepted-shot cost = attempt price x attempts + stills +
upscale/repair. Plan ~3 attempts for a simple one-character shot, ~5 for two
fixed characters or product+dialogue, 8-10 for complex motion/hands. Safe
planning: $3-6 per accepted 10s social shot, $6-12 for publishable fixed
characters, $15-35 for hero/ad 1080p+ shots (December 2026 reference).

## 5. Audio: separate, controlled, licensed

- For Arabic/dialects and brand names, generate voiceover separately and
  build shot timing on it; built-in dialogue is unreliable for dialect.
  One speaker per shot; never dub external audio over lips moving to other
  words. Prefer one narrator + synced captions + silent companions.
- TTS with a commercial licence: ElevenLabs (voice design for an original
  fixed voice) or Fish Audio; open option Chatterbox Multilingual (MIT,
  Arabic). Licence traps: XTTS-v2 and F5-TTS weights are non-commercial;
  Kokoro/Qwen3-TTS are commercial but have no Arabic; edge-tts is drafts
  only. Design an original voice; never clone a real person without rights.
- Clean and mix: DeepFilterNet/RNNoise for noise (not before ASR), Demucs
  (MIT) to separate voice/music, sidechain ducking under voice, loudnorm
  two-pass to about -14 LUFS, true peak <= -1 dBTP for social.
- Music/SFX: YouTube Audio Library (YouTube-safe, do not assume TikTok),
  Pixabay, Freesound CC0/CC-BY only, Mixkit, Sonniss. Keep a licence log:
  file, source, licence, date for every audio asset.

## 6. Captions and programmatic editing

- Script known in advance: align the script text (forced alignment) or take
  word timestamps from faster-whisper (MIT); never trust raw ASR text for
  dialect. WhisperX has no default Arabic alignment model; the MMS aligner
  model is CC-BY-NC — swap models before commercial use.
- Build ASS with pysubs2 (MIT): 3-5 words per line, karaoke `\k`
  word-by-word (never letter-by-letter), active word highlighted. Arabic
  fonts under SIL OFL: Cairo, Almarai, Tajawal, IBM Plex Sans Arabic, Noto
  Sans/Kufi/Naskh Arabic. Use a static Bold weight and pass `fontsdir`.
  Check RTL direction, punctuation and numerals on a test frame.
- Edit with ffmpeg as the final assembler (LGPL/GPL depending on build):
  concat, xfade/acrossfade, zoompan on upscaled stills (Ken Burns),
  blurred-background vertical fill, chromakey+despill, `ass=` filter to burn
  captions (not `subtitles=`, to keep animation), ducking, loudnorm.
  MoviePy (MIT) for quick assembly only. Motion layer: HyperFrames
  (Apache-2.0, HTML/CSS/GSAP to MP4) or Revideo (MIT); Remotion is
  source-available, free only up to 3 people — not open source. Manim for
  technical explainers, auto-editor for silence cutting, PySceneDetect for
  scene boundaries.
- Post order: select shot -> repair/edit -> upscale/restore -> frame
  interpolation if needed -> grade the whole timeline together (same white
  balance and grain) -> captions -> export.

## 7. QC before anything publishes

Automated first, eyes second:

```bash
ffprobe -v error -show_streams -show_format -of json final.mp4
ffmpeg -i final.mp4 -vf "blackdetect=d=0.5:pix_th=0.10" -an -f null -
ffmpeg -i final.mp4 -vf "freezedetect=n=-60dB:d=2" -an -f null -
ffmpeg -i final.mp4 -af "silencedetect=noise=-40dB:d=1.5" -vn -f null -
ffmpeg -i final.mp4 -af "ebur128=peak=true" -vn -f null -
ffmpeg -i final.mp4 -vf "fps=1,scale=270:480,tile=5x6" -frames:v 1 sheet.jpg
```

Then compare the contact sheet side-by-side with the sheets: face, marks and
their side, hair, wardrobe and accessory side, location anchors, light
direction, hands, generated text. OCR extracted frames (PaddleOCR/EasyOCR/
Tesseract ara, all Apache-2.0) against the script to catch garbled text.
Any failure: fix the still or re-roll; never chain from a drifted frame,
never publish unchecked. Enable the platform AI-generated label on every
generated video.

## 8. Publish and learn

- YouTube: Data API upload as private with `publishAt` for native scheduling.
- TikTok: Content Posting API direct post needs platform audit for public
  posting; unaudited apps post private only, and there is no native schedule
  field — schedule externally, or use inbox upload + manual completion, or
  the app's native scheduler. Avoid browser automation for posting.
- Hook in the first 3 seconds from inside the episode, a beat every 3-5s,
  3-5 functional hashtags. Measure retention, saves and shares per episode;
  repeat what passes, fix hook/topic on what fails. Keep a results log next
  to the production log.

## Sources

- Character sheets: https://www.wundernode.com/blog/ai-character-sheet/ ,
  https://www.tapprompts.com/guides/character-consistency-and-turnaround-sheets-in-2026-image-models/ ,
  https://cv.cm/en/learn/ai/consistent-ai-characters/
- Location sheets: https://hackernoon.com/ai-video-locations-keep-breaking-continuity-heres-the-reference-sheet-fix ,
  https://www.screenweaver.ai/blog/consistent-locations-props-ai-video
- Directing language: https://opusvideogen.com/blog/cinematic-ai-video-prompts ,
  https://framesfield.com/guides/camera-and-lighting-lexicon ,
  https://www.scenepoet.com/camera-shots ,
  https://www.lumenkiln.com/ai-film-stock-color-cheat-sheet/
- Open skill repos: https://github.com/wuwangzhang1216/DirectorSKILL (MIT),
  https://github.com/Rylaispirit/cinematic-video-prompt-skill (MIT),
  https://github.com/makaronz/skilslsls (cinematography tables)
- Editing/caption/audio: https://github.com/FFmpeg/FFmpeg ,
  https://github.com/SYSTRAN/faster-whisper (MIT),
  https://github.com/tkarabela/pysubs2 (MIT),
  https://github.com/heygen-com/hyperframes (Apache-2.0),
  https://github.com/resemble-ai/chatterbox (MIT),
  https://github.com/facebookresearch/demucs (MIT)
- Tool docs to re-verify before production: Kling Elements and release
  notes (kling.ai), Seedance/BytePlus, MiniMax pricing, Veo/Flow, Runway
  References/Act-Two, Wan 2.2 (Apache-2.0), LTX.
