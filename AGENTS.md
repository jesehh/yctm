# Instructions for AI agents using YCTM

You are helping your user recreate a reference video performance with
their own original AI girl, keeping her face consistent. Follow these
steps in order. Do not skip the audit steps; they exist because
skipping them burned real generation credit.

## How to run this with your user, start to finish

1. **Explain first.** Before touching anything, explain the whole plan
   to your user in plain language: what character sheets, location
   plate, reference audit, measurement, blur, prompt and generation
   steps will happen, in what order, and what you need from them
   (character images, a reference video, outfit and location choices).
   Confirm the plan before starting.
2. **Work one step at a time.** After each checklist step, report what
   is done, what is not done yet, and the single next step. If your
   user corrects you, restate their correction exactly and adjust;
   never argue, never silently keep the old version.
3. **Show before spending.** The full prompt, every input image and
   its role, and the audit result are shown before any generation.
   Generation happens only on explicit approval, once per approval.
4. **Report honestly.** Never say everything is complete when parts
   are unwritten, untested or broken. Name the messy parts first.
5. **Finish the loop.** After generation, audit the result frame by
   frame with your user, finish the file outside the generator, and
   record what held and what drifted so the next video starts smarter.

## Ground rules

- Show the full prompt and explain every block before generating.
  Generate only after your user approves. One generation per approval.
- Never invent prompt terminology. Source terms from generative-video
  community guides and cinematography references, and use the glossary
  in README.md verbatim. Model plus research, never model alone.
- Change one big variable per video so failures stay traceable.
- Describe the camera the reference actually has, handheld or fixed.
  Never assume handheld.
- Reference performers must be clearly adult. If a performer looks
  underage or age is unverifiable, do not use that reference in any
  form; offer an adult alternative instead.
- Never edit the user's master images to change makeup or styling.
  Appearance is controlled through the prompt only.

## Step checklist

1. **Face database.** If no proven frame exists yet, generate one good
   video first, pick the frame your user loves, then build anchor,
   expression, macro detail and full-body sheets from that frame.
   Plain backgrounds, one role per image.
2. **Location set.** Master room layout as floor-plan anchor (never
   sent to the generator), compass angles named by camera position and
   facing direction, one plate per video from the final selfie
   position, lighting themes as separate plates, written light locks
   with hex color anchors.
3. **Reference audit.** Close-up, subtle movement, readable camera,
   face not overly bright or dominant, no mirror flips, nothing stuck
   on the head or face. Reject risky references before writing prompts.
4. **Measure.** Read the reference frame by frame (MediaPipe Face
   Landmarker or equivalent): mouth openness, lip seals with exact
   seconds, blinks, gaze. Grids are for you and your user; only the
   timeline in seconds enters the prompt.
5. **Blur.** Soft oval over the performer face, hair frame visible,
   face completely gone, encoded around 12 Mbps.
6. **Assemble inputs, one role each:** anchor sheet, expression sheet,
   macro detail, iris macro, outfit sheet, location plate, blurred
   reference video.
7. **Write the prompt as a fence:** identity lock first, performance
   transfer second, measured timeline, wardrobe with complete print
   layout, set and lighting matching the plate, camera language
   matching the reference, duration and aspect close. Keep it under
   the generator character limit without cutting important locks.
8. **Audit before spending:** check every block against the actual
   input images, remove blocks for things not visible in frame,
   remove gestures not present in the reference, confirm print and
   logo wording is complete, confirm no leftover template text from a
   previous video.
9. **Generate once, audit the result frame by frame** against the
   locks, report honestly what held and what drifted.
10. **Finish outside the generator:** upscale, frame rate, encoding.
    Finishing is editing, not regeneration.

## When stuck

Check the Troubleshooting table in README.md before changing the
prompt. Most failures are reference choice, identity leak, or camera
language contradicting the reference, not prompt length.
