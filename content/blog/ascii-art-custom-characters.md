---
title: "ASCII art with custom characters: your own set"
description: "Use your own characters for ASCII art: how order sets the shading, how many to use, and how to type a custom set into ascii-cam's Custom box."
answer: "To make ASCII art with custom characters, type them in order from darkest to lightest, because each pixel's brightness picks one character from that list. In ascii-cam you choose Custom in the character set dropdown, type your characters into the box that appears, and the live art redraws with them."
publishedAt: 2026-12-28
updatedAt: 2026-12-28
---

Most ASCII art tools give you a handful of presets. Searching for custom characters turns up a few command line tools that take a charset string, some web converters with extra sets, and text generators where you pick the one character that draws the letters. The idea underneath is always the same: a custom set is just a list of characters, in an order that matters.

I built [ascii-cam](/) with nine presets and a Custom box, so you can type your own. This post covers how that list works and how to make a good one.

## A custom set is an ordered list

Think of it like a row of paint chips sorted from darkest to lightest. For every cell of the picture, the converter works out a brightness from 0 to 255 and picks the chip at that position. The code for that is `ramp[floor(lum / 255 * (ramp.length - 1))]`, and [How ASCII art works](/blog/how-ascii-art-works) walks through the brightness math.

So two things decide how your art looks:

- **The order.** Characters you put first go to one end of the brightness range, and the last ones go to the other end.
- **The length.** A longer list has more steps between dark and light, so smoother shading. A short list is more graphic.

The characters themselves matter less than their order. [ASCII characters from dark to light](/blog/ascii-characters-dark-to-light) compares the nine presets side by side if you want a feel for what a good order looks like.

## Type your own set in ascii-cam

1. Open [ascii-cam](/). It starts on your webcam, or use **Upload image** for a photo.
2. In the character set dropdown, pick **Custom...**
3. A text box appears with the hint "Type chars, dark → light". Type your characters in order.
4. Watch the art redraw, then adjust order and length until it reads.

The box starts with `@#*+=-. ` (that's eight characters, ending in a space). That's a good model to copy: dense characters first, a space last so the lightest areas stay blank.

## Which way is "dark"?

ascii-cam defaults to light text on a dark background, with Invert on. With Invert on, the first character in your list lands on the brightest parts of the picture and the last one on the darkest. With Invert off it flips, so the first character covers the darkest parts.

If your art looks like a photo negative, press the **Invert** toggle before you rewrite your set.

## Tips for a set that reads

- **Put a space last** if you want a blank background. Without one, even the lightest area is filled with a character.
- **Pick characters that really differ in weight.** `@` is much heavier than `.`, so they make a good pair. `a` and `o` look nearly the same at small sizes.
- **Use more characters for detail, fewer for a poster look.** Two or three characters gives a strong graphic split, like the [Binary set](/blog/binary-webcam-effect). Eight to ten gives soft shading.
- **Adjust Contrast and Char size.** Contrast runs from -1 to 2 and Char size from 6 to 28 px, and both change how a short set looks a lot.
- **Try one character.** A list with a single character can only draw that character everywhere, so you get a flat grid. You need at least two to see a picture.

## What I haven't checked

I haven't tested emoji in the Custom box, so I won't promise they work. The box takes whatever you type, and the preset sets include symbols like stars, hearts and arrows, so symbols are safe. If you try something unusual, check it on screen before you record anything.

Also, the result is an image. You can save a PNG, record a [video](/blog/how-to-make-an-ascii-art-video), or make a [GIF](/blog/how-to-make-an-ascii-art-gif) of up to 15 seconds, but there's no copy-as-text export.

## FAQ

### How many characters can I use?

The code doesn't set a limit on the Custom box. The 70-character Density (complex) preset shows a long set works.

### What if I leave the box empty?

The app falls back to a single space, so you'll see a blank frame until you type something.

### Is my camera or photo uploaded?

No. Camera frames and uploaded photos are converted on your device. The page does load analytics, but your images aren't sent anywhere.

## Try it

Open [ascii-cam](/), choose **Custom...**, and type your own set. Start with `@#*+=-. ` and change one character at a time.
