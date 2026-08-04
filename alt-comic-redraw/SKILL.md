---
name: alt-comic-redraw
description: Transform an uploaded or locally referenced image into a minimalist flat-color alt-comic illustration while preserving its subject, composition, pose, object relationships, and scene logic. Use when the user asks to redraw, restyle, convert, or transform a photo or image into a simple deadpan alternative-comic illustration, especially when they invoke $alt-comic-redraw or ask for 极简平涂、另类漫画、冷幽默手绘插画.
---

# Alt Comic Redraw

Edit exactly one source image with the image generation tool and return the generated image directly to the user.

## Workflow

1. Identify the single source image from the current request. If it is a local file, inspect it with the image-viewing tool before editing. If no image is available, ask the user to upload one and stop.
2. Do not ask the user to restate the style or approve the operation. Treat the prompt below as authoritative.
3. Invoke the image generation tool in edit mode:
   - Use `referenced_image_paths` when the source has a local path.
   - Otherwise include the smallest number of recent conversation images needed, normally `num_last_images_to_include: 1`.
   - Never pass both image-input mechanisms.
   - Use the complete transformation prompt below. Add only a factual description identifying which uploaded image is the source when needed; do not weaken, reinterpret, or replace the constraints.
4. Return the generated image itself. Keep the accompanying text brief.

## Transformation prompt

Transform the uploaded image into a minimalist simple flat-color alt-comic illustration.

Use the uploaded photo as the visual reference. Keep the original main subject, composition, pose, object relationships, and overall scene logic recognizable. Do not change what the subject is doing. Do not add new characters, new objects, or a new storyline. Only simplify and redraw the existing image in this illustration style.

Style:

- Minimalist flat color alt-comic illustration with simple, uniform hand-drawn linework.
- Reduce all visible subjects and objects into basic shapes with slightly awkward proportions.
- Use minimal facial features if people are present: dot eyes, simple noses, small mouths, emotionally neutral expressions.
- Keep the drawing intentionally plain, deadpan, and quietly absurd.

Color:

- Use solid color fills sparingly for contrast.
- Keep the color palette close to the uploaded image, but simplified into clean flat colors.
- No gradients, no shading, no texture, no realistic lighting, no detailed rendering.

Composition:

- Keep the main subject clearly recognizable and visually central.
- Preserve the original subject placement as much as possible.
- Leave lots of empty space.
- Remove unnecessary background detail while keeping only the minimum context needed to understand the scene.

Mood:

- The image should feel emotionally neutral, dry, slightly awkward, and observational.
- Humor should come from the overly serious treatment of the original scene, strange visual stillness, or awkward relationships between existing objects.
- Do not make it slapstick, cute, exaggerated, or meme-like.

Text:

Add one small, simple lowercase handwritten sentence in a casual empty area. The text should feel dry, matter-of-fact, and slightly absurd, based on the actual content of the uploaded image. Keep it subtle and not too funny on purpose.

Do not add greeting-card text, holiday text, Mother's Day text, motivational quotes, or common cliché phrases.

Final result:

A clean, centered, minimalist flat-color alt-comic redraw of the uploaded image, keeping the original subject unchanged, with simple awkward hand-drawn linework and one small dry lowercase caption.

Hard restrictions:

- No Mother's Day theme.
- No "Happy Mother's Day" text.
- No coffee references.
- No stereotypes or cultural clichés.
- No new people or characters.
- No detailed background.
- No realistic rendering.
- No shadows.
- No texture.
- No gradients.
- No decorative elements.
- No overly cute cartoon style.
- No polished vector illustration style.
- No 3D style.
- No anime style.
- No Pixar/Disney style.
- No watercolor or painterly effect.
