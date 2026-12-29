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
