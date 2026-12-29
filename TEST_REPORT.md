# Verification report — v1.0.0, 29 December 2026

Tested against a real local HTTP entry point in standalone Chromium **158.0.8127.0**, 390 × 844 mobile viewport with touch enabled. Original, unrelated synthetic AI demo portrait only; no user or actual client data.

| Check | Result |
| --- | --- |
| JavaScript syntax | Pass: app, catalog, renderer, service worker |
| Single-portrait file input and MediaPipe IMAGE inference | Pass: local tracker found the synthetic face |
| All makeup catalogue previews | Pass: 16 canvases rendered on the same photo |
| Visual fidelity | Pass after correcting a destination-clip compositing defect: original background / non-face pixels unchanged, realistic texture visible |
| Choose another look | Pass: selected Smoky Reception and preview pixel values changed |
| Select and remove hair | Pass: approximate side braid overlay changed pixels, removed successfully |
| Intensity zero | Pass: rendered canvas exactly matched original |
| Before/after comparison | Pass: slider reveals original; no saved copy |
| Recipe selections | Pass: 15 user-adjusted steps |
| Download (deliberate action) and Clear | Pass: explicit local JPEG download; cleared preview and restored generic inspiration thumbnails |
| Static offline cache | Pass: 64 cache entries; all same local origin, no blob or user photo; no cookies, localStorage or sessionStorage written |
| Offline reload and actual face inference | Pass: network disabled in browser; reopened application, selected local photo, model found face and created all 16 previews |
| External network requests during local portrait and video tests | **0**, no uncaught JavaScript page errors |
| Moving-video Face Landmarker VIDEO mode | Pass: synthetic 20 FPS browser MediaStream with a horizontally moving face; active face tracking shown; changed-pixel centroid moved approximately 20 px across eight sampled frames |
| Stream cleanup | Pass: stopped synthetic MediaStream, all retained test tracks ended, preview cleared |
| Denied permission path | Pass: simulated getUserMedia NotAllowedError rendered a clear fallback message |

## Limits

The headless test environment did not expose native camera capture (reported "Not supported"); the moving-video test exercised the actual browser canvas, MediaStream, video element, local VIDEO model, renderer and stop logic with a synthetic browser stream instead. A physical webcam/iPhone camera permission prompt, Safari and device-specific performance remain to be checked by the owner on the hosted link. The app itself calls native browser getUserMedia directly and requests no audio, with HTTPS or localhost required. This report is not a certification of exact makeup or hair outcomes.

Vendor SDK emitted ordinary diagnostic warnings about CPU delegate and WebGL; inference worked. There was no external API call, no cloud inference and no persistent photo storage. Optional linked video sites only open when selected. GitHub Pages deployment is a separate owner-account step.

---

## v1.1.0 verification — 29 December 2026

Compatibility fix and futuristic multipage workflow:
- Chromium 158.0.8127.0 with **WebGL disabled**: confirmed no WebGL context; backend explicitly TensorFlow CPU. TinyFaceDetector + 68-point tiny local model recognized the portrait.
- Mobile 390 × 844 and desktop 1280 × 900: all six wizard views, one active view at a time, browser Back and image retention, 16 same-face previews, intensity zero restoring original pixels, individual pigment controls, checked no default bindi, before/after slider, manual point adjustments, hair selection and combined image, explicit download, Clear, all 15 individually navigable lesson pages and separate hair lesson.
- Normal MediaPipe/WebGL desktop flow passed with no errors; no-WebGL CPU mobile flow passed with no errors. Both actual offline reload + image inference passed with a 70-entry static cache, no external network requests, no cookies, no localStorage/sessionStorage. Subpath /beauty-studio/ used to verify GitHub Pages repository-relative routing. All imagery tested on original synthetic faces only.
- CPU moving-video test used a real browser MediaStream made from the synthetic moving face, WebGL off. Face detected; pigment centroid moved about 42 px with motion. After advancing to hair page all stream tracks ended; preview discarded, simulated NotAllowedError handled. No network calls outside the local origin, no uncaught JS errors. CPU path deliberately paced to leave room for user taps.
- Skin-fidelity check: fair (soft glam), medium (Muhurtham bridal), deep (traditional bold red) synthetic portraits; makeup preview preserved non-face pixels and produced actual changes without default bindi. At 52% natural default: about 753, 1,886 and 1,821 pixel luminance differences above the threshold in the respective CPU samples; a non-generative pigment overlay, not actual makeup coverage. Checked visual appearance; broad tapered gradients avoid hard circular blush spots, and lip/eye masks follow facial landmarks. Optional intensity settings offer more definition.
- Manual alignment is explicitly static and available for still portraits if automatic tracking fails or the user opts to adjust. No identifying model/face-recognition weights loaded.
- Native physical camera permissions and device-specific performance still need real phone verification; the headless test environment lacks actual webcam capture. Both live inference engines were tested using controlled synthetic MediaStreams over the local app UI.

Static source, no runtime CDN/API, no photo storage or upload. Versioned assets and prini-beauty-v1.1 offline cache allow v1 users to refresh while online.
