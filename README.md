# Prini Beauty Studio — v1.3.0 (29 December 2026)

A static, mobile-first, offline-capable virtual bridal makeup and hairstyle reference studio. **No backend, no cloud AI/API, no sign-in, no analytics, and no image upload.** This is an augmented-reality colour overlay, not a generative face transformation, a medically accurate analysis, or a promise of real product finish. Hair uses original AI-generated photographic texture assets blended around the existing hairstyle, with face masking. It is not generative hair replacement.

## Start

- Open the hosted HTTPS GitHub Pages URL. Pick a makeup style. Click **Sample**, **Upload photo** (single front-facing portrait), or **Live camera** (browser permission required).
- On upload, one local face-landmark inference produces 16 distinct previews on the **same photo**. The selected look is shown in a larger mirror; choose a different card, set overall and individual lip/blush/eye strength, depth and undertone, or add an approximate hairstyle overlay. Bindi is off by default and can be explicitly selected. The split slider compares before/after.
- Select skin type yourself; the app does not infer or diagnose it. The seven-page wizard shows one active view at a time, including browser history navigation; after review the selected makeup recipe has 15 individually navigable practical steps: quantities, tool images, placement drawings, instructions, skin-tone/skin-type variants, time estimates, and optional video references. There are eight hair guides.
- Download creates a local preview file only after a deliberate click. **Clear** discards photo/frames from app memory. **Stop camera** stops tracks; the app also stops them on source switch, clear, page hiding or page close.
- The local face tracker is roughly 27 MB uncompressed including browser WASM variants. Wait for the offline-ready indicator on the first online visit. After successful cache installation, use offline while your browser preserves the site's static cache. Safari/iOS and other browsers may evict website data. No claim of permanent availability.
- Camera requires HTTPS or `localhost`. Opening `index.html` via `file://` is not supported by MediaPipe modules/service workers. For offline use on a computer, extract all files and run a local server without any internet:
  
  ```bash
  python3 -m http.server 8080 --bind 127.0.0.1
  ```
  
  Then visit `http://localhost:8080`. Python is just serving static files locally.

## The seven-step flow

1. Select any of 16 looks. Each catalogue image was rendered with this same local pigment engine on a synthetic face at the balanced preset.
2. Choose upload, live camera or one of three synthetic sample depths (fair, medium, deep); manually confirm undertone and skin type. Compare the original with your preview.
3. Add one of eight optional textured hair style references. The same source remains active.
4. Choose soft, balanced or full automatic makeup, or manually adjust eight feature-specific strengths. 
5. Choose an estimated budget tier (low/mid/high) or individual generic product categories, editable names, pack cost and usage. These are planning numbers, not live offers or shade recommendations.
6. Preview the combined makeover. On camera, explicitly capture before sharing. Download a local JPEG card or use the browser's native share interface (if supported), with copyable makeover request/details. Sharing is deliberately user-initiated; the application chooses no recipient.
7. Review itemized full-pack purchase and one-client consumption estimates, separate from labour/travel/taxes or an artist's quote. Open the detailed fifteen-step recipe or hair lesson.

## Architecture

