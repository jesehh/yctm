# YCTM — Your Character, Their Motion

Recreate reference video performances with your own original AI girl: copy the motion, expression and timing, keep her face consistent, video after video. Built around Muse Video 2.


The common failure: every new generation, the character's face morphs
into the person in the reference video. New prompt, same leak. New
master sheet, same leak.

What works is not a magic prompt. It is a workflow. Here is the whole
thing, step by step.

The short version: **the reference is the engine, the prompt is the fence,
and the face database is the key.** All three have to work together. A great
prompt with the wrong reference still fails. A great reference without an
identity fence gives you someone else's face.

> [!IMPORTANT]
> The reference owns **when** things happen. The character owns **how much**.

## Workflow overview

1. Build the character identity: anchor, expression, detail and body sheets.
   Build the location set: master layout, compass angles, one plate per video.
2. Analyze the reference: lip-sync, blinks, gestures, timing.
3. Prepare the reference: blur the performer's face, keep motion and audio.
4. Assemble the inputs, one role per image or video.
5. Generate once, then audit identity and timing frame by frame.
6. Finish outside the generator: upscale, frame rate, encode.

## For AI agents

If your Muse or coding agent is doing the work, point it at
[AGENTS.md](AGENTS.md): the same workflow as an ordered checklist with
ground rules, so it does not have to improvise the steps.

## Contents

