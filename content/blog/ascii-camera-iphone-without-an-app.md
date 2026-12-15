---
title: "ASCII camera on iPhone without an app"
description: "Use an ASCII camera on your iPhone in the browser, with no app to download: open the page, allow the camera, and save a PNG or video through the share sheet."
answer: "To use an ASCII camera on an iPhone without an app, open a web-based ASCII camera in your browser, allow camera access, pick a character set, then save a PNG or video. In ascii-cam the picture is converted on your phone and saving opens the share sheet, so it can go straight to Photos."
publishedAt: 2026-12-15
updatedAt: 2026-12-15
---

Search for an ASCII camera on iPhone and the App Store fills the page. That's fine if you want an app, but plenty of people just want to try the effect once, or don't want one more icon on their phone. A web page can do the same job, because the browser can read your camera and draw on a canvas.

I built [ascii-cam](/) as a web app, so this post is the no-install route, with only what the code does.

## What the apps do, and what the browser route trades

The app I opened is [ASCII Camera (also called ASCII Camcorder)](https://apps.apple.com/us/app/id6748850196). Its listing says it costs $0.99, with no ads or account. It has front and rear cameras, and exports video with audio, photos, and text formats. Its listing says iOS 17.0 or later in one place and iOS 15 in another, so check before buying.

A browser page is different in a few ways:

| | App | ascii-cam in the browser |
|---|---|---|
| Install | App Store | None, just open the page |
| Price | Listing says $0.99 | Free, no signup, no ads |
| Cameras | Front and rear | Front camera only |
| Sound in video | Listing says audio | No sound |
| Text export | Listing says TXT and RTF | No, PNG, video and GIF only |

If you want the rear camera, sound or copyable text, an app is the better pick. If you want a quick look at yourself as ASCII art and a picture or clip to send, the browser is enough.

## Use it on your iPhone in five steps

1. Open [ascii-cam](/) in your phone's browser. It starts on the webcam, which on a phone means the front camera.
2. Allow the camera when asked. The page asks for 1280x720, and the art redraws every frame as you move.
3. Use the chip bar to pick a character set, colors, Contrast, Brightness and Char size. [ASCII characters from dark to light](/blog/ascii-characters-dark-to-light) shows what each set looks like.
4. Tap portrait for a 3:4 crop or land for 16:9.
5. Use the bar at the bottom to save a PNG, record a video, or record a GIF.

The upload chip also lets you pick a photo from your library instead of using the camera, and the photo isn't sent anywhere. [How to turn a photo into ASCII art](/blog/how-to-turn-a-photo-into-ascii-art) covers that route.

## Saving to Photos

On touch devices ascii-cam opens the share sheet (the Web Share API) with the file, so you can choose Save Image or Save Video and it lands in Photos, or send it to a chat. If the share sheet isn't available it falls back to a normal download. I added the share sheet path specifically so iOS could save to Photos.

If you dismiss the share sheet, nothing is saved.

## What I haven't tested

The code has a phone layout and the share sheet path, but I haven't written down testing on a particular iPhone model or iOS version, so I won't tell you what works where. If something doesn't work on your phone, a reload and allowing the camera again in browser settings is the first thing to try.

## Things to know

- Video saves as MP4 when your browser can record it and WebM otherwise, so check the file you get. [How to make an ASCII art video](/blog/how-to-make-an-ascii-art-video) has the details.
- A GIF is 10 fps, up to 15 seconds and at most 640 px wide. [How to make an ASCII art GIF](/blog/how-to-make-an-ascii-art-gif) walks through it.
- Your camera feed is converted on your device and isn't uploaded.

## FAQ

### Is there an ASCII camera built into the iPhone?

I didn't find one. The iPhone options I found are third-party apps, or a web page like this.

### Does it work with the rear camera?

No. ascii-cam asks for the front camera.

### Can I copy the result as text?

No. Every export is an image or a video.

## Try it

Open [ascii-cam](/) on your phone, allow the camera and save your first PNG. If you want to know how each frame becomes characters, [how ASCII art works](/blog/how-ascii-art-works) has the code.
