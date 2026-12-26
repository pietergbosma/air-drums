# Air Drums

A browser-based virtual 3D drum kit controlled by hand movements in front of the device camera.

## Run locally
Open the page from a secure origin (GitHub Pages/HTTPS or localhost), allow camera access, and tap **Start camera**. Headphones are recommended.

## Technology
- Three.js for the 3D drum kit
- MediaPipe Hand Landmarker for two-hand tracking
- Web Audio API for recorded acoustic drum samples, velocity-based volume, and round-robin-ready sample playback

Camera frames are processed in the browser. They are not sent to an application server. The page downloads its JavaScript libraries and hand-landmark model from their public CDNs.

## Drum sound samples
The kit uses selected close-mic FLAC one-shots from **Big Rusty Drums / Rusty Sticks** by Karoryfer Samples, distributed by [sfzinstruments](https://github.com/sfzinstruments/karoryfer.big-rusty-drums). The source is licensed **CC0 1.0**. Samples are loaded on demand from a pinned source revision; an internet connection is required. The selected sounds cover kick, snare, three toms, hi-hat, crash, and ride.

## Current prototype
This is an experimental first browser prototype. Hit detection and pad mapping need real-device calibration and testing. It is not yet a production-ready instrument.

## Deployment
If a GitHub Pages deployment fails, start a new workflow run rather than using **Re-run failed jobs**. Re-running the failed deployment job can leave multiple `github-pages` artifacts in the same workflow run, which prevents `deploy-pages` from selecting a single artifact.


The 3D model and acoustic sample playback are being validated on Android Chrome; camera-zone calibration remains experimental.
