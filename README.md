# Watermark Studio

A browser-based animated watermark creator. Configure typography and motion, preview it on a fixed chroma-green canvas, then record the animation to a video file.

## Features
- DVD-style bouncing, soft bounce, and floating motion
- Text, system fonts, custom TTF/OTF font upload
- Text size, fill color, outline color and outline thickness
- Fixed `#00FF00` background (no opacity control by design)
- 16:9, 9:16, 1:1, 4:3 and 5:5 preview aspect ratios
- 720p, 1080p and square export presets; 30/60 FPS setting
- WebM export, with MP4 offered only when supported by the browser
- Uses the reusable `video-recording-engine.js` module

## Run locally
Because the app uses JavaScript modules, serve the folder over HTTP instead of opening `index.html` directly.

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000>.

## Browser support
Use a current Chromium-based browser or Firefox. Actual MP4 recording support depends on the browser and platform. The app falls back only when the selected recording format is supported; choose WebM for the broadest compatibility.

## License
MIT. See [LICENSE](LICENSE).
