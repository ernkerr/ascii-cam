---
title: "ASCII webcam in JavaScript and canvas"
description: "Build a live ASCII webcam in JavaScript with getUserMedia and two canvases. Simplified code from a working app: grid, brightness, ramp and the render loop."
answer: "To build an ASCII webcam in JavaScript, open the camera with getUserMedia, play it in a hidden video element, and draw each frame onto a tiny canvas with one pixel per character. Read those pixels, turn each into a brightness, pick a character from a ramp, and draw each row of characters to a visible canvas."
publishedAt: 2026-12-08
updatedAt: 2026-12-08
---

Most tutorials for this land in the same place: a hidden `<video>`, a canvas to read pixels from, and a loop. [Joe Skeen's gist](https://gist.github.com/joeskeen/1f998a804b08e94aaacadfd092acb34f) fixes the grid at 250 columns, averages red, green and blue for brightness, and writes the rows into a text `<div>` ten times a second. That works, and it's a good way to learn the idea.

I built [ascii-cam](/) a slightly different way, with two canvases and a `requestAnimationFrame` loop, so everything below is simplified from its real code (`src/utils/asciiConverter.ts` and `src/components/AsciiCanvas.tsx`). If you want the concepts behind each step first, [how ASCII art works](/blog/how-ascii-art-works) goes through them.

## The setup: one video and two canvases

Think of it like a photocopier with a reducing setting. The video is the original, the tiny canvas is the shrunken copy where each pixel stands for one character, and the big canvas is where the finished characters get written.

```html
<video id="cam" playsinline autoplay muted></video>
<canvas id="tiny"></canvas>   <!-- 1 pixel per character, never shown -->
<canvas id="out"></canvas>    <!-- what you see -->
```

In ascii-cam the video sits off-screen with a CSS class instead of `display: none`, because the code comment notes that some browsers need it in the DOM to decode frames. The tiny canvas can be `display: none`, since you only read its pixels.

## Step 1: get the camera

```js
const stream = await navigator.mediaDevices.getUserMedia({
  video: { width: { ideal: 1280 }, height: { ideal: 720 }, facingMode: 'user' },
});
video.srcObject = stream;
await video.play();
```

`ideal` means the browser can hand you something close if it can't do 1280 by 720. When you're done, call `stream.getTracks().forEach(t => t.stop())`, or the camera light stays on.

## Step 2: shrink each frame to one pixel per character

Pick a font size and work out how many characters fit on the output canvas. A monospace character is roughly 0.6 times as wide as it is tall, which is the number ascii-cam uses.

```js
const charHeight = fontSize;
const charWidth = fontSize * 0.6;
const cols = Math.ceil(out.width / charWidth);
const rows = Math.ceil(out.height / charHeight);

tiny.width = cols;   // only set these when they change,
tiny.height = rows;  // because resizing a canvas clears it
tinyCtx.drawImage(video, 0, 0, cols, rows);
```

That `drawImage` call is the trick. The browser scales the video down to `cols` by `rows` and blends the pixels inside each cell for you, so you never write an averaging loop. ascii-cam uses `Math.ceil` so the grid runs a little past the canvas edge instead of leaving a strip of background color.

Create the tiny canvas's context with `getContext('2d', { willReadFrequently: true })`. That tells the browser you'll call `getImageData` every frame, so it keeps the pixels where reads are fast.

## Step 3: read the pixels and pick characters

```js
const { data } = tinyCtx.getImageData(0, 0, cols, rows); // [R,G,B,A, R,G,B,A, ...]
const ramp = '@%#*+=-:. ';  // dark to light

for (let y = 0; y < rows; y++) {
  let line = '';
  for (let x = 0; x < cols; x++) {
    const i = (y * cols + x) * 4;
    const lum = 0.2126 * data[i] + 0.7152 * data[i + 1] + 0.0722 * data[i + 2];
    line += ramp[Math.floor((lum / 255) * (ramp.length - 1))];
  }
  ctx.fillText(line, 0, y * charHeight);
}
```

Two things worth copying here. The weights are the ITU-R BT.709 ones, because green looks brighter to us than blue does (a plain average works, but weighted looks better). And each row is built as one string and drawn with a single `fillText`, so a 75-row grid is 75 draw calls, not one per character.

Before the loop, paint the background and set the text up:

```js
ctx.fillStyle = background;
ctx.fillRect(0, 0, out.width, out.height);
ctx.fillStyle = color;
ctx.font = `${fontSize}px ui-monospace, Menlo, monospace`;
ctx.textBaseline = 'top';
```

With `textBaseline = 'top'`, `y = 0` means the top of the character, which makes the row math simple. If you're drawing light text on a dark background, the ramp needs to run the other way (bright pixel, dense character), which is what ascii-cam's Invert option does. Ramps to try are in [ASCII characters from dark to light](/blog/ascii-characters-dark-to-light).

## Step 4: run it every frame, without restarting it

```js
function tick() {
  if (video.readyState >= 2) renderAscii();  // a frame is ready
  requestAnimationFrame(tick);
}
requestAnimationFrame(tick);
```

`readyState >= 2` means the first frame has loaded, and drawing before that gives you a blank grid.

If you build this in React, there is one gotcha. If the options (font size, contrast, colors) are dependencies of the effect that starts the loop, every slider tick tears the loop down and starts a new one. ascii-cam keeps the options in a ref and updates it on every render, and the loop reads `optionsRef.current` each frame:

```js
const optionsRef = useRef(options);
optionsRef.current = options;
```

The effect that starts the loop has an empty dependency list, so there's one loop for the life of the component and the sliders still apply on the next frame.

## Step 5: add contrast

A mostly mid-gray picture lands in the middle of the ramp. Pushing values away from 128 fixes that:

```js
const contrastFactor = Math.pow(2, contrast * 3);
lum = contrastFactor * (lum - 128) + 128;
lum = Math.min(255, Math.max(0, lum));  // clamp before indexing the ramp
```

At 0 nothing changes, at 1 the distance from the middle is multiplied by 8, and at 2 by 64. I used `2^(3c)` over the classic GIMP-style formula because that one divides by zero at a contrast of 1. Clamp afterwards, or the ramp index goes out of range.

## What I'd skip at first

- **Color per character.** ascii-cam uses one text color for the whole frame. Per-character color needs a `fillText` per character, which is the slow path.
- **Frame smoothing.** The code has a `prevPixelsRef` that was meant for it, but the renderer never reads it, so don't count on it.
- **Saving the result.** The canvas is already an image, so `canvas.toBlob` gives you a PNG. Copyable text would be a separate piece of work.

## FAQ

### Should I draw to a canvas or put the text in a `<div>`?

Both work. Text in a `<div>` is selectable and easy to copy, which the gist above does. A canvas keeps the font and grid under your control and gives you a PNG or a video stream straight from `canvas`, which is why ascii-cam uses it.

### Why is my picture stretched tall?

Because you made one character per square pixel. Characters are taller than they are wide, so size the grid in character-shaped cells (0.6 wide to 1 tall here).

### Can I try this without writing it?

Yes. Open [ascii-cam](/), allow the camera, and move the Char size and Contrast sliders to see what each number above does. Nothing is uploaded, since the frames are converted in your browser. More posts like this one are on [the ascii-cam blog](/blog).
