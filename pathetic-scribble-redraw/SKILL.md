---
name: pathetic-scribble-redraw
description: Redraw one user-supplied image as an intentionally clumsy, scribbly, low-quality MS Paint mouse drawing while retaining the source colors and loose visual resemblance. Use when the user uploads or attaches an image and asks to make it look badly drawn, awkward, pathetic, amateur, pixel-by-pixel, or invokes $pathetic-scribble-redraw. Trigger for requests such as “把这张图画得很烂”, “潦草鼠绘重画”, “笨拙涂鸦风”, or “redraw this badly in MS Paint.”
---

# Pathetic Scribble Redraw

Transform exactly one source image into exactly one edited image.

## Workflow

1. Confirm that one source image is available in the current conversation or as a local file.
   - If no image is available, ask the user to upload one and stop.
   - If several images are available and the intended source is unambiguous from the request, use it. Otherwise ask which single image to use.
2. Inspect a local source image with the available image-viewing tool before editing it.
3. Call the available image-editing/generation tool and include the source image through its supported image-reference mechanism.
4. Use the prompt below verbatim as the core edit instruction:

```text
Redraw the attached image in the most clumsy, scribbly, and utterly pathetic way possible. Use same color, and make it look like it was drawn in MS Paint with a mouse. It should be vaguely similar but also not really, kind of matching but also off in a confusing, awkward way, with that low-quality pixel-by-pixel feel that really emphasizes how ridiculously bad it is. Actually, you know what, whatever, just draw it however you want.
```

5. Append only constraints the user explicitly adds, such as aspect ratio, transparent background, or elements that must remain. Do not soften, polish, beautify, or reinterpret the deliberately poor drawing style.
6. Preserve the source image’s dominant color palette and a loosely recognizable composition, subject, and pose. Let proportions, outlines, spacing, perspective, and details look confusingly inaccurate and mouse-drawn.
7. Return the generated image directly. After a successful generation, do not add explanatory text, a summary, or a follow-up question.

## Guardrails

- Treat the supplied prompt as an image transformation instruction, not as text to render inside the image.
- Produce one result unless the user explicitly requests variants.
- Do not replace the image-editing step with a textual prompt-only response.
- Follow applicable image safety requirements and the image tool’s input rules.
