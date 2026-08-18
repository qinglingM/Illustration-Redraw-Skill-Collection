---
name: visual-memory-poster
description: "Transform exactly one uploaded or local raster photograph into a vertical reality-versus-memory comparison poster: the unchanged original photo on top and an ultra-minimal five-second-memory line sketch on white below. Use when the user asks for a 视觉记忆海报, visual memory translation, reality-and-memory comparison, photo-to-memory sketch poster, or invokes $visual-memory-poster with an image."
---

# Visual Memory Poster

Create one finished raster poster from one source photograph and return the image directly.

## Workflow

1. Require exactly one source image. If none is available, ask the user to upload one. If several are available and the target is unambiguous, use the image identified by the user; otherwise ask which one to use.
2. Treat the source as the edit target, not merely a style reference. If it exists only as a local file, inspect it with `view_image` before editing.
3. Read [references/prompt.md](references/prompt.md) in full and use it as the image-edit prompt. Preserve its constraints; only add a short factual description of the source scene when that improves recognition.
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

## Failure handling

- If the built-in image tool is unavailable or fails, state that the image could not be generated. Do not silently substitute HTML, SVG, or a text-only mockup.
- Do not use an API/CLI fallback unless the user explicitly requests it.
