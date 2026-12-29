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

---

## v1.2.0 verification — 29 December 2026

- Build and syntax: every JavaScript source checked by Node syntax parser. Local product calculations independently verified: low/high purchase and consumption costs differ as expected; custom foundation ₹600/30 ml and 2 ml consumption = ₹40. These are computational test values, not product prices.
- Catalogue generation: 16 actual local-render JPEGs for each of three original synthetic sample tones (48 images); original renderer, balanced preset and CPU tracker; no external network or user photo. Visually reviewed fair soft-glam, medium muhurtham and deep traditional red side-by-side. Skin texture and identity remain visible; no default red dot/bindi. Hair remains a schematic effect.
- Initial browser sample test successfully detected and processed all three tone samples using CPU compatibility. Mobile 390×844 and desktop 1280×900 startup views rendered 16 local catalogue cards; reviewed the mobile initial screen.
- Browser camera compatibility test selected Live camera and reached `Live tracking on this device · CPU compatibility` using a synthetic moving stream. Native hardware camera/iOS testing was not performed. The v1.2 motion, route continuity and snapshot cleanup test did not complete during the original concurrent headless run; no additional passes are claimed for these until verified.
- Static service-worker allowlist contains 114 local requests (including 48 render thumbnails, 3 samples and both local models), no URLs for user photos or external resources. Existing v1.1 runtime successfully completed full browser offline image inference and moving-video tests (above); v1.2 cache/reload and cross-view tests are being rerun separately.
- Important limitations: this is non-generative colour AR, with 68-point CPU compatibility or richer MediaPipe geometry. Neither exact salon appearance nor photoreal hair replacement is claimed. Actual performance and camera permission vary by browser/device.

---

## v1.3.0 visual upgrade — 29 December 2026

Original generated, unrelated synthetic faces and hair-only photo textures only. No personal photos or logs are included.

- All seven source JavaScript modules pass Node syntax checking. The final 48 catalogue images (3 sample depths × 16 looks) are freshly rendered with the exact v1.3 CPU landmark adapter, local renderer and balanced preset.
- Visually reviewed actual same-face, equal-size renders, not aspiration photos: fair smoky, medium Muhurtham, deep traditional bold red, each at no makeup, Balanced and Full. Shade-matched foundation, under-eye coverage, shadow, upper lid/liner/lashes, feathered brows, blush/contour, highlights and lip colours are now distinct. Deep blush is warmed and broadly diffused. No default bindi.
- Per-pixel comparison of actual renderer output with zero makeup. For max channel change >10 on the original 427–428 px sample, count **non-lip within face / lip / beyond face margin**:
  - Fair: Balanced 6,518 / 1,326 / 0; Full 9,185 / 1,449 / 0.
  - Medium: Balanced 6,941 / 1,507 / 0; Full 10,219 / 1,603 / 0.
  - Deep: Balanced 7,749 / 1,546 / 0; Full 11,260 / 1,638 / 0.
  - Face margin is the landmark oval expanded 4 px (9 px max filter); lip region expanded 3 px (7 px max filter). These are test image metrics, not medical or product-efficacy claims.
- Actual same synthetic medium face tested with all eight hair overlays at identical balanced makeup. Photographic textures retain visible strand/highlight details; roots feathered and hair brightness sampled from source where possible; face and approximate ear exclusion. For changed pixels >10, each style has **0 pixels inside the face eroded 3 px** and 5,242–39,371 changed pixels outside the face. Hair is still a composited reference preserving actual original hair and approximate positioning, not complete hair replacement.
- Ten local transparent hair-only PNG files generated at build time, not fetched from external sources. Runtime uses only local assets and local inference; no external AI, no personal images stored.
- Atomic `prini-beauty-v1.3` cache uses 124 allowlisted static URLs (new ten hair textures; recipe diagrams kept). Application entries, presets and products have 1.3.0 query-versioned URLs. User-uploaded pictures/camera frames are excluded from caching.
- Actual standalone Chromium mobile viewport (390×844, WebGL disabled, local CPU compatibility) processed synthetic sample and separate synthetic photo file upload. The seven-step workflow successfully rendered the selected textured braid on the same face, changed pixels between soft/full/custom modes, adjusted per-feature strength, switched low/high costs, retained individual product text, exported a local JPEG card and opened the final cost page. All 15 individual makeup lesson screens and the hair lesson passed. Explicit downloaded card visually inspected. Static cache count 124; no browser cookies, localStorage or sessionStorage present. The new visual catalogue URLs also include 1.3.0 query version to avoid stale prior thumbnails.
- v1.3 physical iPhone camera, device-specific rendering speed, and full WebGL regression are not verified. The prior versions' controlled synthetic moving camera tests are documented above; the v1.3 camera and network-disabled regression were still in progress when packaging. No claim of exact salon results or real generative hairstyle replacement is made.
