# Simple Video Amplifier

A single-page web app for experimenting with **video motion amplification** (Eulerian video magnification). It makes tiny movements visible, such as machine vibration, pipe sway and breathing, and can also amplify subtle colour changes such as a pulse in skin.

**Live page:** https://hugoagogo.github.io/Simple-Video-Amplifier/

Everything runs in the browser. Videos are processed on your own device and never uploaded.

## Features

- **Motion and colour amplification** with presets, an adjustable frequency band, amplification and spatial cut-off.
- **GPU processing (WebGL2):** frames are stored in video memory and amplified as they play, so setting changes apply instantly. There's a cache of amplified frames, and jumps only re-run the short stretch of video the filter needs. A CPU engine is used automatically when no suitable GPU is available.
- **Fast loading:** MP4/MOV files are decoded directly with WebCodecs. Otherwise the page falls back to seeking the video element.
- **Rotation:** handles the rotation flags phones and GoPros write into files, plus manual rotation.
- **Frequency finder:** a whole-clip spectrum, plus up to 6 **probes** you place on the image. Probes measure local movement in pixels (amplitude, direction and frequency) or local colour change. Each probe can show its strongest peak (frequency and size) next to it on the video, either within the amplified band or over the whole range.
- **Plots:** frequency (shape or real amplitude), amplitude vs time, peak frequency vs time, and a spectrogram.
- **Views:** amplified, original, side by side (it picks the best layout for the screen) and difference. Results can be saved as video.
- **Live camera mode:** works with webcams and phone cameras. It has camera, resolution and frame-rate selection, a camera mode scan, exposure/focus/white-balance lock where supported, a brightness slider, and live probes.

## Using it

1. Film on a tripod in steady light, preferably 3–10 s clips. For vibration above about 15 Hz, film in slow motion and set the slow-mo factor.
2. Choose the video and press **Load frames**.
3. Use the frequency finder or probes to find the frequency you care about, and tap a peak to set the band.
4. Press **Magnify**, then adjust the settings while watching.

Live camera mode needs the page served over **https** (as on GitHub Pages) or from `localhost`. Browsers block the camera on pages opened from local files and inside the Claude app.

## Browser support

- **Best:** Chrome or Edge on desktop or Android. These have the GPU engine, fast decoding and camera controls.
- **Firefox and Safari:** the page works, but some features fall back. For example, Safari doesn't allow exposure or focus locking.

## Credits

- The method is from *Eulerian Video Magnification for Revealing Subtle Changes in the World*. H.-Y. Wu, M. Rubinstein, E. Shih, J. Guttag, F. Durand and W. T. Freeman, ACM Transactions on Graphics (SIGGRAPH 2012). MIT CSAIL.
- MP4 parsing for fast loading uses [mp4box.js](https://github.com/gpac/mp4box.js) (BSD-3-Clause). It's loaded from the jsDelivr CDN when needed.
- Fonts: IBM Plex Sans and IBM Plex Mono (SIL Open Font License), via Google Fonts.

**Patent note:** MIT holds US patents on the technique (9,811,901, 10,007,986 and 10,217,218, "linear-based Eulerian motion modulation"), which it licenses through its [Technology Licensing Office](https://tlo.mit.edu/industry-entrepreneurs/available-technologies/eulerian-video-magnification-revealing-subtle-changes). This project is intended for personal experimentation and learning; check the patent position before any commercial use.
