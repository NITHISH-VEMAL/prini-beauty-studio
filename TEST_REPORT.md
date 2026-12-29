# Prini Beauty v1.4 verification — 29 December 2026

Tested against actual local HTTP repository subpath in Chromium headless, 390×844 mobile touch viewport, WebGL disabled, CPU compatibility. Original synthetic bundled photos only. This is a non-generative AR simulation; actual cosmetic effect and device speed vary.

- 16 makeup styles, three sample skin depths, 48 fresh local-rendered catalogue images. Each uses exact same packaged synthetic-only landmarks, local renderer and per-look default preset as sample mode. Stronger Bridal/Reception styles default to Full.
- Sample mode processed all three depths with **no face-api model initialized**; measured elapsed button-to-render test times were 4.78s, 1.49s, 1.19s under shared-machine load. Never store personal landmarks; packaged sample geometry belongs solely to three generated synthetic faces.
- Actual local rendered images before/after were visually inspected at equal size: fair Smoky reception, medium Muhurtham bridal, deep Traditional red. Foundation and concealer, brow, eyeshadow, liner, individual lashes, blush, contour, highlight and lip. No face reshaping, hair overlay or bindi.
- Raw PNG comparison, changed pixels max RGB channel difference >10, excluding lip region (expanded 3 px), vs lip area, vs beyond face (expanded 4 px):
  - Fair balanced 9,760 / 1,312 / 0; Full **13,463 / 1,429 / 0**.
  - Medium balanced 11,356 / 1,560 / 0; Full **15,706 / 1,712 / 0**.
  - Deep balanced 15,292 / 1,662 / 0; Full **24,134 / 1,845 / 0**.
  Stronger non-lip effects are visible without changed pixels outside the facial mask margin. The original image remains untouched.
- Minimal two-screen flow, actual before/after slider, soft vs full, individual zero-intensity output equal to original, explicit photo download, mocked browser-native file share and no automatic sends all passed. Actual export is a plain makeup JPEG, not a branded card.
- Exactly 75 static cache entries: only application shell, sample images, catalogue, synthetic geometry and local runtime/model assets. No hairstyle, product or lesson assets/flows. No cookies, localStorage/sessionStorage, personal image caches or network destinations outside the local origin in the completed sample tests.
- Network-disabled reload: sample processing passed. Actual synthetic file upload while offline, local CPU face alignment and makeup rendering passed.
- Controlled synthetic MediaStream (not physical webcam): reached live local CPU tracking. Physical iPhone camera permissions/performance and native device share sheet are not verified. The app uses browser-native camera permission, no audio, and stops tracks on capture/clear/leave/hide. Tested native share call with a test stub; actual destination is always selected manually.