- [Tools](#tools)
- [Prerequisites](#prerequisites)
- [Step 1: Build the face database from a proven frame](#step-1-build-the-face-database-from-a-proven-frame)
- [Step 1b: Build the location set](#step-1b-build-the-location-set)
- [Step 2: Audit the reference before spending credit](#step-2-audit-the-reference-before-spending-credit)
- [Step 3: Read the lip-sync frame by frame](#step-3-read-the-lip-sync-frame-by-frame)
- [Step 4: Blur the reference face](#step-4-blur-the-reference-face)
- [Step 5: Assemble the inputs, one role each](#step-5-assemble-the-inputs-one-role-each)
- [Step 6: Write the prompt like a fence, not a wish](#step-6-write-the-prompt-like-a-fence-not-a-wish)
- [Step 7: Audit the result frame by frame](#step-7-audit-the-result-frame-by-frame)
- [Step 8: Finish outside the generator](#step-8-finish-outside-the-generator)
- [Copy the timing, not every micro-gesture](#copy-the-timing-not-every-micro-gesture)
- [Example prompt](#example-prompt-real-structure-character-details-replaced)
- [Prompt terminology: model plus research](#prompt-terminology-model-plus-research)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Responsible use](#responsible-use)
- [Lessons from the start](#lessons-from-the-start)
- [Roadmap: from copying to choreography](#roadmap-from-copying-to-choreography)
- [Contributions welcome](#contributions-welcome)



## Tools

- **Muse Video 2** — the video generator. The character sheets, location
  plate and blurred reference go in here.
- **GPT Image / Nano Banana** — for rebuilding clean character sheets and location
  plates from the proven anchor frame. The exact model matters less than
  this rule: every sheet is rebuilt from the anchor face, never from a
  previous sheet of a sheet.
- **[MediaPipe Face Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker)** ([repo](https://github.com/google-ai-edge/mediapipe)) — reads the reference frame by frame:
  mouth opening, lip seals, blinks. This is the lip-sync measuring tool.
- **RTMW (via [rtmlib](https://github.com/Tau-J/rtmlib)), optional** — whole-body tracking, 133 keypoints.
  MediaPipe reads the face well but hands and body gestures are where references are easy to misread. RTMW gives those gestures exact seconds:
  when a hand rises, points, or touches the chin. Honest cost: in balanced
  mode on CPU, rendering a 15-second tracked overlay takes about
  12 minutes. Use it when a reference has hand gestures worth measuring,
  not on every video. The measurements still never go into the prompt raw;
  pick the few gesture seconds that matter and write them as plain
  movement language.
- **[YuNet](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet) / [OpenCV](https://github.com/opencv/opencv)** — face detection for blurring the reference face.
- **[ffmpeg](https://ffmpeg.org)** — blurring the reference face at high bitrate, and finishing
  the result (upscale, frame rate, bitrate) outside the generator.

## Prerequisites

**Required:** Muse Video 2 access, ffmpeg, and reference images of your
own character.

**Recommended:** Python with MediaPipe Face Landmarker for measuring
lip-sync and blinks.

**Optional:** RTMW via rtmlib for hand/body gesture tracking, and
OpenCV/YuNet for face detection and blurring.

This workflow is tuned for vertical selfie/performance videos. Reference
clips around 10–15 seconds, close-up, with subtle movement work best.

## Step 1: Build the face database from a proven frame

This is the turning point. Stop anchoring the character on a studio
master sheet, because a master sheet is a reinterpretation: the cheeks, the
hair strands, the whole feel of the face had already shifted.

Instead, take frames from the one generated video where her face was
exactly right, and built the database from those:

- **Anchor sheet** — four frames of her face from the proven video (hero
  frame, opening frame, an expression frame, a three-quarter angle),
  reconstructed cleanly and combined into one sheet to save input slots.
- **Expression sheet** — six expressions on a plain background: neutral,
  gentle smile, happy smile, surprised, pout, eyes closed smiling.
- **Macro detail sheet** — eyes and under-eye makeup, any distinguishing mark, nose,
  closed lips, teeth slightly visible, ear and earring.
- **Full-body sheet** — front and back, the outfit she wears, natural
  head-to-body proportions.
- **Location plate** — one chosen camera angle of the room, not a wide shot
  of the whole place. The plate is shot from the final selfie position, with
  the center foreground empty where she will sit.

Every sheet is built from the anchor face, never from a studio translation.
Plain backgrounds. One role per image.

Write your character's locks down so they never drift: face shape, any
distinguishing marks and exactly where they sit, accessories, hair, nails,
and an expression ceiling such as a gentle smile with teeth slightly
visible, never a wide grin.


Example sheets from a character database:

<p><img src="images/anchor-sheet.jpg" width="48%" alt="Anchor sheet: four proven frames of the character face"> <img src="images/expression-sheet.jpg" width="48%" alt="Expression sheet: six expressions on a plain background"></p>

<p><img src="images/macro-detail-sheet.jpg" width="32%" alt="Macro detail sheet: eyes, nose, lips, ear"> <img src="images/iris-macro.jpg" width="32%" alt="Iris macro"> <img src="images/full-body-sheet.jpg" width="32%" alt="Full-body sheet, front and back"></p>

These sheets can be made with GPT Image or Nano Banana from the proven frames.

### Creating your character from scratch

No character yet? Create her first, then prove her:

1. **Design her in words.** Age clearly adult, face shape, hair color
   and style, eye makeup, one distinguishing mark and its exact
   position, signature accessories, nails, expression ceiling. Write
   these as locks; they never drift later.
2. **Generate candidate faces** in GPT Image or Nano Banana from that
   description. Pick the one face you love; discard the rest. Do not
   blend candidates.
3. **Prove her in one video.** Generate a short close-up performance
   video with that face. If the face holds and you love it, that video
   becomes the proven source. If not, change one variable and retry.
4. **Build the database from the proven frames** as described above.
   From here on, sheets are rebuilt from the anchor face only.
5. **Outfit sheets** are made the same way: the anchor face plus a
   complete outfit description, print layout and any text written out
   in full, natural head-to-body proportions, plain background. One
   outfit per sheet. Logos and prints are either described completely
   or left out entirely, never half-described.

### How to make the sheets (your character will differ)

1. Pull frames from the one generated video where the face was exactly
   right: a hero frame, an opening frame, an expression frame, a
   three-quarter angle. ffmpeg extracts them.
2. Rebuild each frame cleanly in Nano Banana or GPT Image: same face,
   same marks, same makeup, plain background, no reshaping. Nano Banana
   stays closest to the original face; GPT Image is better for outfit
   sheets and full-body proportions.
3. Build every other sheet from that anchor face, never from a sheet of
   a sheet: six expressions on a plain background, macro details (eyes,
   nose, lips, ear), an iris macro, and a front/back full-body sheet.
   Full-body prompts must say natural head-to-body proportions, or the
   head comes out too big.
4. Write your own locks with placeholders, for example:
   `distinguishing mark: [yours, exact position]`,
   `makeup: [yours]`, `hair: [yours]`, `accessories: [yours]`,
   `expression ceiling: [yours, e.g. gentle smile, never a wide grin]`.
5. Audit every sheet before it enters a video: marks in the right
   place and nowhere else, makeup not widened, accessories paired,
   hair clean and voluminous. Throw away sheets that drift; do not try
   to patch them later in the video prompt.

## Step 1b: Build the location set

The background needs the same discipline as the face. Build a small
location set once, then reuse it:

1. **Master layout first.** One wide reference of the whole room as a
   floor-plan anchor: where the bed, desk, shelves and lamps sit. This
   master never goes into the generator; it only keeps every angle
   consistent with the same room.
2. **Compass angles.** From the master, generate a few fixed camera
   angles and name them by position and facing direction, like a
   compass: foot of the bed facing the pillows, on the bed facing the
   wardrobe, at the desk facing the door. State camera position,
   facing direction, and what sits foreground left and right before
   writing any prompt. Angles that look bad get cut permanently.
3. **One plate per video.** The generator receives exactly one chosen
   angle, shot from the final selfie position, center foreground empty
   where she will sit, few elements, one clear light direction. Never
   a wide shot of the whole place, never the master layout.
4. **Lighting themes are separate plates.** The same angle in a bright
   theme and a dark theme are two different images. The prompt lighting
   must match the chosen plate exactly; never mix themes.
5. **Light locks.** A signature light gets a written lock: exact shape,
   exact color with a hex anchor, copied word for word into the prompt,
   and only when the lamp itself is visible in frame. If only its glow
   shows, the lock comes out.
6. **Outdoor works the same way.** Build the plate from the final
   selfie position with empty center foreground, one light source from
   above at night, no frontal fill unless the plate shows it. Take the
   vibe from inspiration images, never copy them.

## Step 2: Audit the reference before spending credit

The reference video is the engine. If it is wrong, no prompt saves you.

What works:
- A close-up selfie with subtle movement
- A camera whose movement you can read clearly, handheld or fixed.
  Handheld references are the proven pattern here; what matters is that the
  prompt describes the camera the reference actually has
- A song that is not in the character's lip-sync weak spot
- A face that is not overly bright or dominant in the frame
- No mirror flips, nothing stuck on the head or face (cat-ear hoodies,
  earphones, big glasses)

What failed, proven: a male performer with big expressions (the mouth opens
far too wide), a bright dominant face, objects on the head,
a flip in the middle. Audit every reference against this list before
writing a single prompt line, and change only one big variable per video
so failures stay traceable.

## Step 3: Read the lip-sync frame by frame

Muse Video 2 hears the song and moves the mouth on its own. That is the
foundation, but on its own it lip-syncs through everything, including the
moments where the performer stops singing and just poses.

So before touching the reference, measure it. A small script using
MediaPipe Face Landmarker reads every frame: mouth opening, closed /
touching / slightly open / open / wide open states, eyelid openness for
blinks, plus numbered mouth and eye crops so it can be verified visually.

From that, pull the moments that matter:
- The exact seconds her lips seal shut
- The widest openings, and how the performer's mouth scale compares to the
  character's (in one video the performer opened her mouth 2.4x wider than
  the character ever should)
- Long closed-lip poses while the vocals keep going
- The closing pout
- Blinks and eye closures
- Big head movements and hand-to-head contact, with start times

The measurements never go into the prompt. The model does not understand
numbers like mouth-aspect-ratio. What goes in is plain movement language
with exact seconds: "Lips seal briefly at 2.30, 3.43 and 5.37s. Hold a
closed-lip pose 8.70–9.60s despite continuing vocals. Hold a closed soft
pout from 13.73s to the end."

That last part is the difference. Without the timeline, she sings through
the poses. With it, she knows when to stop.

This is what the measurement looks like: numbered crops, one per frame,
so lip seals, openings and blinks can be verified visually.

<p align="center">
<img src="images/mouth-grid.jpg" width="48%" alt="Numbered mouth grid, one crop per frame">
<img src="images/eye-grid.jpg" width="48%" alt="Numbered eye grid, one crop per frame">
</p>
<p align="center"><em>Left: mouth grid for lip seals and openings. Right: eye grid for blinks and eyelid openness.</em></p>

> [!NOTE]
> The grids are for the script and for human eyes. They never go into
> the generator; only the timeline in seconds does.

## Step 4: Blur the reference face

Then blur the performer's face in the reference video: a soft oval that
follows the face, hair frame still visible, face completely gone. The
original audio stays untouched.

Two rules learned the hard way:
- **Encode the blurred reference at high bitrate, around 12 Mbps.** A 2.7 Mbps blurred reference
  makes the whole result come out mushy.
- **Blur alone does not break identity.** If every other input is identical
  to a previous result, the model reconstructs the same face from head
  shape, hair framing and pose. Blur works as part of the package: real
  anchor database + high-bitrate blur + measured timeline.

## Step 5: Assemble the inputs, one role each

The proven setup is six images and one video:

1. `@Image1` anchor sheet — facial identity, the highest anchor
2. `@Image2` expression sheet — expression range
3. `@Image3` macro detail — facial detail
4. `@Image4` iris macro — iris pattern and size
5. `@Image5` outfit sheet — wardrobe and body
6. `@Image6` location plate — the room only
7. `@Video1` blurred reference — movement, camera and audio only

Muse Video 2 officially accepts up to 20 reference images, 5 videos and 5
audio clips, so there is room to grow. But only claim what is proven,
and this set is proven across different locations and outfits.

## Step 6: Write the prompt like a fence, not a wish

Proven prompts run close to the 4,000-character cap, and every character works.
The structure:

1. **Role line** — what each input is for.
2. **IDENTITY LOCK (immutable)** — her face comes exclusively from @Image1,
   the highest identity anchor. If references conflict, @Image1 wins for the
   face. Same face shape, jawline, eye shape, iris color, brows,
   nose, lips, skin tone, under-eye makeup, hairline. Exactly the distinguishing marks from the anchor, no more, no less.
   Accessories exactly as in the anchor. Then the forbidden list: never the
   performer's face, eye color, nose, makeup, brows, lips, body, hair,
   skin, clothes or room. "@Video1 supplies motion only, never identity."
   Never reconstruct a face from behind the blur; her face stays sharp,
   never blurred. No drift, face swap, beautification or reshaping.
   @Image1-@Image4 decide WHO, @Video1 decides HOW.
3. **PERFORMANCE TRANSFER** — head and shoulder movement, eyeline, hand
   contact, lip articulation, timing and framing from @Video1. Calm gaze
   into the lens. Natural blinks, with the measured blink seconds. The
   lip-sync timeline from Step 3, with every mouth opening shrunk to her
   scale: small parted lips, gentle smile, teeth slightly visible, never a
   wide open O or wide grin.
4. **WARDROBE, HAIR, LIPS, NAILS** — the outfit from the outfit sheet,
   described completely, including print layout and text. Hair clean and
   voluminous, face-crossing strand moving naturally, never one rigid X.
   Lip color described in the prompt only; never edit the master images
   to change makeup.
5. **SET AND LIGHTING** — the exact room from the plate, never mirrored.
   One light source, named precisely, with a color anchor. No second lamp,
   no global color grade, mild phone grain, no beauty filter.
6. **CAMERA AND REALISM** — one continuous shot. Describe the camera the
   reference actually has, never assume handheld: if the reference is a
   handheld selfie, say one hand holds the phone throughout, arm and
   shoulder anchoring the frame, wide lens feel, micro-shake and framing
   drift; if it is a fixed camera, say locked-off tripod framing and do
   not invent handheld movement. Camera language that contradicts the
   reference fights the motion transfer. If the camera moves on the
   beat, it moves on sparse downbeats only and rests between beats.
7. **Close** — duration, vertical 9:16, copy @Video1's audio exactly.

Prompt rules:
- Source your terminology from the generative-video community and
  cinematography guides. Do not invent terms and hope.
- Audit duplication. Strategic repetition on identity stays; neutral
  doubles get cut. Never cut an important lock to make room.
- Drop blocks for things not visible in frame. A lamp lock only goes in
  when the lamp itself is visible, not just its glow.
- Never tell the model to follow the gaze or blinks of a blurred face. It
  cannot read them. Write gaze and blinks from your measurements instead.
- Name logos and prints explicitly and completely, or remove them
  completely. Half-describing a logo gives you half a logo.

Before generating, read the full prompt once, section by section, and
check it against the inputs. Then one generation at full target duration.
No throwaway test clips. Regenerate only after judging the result.

## Step 7: Audit the result frame by frame

Check the key moments: identity did not leak from the reference, distinguishing marks
count and position, cheeks and jaw did not slim down, under-eye makeup did
not widen, earrings present, hair volume, outfit and print correct, room
not mirrored, light color right, hands and fingers sane, lip-sync seals and
poses landing on their seconds.

Problems get reported with timestamps and a cause tied to evidence. One
variable changes next time.

## Step 8: Finish outside the generator

Clarity is two layers. First, clean high-bitrate inputs; a low-quality
reference poisons everything downstream. Second, finishing:

- Upscale to 1080×1920
- Raise to 30 fps (frame duplication is fine; interpolation is optional and
  can morph faces and hands)
- H.264 around 12 Mbps so platform compression has something to work with
- SDR Rec.709, original audio
- No color grading, no added grain or detail filters. Those change her face
  and make it look more AI, not less.

Do this in ffmpeg. The prompt generates the raw clip; finishing is
editing, not generating.


## Copy the timing, not every micro-gesture

One proven lesson: copying the reference too exactly
also looks wrong. The timing, lip-sync seals and big gesture beats should
land on their seconds, but if every tiny head tilt and expression is
cloned, the character stops feeling like herself and starts feeling like
the performer wearing her face.

So split it: the reference owns *when* things happen, the character
owns *how much*. Her expression ceiling, her mouth scale, her calmness
stay hers. Measurements help here too, because they show exactly which
gestures exist, so the few worth copying can be chosen instead of copying
everything by default.

## Example prompt (real structure, character details replaced)

One proven prompt skeleton, from a 14.8-second seated selfie where the
phone rolls sideways for the first six seconds. Character-specific
locks are shown as placeholders; timings are real measured seconds.

```text
@Image1: mastersheet identity. @Image2: expression. @Image3: facial
detail. @Image4: iris. @Image5: wardrobe/body. @Image6: location.
@Video1: blurred performance/camera/audio only.

IDENTITY LOCK (immutable): Her face comes exclusively from @Image1,
the highest identity anchor; @Image1 wins every face conflict. Same
woman in @Image1-@Image4: same face, iris, brows, nose/lips, skin,
[makeup lock], age. [distinguishing mark lock, exact position].
[accessories lock]. Zero transfer from @Video1: never performer face,
body, hair, glasses, tattoos, clothing or background. @Video1 supplies
motion only, never identity; never reconstruct a face behind the
blur. No drift or reshaping. @Image1-@Image4 determine WHO,
@Video1 HOW.

PERFORMANCE TRANSFER: Follow all movements and timing in @Video1
exactly, frame for frame. 0-6s seated upright; only the phone rolls
sideways, face sideways in frame, never reclining; 6-7.6s phone rolls
upright; 7.6-14.8s upright face-and-shoulders selfie. Gaze and blinks
from this timeline, since @Video1 face is blurred: calm gaze into
lens, natural blinks at phrase ends. Pupils small, round, equal, iris
exactly as @Image4. Free hand only as in @Video1; same camera hand
throughout. Mouth follows sung syllables with small natural lip-sync;
gentle smile, teeth slightly visible, never a wide grin. Widest
openings 1.67-1.83, 2.20-2.57, 4.13-4.47, 6.77-7.20, 10.00-10.30,
10.47-11.00, 11.97-12.47, 13.83-14.03s, kept gentle. Lips seal
6.53-6.57, 7.60-7.67, 9.73-9.77s. Relax on pauses.

WARDROBE, HAIR, LIPS: [outfit from @Image5, print layout complete].
[hair lock]. [lip lock].

SET AND LIGHTING: Exact room from @Image6, never mirrored. [lighting
theme matching the plate, one light source, no frontal fill].
Constant exposure, mild phone grain.

CAMERA AND REALISM: One continuous shot, no cuts. Front phone selfie,
half arm's length, slightly below eye level, wide lens feel, handheld
breathing sway, micro-drift/roll. Distance/framing follow @Video1
exactly; never optical/dolly zoom. Camera arm/shoulder anchor lower
frame, never floating. Photorealistic UGC, matte natural skin,
visible pores; no extra people, text, watermark.

14.8s, vertical 9:16. Copy @Video1 audio exactly.
```

## Prompt terminology: model plus research

Prompt wording is not decoration. The video model only responds to
terms it actually knows, and an AI assistant writing from its own
weights alone will invent phrases that sound convincing but mean
nothing to the generator. So every term in the prompt is checked two
ways: the assistant drafts, then community guides and cinematography
references correct the vocabulary. Model plus research, never model
alone.

Terms that proved themselves in real generations:

| Term | What it does |
| --- | --- |
| identity lock | The immutable block: the character's face never changes, never morphs toward the reference performer |
| performance transfer | The reference supplies motion, expression and timing only, never identity |
| highest identity anchor | The one image that outranks every other reference for the face |
| lip seal | A measured interval where lips stay closed despite continuing vocals |
| handheld micro-shake | The small natural shake of a phone held in one hand; use only when the reference is handheld |
| wide lens feel | The slight wide-angle look of a front phone camera at arm's length |
| mild phone grain | Natural phone-camera noise; keeps skin from turning plastic |
| locked-off framing | A fixed camera that does not move; use when the reference is static |
| framing drift | Slow natural wandering of a handheld frame |
| downbeat camera move | Camera nudges on sparse main beats only, resting between them |

Rules for your own assistant: source terminology from generative-video
community guides and cinematography references, audit every term
before spending credit, and never paraphrase a proven term into a
synonym the model has never seen.

## Troubleshooting

| Problem | Likely cause | Fix |
| --- | --- | --- |
| Face morphs into the reference performer | Identity leak | Strengthen the identity lock, blur the reference face at high bitrate, check sheet quality |
| Mouth moves during pauses | No measured lip seals in the prompt | Add the closed-mouth intervals from the frame reading, with exact seconds |
| Wrong hand gestures | Gestures guessed, not measured | Track the key gestures, simplify the instruction, copy timing not every micro-gesture |
| Face differs between videos | Sheets rebuilt from sheets | Rebuild every sheet from the proven anchor frame |
| Blurry output | Low-bitrate reference or finishing | Encode the blurred reference around 12 Mbps, finish at 1080x1920 |
| Unnatural camera movement | Camera language contradicts the reference | Describe the camera the reference actually has, handheld or fixed, and simplify |

These are diagnostic starting points, not guarantees.

## Limitations

- Face consistency is not guaranteed. A fair bar is ten videos with the
  same face before calling it consistent.
- Blurring reduces identity leak; it does not eliminate it.
- Lip-sync measurement is an estimate from landmarks, not ground truth.
- Different songs, camera angles and performers give different results.
- The workflow is optimized for vertical selfie/performance clips.

## Responsible use

Use reference videos you own or have permission to use. Respect the
original performer's likeness and privacy, check music/audio licensing
before publishing, and do not claim someone else's performance as your
own. Blurring the face is an identity-control technique, not permission
to use copyrighted footage.

## Lessons from the start

- One good video is easy. The same face across ten videos is the actual
  problem, and it is the industry's problem too, not a beginner mistake.
  Meta's own documentation says references keep a character consistent,
  but not always exactly.
- Two consistent videos are an indication, not proof. Ten is a fair standard.
- The model is strong with complex prompts. It reads the timeline, lands
  the closing pout on the second, keeps clothing text readable. But it only
  does that when the inputs are prepared properly.
- Do not share a raw prompt and expect it to transfer. The prompt is the
  fence. Without the database, the blurred reference and the measured
  timeline, the same prompt produces the original failures.

That is the whole method. Nothing here is a secret ingredient; the order is
the ingredient.

## Roadmap: from copying to choreography

Right now YCTM is full copy: the reference supplies the motion. The
long-term goal is the opposite end of the same workflow — original
choreography for your own character, designed instead of borrowed:
movement, expression and timing written from scratch, with the same
identity locks keeping the character consistent.

Experiments toward that goal, and pull requests with tested results,
are especially welcome.

## Contributions welcome

Pull requests are very welcome. This guide grows from experiments, and
the most valuable contributions are tested ones:

- **Original motion without a reference video** — if you found a way to
  give the character its own movement and timing instead of copying a
  reference, that is the most wanted experiment.
- Better lip-sync or gesture measurement, with real before/after proof.
- Prompt fence improvements that survived an actual generation.
- Troubleshooting cases from your own failures.

Please include what you tested, what changed, and honest notes on what
still fails. Untested theory is fine in an issue; pull requests should
carry evidence.