- `index.html`, `style.css`: mobile-first accessible interface.
- `catalog.js`: 16 styles and recipes, eight hairstyle guides.
- `app.js`: consentful media lifecycle, one-face still-image path, VIDEO-mode frame tracking, source cleanup, before/after, local downloads and gallery. Front camera uses browser-native `getUserMedia` with audio disabled. Visible tab tracking runs at up to roughly 13 MediaPipe frames/sec with smoothing; slower CPU compatibility uses deliberate pauses. Performance varies.
- `renderer.js`: original soft pigment blending with landmark polygons, broad tapered elliptical cheek gradients, shade-matched skin coverage with retained texture, under-eye correction, brow tint, full lid pigment/liner/lashes, blush, contour, highlights, gradient lip within mouth geometry and local photographic hair cutouts with face masking.
- `cpu-tracker.js`: local face-api.js TinyFaceDetector and 68-point tiny landmark CPU fallback when WebGL is absent or MediaPipe initialization/inference fails. No identity model, demographic model or recognition template. A lower-detail manual five-point alignment is optional for still portraits. Does not change face identity or erase skin texture; base texture/coverage/HD/airbrush are taught rather than simulated as realistic product effects.
- `vendor/`: unmodified MediaPipe Tasks Vision 0.10.32 ESM/runtime (SIMD and non-SIMD WASM), official Face Landmarker float16 v1 model asset; open-source license and provenance in THIRD_PARTY_NOTICES.txt.
- `assets/`: original AI-generated, unrelated synthetic demo portraits, 48 actual on-device-rendered catalogue JPEGs from three synthetic sample tones, generic tool illustrations and original schematic placement maps/hair illustrations and ten original photographic transparent cutouts. No user photographs or user-uploaded photo data.
- `sw.js`: precaches only an explicit list of static asset URLs. This never caches a user image, a canvas, a Blob URL, a media stream, or a dynamic user request. Photo and wizard selections remain in memory while moving through hash routes. Live camera tracks continue across source, hair, customization, products and share; they stop when leaving those active stages. A deliberate capture remains in tab RAM until cleared. No saved preferences, localStorage, IndexedDB, accounts, cookies or database in application code. Static browser Cache Storage is allowed and contains only application assets.
- CSP restricts scripts, connect, media and images to the origin plus local blob/data sources and WASM. No runtime CDN; no analytics. Browser/system services outside the app are not controlled. Optional YouTube references navigate externally **only if clicked**; they require internet and are not needed for the written guide.

## GitHub Pages deployment

Create a new repository dedicated to the project. Publish all contents of this directory at the repository root/main branch with GitHub Pages "Deploy from a branch" (root). `.nojekyll` is included. All runtime paths are relative so repository URLs like `https://ACCOUNT.github.io/bridal-beauty-studio/` work. GitHub Pages is HTTPS. No paid plan should be required for a public new repo. Do not add any user images, credentials, logs or test files. All distributable assets are less than GitHub's individual file limit.

## Product and safety

Skin selections and displayed style swatches are suggestions; use actual foundation swatches on jaw/neck and a professional trial. Do not apply makeup to infected or inflamed eye skin or open lesions. Test unfamiliar skincare ahead, follow labelled adhesives, use clean individual disposables, and stop if irritation. For airbrush/heat/hair extensions obtain training. The optional educational videos are not proof of safety or exact outcomes.

- AAD tolerance test: https://www.aad.org/public/everyday-care/skin-care-secrets/prevent-skin-problems/test-skin-care-products
- FDA eye cosmetic safety: https://www.fda.gov/cosmetics/resources-consumers-cosmetics/cosmetics-safety-qa-eye-cosmetic-safety
- AAD sunscreen: https://www.aad.org/public/everyday-care/sun-protection/shade-clothing-sunscreen/how-to-apply-sunscreen

Original application code: MIT (LICENSE). Vendored third-party software/model retain their own notices (THIRD_PARTY_NOTICES.txt).

## v1.3 upgrade

The app has versioned CSS/JS entry URLs and an atomic `prini-beauty-v1.3` cache with both local inference engines. Existing v1/v1.1/v1.2 users should refresh the hosted page online once, wait for **Offline ready**, then try a portrait again. Previous cached application assets are retired after the new worker activates. User-supplied images are never cached. The ordinary 478-point MediaPipe model is preferred when WebGL works; compatibility mode uses TensorFlow.js CPU with only 68 facial landmarks and is slower/coarser. Optional manually aligned portrait results are explicitly static approximations, not automatic tracking.

## v1.3 visual upgrade

Realistic synthetic transparent hair-only textures replace the old geometric render. Ten local PNG cutouts support eight style references, with face exclusion, approximate ear preservation for bun/braid/pony, feathered roots, sampled crown brightness and photo-relative positioning. The photo may crop long hair; neither original hair removal nor 3D hair physics is implemented. Foundation uses a limited shade-matched coverage layer rather than replacing skin; the source face is unchanged and high-frequency skin texture remains visible. Under-eye correction, upper lid pigments, eyeliner, fine lashes, brow tint, graduated cheek blush/bronzer and highlight are individually adjustable. The full look is still an AR approximation, not a generative edit or guaranteed salon result.
