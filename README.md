# Cute Krishna Reveal Animation

A Python + OpenCV animation script that transforms an image into a glowing neon edge-sketch using a random dot-mosaic reveal, progressively refines it, adds a soft bottom reflection, and smoothly crossfades into the original image.

## Features

- **Neon Edge Detection:** Uses bilateral filtering, Canny edge detection, HSV saturation/value boosting, and dual Gaussian blurs (inner & outer glow).
- **Random Dot Reveal:** Splits the neon sketch into circular mosaic blocks and reveals them in a randomized order.
- **Progressive Refinement:** Smoothly shrinks the mosaic block size until the sharp neon sketch appears.
- **Soft Reflection:** Adds a faded mirror reflection at the bottom of the frame.
- **Crossfade Transition:** Smoothly fades from the glowing neon sketch into the original image.
- **Fullscreen Widescreen Support:** Centered on a `1920x1080` canvas at `60 FPS`.

## Animation Sequence

1. **Dot Reveal** (`3.5s`) — Glowing circular dots appear randomly.
2. **Refine Edge Sketch** (`3.0s`) — Mosaic blocks shrink into sharp neon edges.
3. **Hold Sketch** (`3.0s`) — Displays the completed neon sketch with reflection.
4. **Crossfade** (`1.5s`) — Transitions from the neon sketch to the original image.
5. **Final Hold** (`3.0s`) — Holds the final original image on screen.

## Requirements

- Python 3.x
- OpenCV (`opencv-python`)
- NumPy (`numpy`)

Install dependencies using:

```bash
pip install opencv-python numpy