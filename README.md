# ClearCapture

Simple screen, camera and audio recorder. All recording happens in your browser, without subscriptions, accounts, or uploads.

## Open the recorder

[Open ClearCapture](https://timserban.github.io/clearcapture/) after GitHub Pages is enabled (Settings → Pages → Deploy from a branch → main → / (root)). Use a current desktop Chrome or Microsoft Edge browser.

Choose Screen, Camera, and Microphone independently. For silent video, disable both microphone and shared audio. For audio-only capture, select Microphone alone. Start, approve browser capture permissions, pause or resume as needed, then stop, review, name, and save the recording.

The camera is composited into the captured video when both Screen and Camera are selected. Shared tab or system audio depends on the browser and selected capture source. Your recordings remain in the browser's local storage or as downloaded files. Always download important recordings. Long recordings may use substantial memory; the browser determines available recording formats.

## Virtual camera backgrounds

Enable Camera and pick a background: original room, blur, softly mottled portrait blue, portrait green, portrait neutral, a solid green screen, or your own JPEG/PNG/WebP images. Portrait presets feature a hand-painted studio-wall look with a small selection preview. The custom background library lets you add up to three images (20 MB per image), select one, save a downloaded copy, remove it, and upload a replacement. Images are saved in your browser's local IndexedDB when available, and never uploaded to GitHub. The last selected custom image is remembered across visits. If storage is unavailable, added images are available for the current session only. The image is read on your device, and the effect is recorded into the video, including the camera inset when recording your screen. Enable Camera to immediately open a live, muted camera preview. Select or change a background and wait until Live preview appears before pressing Start recording. The prepared camera and background engine are reused for the recording. Turning Camera off releases it; New recording returns to the preview. If the background fails, the app displays the error and allows retry or None. Use good lighting for the best person-mask results; segmentation is not a guarantee of privacy.

The optional background feature downloads Google MediaPipe Tasks Vision (pinned version 0.10.35, with 0.10.21 as a compatibility fallback) and its selfie segmentation model from jsDelivr and Google-hosted model files on first use. It runs inference in the browser; ClearCapture does not send camera frames or recordings to those services. Internet access is needed to fetch the assets if not cached. If the model fails to load, choose None to use normal recording; when an active effect fails, the recording stops rather than revealing an unprocessed camera view.

## Source

The complete original implementation is in `index.html` and uses native browser media APIs. Normal capture has no external dependencies or service keys. The optional virtual background feature uses MediaPipe. The project does not copy Loom's interface or proprietary code.
