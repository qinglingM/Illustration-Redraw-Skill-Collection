---
name: visual-memory-poster
description: "Transform exactly one uploaded or local raster photograph into a vertical reality-versus-memory comparison poster: the unchanged original photo on top and an ultra-minimal five-second-memory line sketch on white below. Use when the user asks for a 视觉记忆海报, visual memory translation, reality-and-memory comparison, photo-to-memory sketch poster, or invokes $visual-memory-poster with an image."
---

# Visual Memory Poster

Create one finished raster poster from one source photograph and return the image directly.

## Workflow

1. Require exactly one source image. If none is available, ask the user to upload one. If several are available and the target is unambiguous, use the image identified by the user; otherwise ask which one to use.
2. Treat the source as the edit target, not merely a style reference. If it exists only as a local file, inspect it with `view_image` before editing.
3. Use the prompt in the **Image edit prompt** section verbatim. Preserve its constraints; only add a short factual description of the source scene when that improves recognition.
4. Use the built-in `image_gen` tool in edit mode. For local targets, pass `referenced_image_paths`. For a conversation image without a local path, use the smallest `num_last_images_to_include` that includes the target.
5. Generate one portrait-format final image. Do not ask for confirmation once the source image is available.
6. Inspect the result when possible. Verify that it has two equal vertical sections, an unchanged-looking original on top, a centered sparse line sketch on white below, generous whitespace, and no added text, labels, border, frame, arrows, decoration, signature, or watermark.
7. If a required structural constraint is visibly wrong, make one focused revision that repeats the invariants. Do not introduce new creative elements.
8. Return the final image inline. Keep the handoff terse; do not explain the poster unless asked.

## Invariants

- Keep the top half as a faithful copy of the uploaded photograph. Do not stylize, repaint, crop away important content, retouch faces, change objects, or add anything to it.
- Derive the bottom sketch only from recognizable elements actually present in the source.
- Favor recognition over accuracy and minimum strokes over detail.
- Keep the bottom background pure white and the line work sparse, naive, continuous, and monochrome or near-monochrome.
- Never place the words from the prompt into the image.
- Output one combined poster, not two separate images.

## Image edit prompt

```text
Transform the uploaded photo into a visual memory translation poster.

The final output must contain TWO sections.

Top section:
Display the original uploaded photograph.

Bottom section:
Display an ultra-minimal visual memory sketch extracted from the photo.

The final image should look like a comparison between reality and memory.

Layout Rules

Vertical composition.

Top 50%:
Original photo.

Bottom 50%:
White background.

Place the visual memory sketch in the center of the white area.

Large margins.

Generous negative space.

No borders.

No frames.

No decorative elements.

No captions.

No explanations.

No arrows.

No labels.

Visual Memory Sketch Rules

Do NOT recreate the photo realistically.

Identify only the most recognizable visual elements.

Reduce the scene to its visual essence.

Draw only what is necessary for recognition.

Everything else should be removed.

The sketch should feel like a memory rather than an illustration.

Style

extremely simplified

visual essence only

memory captured in 5 seconds

naive observational drawing

continuous line doodles

broken contours

unfinished strokes

childlike confidence

accidental elegance

playful reduction

imperfect proportions

visual shorthand

poetic abstraction

museum sketchbook aesthetic

Drawing Technique

use quick marker strokes

use scribble lines

use continuous single-line drawing whenever possible

use rough pressure variation

leave unfinished areas

embrace asymmetry

embrace imperfection

avoid precision

avoid realism

avoid detail

Color Rules

sample only 3–6 key colors from the original photo

use flat marker-like color marks

no gradients

no realistic shadows

no realistic highlights

no texture rendering

no photorealistic coloring

colors should behave like quick marker swatches

Reduction Principle

Reduce every object to the minimum number of strokes required for human recognition.

If an object can be recognized with 3 lines, use 3 lines.

If it can be recognized with 5 lines, use 5 lines.

Never use 20 lines when 5 lines are enough.

Recognition is more important than accuracy.

Composition of the Sketch

The sketch should occupy only 20–40% of the white canvas area.

The rest should remain empty.

Large white space is required.

The drawing should feel light, effortless, and incomplete.

Important

Do NOT create an illustration.

Do NOT create a realistic sketch.

Do NOT create a cartoon.

Do NOT create vector art.

Do NOT create a polished artwork.

Create a visual memory.

The viewer should feel:

"I saw this scene for one second, looked away, and then drew only what remained in my memory."
```

## Failure handling

- If the built-in image tool is unavailable or fails, state that the image could not be generated. Do not silently substitute HTML, SVG, or a text-only mockup.
- Do not use an API/CLI fallback unless the user explicitly requests it.
