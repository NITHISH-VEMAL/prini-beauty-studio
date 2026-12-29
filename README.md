# Prini Beauty Studio v1.5 — 29 December 2026

Private makeup-only, two-screen web app. Choose any of 16 looks, then use a synthetic sample, upload a single-person portrait, or start the front camera. The mirror shows the same face with local makeup effects and an interactive before/after slider. Stronger bridal/reception looks start Full; Soft, Balanced, Full and individual feature strengths are adjustable.

- Instant sample mode uses precomputed landmarks for the three bundled synthetic portraits only, with the same renderer and default preset as the actual catalogue thumbnails. No face tracker model load needed for sample mode.
- Uploaded photos and live camera use local MediaPipe Face Landmarker (when supported) or face-api.js CPU compatibility. No external service, API, account, analytics, or storage of personal photos. Camera starts only after browser permission, and stops on Clear, Stop, capture, leaving the mirror, tab hiding or page close. Local capture remains adjustable. Native Share or Download outputs a plain makeover JPEG, initiated by the user.
- Skin-tone-matched complexion simulation retains visible texture; final look consists of localized coverage, concealer, brow tint, eyeshadow, eyeliner, lashes, cheeks, contour, highlight and lip colour without face warping. No hairstyle, budget, product or lesson flows. Makeup is a non-generative AR approximation, not exact salon results; face placement/lighting and cosmetics differ.
- Offline after one complete online visit with Offline ready. Local model downloads at first visit; cache only explicit static shell, images, model, modules. No user photos, frames, blobs or captures in cache. Browser may later evict static cache.
- Camera needs HTTPS or localhost. Do not open via file://. For local offline serving: extract archive, run `python3 -m http.server 8080 --bind 127.0.0.1` and visit http://localhost:8080.

## GitHub Pages

Publish the directory contents at repository root (branch main, root folder). All paths are relative; repository subpaths supported. Versioned modules and catalogue assets, and atomic `prini-beauty-v1.5` cache replace previous application versions. Refresh online to load the new version. No user files should ever be committed.

Code and original application design: MIT; vendored models/runtime retain original notices. See THIRD_PARTY_NOTICES.txt.

## v1.5 rendering

The bounded facial region uses separable box-filter low-frequency luminance/chroma estimation and local high-frequency preservation. It corrects uneven colour and skin tone in the low-frequency layer, lifts actual under-eye shadows without a flat patch, and preserves original facial illumination and fine detail. Cheek colour uses an elongated feathered sweep, and eyes use outer crease shadow, gradual colour/soft-light blend, inner shimmer, curved liner and lashes. Live mode caps the local analysis region at 240 px for responsiveness, while still-photo/sample/capture uses up to 570 px and retains source resolution. All processing is local; GitHub Pages provides static hosting, not a server inference service. No generative makeup-transfer model or cloud server is used.
