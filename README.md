# Video to GIF Converter

A browser tool that turns a video clip into an animated GIF. Drop in an MP4, pick the part
you want, choose the size, frame rate and colors, and download the GIF. Everything runs in
your browser, so your video is never uploaded anywhere.

**Live site:** https://banana-j0ee.github.io/Video-To-Gif-Utility/

## Features

- **Drag and drop or pick a file.** MP4 works best; WebM and MOV work if your browser can play them.
- **Clip selection.** Set start and end times by typing them, or scrub the video and press "Use current".
- **Width presets.** 240, 320, 480, 640 or 800 px, or the original size. Height follows the video's shape.
- **Frame rate.** 5 to 30 fps.
- **Speed.** 0.5×, 1×, 1.5× or 2× playback.
- **Colors.** 32 to 256. Fewer colors makes a smaller file.
- **Dithering** to smooth color banding, and a **loop forever** toggle.
- **Summary before you convert.** Output size, frame count, how long the GIF plays, and a rough file-size estimate.
- **Progress bar with Cancel**, a preview of the finished GIF, and a download button.

## How it works

A hidden video player seeks to each frame time and draws the frame onto a canvas. Each
frame is reduced to a palette of up to 256 colors, optionally dithered, and written into the
GIF by [gifenc](https://github.com/mattdesl/gifenc). gifenc is bundled in `vendor/`, so the
page doesn't depend on any CDN except Google Fonts.

## Tips

- GIFs get big fast. A few seconds at 480 px and 10 to 15 fps is usually a good balance.
- If a file won't load, your browser probably can't decode it. MP4 with H.264 video plays almost everywhere.
- Very long or high-resolution clips can take a while to convert on slower machines.

## Running it

Opening `index.html` straight from your disk won't work, because browsers block module
scripts on `file://` pages. Use the live site, or serve the folder locally, for example:

```
python3 -m http.server
```

then open http://localhost:8000.

## Deploying your own copy

1. Fork or clone this repo.
2. In **Settings → Pages**, set the source to the `main` branch, `/ (root)` folder.
3. Wait a minute, then open `https://<your-username>.github.io/<repo-name>/`.

## Credits

GIF encoding by [gifenc](https://github.com/mattdesl/gifenc) © Matt DesLauriers, MIT
License (see `vendor/gifenc-LICENSE.md`).
