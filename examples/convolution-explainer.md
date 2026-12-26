# Worked example: "What a convolution actually does" (Visual Intuition Lab, V0-V1)

## User request

> I'm starting a computer vision channel. First video: convolutions, for beginners who know a bit of Python. 10 minutes, with a small OpenCV demo, and a Short.

## Questions asked once

Hardware for the demo? Your own photos? Voice? Assumed: laptop CPU, creator's own photo of their desk (no people), ElevenLabs v3, both aspects.

## Demo spec (run before scripting)

- Python 3.11, opencv-python pinned in `scenes/demo/ENV.md`.
- Input: creator's desk photo (owned), resized to 640 px wide.
- Steps: grayscale -> 3x3 box blur -> sharpen kernel -> Sobel x and y -> magnitude.
- Failure shown: Sobel on a noisy low-light photo produces speckle; fix with blur first.
- Outputs saved as PNGs; those exact images appear in the video.

## Outline (10:00)

| Beat | Movement | Time | Visual | Style |
| --- | --- | --- | --- | --- |
| [B01] | Intuition | 0:00-1:10 | Photo; "where are the edges?" Human traces edges by hand | `whiteboard-sketch-style` over the photo |
| [B02] | Pixels/math | 1:10-3:30 | Zoom into a 6x6 patch of numbers; 3x3 kernel slides; products appear; sum lands in output cell | `3blue1brown-style` |
| [B03] | Pixels/math | 3:30-4:40 | Same slide with blur, sharpen, Sobel kernels side by side | `3blue1brown-style` |
| [B04] | Architecture | 4:40-6:20 | Many kernels -> many feature maps; shapes 640x480x1 -> 638x478x8 (valid padding) badge; "a CNN learns the kernel numbers" | `neural-network-explainer-style` |
| [B05] | Code demo | 6:20-8:30 | Real notebook recording; outputs fade in from saved PNGs; noisy-photo failure and fix | recording composited in `deterministic-canvas-engine` |
| [B06] | Results/limits | 8:30-10:00 | Hand-made kernels vs learned ones; limits: rotation, scale, lighting; tease CNN episode | `neural-network-explainer-style` |

## Short (50 s)

0-3 s "This 3x3 grid of numbers finds every edge in a photo." -> kernel slide 3-30 s -> real Sobel output 30-45 s -> "now imagine learning the numbers" 45-50 s.

## Ethics notes

No people in the demo image. The intro photo contains no personal information visible (checked at 1 fps).
