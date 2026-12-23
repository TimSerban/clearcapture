# ClearCapture

Simple screen, camera and audio recorder. All recording happens in your browser, without subscriptions, accounts, or uploads.

## Open the recorder

[Open ClearCapture](https://timserban.github.io/clearcapture/) after GitHub Pages is enabled (Settings → Pages → Deploy from a branch → main → / (root)). Use a current desktop Chrome or Microsoft Edge browser.

Choose Screen, Camera, and Microphone independently. For silent video, disable both microphone and shared audio. For audio-only capture, select Microphone alone. Start, approve browser capture permissions, pause or resume as needed, then stop, review, name, and save the recording.

The camera is composited into the captured video when both Screen and Camera are selected. Shared tab or system audio depends on the browser and selected capture source. Your recordings remain in the browser's local storage or as downloaded files. Always download important recordings. Long recordings may use substantial memory; the browser determines available recording formats.

## Source

The complete original implementation is in `index.html` and uses native browser media APIs. No external dependencies, servers, or service keys are required. The project does not copy Loom's interface or proprietary code.
