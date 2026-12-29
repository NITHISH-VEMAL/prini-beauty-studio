# Prini Beauty v1.5 — 29 December 2026

Visual regression uses the same three original unrelated synthetic sample portraits at original pixel dimensions, with each look's Full preset. The user has not provided their private photo for any offline test. Local AR only; no external inference, no personal photo persistence. Static GitHub Pages cannot host an inference server.

## Actual visual and numerical comparisons
- Original, v1.4 Full and v1.5 Full side-by-side visually inspected for fair Smoky Reception, medium Muhurtham, deep Traditional Red. New frequency-separated foundation reduces plastic smoothing, preserves visible texture and native skin depth, and corrects localized darkness/colour without flattening face lighting. Swept blush, gradual outer crease/inner shimmer replace circular/opaque pigment blotches. No face reshaping.
- Cheek texture retention metric: high-pass luminance RMS (source minus Gaussian sigma 1.4), measured in two small cheek regions away from major facial edges. v1.4 vs v1.5 RMS as percent of original: fair 52.0% → 86.2%; medium 54.4% → 84.6%; deep 50.3% → 83.0%. Higher retention here means less texture loss; not a clinical or salon efficacy measure.
- Mean facial luminance change (8-bit weighted RGB units), v1.4 then v1.5: fair +0.97 → −2.25; medium +3.34 → −1.05; deep +5.16 → +0.40. The new algorithm is shade/lighting preserving rather than a whole-face brightening layer.
- Pixels with max RGB channel difference >10 inside face excluding lip / at lip: fair 17,545 / 1,565; medium 16,688 / 1,752; deep 21,325 / 1,778. Outside facial oval plus 4-pixel margin: exactly zero changed pixels; maximum absolute channel difference is 0 in all three portraits.
- Samples use bundled synthetic-only landmarks and do not initialize runtime models. Catalogue generated from the same renderer and preset, and live mode uses a 240-pixel analysis cap while photos retain full source-resolution pixels with up to 570-pixel analysis.
- No change to the two-screen makeup-only workflow, privacy controls, 16 look designs, before/after, downloadable photo, native share, local runtime, or 75-static-URL offline structure. Physical camera and real native device share require owner testing; simulated Chromium camera and share tests exercise the actual on-device software paths.

## Actual v1.5 entrypoint regression
- Chromium 390×844 touch viewport, WebGL disabled and local CPU compatibility; actual repository-relative HTTP entry point.
- All three synthetic samples rendered (1.89, 1.23, 1.40 seconds under shared workload) and sample mode correctly avoided initializing the face tracker.
- Two-screen chooser/mirror, before/after comparison, changing presets, zero intensity exactly matching original pixels, direct JPEG download, mocked native file-share call all passed. No hair, products, cost or lesson UI/assets.
- 75 allowlisted static cache entries, no cookies or local/session storage. Actual offline reload, sample render and file upload, real local CPU alignment and makeup rendering all passed.
- Controlled synthetic moving browser MediaStream reached live local CPU tracking. Motion/capture/track-release assertions still in progress at immutable packaging; no physical iPhone testing or true native share destination tested. The source remains an AR approximation and the app has no inference server.
