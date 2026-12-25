# Air Drums

A browser-based virtual 3D drum kit controlled by hand movements in front of the device camera.

## Run locally
Open the page from a secure origin (GitHub Pages/HTTPS or localhost), allow camera access, and tap **Start camera**. Headphones are recommended.

## Technology
- Three.js for the 3D drum kit
- MediaPipe Hand Landmarker for two-hand tracking
- Web Audio API for synthesized drum sounds

Camera frames are processed in the browser. They are not sent to an application server. The page downloads its JavaScript libraries and hand-landmark model from their public CDNs.

## Current prototype
This is an experimental first browser prototype. Hit detection and pad mapping need real-device calibration and testing. It is not yet a production-ready instrument.

## Deployment
If a GitHub Pages deployment fails, start a new workflow run rather than using **Re-run failed jobs**. Re-running the failed deployment job can leave multiple `github-pages` artifacts in the same workflow run, which prevents `deploy-pages` from selecting a single artifact.
