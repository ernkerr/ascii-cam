---
title: "Binary webcam effect: your face in 1s and 0s"
description: "Turn your webcam into a live binary effect in the browser: the Binary set in ascii-cam, which settings make it read, and what it can't do."
answer: "To get a binary webcam effect, use a tool that maps each part of the camera image to a 1 or a 0 by brightness. In ascii-cam you pick the Binary character set, keep the green text on a dark background, and your face redraws live as 1s and 0s with nothing to install."
publishedAt: 2026-12-21
updatedAt: 2026-12-21
---

If you search for this, most of what comes up is small open source projects. CodeCam on GitHub renders your face as binary, regex or source code in the browser, and a few Matrix rain repos have a camera option you switch on. Those are fun, and they're mostly things you download and open yourself.

I built [ascii-cam](/) as a live ASCII webcam, and one of its nine character sets is Binary. This post is how to use that set for the binary look, and what it really does with your face.

## Make a binary webcam effect in four steps

1. Open [ascii-cam](/) and allow the camera when your browser asks. It starts on the webcam by default.
2. Pick **Binary** from the character set dropdown.
3. Leave the colors alone for the classic look. The default text is green (`#00ff88`) on a near black background (`#0a0a0a`), and Invert is on (light text on a dark background needs the ramp flipped).
4. Move the **Char size** slider (6 to 28 px) until your face reads. Smaller characters mean more 1s and 0s across the frame, so more detail.

The art redraws every frame, so you can tune it while you watch yourself.

## What the Binary set really does

The set is three characters, dark to light: `1`, `0` and a space. A tiny ramp like that means each character covers a big slice of brightness, so there are only a few tone steps in the picture. [How ASCII art works](/blog/how-ascii-art-works) has the full brightness math.

Here's what that works out to in the code. Each cell's brightness is run through the ramp with `floor(lum / 255 * 2)`, which gives index 0 (`1`) for the lower half of the range and index 1 (`0`) for almost all of the upper half. The space only shows up at the very top of the range, so only for pure black with Invert on, or pure white with it off. In practice your image is mostly 1s and 0s, with blank areas where the camera sees pure black.

| Invert | Bright areas | Dark areas | Blank |
|---|---|---|---|
| On (default) | `1` | `0` | pure black |
| Off | `0` | `1` | pure white |

So the shapes show up as a split between two characters, not as smooth shading. That's why it looks so graphic.

## Making it read better

- **Light your face from the front.** A strong split between light and dark is what separates the 1s from the 0s.
- **Raise Contrast.** Contrast runs from -1 to 2 and pushes more of the picture to the extremes, which suits a two-character look.
- **Try a different size.** Bigger characters give a bolder, more poster-like face. Smaller ones give a finer texture.
- **Pick Portrait or Landscape.** Portrait crops to 3:4 and Landscape to 16:9.

## Save it

You can save a PNG, record a [video](/blog/how-to-make-an-ascii-art-video), or make a [GIF](/blog/how-to-make-an-ascii-art-gif) of up to 15 seconds. The video is MP4 when your browser can record it and WebM when it can't.

## What this isn't

This is not falling Matrix rain. Nothing streams down the screen, and there's one text color for the whole frame, so you won't get a per-pixel color effect. It also doesn't create a virtual camera, so you can't pick it as your camera in a video call. It makes an image, a video or a GIF.

## FAQ

### Is my camera feed uploaded?

No. The camera image is converted on your device. The page does load analytics, but your video isn't sent anywhere.

### Can I use a different pair of characters?

Yes. The Custom box takes any characters you type, dark to light, so you could try `10` with other symbols. [ASCII characters from dark to light](/blog/ascii-characters-dark-to-light) shows how order works.

## Try it

Open [ascii-cam](/), pick **Binary**, and sit facing a window.
