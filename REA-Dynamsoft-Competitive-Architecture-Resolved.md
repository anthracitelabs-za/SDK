# Dynamsoft Capture Vision SDK — competitive report extension

**Append after Section 25 of the preceding Dynamsoft report.** This is deliberately an append-only document: Sections 1–25 of the earlier chat report are not rewritten or corrected here. No standalone original report file was available to concatenate byte-for-byte. The previous text remains intact in the chat; the attached catalogue is the ranking source for this extension. A project copy of the catalogue with the suffix `(1)` was readable; the exact newly uploaded path was not present in the working container. Its content identifies the same 24-category, 271-row catalogue. No claim of byte identity with the missing upload is made.

**Date:** 10 December 2026. **Competitive baseline:** Dynamsoft Capture Vision C++ 3.6.6000 (26 November 2026 per preceding report), not a measured binary-level comparison. **Ranking source:** REA-SDK-Expanded-Ranked-Dependency-Catalogue (1).md. The source rating and original order are preserved; candidate routes are chosen for the capability, not simply by total score. Ratings are qualitative prior screening values, not new benchmark scores. The term “candidate route” includes combinations, alternatives, and explicitly custom implementation work. Two routes do not necessarily mean two independent or ready-made implementations. Where the catalogue lacks two verified direct substitutes, the gap is stated rather than filled with fictional parity.

# 26. Complete capability-to-dependency mapping

## 26.1 Interpretation and evidence rules

The preceding report identifies shared capture, image processing, recognition, neural resources, PDF, identity, semantic parsing, streaming and FFI. This extension maps each of those responsibilities, all 13 native modules, all 19 third-party attributions, all 21 named neural artifacts, the 12 parser identifiers and the symbology families into two candidate routes wherever feasible. Tooling, OS targets, standards, datasets and exclusions are mapped separately. The routes do not require shipping both choices. No claim is made that a generic OCR or inference engine supplies a trained barcode restoration model. An ID such as `04.01` means catalogue category 4, first ranked row. The complete original six columns and added role are in Section 27.

**Evidence levels:** catalogue-derived (rank, version, listed OS); upstream-supported (specific API or documented feature); proposed (integration plan); unfilled (specialist capability missing). Every route is unqualified for REA until it passes tests. No library is asserted to outperform Dynamsoft based on its score. For supported OS/CPU, distinguish portable source, official binary support, native build requirements and actual qualification. The original catalogue's `P`, `A-native`, `Mdl`, `H`, `T`/data/standard distinctions remain authoritative as recorded there. Latest versions are not silently repinned; recheck exact release, yanks and MSRV before lockfile generation.

## 26.2 Capture, shared vision and orchestration

| Dynamsoft capability / component | Candidate route A (catalogue rating; ID) | Candidate route B (catalogue rating; ID) | Connection / parity gate |
|---|---|---|---|
| Native core and shared types | Rust (Edition 2024) (10/10; 01.01) + Rust std (10/10; 01.03) | kornia-image (10/10; 03.01) + C (7/10; 01.05) | One Rust-owned core; Kornia adapter over validated image views, not a second core; C is public boundary. |
| Router and workflow JSON | serde (10/10; 11.01) + serde_json (9.9/10; 11.02) | schemars (8.5/10; 11.05) + nom (8/10; 10.06) | First-party typed DAG; schema validation and parser utilities are complementary, not existing routers. |
| ROI dependencies and coordinate transforms | kornia-imgproc (10/10; 03.02) + nalgebra (8/10; 03.08) | imageproc (9/10; 03.03) + kornia-image (10/10; 03.01) | Compose source-to-ROI homographies; reject cycles and singular transforms; grid/ROI compiler is custom. |
| Synchronous capture and multi-page job API | Rust std (shared) (10/10; 12.01) + crossbeam-channel (9.8/10; 12.02) | flume (8/10; 12.05) + serde_json (9.9/10; 11.02) | Bounded job runner, return owned immutable results, page IDs and ordered output; custom orchestration. |
| Continuous image source and backpressure | crossbeam-channel (9.8/10; 12.02) + Rust std (shared) (10/10; 12.01) | flume (8/10; 12.05) + parking_lot (8.5/10; 12.04) | Use bounded channels, latest-frame policy only for live video, lossless backpressure for files; adapter is custom. |
| Frame metadata, raw strides, ownership | kornia-image (10/10; 03.01) + Rust std (10/10; 01.03) | bytes (7.5/10; 11.10) + Rust std (10/10; 01.03) | Validate plane extents and formats with checked arithmetic; borrow only during call or retain via owner token. |
| Camera input / focus / zoom / torch | yuvutils-rs (9/10; 03.04) + Android NDK (8.8/10; 19.06) | libyuv (8/10; 03.09) + iOS / Xcode SDK (8.8/10; 19.07) | Conversion and platform toolchains only; actual CameraX/Camera2, AVFoundation and desktop capture adapters must be written/qualified; no equivalent camera SDK in list. |
| JPEG decode/encode | image (10/10; 02.01) + zune-jpeg (9/10; 02.03) | libjpeg-turbo (8/10; 02.07) | Measure exact EXIF handling, malformed input and throughput; zune-jpeg decode only, use image encoder or native JPEG route. |
| PNG and alpha | image (10/10; 02.01) | png (8.5/10; 02.04) | Use explicit alpha compositing rules; direct png if limits/streaming control needed. |
| TIFF/BigTIFF and multipage | tiff (9.5/10; 02.02) | tiff (shared) (9/10; 09.03) + image (10/10; 02.01) | Same tiff project cross-referenced, not two independent TIFF implementations; alternate wrapper route only, native LibTIFF would need new candidate. |
| GIF/BMP/WebP input | image (10/10; 02.01) | zune-image (8.5/10; 02.05) + image-webp (8/10; 02.06) | Select codec features; zune-image does not guarantee GIF support, retain image for GIF unless independently qualified. |
| HEIC/JPEG XL optional | libheif (6.5/10; 02.11) | jxl-oxide (7.5/10; 02.08) + jpegxl-rs (7/10; 02.09) | Different formats; HEIC native profile, JXL pure decode vs native encoding; no unsupported parity claim. |
| Grayscale, RGB and channel conversion | kornia-imgproc (10/10; 03.02) | imageproc (9/10; 03.03) | Use one shared linear/pixel-domain contract; compare output precision. |
| NV12/NV21/YUV camera processing | yuvutils-rs (9/10; 03.04) | libyuv (8/10; 03.09) | Use luma plane directly when sufficient; validate full/limited range, BT.601/709 and stride. |
| Color inversion and mirrored capture | kornia-imgproc (10/10; 03.02) + Tapirscan (9.5/10; 04.01) | imageproc (9/10; 03.03) + ZXing-C++ (9/10; 04.03) | Create alternate ROI view only if needed; preserve mirror/inversion flags; validate per symbology. |
| Downscale/upscale and small symbol recovery | pic-scale (8.8/10; 03.05) | fast_image_resize (8.8/10; 03.06) | Both high-ranked specialist candidates; benchmark against built-in Kornia scaling, retain one extra. |
| Binarization / adaptive local thresholds | imageproc (9/10; 03.03) | kornia-imgproc (10/10; 03.02) + Rust std (10/10; 01.03) | Classical local threshold in imageproc; Kornia + first-party adaptive method where missing; no fixed threshold across corpus. |
| Morphology and noise suppression | kornia-imgproc (10/10; 03.02) | imageproc (9/10; 03.03) | Kernel bank, chosen by ROI quality; avoid destroying tiny modules. |
| Contours / regions / connected components | kornia-imgproc (10/10; 03.02) + imageproc (9/10; 03.03) | OpenCV / opencv-rust (7.5/10; 03.11) | Ranked pure Rust composition; OpenCV reference exception. |
| Line detection and texture suppression | imageproc (9/10; 03.03) + nalgebra (8/10; 03.08) | kornia-imgproc (10/10; 03.02) + OpenCV / opencv-rust (7.5/10; 03.11) | First-party line assembly and texture heuristics; do not interpret generic edge detection as complete feature parity. |
| Smoothing and sharpness/quality scoring | libblur (8.5/10; 03.07) + kornia-imgproc (10/10; 03.02) | imageproc (9/10; 03.03) + nalgebra (8/10; 03.08) | Measure contrast, saturation, blur and geometry; conventional blur is not learned deblur. |
| Perspective correction and deskew | kornia-imgproc (10/10; 03.02) + nalgebra (8/10; 03.08) | imageproc (9/10; 03.03) + nalgebra (8/10; 03.08) | Prefer fixed-point u8 where error tolerance permits; test pixel centers and interpolation. |
| Region predetection and shared cache | kornia-imgproc (10/10; 03.02) + Tapirscan (9.5/10; 04.01) | imageproc (9/10; 03.03) + AnyDCode (anyd) (8.7/10; 04.05) | Reuse grayscale/pyramid/cache by frame+ROI+transform+algorithm parameters; custom cache budget. |
| Candidate-level scheduling and cancellation | Rust std (shared) (10/10; 12.01) + crossbeam-channel (9.8/10; 12.02) | Rayon (9/10; 12.03) + flume (8/10; 12.05) | First-party priority scheduler; avoid nested worker pools; cancellation at adapter stage boundaries; no claim library splits opaque scanner calls. |
| Intermediate results and trace events | tracing (9.5/10; 11.04) + serde (10/10; 11.01) | tracing-subscriber (8.3/10; 11.07) + thiserror (9.7/10; 11.03) | Typed immutable events with source geometry; sampling and redaction; tracing alone is not a result receiver. |
| Final aggregation and result filtering | serde (10/10; 11.01) + Rust std (shared) (10/10; 12.01) | bytes (7.5/10; 11.10) + parking_lot (8.5/10; 12.04) | Custom aggregation, schema, ownership and deterministic result order. |
| Multi-frame verification/deduplication | Rust std (shared) (10/10; 12.01) + crossbeam-channel (9.8/10; 12.02) | parking_lot (8.5/10; 12.04) + flume (8/10; 12.05) | First-party track association, evidence votes, forget TTL, time ordering, distinct identical payloads at separate locations. |
| Grid/barcode line layout and gap inference | nalgebra (8/10; 03.08) + kornia-imgproc (10/10; 03.02) | imageproc (9/10; 03.03) + kornia-image (10/10; 03.01) | Fit robust axes and rows/columns; infer gaps only as candidate ROIs, never fabricate decoded values. |

## 26.3 Barcode coverage and difficult conditions

| Dynamsoft capability / component | Candidate route A (catalogue rating; ID) | Candidate route B (catalogue rating; ID) | Connection / parity gate |
|---|---|---|---|
| Broad barcode image localization | Tapirscan (9.5/10; 04.01) | Barry (9.3/10; 04.02) + ZXing-C++ (9/10; 04.03) | Independent evaluation; primary Tapirscan, Barry complement; ZXing-C++ mature reference, not automatic shipping. |
| EAN-8 / EAN-13 / UPC-A / UPC-E | Tapirscan (9.5/10; 04.01) | ZXing-C++ (9/10; 04.03) + rxing (8.8/10; 04.04) | Test supplements, leading zeros, checksums, quiet zones and ECI separately. |
| Code 39 / Extended Code 39 | Tapirscan (9.5/10; 04.01) | ZXing-C++ (9/10; 04.03) + AnyDCode (anyd) (8.7/10; 04.05) | Validate extended encoding, check-digit policy and blurred symbols. |
| Code 93 / Code 128 / GS1-128 | Tapirscan (9.5/10; 04.01) | ZXing-C++ (9/10; 04.03) + rxing (8.8/10; 04.04) | Qualify GS1 FNC1 handling and raw bytes; GS1 parser downstream. |
| Code 11 / MSI | AnyDCode (anyd) (8.7/10; 04.05) | Tapirscan (9.5/10; 04.01) | Format-level image-scan support is conditional; structural decode may need a separate sampler; verify exact release. |
| Codabar / ITF | Tapirscan (9.5/10; 04.01) | ZXing-C++ (9/10; 04.03) + rxing (8.8/10; 04.04) | Test bearer bars and check-digit variants. |
| Industrial 2 of 5 | AnyDCode (anyd) (8.7/10; 04.05) | Tapirscan (9.5/10; 04.01) | No guaranteed scanner parity; confirm decode table and independent conformance tests. |
| QR Model 2 | Tapirscan (9.5/10; 04.01) | ZXing-C++ (9/10; 04.03) + AnyDCode (anyd) (8.7/10; 04.05) | Include binary data, ECI, structured append and inverted/curved labels. |
| Micro QR / QR Model 1 / rMQR | Barry (9.3/10; 04.02) | ZXing-C++ (9/10; 04.03) + AnyDCode (anyd) (8.7/10; 04.05) | Individually qualify Micro QR and rMQR; Model 1 is separate and not established for every route. |
| Data Matrix ECC200 | Tapirscan (9.5/10; 04.01) | ZXing-C++ (9/10; 04.03) + datamatrix-rs (datamatrix) (7.7/10; 04.08) | datamatrix crate structural sample decoding, not full image detector; test rectangular matrices, ECI and inversion. |
| Legacy Data Matrix ECC / DMRE | AnyDCode (anyd) (8.7/10; 04.05) | ZXing-C++ (9/10; 04.03) | No guarantee of legacy ECC coverage; DMRE and ECC200 separate; gap until conformance. |
| PDF417 / Compact PDF417 | Barry (9.3/10; 04.02) | ZXing-C++ (9/10; 04.03) + rxing (8.8/10; 04.04) | Macro metadata, row indicators, clipped edges and error correction fixtures. |
| MicroPDF417 | Barry (9.3/10; 04.02) | ZXing-C++ (9/10; 04.03) | Both candidates to qualify; upstream ZXing-C++ lists MicroPDF417; verify pinned release/feature flags. |
| Aztec / Aztec Rune | AnyDCode (anyd) (8.7/10; 04.05) | ZXing-C++ (9/10; 04.03) | Separate rune support test; do not assume image localization from structural list. |
| MaxiCode modes 2–5 | ZXing-C++ (9/10; 04.03) | AnyDCode (anyd) (8.7/10; 04.05) | Verify modes and carrier-message semantics, including binary content. |
| DotCode | AnyDCode (anyd) (8.7/10; 04.05) | Tapirscan (9.5/10; 04.01) | AnyDCode structural candidate; independent image-decoder coverage uncertain; second route exploratory. |
| GS1 DataBar family | ZXing-C++ (9/10; 04.03) | Tapirscan (9.5/10; 04.01) + rxing (8.8/10; 04.04) | Test all seven variants separately; GS1 parsing after decoding. |
| GS1 Composite | AnyDCode (anyd) (8.7/10; 04.05) | ZXing-C++ (9/10; 04.03) + GS1 Barcode Syntax Engine (9.8/10; 10.01) | Barry documents linked DataBar with CC-A/CC-B partial Composite support; add Barry as first specialist trial. AnyDCode structural research and component decode are not evidence of full Composite coverage; GS1 parser does not decode images. |
| Patch Code / Pharmacode | AnyDCode (anyd) (8.7/10; 04.05) | Tapirscan (9.5/10; 04.01) | Coverage gap for exact variant until verified; custom structural route may be necessary. |
| USPS Intelligent Mail / Postnet / Planet | AnyDCode (anyd) (8.7/10; 04.05) | Tapirscan (9.5/10; 04.01) | AnyDCode documents postal codecs but detection is marked unimplemented; build a height-modulated-bar sampler and independent conformance fixtures. Second route is an unverified screening candidate, not a ready reader. |
| Australian Post / Royal Mail | AnyDCode (anyd) (8.7/10; 04.05) | Tapirscan (9.5/10; 04.01) | AnyDCode codec plus custom localization; the other route is exploratory. No second confirmed end-to-end reader. |
| Multiple and mixed-format barcodes | Tapirscan (9.5/10; 04.01) | Barry (9.3/10; 04.02) + ZXing-C++ (9/10; 04.03) | Separate detection from deduplication; preserve same payload at distinct positions. |
| Orientation and geometric distortion | Tapirscan (9.5/10; 04.01) + kornia-imgproc (10/10; 03.02) | AnyDCode (anyd) (8.7/10; 04.05) + nalgebra (8/10; 03.08) | Use source transforms and geometric sample recovery; curved QR has explicit AnyDCode path. |
| Curved / nonplanar barcodes | AnyDCode (anyd) (8.7/10; 04.05) | kornia-imgproc (10/10; 03.02) + Tapirscan (9.5/10; 04.01) | Second route requires first-party piecewise sampling, not planar warp alone. |
| Low-resolution / tiny modules | Tapirscan (9.5/10; 04.01) + pic-scale (8.8/10; 03.05) | ZXing-C++ (9/10; 04.03) + fast_image_resize (8.8/10; 03.06) | Targeted scaling; no hallucinated modules; exact payload and calibrated acceptance. |
| Blur and motion recovery (classical) | Tapirscan (9.5/10; 04.01) + kornia-imgproc (10/10; 03.02) | AnyDCode (anyd) (8.7/10; 04.05) + libblur (8.5/10; 03.07) | Preprocessing/alternative sampling, not verified learned restoration; defer model until measured failure cluster. |
| DPM damaged/etched Data Matrix | DPMRead (7/10; 04.10) + datamatrix-rs (datamatrix) (7.7/10; 04.08) | Tapirscan (9.5/10; 04.01) + imageproc (9/10; 03.03) | DPMRead has optional ML localization/module classification (release/build flags differ). Isolate structural decoder; second pipeline uses adaptive ROI processing. DPM benchmark and model rights required. |
| QR-specific alternative | rqrr (7.8/10; 04.07) | quircs (7.3/10; 04.09) | Specialist alternatives; enable only with incremental recall gain. |
| Partial payload and unread geometry | Tapirscan (9.5/10; 04.01) | AnyDCode (anyd) (8.7/10; 04.05) + Barry (9.3/10; 04.02) | Tapirscan inspect exposes unread candidates; never treat inferred partial values as accepted payload. |
| Confidence, source geometry and module estimate | Tapirscan (9.5/10; 04.01) | Barry (9.3/10; 04.02) + ZXing-C++ (9/10; 04.03) | Expose nullable metadata with provenance; calibrate independently by backend, no invented confidence. |
| ECI and raw bytes | ZXing-C++ (9/10; 04.03) | rxing (8.8/10; 04.04) + AnyDCode (anyd) (8.7/10; 04.05) | Check ECI segments and raw bytes at pinned API; preserve unknown encoding, no lossy UTF-8 substitution for validation. |
| Symbology-specific constraints | Tapirscan (9.5/10; 04.01) + serde (10/10; 11.01) | ZXing-C++ (9/10; 04.03) + nom (8/10; 10.06) | Format whitelist, lengths, check digit and ROI policy; strict postvalidation separate from confidence. |

## 26.4 OCR, neural assets and identity

| Dynamsoft capability / component | Candidate route A (catalogue rating; ID) | Candidate route B (catalogue rating; ID) | Connection / parity gate |
|---|---|---|---|
| Text detection and line OCR | RustO! (rusto-rs) (9.5/10; 05.01) + PP-OCRv6 Tiny FP32 (9.7/10; 07.01) | Ocrs (9/10; 05.02) + Ocrs model weights (8.4/10; 07.08) | Compare PP-OCR Tiny vs Ocrs on CER/WER and geometry; choose one default OCR pipeline. |
| Full-page multilingual OCR | RustO! (rusto-rs) (9.5/10; 05.01) + OCR dictionaries/language packs (8.5/10; 07.06) | OAR-OCR (8.8/10; 05.03) + OAR-OCR layout weights (8/10; 07.14) | Extra capability beyond verified DCV zonal OCR; qualify each language and reading order; model-specific license. |
| Character geometry / confidence | Ocrs (9/10; 05.02) + Ocrs model weights (8.4/10; 07.08) | RustO! (rusto-rs) (9.5/10; 05.01) + PP-OCRv6 Tiny FP32 (9.7/10; 07.01) | Require real alignment and per-character geometry evidence; do not split line bbox into fake character boxes. |
| Numeric and alphabetic text models | PP-OCRv6 Tiny FP32 (9.7/10; 07.01) + RustO! (rusto-rs) (9.5/10; 05.01) | Ocrs model weights (8.4/10; 07.08) + Ocrs (9/10; 05.02) | Use restricted charset/postfilter or separately trained decoder; not equivalent to dedicated Dynamsoft weights. |
| Text line orientation | PP-LCNet document/textline orientation (8.3/10; 07.09) + RTen (9.7/10; 06.01) | RustO! (rusto-rs) (9.5/10; 05.01) + kornia-imgproc (10/10; 03.02) | PP-LCNet model candidate; second route evaluates rotated ROIs; test all orientations, no claim beyond verified profile. |
| MRZ localization | RustO! (rusto-rs) (9.5/10; 05.01) + kornia-imgproc (10/10; 03.02) | DocAligner (8.2/10; 07.10) + Ocrs (9/10; 05.02) | Geometric document/line proposals, restricted MRZ ROI and first-party localization; no dedicated verified MRZ locator in catalogue. |
| MRZ character and text-line OCR | PP-OCRv6 Tiny FP32 (9.7/10; 07.01) + RustO! (rusto-rs) (9.5/10; 05.01) | Ocrs model weights (8.4/10; 07.08) + Ocrs (9/10; 05.02) | Use restricted alphabet and check-digit-assisted ranking; OCR-B training candidate remains gap. |
| VIN printed recognition | RustO! (rusto-rs) (9.5/10; 05.01) + PP-OCRv6 Tiny FP32 (9.7/10; 07.01) | Ocrs (9/10; 05.02) + Ocrs model weights (8.4/10; 07.08) | Restricted alphabet and syntax; do not conflate printed VIN OCR with barcode VIN. |
| Portrait region localization | YuNet ONNX (8.2/10; 07.11) + RTen (9.7/10; 06.01) | DocAligner (8.2/10; 07.10) + kornia-imgproc (10/10; 03.02) | YuNet face box plus calibrated document portrait geometry; second route template/geometry not face detector; not biometric verification. |
| Blank portrait detection | YuNet ONNX (8.2/10; 07.11) + kornia-imgproc (10/10; 03.02) | imageproc (9/10; 03.03) + DocAligner (8.2/10; 07.10) | Use quality and region heuristics; abstain if uncertain, no identity matching. |
| Character correction and overlapping glyphs | Ocrs (9/10; 05.02) + nom (8/10; 10.06) | RustO! (rusto-rs) (9.5/10; 05.01) + OCR dictionaries/language packs (8.5/10; 07.06) | First-party constrained decoding/repair with provenance; no silent change to raw OCR. |
| OCR precision selection | PP-OCRv6 Tiny FP32 (9.7/10; 07.01) | PP-OCRv6 Tiny INT8 (9.3/10; 07.02) + PP-OCRv6 Tiny FP16 (9/10; 07.03) | FP32 accuracy baseline, INT8/FP16 candidates; compare speed and CER; separate Small FP32 escalation. |
| Neural runtime CPU | RTen (9.7/10; 06.01) + rusto-rten (9.5/10; 06.02) | rusto-nn (9/10; 06.03) | RTen/RustO adapter vs rusto-nn; one selected backend per default build. |
| Native inference compatibility | ONNX Runtime (8.9/10; 06.04) + ort (8.7/10; 06.06) | Tract (8.8/10; 06.05) | ORT native reference + Rust wrapper versus Tract; verify ops, artifact format and RC status. |
| Mobile/edge inference | MNN (8.2/10; 06.07) | LiteRT (TensorFlow Lite) (8/10; 06.09) + ncnn (7.9/10; 06.10) | Alternate MNN, LiteRT, ncnn profiles only if qualified; CPU remains baseline. |
| On-demand model loading and versioning | RTen (9.7/10; 06.01) + sha2 (9.8/10; 13.02) | ONNX Runtime (8.9/10; 06.04) + ed25519-dalek (9.8/10; 13.01) | Custom manifest/cache with lazy load, verified hash and signature, eviction; no proprietary weights. |
| Document orientation | PP-LCNet document/textline orientation (8.3/10; 07.09) + RTen (9.7/10; 06.01) | RustO! (rusto-rs) (9.5/10; 05.01) + kornia-imgproc (10/10; 03.02) | Model classification versus multi-orientation scoring; evaluate rotation and mixed text lines. |
| Page layout and reading order | OAR-OCR (8.8/10; 05.03) + OAR-OCR layout weights (8/10; 07.14) | PicoDet (7.8/10; 07.16) + RTen (9.7/10; 06.01) | OAR layout profile vs custom detector+layout reconstruction; trained model and reading order required. |
| Table structure and cell extraction | SLANet (8/10; 07.12) + OAR-OCR (8.8/10; 05.03) | SLANeXt (8/10; 07.13) + OAR-OCR table/cell weights (8/10; 07.15) | SLANet vs SLANeXt + cell model; validate TEDS/cell exactness, not merely table boundary. |

## 26.5 Documents, PDF, semantics and delivery

| Dynamsoft capability / component | Candidate route A (catalogue rating; ID) | Candidate route B (catalogue rating; ID) | Connection / parity gate |
|---|---|---|---|
| Document/table quadrilateral detection | doc-quad (9/10; 08.01) | DocAligner (shared) (8.5/10; 08.03) | Classical vs learned; table boundary is not table cell recognition. |
| White-on-white / cluttered document detection | DocAligner (shared) (8.5/10; 08.03) + Kornia (shared) (9/10; 08.02) | doc-quad (9/10; 08.01) + imageproc (9/10; 03.03) | Compare edge/corner recall; require benchmark on white backgrounds and low contrast. |
| Crop, deskew, perspective and enhancement | Kornia (shared) (9/10; 08.02) + nalgebra (8/10; 03.08) | OpenCV document pipeline (7.5/10; 08.06) | Native OpenCV fallback only if qualified; coordinate roundtrip and image fidelity. |
| Nonplanar document correction | UVDoc (shared) (8.4/10; 08.05) | DocTr (7/10; 08.07) | UVDoc vs DocTr; both separate model/license qualification; not guaranteed Dynamsoft feature. |
| Multiple document regions | doc-quad (9/10; 08.01) + kornia-imgproc (10/10; 03.02) | DocAligner (shared) (8.5/10; 08.03) + OAR-OCR (8.5/10; 08.04) | First-party non-max suppression and containment rules; measure duplicate/overlap errors. |
| Native PDF text/image/path extraction | PDF Oxide (pdf_oxide) (9.4/10; 09.01) | pdfium-render (8.5/10; 09.04) + lopdf (8/10; 09.05) | PDF Oxide primary; PDFium/lopdf alternative route; validate native text glyphs, transforms, path and image availability. |
| PDF rasterization | Hayro (9.3/10; 09.02) | pdfium-render (8.5/10; 09.04) + PDFium (7.5/10; 09.07) | Hayro vs PDFium native; compare fidelity and throughput on encrypted/rotated/complex PDFs. |
| Multimodal PDF capture | PDF Oxide (pdf_oxide) (9.4/10; 09.01) + Hayro (9.3/10; 09.02) | pdfium-render (8.5/10; 09.04) + lopdf (8/10; 09.05) | Custom hybrid router merges native evidence and ROI raster fallback; libraries alone do not establish multimodal capture parity. |
| PDF page order/coordinates and DPI | PDF Oxide (pdf_oxide) (9.4/10; 09.01) + Hayro (9.3/10; 09.02) | pdfium-render (8.5/10; 09.04) | Normalize cropbox/mediabox, rotation and user units; page IDs preserved. |
| PDF/TIFF streaming and memory cap | PDF Oxide (pdf_oxide) (9.4/10; 09.01) + tiff (shared) (9/10; 09.03) | pdfium-render (8.5/10; 09.04) + tiff (9.5/10; 02.02) | Lazy pages, bounded decoded pixels, reject decompression bombs; no full document buffering. |
| Image-to-PDF export | PDF Oxide (pdf_oxide) (9.4/10; 09.01) + image (10/10; 02.01) | lopdf (8/10; 09.05) + image (10/10; 02.01) | Validate output fidelity, page boxes and metadata; searchable PDF separate feature. |
| GS1 AI and Digital Link | GS1 Barcode Syntax Engine (9.8/10; 10.01) | nom (8/10; 10.06) + GS1 Barcode Syntax Resource / reference dictionary (10/10; 22.01) + GS1 Digital Link (9.8/10; 22.02) | Second route first-party standards parser; no second verified ready-made GS1 engine in list. |
| MRTD TD1 ID | mrz (9/10; 10.02) | nom (8/10; 10.06) + ICAO Doc 9303 (9.8/10; 22.03) | Compare independent rules implementation; document format and check digits. |
| MRTD TD2 ID | mrz (9/10; 10.02) | mrz (cheminfo JS) (6.5/10; 10.07) + ICAO Doc 9303 (9.8/10; 22.03) | JS reference only, no production native dependency; verify MRZ variants. |
| MRTD TD2 VISA | mrz (9/10; 10.02) | nom (8/10; 10.06) + ICAO Doc 9303 (9.8/10; 22.03) | Verify MRV-A/B nomenclature and field layout, not identical to every Dynamsoft identifier. |
| MRTD TD3 passport | mrz (9/10; 10.02) | mrz (cheminfo JS) (6.5/10; 10.07) + ICAO Doc 9303 (9.8/10; 22.03) | Independent reference plus conformance; parse raw text, preserve filler characters. |
| MRTD TD3 VISA | mrz (9/10; 10.02) | nom (8/10; 10.06) + ICAO Doc 9303 (9.8/10; 22.03) | Specific visa layout fixtures required. |
| French TD2 ID | mrz (9/10; 10.02) | mrz (cheminfo JS) (6.5/10; 10.07) + nom (8/10; 10.06) | French national variation coverage uncertain; first-party rules if absent. |
| AAMVA DL/ID | aamva (8.5/10; 10.03) | nom (8/10; 10.06) + AAMVA DL/ID (9.5/10; 22.05) | Parse predecoded payload; avoid redundant rxing scan; versioned issuer rules. |
| AAMVA magnetic stripe payload | aamva (8.5/10; 10.03) + nom (8/10; 10.06) | nom (8/10; 10.06) + AAMVA DL/ID (9.5/10; 22.05) | Magstripe parser not confirmed in crate; second route custom rules; acquisition hardware out of scope. |
| South African driver's licence | South African driver's licence codec (unselected) (5/10; 10.09) + nom (8/10; 10.06) | South African driver's licence codec (unselected) (5/10; 10.09) + ring (8/10; 13.06) | Both are implementation routes, not existing codec choices. Authorized specifications, keys where applicable and lawful test data; no invented decryption support. |
| Aadhaar | aadhaar-offline-kyc (8.5/10; 10.04) | quick-xml (8/10; 10.05) + ring (8/10; 13.06) | First-party second route requires authorized schema/trust roots and correct signature algorithms; no blanket authenticity guarantee. |
| VIN parsing | VIN parser (unselected) (6/10; 10.08) + nom (8/10; 10.06) | VIN parser (unselected) (6/10; 10.08) + VIN standards (8.8/10; 22.13) | Unselected parser; custom validation per jurisdiction, check digit where applicable; no second ready-made library. |
| Semantic status and raw payload | serde (10/10; 11.01) + thiserror (9.7/10; 11.03) | nom (8/10; 10.06) + serde_json (9.9/10; 11.02) | Distinguish visual decode, structural parse, checksum, signature verification, and unknown; preserve raw data securely. |
| C/C++ native ABI | C ABI (10/10; 14.01) + cbindgen (9.8/10; 14.02) | C++ RAII (9.5/10; 14.03) + CMake (8.7/10; 15.10) | One C ABI with C++ RAII wrapper; cbindgen header; ABI regression tests. |
| Python binding | PyO3 (8.8/10; 14.06) + maturin (7.8/10; 14.13) | C ABI (10/10; 14.01) + cbindgen (9.8/10; 14.02) | PyO3 wheel versus thin host C FFI; no duplicate engine. |
| .NET binding | .NET Native Interop (9/10; 14.04) + .NET SafeHandle (9/10; 14.05) | C ABI (10/10; 14.01) + cbindgen (9.8/10; 14.02) | Both one native ABI; SafeHandle and generated header as complementary integration, not independent SDKs. |
| Java/Android binding | JNI / jni (8.8/10; 14.07) + cargo-ndk (8.5/10; 15.11) | UniFFI (8.7/10; 14.08) + Android NDK (8.8/10; 19.06) | JNI vs UniFFI Kotlin adapter; Android ABI packaging and lifecycle. |
| iOS Swift/Objective-C binding | UniFFI (8.7/10; 14.08) + iOS / Xcode SDK (8.8/10; 19.07) | C ABI (10/10; 14.01) + cbindgen (9.8/10; 14.02) | UniFFI vs C ABI bridge; XCFramework packaging and privacy manifests. |
| Flutter binding | Dart FFI (8.5/10; 14.09) + Flutter (8.3/10; 14.10) | flutter_rust_bridge (8/10; 14.12) | Direct Dart FFI vs Flutter Rust Bridge; mobile UI and capture are separate. |
| Web/React Native/MAUI | WASM / WebAssembly (7/10; 19.12) + C ABI (10/10; 14.01) | JNI / jni (8.8/10; 14.07) + .NET Native Interop (9/10; 14.04) | WASM host bridge vs native wrappers; catalogue lacks ready-made REA RN/MAUI adapters; treat as separate profiles. |
| Licence and offline entitlements | ed25519-dalek (9.8/10; 13.01) + sha2 (9.8/10; 13.02) | ring (8/10; 13.06) + jsonwebtoken (7.8/10; 13.07) | Ed25519 signature and SHA-256 hash vs ring/JWS verification; no need for network in recognition path. |
| Activation/network transport | Host-provided transport (8.8/10; 13.04) | rustls (8.8/10; 13.05) | Host-provided transport default, rustls optional; TLS does not implement HTTP or licensing by itself. |

## 26.6 All 21 Dynamsoft model artifacts — alternative routes

| Dynamsoft capability / component | Candidate route A (catalogue rating; ID) | Candidate route B (catalogue rating; ID) | Connection / parity gate |
|---|---|---|---|
| Code128Decoder.data | Tapirscan (9.5/10; 04.01) + ZXing-C++ (9/10; 04.03) | RTen (9.7/10; 06.01) + DBNet / CRNN (7.7/10; 07.17) | Classical pair first; research separately trained stripe sequence decoder; DBNet/CRNN is an architecture seed, not a trained Code128 model. |
| Code39ITFDecoder.data | Tapirscan (9.5/10; 04.01) + AnyDCode (anyd) (8.7/10; 04.05) | RTen (9.7/10; 06.01) + DBNet / CRNN (7.7/10; 07.17) | Restricted symbol-specific trained sequence model absent; test classical decoder and neural research route. |
| EAN13Decoder.data | Tapirscan (9.5/10; 04.01) + ZXing-C++ (9/10; 04.03) | rusto-nn (9/10; 06.03) + DBNet / CRNN (7.7/10; 07.17) | Classical checksum route first; need rights-cleared EAN13 training and validation for neural route. |
| DataMatrixQRCodeLocalization.data | Tapirscan (9.5/10; 04.01) + AnyDCode (anyd) (8.7/10; 04.05) | RTen (9.7/10; 06.01) + PicoDet (7.8/10; 07.16) | Classical localization vs trained detector research; PicoDet not barcode-trained by default. |
| DataMatrixQRCodeDeblur.data | AnyDCode (anyd) (8.7/10; 04.05) + kornia-imgproc (10/10; 03.02) | RTen (9.7/10; 06.01) + ONNX Runtime (8.9/10; 06.04) | Neither inference runtime nor blur filter is a trained deblur model; research licensed model/learned restoration and exact payload checks. Barry has selected learned assets; no verified family-wide suite. |
| OneDDeblur.data | Tapirscan (9.5/10; 04.01) + pic-scale (8.8/10; 03.05) | RTen (9.7/10; 06.01) + rusto-nn (9/10; 06.03) | Classical targeted scale/retry vs train/infer a specialist; no model in catalogue. |
| OneDLocalization.data | Tapirscan (9.5/10; 04.01) + AnyDCode (anyd) (8.7/10; 04.05) | RTen (9.7/10; 06.01) + PicoDet (7.8/10; 07.16) | Use oriented candidates; train a compact detector if failure corpus warrants. |
| PDF417Deblur.data | Barry (9.3/10; 04.02) + ZXing-C++ (9/10; 04.03) | RTen (9.7/10; 06.01) + ONNX Runtime (8.9/10; 06.04) | No matching learned weights; classical multi-pass and specialist R&D. |
| PDF417Localization.data | Barry (9.3/10; 04.02) + ZXing-C++ (9/10; 04.03) | RTen (9.7/10; 06.01) + PicoDet (7.8/10; 07.16) | Explicit PDF417 detector model missing; use candidate scan, then train detector if needed. |
| LetterCharRecognition.data | RustO! (rusto-rs) (9.5/10; 05.01) + PP-OCRv6 Tiny FP32 (9.7/10; 07.01) | Ocrs (9/10; 05.02) + Ocrs model weights (8.4/10; 07.08) | Constrain alphabet with explicit evidence; dedicated weights not provided. |
| LowercaseCharRecognition.data | RustO! (rusto-rs) (9.5/10; 05.01) + OCR dictionaries/language packs (8.5/10; 07.06) | Ocrs (9/10; 05.02) + Ocrs model weights (8.4/10; 07.08) | Lowercase model/charset qualification, not existing same weights. |
| MRZCharRecognition.data | Ocrs (9/10; 05.02) + Ocrs model weights (8.4/10; 07.08) | RustO! (rusto-rs) (9.5/10; 05.01) + OCR-B specialist (6.5/10; 07.19) | Character geometry alternative vs OCR-B research; special OCR-B checkpoint not selected. |
| MRZLocalization.data | RustO! (rusto-rs) (9.5/10; 05.01) + kornia-imgproc (10/10; 03.02) | DocAligner (8.2/10; 07.10) + Ocrs (9/10; 05.02) | Text localization + document geometry; dedicated MRZ/portrait model absent; add YuNet for face-based cue only. |
| MRZTextLineRecognition.data | RustO! (rusto-rs) (9.5/10; 05.01) + PP-OCRv6 Tiny FP32 (9.7/10; 07.01) | Ocrs (9/10; 05.02) + Ocrs model weights (8.4/10; 07.08) | Constrained sequence recognition; compare exact MRZ and field validation. |
| NumberCharRecognition.data | RustO! (rusto-rs) (9.5/10; 05.01) + PP-OCRv6 Tiny FP32 (9.7/10; 07.01) | Ocrs (9/10; 05.02) + Ocrs model weights (8.4/10; 07.08) | Numeric whitelist, test ambiguous O/0, I/1 without silent repair. |
| NumberLetterCharRecognition.data | RustO! (rusto-rs) (9.5/10; 05.01) + OCR dictionaries/language packs (8.5/10; 07.06) | Ocrs (9/10; 05.02) + Ocrs model weights (8.4/10; 07.08) | Alphanumeric profile, character-level validation. |
| NumberLowercaseCharRecognition.data | RustO! (rusto-rs) (9.5/10; 05.01) + OCR dictionaries/language packs (8.5/10; 07.06) | Ocrs (9/10; 05.02) + Ocrs model weights (8.4/10; 07.08) | Restrict to configured character set; separate training only if necessary. |
| NumberUppercaseCharRecognition.data | RustO! (rusto-rs) (9.5/10; 05.01) + OCR dictionaries/language packs (8.5/10; 07.06) | Ocrs (9/10; 05.02) + Ocrs model weights (8.4/10; 07.08) | Restricted profile; evaluate uppercase errors. |
| TextLineOrientationCls.data | PP-LCNet document/textline orientation (8.3/10; 07.09) + RTen (9.7/10; 06.01) | RustO! (rusto-rs) (9.5/10; 05.01) + kornia-imgproc (10/10; 03.02) | PP-LCNet classifier vs explicit rotated ROI scoring. |
| UppercaseCharRecognition.data | RustO! (rusto-rs) (9.5/10; 05.01) + OCR dictionaries/language packs (8.5/10; 07.06) | Ocrs (9/10; 05.02) + Ocrs model weights (8.4/10; 07.08) | Restrict alphabet, preserve model output and confidence. |
| VINCharRecognition.data | RustO! (rusto-rs) (9.5/10; 05.01) + PP-OCRv6 Tiny FP32 (9.7/10; 07.01) | Ocrs (9/10; 05.02) + Ocrs model weights (8.4/10; 07.08) | Restricted OCR and independent VIN rules; no dedicated trained VIN artifact established. |

## 26.7 All 19 attributed third-party projects

| Dynamsoft capability / component | Candidate route A (catalogue rating; ID) | Candidate route B (catalogue rating; ID) | Connection / parity gate |
|---|---|---|---|
| Zlib | image (10/10; 02.01) + tiff (9.5/10; 02.02) | zune-image (8.5/10; 02.05) | Codec wrappers include compression routes; flate2/miniz_oxide were previous report suggestions but not separately ranked in attached catalogue; direct dependency choice is a gap. |
| LibTIFF | tiff (9.5/10; 02.02) | tiff (shared) (9/10; 09.03) + image (10/10; 02.01) | Same underlying tiff project; not two independent engines. |
| libjpeg-turbo | zune-jpeg (9/10; 02.03) + image (10/10; 02.01) | libjpeg-turbo (8/10; 02.07) | Pure Rust JPEG decode vs native baseline. |
| LibPNG | png (8.5/10; 02.04) | image (10/10; 02.01) | Direct png vs image façade; may share underlying implementation. |
| Giflib | image (10/10; 02.01) | zune-image (8.5/10; 02.05) | GIF support in second route not established; direct gif crate outside catalogue needs qualification if needed. |
| ZXing | rxing (8.8/10; 04.04) | ZXing-C++ (9/10; 04.03) + Tapirscan (9.5/10; 04.01) | Rust port vs native ZXing-C++ / alternative oriented engine; not exact internal parity. |
| OpenCV | kornia-imgproc (10/10; 03.02) + imageproc (9/10; 03.03) | OpenCV / opencv-rust (7.5/10; 03.11) | Pure Rust composition vs native reference. |
| JsonCpp | serde_json (9.9/10; 11.02) + serde (10/10; 11.01) | postcard (7.5/10; 11.09) | JSON interchange vs alternate binary representation; latter not wire-compatible JSON replacement. |
| Libcurl | Host-provided transport (8.8/10; 13.04) | rustls (8.8/10; 13.05) | Host transport or TLS plus HTTP adapter not selected; no mandatory network client. |
| OpenSSL | rustls (8.8/10; 13.05) + ed25519-dalek (9.8/10; 13.01) | ring (8/10; 13.06) + libsodium (7/10; 13.08) | Different primitives; map per purpose, not universal replacement. |
| PDFium | PDF Oxide (pdf_oxide) (9.4/10; 09.01) + Hayro (9.3/10; 09.02) | pdfium-render (8.5/10; 09.04) + PDFium (7.5/10; 09.07) | Pure Rust hybrid vs native reference. |
| protobuf | RTen (9.7/10; 06.01) + ONNX (9.2/10; 22.08) | ONNX Runtime (8.9/10; 06.04) + ONNX (9.2/10; 22.08) | Runtime-owned ONNX decoding; prost mentioned previously but not independently ranked; don't add duplicate serialization. |
| ONNX Runtime | RTen (9.7/10; 06.01) | ONNX Runtime (8.9/10; 06.04) + ort (8.7/10; 06.06) | Pure Rust vs native ONNX Runtime with Rust interface. |
| pytorch_cpuinfo | Rust std (10/10; 01.03) + NEON (8.8/10; 19.08) + AVX2 (8.8/10; 19.09) | wide (7.5/10; 03.10) + SIMD (9.7/10; 20.02) | Feature detection and dispatch; no equivalent full topology library established in catalogue. |
| FlatBuffers | RTen (9.7/10; 06.01) + ONNX (9.2/10; 22.08) | postcard (7.5/10; 11.09) | RTen artifact internals vs alternate versioned binary wire format, not compatible FlatBuffers substitute. |
| Abseil C++ | Rust std (10/10; 01.03) | parking_lot (8.5/10; 12.04) + bytes (7.5/10; 11.10) | Rust standard library and measured specialists. |
| ONNX | ONNX (9.2/10; 22.08) + RTen (9.7/10; 06.01) | ONNX Runtime (8.9/10; 06.04) + ort (8.7/10; 06.06) | Same format standard, different consumers; not competing standards. |
| Google nsync | Rust std (shared) (10/10; 12.01) + crossbeam-channel (9.8/10; 12.02) | parking_lot (8.5/10; 12.04) + flume (8/10; 12.05) | Rust sync and channel primitives; custom scheduling semantics. |
| libzueci | ZXing-C++ (9/10; 04.03) + rxing (8.8/10; 04.04) | AnyDCode (anyd) (8.7/10; 04.05) + nom (8/10; 10.06) | ECI-aware decoder routes, explicit mapping and unknown encodings; encoding_rs prior report suggestion not separately ranked. |

## 26.8 All 13 observed native modules

| Dynamsoft capability / component | Candidate route A (catalogue rating; ID) | Candidate route B (catalogue rating; ID) | Connection / parity gate |
|---|---|---|---|
| DynamicPdf | PDF Oxide (pdf_oxide) (9.4/10; 09.01) + Hayro (9.3/10; 09.02) | pdfium-render (8.5/10; 09.04) + PDFium (7.5/10; 09.07) | Native content plus raster / native reference. |
| DynamsoftCore | Rust (Edition 2024) (10/10; 01.01) + Rust std (10/10; 01.03) | kornia-image (10/10; 03.01) + bytes (7.5/10; 11.10) | First-party typed core, alternate buffer adapter. |
| DynamsoftCaptureVisionRouter | crossbeam-channel (9.8/10; 12.02) + serde (10/10; 11.01) | flume (8/10; 12.05) + schemars (8.5/10; 11.05) | Custom scheduler and DAG; libraries are enablers. |
| DynamsoftBarcodeReader | Tapirscan (9.5/10; 04.01) + Barry (9.3/10; 04.02) | ZXing-C++ (9/10; 04.03) + rxing (8.8/10; 04.04) | Primary plus complement, alternate benchmark path. |
| DynamsoftLabelRecognizer | RustO! (rusto-rs) (9.5/10; 05.01) + PP-OCRv6 Tiny FP32 (9.7/10; 07.01) | Ocrs (9/10; 05.02) + Ocrs model weights (8.4/10; 07.08) | OCR pipeline alternatives. |
| DynamsoftDocumentNormalizer | doc-quad (9/10; 08.01) + Kornia (shared) (9/10; 08.02) | DocAligner (shared) (8.5/10; 08.03) + UVDoc (shared) (8.4/10; 08.05) | Classical vs learned detection/optional nonplanar correction. |
| DynamsoftCodeParser | GS1 Barcode Syntax Engine (9.8/10; 10.01) + mrz (9/10; 10.02) | nom (8/10; 10.06) + GS1 Barcode Syntax Resource / reference dictionary (10/10; 22.01) + ICAO Doc 9303 (9.8/10; 22.03) | Multiple distinct format parsers; custom fallback. |
| DynamsoftCodeParserDedicator | nom (8/10; 10.06) + serde (10/10; 11.01) | quick-xml (8/10; 10.05) + serde_json (9.9/10; 11.02) | Internal DCV role undisclosed; only plausible parser infrastructure mapping. |
| DynamsoftIdentityUtility | mrz (9/10; 10.02) + YuNet ONNX (8.2/10; 07.11) | DocAligner (8.2/10; 07.10) + Ocrs (9/10; 05.02) | Identity fields, face-region cue and document geometry. |
| DynamsoftImageProcessing | kornia-image (10/10; 03.01) + kornia-imgproc (10/10; 03.02) | imageproc (9/10; 03.03) + OpenCV / opencv-rust (7.5/10; 03.11) | Modular Rust vision versus native reference. |
| DynamsoftNeuralNetwork | RTen (9.7/10; 06.01) + rusto-rten (9.5/10; 06.02) | ONNX Runtime (8.9/10; 06.04) + ort (8.7/10; 06.06) | CPU-first and native alternate. |
| DynamsoftLicense | ed25519-dalek (9.8/10; 13.01) + sha2 (9.8/10; 13.02) | ring (8/10; 13.06) + jsonwebtoken (7.8/10; 13.07) | Custom offline entitlement policy. |
| DynamsoftUtility | image (10/10; 02.01) + crossbeam-channel (9.8/10; 12.02) | nalgebra (8/10; 03.08) + tracing (9.5/10; 11.04) | I/O, layout, streaming and diagnostics; custom utility layer. |

# 27. Full ranked catalogue traceability

All 271 source entries are included below in source order, with original purpose, version, architecture support, URL and score preserved. Row IDs identify repeat references rather than unique packages. Roles: S = selected trial; C = complementary; A = alternative; Q = research/conditional; T = tool/test/standard/target; X = excluded/reference. No row is an unconditional shipping approval.

## 27.1 Category-level top candidate compositions

| Category | Initial route | Alternative / complementary route | Decision |
|---|---|---|---|
| 1. Core language and runtime | Rust + rustc + std | C/C++ or Zig for isolated exceptions | Native core and ABI; language/toolchain not mutually exclusive. |
| 2. Image decoding and encoding | image + tiff | zune-image; native JPEG fallback | One codec façade; no duplicated codecs except proven need. |
| 3. Image processing and computer vision | kornia-image + kornia-imgproc | imageproc + one measured specialist | Shared preprocess graph; optional SIMD/camera specialists. |
| 4. Barcode recognition and decoding | Tapirscan + Barry | ZXing-C++ / rxing; AnyDCode structural recovery | Compare by format and condition, not global scores; no routine four-engine full-frame scanning. |
| 5. OCR and text recognition | RustO! | Ocrs; OAR-OCR advanced profile | Benchmark CER/WER and geometry; one default. |
| 6. Neural inference engines | RTen + rusto-rten adapter | rusto-nn or ONNX Runtime + ort | Select one runtime in minimal build; adapters not distinct engines. |
| 7. Neural models and model assets | PP-OCRv6 Tiny FP32 | Tiny INT8 / Small FP32 | Models versioned and signed; other models feature-specific. |
| 8. Document detection and normalization | doc-quad + Kornia | DocAligner + optional UVDoc | Measure classical vs learned; correct geometry before OCR. |
| 9. PDF and multipage processing | PDF Oxide + Hayro | pdfium-render / PDFium | Native text/graphics extraction plus selective raster fallback. |
| 10. Standards parsing and identity intelligence | GS1 Syntax Engine + mrz | aamva + aadhaar-offline-kyc; nom for gaps | Different domains are complementary; two candidates cannot replace all parser types. |
| 11. Serialization, configuration and diagnostics | serde + serde_json | thiserror + tracing | Typed settings and errors; schema/observability enablers, not substitutes. |
| 12. Concurrency and execution | std + crossbeam-channel | flume + parking_lot; Rayon for measured kernels | One global CPU budget and bounded queues. |
| 13. Cryptography, security and licensing | ed25519-dalek + sha2 | ring + rustls (if transport required) | Sign entitlements and manifests; host transport optional. |
| 14. Foreign function interfaces and language bindings | C ABI + cbindgen | C++ RAII + UniFFI/other bindings | All wrappers use one engine and ownership contract. |
| 15. Build and compiler tooling | Cargo + rustup | cargo-ndk + cross / CMake | Host build tools; lock and test target matrix. |
| 16. Testing and verification | cargo-nextest + proptest | cargo-fuzz + Miri / loom | Test-only complementary evidence, not runtime. |
| 17. Benchmarking and performance measurement | Criterion + CLI harness | iai-callgrind + profilers | Benchmark competitor legally, measure end-to-end. |
| 18. Supply-chain security and DevSecOps | cargo-deny + cargo-vet | cargo-audit + Syft / CycloneDX | Complementary supply-chain controls; sign release artifacts. |
| 19. Native platform and system dependencies | Linux/glibc + Windows/UCRT | macOS + ARM64/mobile toolchains | Targets are coverage commitments, not interchangeable dependencies. |
| 20. Hardware acceleration technologies | CPU + SIMD | XNNPACK / Core ML / wgpu optional | Do not bundle accelerators without gain and support. |
| 21. Evaluation datasets and reference assets | Rights-cleared captures + conformance vectors | BarBeR + SmartDoc + MIDV-2020 | Independent held-out corpus, per-domain datasets; not runtime. |
| 22. Standards and specification dependencies | GS1 + ICAO standards | ISO/IEC + other domain specifications | Conformance inputs; not alternatives to software. |
| 23. Explicitly excluded or non-selected dependencies (reference-only rankings) | OpenCV / Tract reference | Candle / Burn alternative trial only | Retain exclusions; no restricted weights or competitor runtime in production. |
| 24. Engineering and research tools | Competitive report + knowledge map | Exa + Context7 / registries | Research provenance only; not product dependencies. |

## 27.2 1. Core language and runtime

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 01.01 | Rust (Edition 2024) [B] | Rust ownership, memory safety, native ABI-compatible exports, static/dynamic libraries, SIMD and concurrency; primary engine language. | Edition 2024; compiler NV | A | [Official / source](https://doc.rust-lang.org/rustc/platform-support.html) | 10/10 | S: primary language |
| 01.02 | rustc [B] | Rust compiler; native code generation, target features and cross compilation. | NV | H→A | [Official / source](https://www.rust-lang.org/tools/install) | 10/10 | C: pin stable compiler; check maximum MSRV |
| 01.03 | Rust std [B] | Threads, synchronization, allocation, I/O, collections and platform abstraction. | Matches rustc | A | [Official / source](https://doc.rust-lang.org/std/) | 10/10 | C: allocation, ownership and synchronization |
| 01.04 | C++ [N] | Native high-performance kernels, existing CV libraries, SIMD and ABI adapters; use only for justified exceptions. | C++23 standard; compiler dependent | A | [Official / source](https://isocpp.org/) | 7/10 | Q: isolated native bridges |
| 01.05 | C [N] | Small portable native libraries, stable interface boundary, low-level codec or parser integration. | C23 standard; compiler dependent | A | [Official / source](https://www.open-std.org/jtc1/sc22/wg14/) | 7/10 | C: stable C ABI and GS1 bridge |
| 01.06 | Zig [N] | Cross-compilation, native C/C++ interop and potential isolated kernels; not a replacement for Rust baseline. | NV | H→A | [Official / source](https://ziglang.org/download/) | 5/10 | Q: cross-toolchain alternative |

## 27.3 2. Image decoding and encoding

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 02.01 | image [B] | General image I/O; JPEG, PNG, TIFF, BMP, WebP, AVIF, GIF and other feature-gated codecs; pixel buffers and basic transforms. | 0.25.10 | P | [Official / source](https://crates.io/crates/image) | 10/10 | S: canonical general codec entry point |
| 02.02 | tiff [B] | TIFF/BigTIFF, multipage iteration, incremental decoding, grayscale/RGB/CMYK, LZW, Deflate, PackBits, JPEG/Fax4 decoding; codec features vary. | 0.11.3 | P | [Official / source](https://crates.io/crates/tiff) | 9.5/10 | C: bounded TIFF page iterator |
| 02.03 | zune-jpeg [B] | Pure-Rust JPEG decoding, SIMD and low-level decoding controls; benchmark against existing image dependency. | 0.5.15 | P | [Official / source](https://crates.io/crates/zune-jpeg) | 9/10 | C: JPEG specialist; reuse existing transitive route |
| 02.04 | png [N] | PNG/APNG decode and encode, streaming, indexed colors, alpha, filtering and bit-depth handling. | 0.18.1 | P | [Official / source](https://crates.io/crates/png) | 8.5/10 | A: direct PNG only if a missing control warrants it |
| 02.05 | zune-image [B] | Feature-gated codecs and image manipulation, JPEG/PNG/BMP/HDR/QOI/PSD and more via specialists. | 0.5.0 | P | [Official / source](https://crates.io/crates/zune-image) | 8.5/10 | A: alternate codec framework |
| 02.06 | image-webp [N] | Rust WebP decode/encode; lossless output and lossy decoding; qualify animation and limits. | 0.2.4 | P | [Official / source](https://crates.io/crates/image-webp) | 8/10 | Q: WebP profile |
| 02.07 | libjpeg-turbo [N] | Highly optimized JPEG encode/decode, SIMD and YUV APIs; native packaging and build audit. | NV | A-native | [Official / source](https://github.com/libjpeg-turbo/libjpeg-turbo/releases) | 8/10 | A: native JPEG comparison/fallback |
| 02.08 | jxl-oxide [N] | Pure Rust JPEG XL decoding, progressive and high-bit-depth images; no JPEG XL encoding. | 0.12.6 | P | [Official / source](https://crates.io/crates/jxl-oxide) | 7.5/10 | Q: JPEG XL decode extension |
| 02.09 | jpegxl-rs [N] | JPEG XL encoding/decoding and JPEG reconstruction through libjxl; native toolchain required. | 0.17.0+libjxl-0.13.0 | A-native | [Official / source](https://github.com/inflation/jpegxl-rs) | 7/10 | Q: JPEG XL native extension |
| 02.10 | rimage [N] | Image optimization and conversion across multiple codecs; resize and metadata; more suitable for tooling than baseline runtime. | 0.14.0 | P/native | [Official / source](https://github.com/SalOne22/rimage) | 6.5/10 | T: offline conversion tooling |
| 02.11 | libheif [N] | HEIF/HEIC and AVIF containers, decoding and encoding with codec plugins; review patents and codec licensing. | NV | A-native | [Official / source](https://github.com/strukturag/libheif/releases) | 6.5/10 | Q: HEIC profile; patent/license review |

## 27.4 3. Image processing and computer vision

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 03.01 | kornia-image [B] | Typed image storage, dimensions, pixel/channel types and interoperability; use minimal CPU features. | 0.2.0 | P | [Official / source](https://crates.io/crates/kornia-image) | 10/10 | S: typed vision adapter, avoid duplicate canonical ownership |
| 03.02 | kornia-imgproc [B] | Color/YUV operations, resize, filters, gradients, morphology, contours, histograms, normalization, calibration, affine and perspective warps, SIMD. | 0.2.0 | P | [Official / source](https://crates.io/crates/kornia-imgproc) | 10/10 | S: shared kernels and transforms |
| 03.03 | imageproc [B] | Adaptive thresholding, morphology, connected components, geometric transforms, filtering, edges, drawing and feature detection. | 0.27.0 | P | [Official / source](https://crates.io/crates/imageproc) | 9/10 | C: adaptive threshold and connected-components gaps |
| 03.04 | yuvutils-rs [B] | YUV/YCbCr to RGB/BGR and reverse, camera pixel formats, subsampling, SIMD and optional parallel processing. | 0.8.3 | P | [Official / source](https://crates.io/crates/yuvutils-rs) | 9/10 | C: camera YUV conversion if needed |
| 03.05 | pic-scale [B] | High-performance scaling, resampling filters, SIMD and multithreading; qualify color/alpha behavior. | 0.7.16 | P | [Official / source](https://crates.io/crates/pic-scale) | 8.8/10 | A: scaling shootout |
| 03.06 | fast_image_resize [B] | SIMD resize with multiple interpolation/convolution filters and u8/u16/f32 pixels; x86, Arm and WASM SIMD options. | 6.2.0 | P | [Official / source](https://crates.io/crates/fast_image_resize) | 8.8/10 | A: scaling shootout |
| 03.07 | libblur [B] | Optimized Gaussian, stack and other blurs, convolution and edge filters; conditional hot-kernel specialist. | 0.24.3 | P | [Official / source](https://crates.io/crates/libblur) | 8.5/10 | Q: blur hot-kernel specialist, not inverse deblur |
| 03.08 | nalgebra [N] | Linear algebra, matrices, vectors, decompositions, rotations and projective geometry; for transformation math if needed. | 0.35.0 | P | [Official / source](https://crates.io/crates/nalgebra) | 8/10 | C: homography/geometry solver if necessary |
| 03.09 | libyuv [N] | Native optimized YUV conversions, scaling, rotation, planar and packed video formats; camera preprocessing alternative. | NV | A-native | [Official / source](https://chromium.googlesource.com/libyuv/libyuv/) | 8/10 | A: native YUV fallback |
| 03.10 | wide [N] | Portable SIMD vector types for specialized pixel kernels; avoid duplicate handwritten optimizations. | 1.7.1 | P | [Official / source](https://crates.io/crates/wide) | 7.5/10 | Q: isolated SIMD kernels |
| 03.11 | OpenCV / opencv-rust [P] | Broad CV: filtering, geometry, camera calibration, feature detection, tracking, DNN and image I/O; native C++ overhead; not default. | Binding 0.102.0; OpenCV NV | A-native | [Official / source](https://github.com/twistedfall/opencv-rust) | 7.5/10 | X: native CV reference/optional exception |
| 03.12 | vision-rs [N] | CUDA-oriented object detection, segmentation and tracking; limited documented deployment compared with CPU-first stack. | 0.1.3 | L (Ubuntu documented) | [Official / source](https://github.com/teenygrad/vision-rs) | 4.5/10 | X: limited-target detection research |

## 27.5 4. Barcode recognition and decoding

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 04.01 | Tapirscan [B] | Broad linear and matrix recognition, photographic scanning, reusable scanner, source geometry, payload metadata and opt-in postal/Composite formats; exact format matrix must pass tests. | 1.7.0 (Dec 8) | P | [Official / source](https://crates.io/crates/tapirscan) | 9.5/10 | S: primary scanner trial, inspect unread regions |
| 04.02 | Barry [B] | Grayscale localization/decoding, reusable state, typed results, region proposals, Micro QR/MicroPDF417; 1.0.0 yanked, 1.1.0 requires Rust 1.99.1. | 1.1.0 (Dec 8) | P; JNI/WASM features | [Official / source](https://crates.io/crates/barry) | 9.3/10 | C: complementary scanner trial; yanked prior release/MSRV gate |
| 04.03 | ZXing-C++ [B] | Mature multi-format 1D/2D recognition, QR, Data Matrix, Aztec, PDF417, EAN/UPC, Code 128 and more; native C++ fallback/independent benchmark, not automatic third reader. | 3.2.2 (Exa release observation) | A-native | [Official / source](https://github.com/zxing-cpp/zxing-cpp/releases) | 9/10 | A: established native fallback/reference |
| 04.04 | rxing [N] | Rust ZXing port; broad linear/matrix support, encode/decode and metadata; evaluate lineage and coverage gaps against selected providers. | 0.9.4 | P | [Official / source](https://crates.io/crates/rxing) | 8.8/10 | A: Rust broad fallback against ZXing-C++ |
| 04.05 | AnyDCode (anyd) [B] | Lossless barcode structural encode/decode, many symbologies, scanning, frame hints, curved/nonplanar sampling candidates; qualify individual coverage. | 0.3.1 | P; WASM documented | [Official / source](https://crates.io/crates/anyd) | 8.7/10 | C: structural/curved recovery, feature-select |
| 04.06 | qrcode-ai-rxing [N] | rxing fork with GS1 DataBar Limited reader and additional QR/Data Matrix/DX Film changes; compare upstream and audit fork. | 0.10.0 | P | [Official / source](https://docs.rs/crate/qrcode-ai-rxing/latest) | 7.8/10 | Q: rxing fork comparison; name is not evidence of a neural decoder |
| 04.07 | rqrr [N] | QR localization and decoding from grayscale images, perspective sampling and error correction; specialist fallback. | 0.11.0 | P | [Official / source](https://crates.io/crates/rqrr) | 7.8/10 | Q: QR specialist if corpus gain |
| 04.08 | datamatrix-rs (datamatrix) [B] | ECC200 structural Data Matrix decoding/encoding, error correction and ECI; not a complete photographic detector. | 0.3.3 | P | [Official / source](https://crates.io/crates/datamatrix) | 7.7/10 | C: sampled ECC200 matrix codec |
| 04.09 | quircs [N] | QR-only detector/decoder, useful for targeted fallback and benchmark. | 0.10.3 | P | [Official / source](https://github.com/dignifiedquire/quircs) | 7.3/10 | Q: QR specialist alternate |
| 04.10 | DPMRead [B] | Direct-part-mark Data Matrix research/application route, recovery of damaged industrial marks; inspect ZXing-C++ integration and rights. | NV | U | [Official / source](https://github.com/aharjajarvi/dpmread) | 7/10 | Q: DPM specialist with optional ML path; qualify model rights, footprint and release features |
| 04.11 | ZBar [N] | Mature C reader for common 1D and QR barcodes, video scanner; LGPL distribution review and narrower 2D coverage. | 0.23.95 (observed) | A-native | [Official / source](https://github.com/mchehab/zbar/releases) | 6.3/10 | X: LGPL/native alternative only after legal review |
| 04.12 | bardecoder [N] | Rust QR reader with modular extraction and decoding steps; legacy maintenance risk, not broad symbology substitute. | 0.5.0 | P | [Official / source](https://crates.io/crates/bardecoder) | 5.5/10 | X: low priority fallback |

## 27.6 5. OCR and text recognition

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 05.01 | RustO! (rusto-rs) [B] | PaddleOCR-based OCR, detection, recognition, orientation, layout and UVDoc; pluggable RTen/rusto-nn/MNN backends; local model files. | 0.4.1 | P/native features | [Official / source](https://crates.io/crates/rusto-rs) | 9.5/10 | S: first OCR trial; explicit PP model and backend |
| 05.02 | Ocrs [B] | Pure Rust OCR with RTen text detection/recognition and CTC-aligned character boxes; multilingual coverage depends on weights. | 0.14.0 | P; WASM documented | [Official / source](https://crates.io/crates/ocrs) | 9/10 | C: alternate text/character geometry |
| 05.03 | OAR-OCR [B] | Text OCR, layout, tables, formula/seal recognition, orientation, rectification; optional VLM route outside default. | 0.11.2 | P/native EPs | [Official / source](https://crates.io/crates/oar-ocr) | 8.8/10 | Q: advanced document OCR profile |
| 05.04 | PaddleOCR [B] | Reference OCR/model ecosystem, multilingual detection/recognition, layout, orientation, dewarping and table pipelines; not required Python runtime. | 3.8.0 reported; verify official release | D; mobile via separate deployments | [Official / source](https://github.com/PaddlePaddle/PaddleOCR/releases) | 8.7/10 | T: training/export/reference, not default Python runtime |
| 05.05 | ocr-rs [N] | PaddleOCR models over MNN, lightweight native OCR alternative; compare model and ABI packaging. | 2.4.1 | A-native* | [Official / source](https://crates.io/crates/ocr-rs) | 8/10 | A: alternate MNN pipeline |
| 05.06 | RapidOCR [N] | PaddleOCR-derived OCR pipeline and alternative inference engines; useful deployment/reference ecosystem. | NV | D; mobile via native ports | [Official / source](https://github.com/RapidAI/RapidOCR/releases) | 7.8/10 | A: reference alternative; native packaging qualification |
| 05.07 | Tesseract [N] | Mature LSTM OCR, multilingual traineddata, layout/segmentation, character/word confidence and boxes; native engine, good printed-text baseline. | NV | D; iOS/Android port builds | [Official / source](https://github.com/tesseract-ocr/tesseract/releases) | 7.6/10 | A: classical OCR fallback |
| 05.08 | tesseract-rs [N] | Rust FFI bindings to Tesseract, native OCR and traineddata integration. | 0.6.1 | A-native* | [Official / source](https://crates.io/crates/tesseract-rs) | 7.4/10 | Q: native Tesseract wrapper trial |
| 05.09 | leptess [N] | Rust Tesseract/Leptonica binding; image preprocessing and OCR result geometry; older release. | 0.14.0 | A-native* | [Official / source](https://github.com/houqp/leptess) | 6.8/10 | Q: alternate native Tesseract wrapper |
| 05.10 | EasyOCR [N] | PyTorch-based multilingual detection/recognition; useful research baseline, larger Python deployment. | NV | D* | [Official / source](https://github.com/JaidedAI/EasyOCR/releases) | 5.5/10 | X: Python-heavy reference |

## 27.7 6. Neural inference engines

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 06.01 | RTen [B] | Pure Rust ONNX/RTen inference, CPU SIMD on x86/Arm, parallel operators, WASM SIMD; qualify operator coverage and conversion. | 0.28.0 | P; WASM documented | [Official / source](https://crates.io/crates/rten) | 9.7/10 | S: CPU inference trial |
| 06.02 | rusto-rten [N] | RustO! adapter for RTen models, integrates existing OCR pipelines without native default runtime. | 0.4.1 | P | [Official / source](https://crates.io/crates/rusto-rten) | 9.5/10 | C: RustO RTen adapter, not second runtime |
| 06.03 | rusto-nn [B] | Rust inference runtime for RustO!; MNN model loading, CPU SIMD, optional accelerated backends; evaluate instead of stacking defaults. | 0.4.1 | P/native features | [Official / source](https://crates.io/crates/rusto-nn) | 9/10 | A: RustO native default alternative |
| 06.04 | ONNX Runtime [B] | Native ONNX inference, graph optimization, quantization and pluggable CPU/GPU/NPU EPs; official mobile C/C++ packages. | 1.32.0 | A-official; EP-specific | [Official / source](https://github.com/microsoft/onnxruntime/releases) | 8.9/10 | A: native inference/compatibility trial |
| 06.05 | Tract [P] | Rust ONNX/TensorFlow inference, optimized CPU kernels; alternative if RTen operators or performance fail; check feature backends. | 0.23.11 | P | [Official / source](https://crates.io/crates/tract-onnx) | 8.8/10 | A: alternative pure-Rust model runtime |
| 06.06 | ort [B] | Rust binding to ONNX Runtime, model execution, sessions and provider selection; retrieved release is RC, not stable. | Stable NV; 2.0.0-rc.15 observed | A-native* | [Official / source](https://crates.io/crates/ort) | 8.7/10 | C: ORT Rust wrapper, not a separate runtime; RC gate |
| 06.07 | MNN [N] | Native optimized mobile/edge inference, CPU/GPU backends, conversion and quantization; candidate for compact OCR. | NV | A-native | [Official / source](https://github.com/alibaba/MNN/releases) | 8.2/10 | A: mobile/edge alternative |
| 06.08 | Candle [P] | Rust tensors, neural networks, vision/transformer models, CPU/CUDA/Metal; not a second baseline runtime. | 0.11.1 | P; GPU OS-specific | [Official / source](https://crates.io/crates/candle-core) | 8/10 | Q: tensor/model research |
| 06.09 | LiteRT (TensorFlow Lite) [N] | Edge inference, quantized models, delegates, hardware acceleration and mobile APIs; distinct model conversion pipeline. | NV | A-native* | [Official / source](https://github.com/google-ai-edge/LiteRT/releases) | 8/10 | Q: mobile alternative |
| 06.10 | ncnn [N] | Mobile-first C++ inference, ARM SIMD, Vulkan, model conversion and quantization. | NV | A-native | [Official / source](https://github.com/Tencent/ncnn/releases) | 7.9/10 | Q: mobile alternative |
| 06.11 | Burn [P] | Rust ML training/inference, ONNX import and multiple CPU/GPU backends, CubeCL; overhead if only fixed OCR needed. | 0.22.1 | P/backend-dependent | [Official / source](https://crates.io/crates/burn) | 7.8/10 | Q: alternate ML framework |
| 06.12 | OpenVINO [N] | Optimized inference on Intel CPU/GPU/NPU and supported platforms, graph conversion and quantization. | NV | L/M/W; hardware dependent | [Official / source](https://github.com/openvinotoolkit/openvino/releases) | 7.3/10 | Q: Intel/platform accelerator profile |
| 06.13 | tch-rs [N] | Rust binding to LibTorch/PyTorch, tensors, model execution and GPU; large native footprint. | NV | D-native | [Official / source](https://github.com/LaurentMazare/tch-rs) | 6/10 | X: libtorch footprint |
| 06.14 | mistral.rs [N] | Rust transformer inference, multimodal generation and GPU acceleration; outside deterministic default capture scope. | NV | D* | [Official / source](https://github.com/EricLBuehler/mistral.rs) | 4.5/10 | X: transformer/LLM focus |

## 27.8 7. Neural models and model assets

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 07.01 | PP-OCRv6 Tiny FP32 [B] | Default candidate for text detection/recognition, compact local weights; benchmark OCR accuracy and latency, pin model hashes. | PP-OCRv6; artifact hash NV | Mdl | [Official / source](https://github.com/PaddlePaddle/PaddleOCR) | 9.7/10 | S: initial OCR artifact |
| 07.02 | PP-OCRv6 Tiny INT8 [B] | Quantized detection/recognition, smaller weight footprint (~3.3–3.4 MB per blueprint); validate CER/WER and operator support. | PP-OCRv6; artifact hash NV | Mdl | [Official / source](https://crates.io/crates/rusto-rs) | 9.3/10 | A: quantized OCR variant |
| 07.03 | PP-OCRv6 Tiny FP16 [B] | Half-precision alternative, smaller weights; CPU conversion and execution effects must be measured. | PP-OCRv6; artifact hash NV | Mdl | [Official / source](https://crates.io/crates/rusto-rs) | 9/10 | A: precision alternative |
| 07.04 | PP-OCRv6 Small FP32 [B] | Higher-capacity OCR alternative (~30.5 MB per blueprint); accuracy/latency/memory comparison. | PP-OCRv6; artifact hash NV | Mdl | [Official / source](https://crates.io/crates/rusto-rs) | 8.9/10 | A: accuracy escalation variant |
| 07.05 | PP-OCRv5 mobile [N] | Prior-generation lightweight multilingual detector/recognizer reference; test whether more mature exports improve compatibility. | PP-OCRv5; artifact hash NV | Mdl | [Official / source](https://github.com/PaddlePaddle/PaddleOCR) | 8.5/10 | A: earlier mobile reference |
| 07.06 | OCR dictionaries/language packs [B] | Character vocabularies and language-specific OCR checkpoints; enforce matching preprocessing, licensing and dictionaries. | Per artifact | Mdl | [Official / source](https://github.com/PaddlePaddle/PaddleOCR) | 8.5/10 | C: explicit language/charset assets |
| 07.07 | UVDoc [B] | Learned document rectification/unwarping for curved pages; validate geometry and preservation of text evidence. | NV; artifact hash required | Mdl | [Official / source](https://github.com/tanguymagne/uvdoc) | 8.5/10 | Q: nonplanar dewarp artifact |
| 07.08 | Ocrs model weights [B] | Text detection and recognition for RTen/Ocrs; character-level alignment; audit model redistribution separately. | Per artifact | Mdl | [Official / source](https://github.com/robertknight/ocrs-models) | 8.4/10 | C: alternate OCR model assets |
| 07.09 | PP-LCNet document/textline orientation [N] | Orientation classifiers for page rotation and text-line orientation; reduce unnecessary rotated OCR attempts. | PP-LCNet family; artifact hash NV | Mdl | [Official / source](https://github.com/PaddlePaddle/PaddleOCR) | 8.3/10 | C: orientation classification artifact |
| 07.10 | DocAligner [B] | Learned document corners and alignment; compare with classical quad route. | NV; artifact hash required | Mdl | [Official / source](https://github.com/DocsaidLab/DocAligner) | 8.2/10 | A: learned quadrilateral model |
| 07.11 | YuNet ONNX [B] | Small face detector, bounding boxes and landmarks; portrait localization only, no identity matching. | Model snapshot; hash NV | Mdl | [Official / source](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet) | 8.2/10 | Q: portrait localizer, not biometric verification |
| 07.12 | SLANet [B] | Table structure prediction from document images; integrate with cell detection and OCR. | Model family; hash NV | Mdl | [Official / source](https://github.com/PaddlePaddle/PaddleOCR) | 8/10 | Q: table structure model |
| 07.13 | SLANeXt [B] | Advanced table structure model; evaluate complex/merged cells and outputs. | Model family; hash NV | Mdl | [Official / source](https://github.com/PaddlePaddle/PaddleOCR) | 8/10 | Q: table structure alternative |
| 07.14 | OAR-OCR layout weights [B] | Layout regions, reading order candidates; model rights and exact class taxonomy separate. | Per artifact | Mdl | [Official / source](https://github.com/GreatV/oar-ocr/blob/main/docs/models.md) | 8/10 | Q: layout profile model |
| 07.15 | OAR-OCR table/cell weights [B] | Table localization, cells, structure and OCR fusion; optional document profile. | Per artifact | Mdl | [Official / source](https://github.com/GreatV/oar-ocr/blob/main/docs/models.md) | 8/10 | Q: table/cell profile model |
| 07.16 | PicoDet [N] | Compact object/layout region detection; useful alternative layout backbone. | Model family; hash NV | Mdl | [Official / source](https://github.com/PaddlePaddle/PaddleDetection) | 7.8/10 | Q: region detector research, not trained barcode model |
| 07.17 | DBNet / CRNN [N] | Differentiable-binarization text detection and sequence recognition; separate detector/recognizer model choices. | Research families; per artifact | Mdl | [Official / source](https://github.com/PaddlePaddle/PaddleOCR) | 7.7/10 | Q: text detection/recognition architecture research |
| 07.18 | Table Transformer [N] | Table detection and structure recognition using transformer models; heavier than small table models. | Per checkpoint | Mdl | [Official / source](https://github.com/microsoft/table-transformer) | 7/10 | Q: table structure alternative |
| 07.19 | OCR-B specialist [B] | Deferred identity-text model, fixed alphabet and MRZ font; exact commercial weights not selected. | No selected artifact | Mdl | [Official / source](https://www.icao.int/publications/pages/publication.aspx?docnum=9303) | 6.5/10 | Q: missing specialist checkpoint/training work |

## 27.9 8. Document detection and normalization

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 08.01 | doc-quad [B] | Initial page quadrilateral detection and geometry; combine with Kornia perspective correction. | 0.1.1 | P | [Official / source](https://crates.io/crates/doc-quad) | 9/10 | S: classical document quad detector trial |
| 08.02 | Kornia (shared) [B] | Contours, perspective, remap, resize and morphology; reuse selected imaging dependency. | 0.2.0 crates | P | [Official / source](https://github.com/kornia/kornia-rs) | 9/10 | C: rectification and enhancement |
| 08.03 | DocAligner (shared) [B] | Neural corner detection for difficult pages; model runtime integration. | NV | Mdl | [Official / source](https://github.com/DocsaidLab/DocAligner) | 8.5/10 | A: learned corner detector |
| 08.04 | OAR-OCR [B] | Advanced layout, tables, cell structures, rectification and OCR integration. | 0.11.2 | P/native EPs | [Official / source](https://crates.io/crates/oar-ocr) | 8.5/10 | Q: advanced layout/reading-order extension |
| 08.05 | UVDoc (shared) [B] | Nonplanar dewarping; use only if geometry and recognition benefits justify cost. | NV | Mdl | [Official / source](https://github.com/tanguymagne/uvdoc) | 8.4/10 | Q: nonplanar correction |
| 08.06 | OpenCV document pipeline [N] | Contours, Canny, thresholding, Hough transforms, homography and perspective warp for custom page detection. | OpenCV NV | A-native | [Official / source](https://docs.opencv.org/) | 7.5/10 | A: native reference pipeline |
| 08.07 | DocTr [N] | Learned document geometric and illumination correction; export model, qualify speed and rights. | NV | Mdl | [Official / source](https://github.com/fh2019ustc/DocTr) | 7/10 | Q: learned rectification research |
| 08.08 | Docling [N] | Document conversion, page layout, tables and reading order; useful comparison/reference, Python/native stack not baseline. | NV | D* | [Official / source](https://github.com/docling-project/docling/releases) | 6.8/10 | X: separate heavy document profile/reference |

## 27.10 9. PDF and multipage processing

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 09.01 | PDF Oxide (pdf_oxide) [B] | Native PDF text, glyphs, coordinates, images, paths, metadata and editing; feature-gated rendering/OCR; keep native extraction and visual truth separate. | 0.3.78 | P/native optional | [Official / source](https://crates.io/crates/pdf_oxide) | 9.4/10 | S: native PDF content extraction |
| 09.02 | Hayro [B] | Pure Rust CPU PDF rasterizer and interpretation, vector graphics, text, images; regression-based coverage; test encryption/fonts/blend edge cases. | 0.10.0 (Dec 7) | P | [Official / source](https://crates.io/crates/hayro) | 9.3/10 | C: visual render fallback |
| 09.03 | tiff (shared) [B] | Multipage TIFF/BigTIFF, incremental decoding and page processing. | 0.11.3 | P | [Official / source](https://crates.io/crates/tiff) | 9/10 | C: multipage TIFF path |
| 09.04 | pdfium-render [N] | Rust PDFium binding; render pages, text extraction, images, annotations and manipulation; native library per target. | 0.9.7 | A-native* | [Official / source](https://crates.io/crates/pdfium-render) | 8.5/10 | A: native PDFium binding fallback |
| 09.05 | lopdf [N] | Rust PDF object parsing, editing, writing, content streams and metadata; not a full rasterizer. | 0.48.0 | P | [Official / source](https://crates.io/crates/lopdf) | 8/10 | A: object-level parsing/editing alternative |
| 09.06 | pdf-extract [N] | Rust PDF text extraction; lighter alternative for text-only workloads; test reading order and geometry gaps. | 0.12.1 | P | [Official / source](https://crates.io/crates/pdf-extract) | 7.5/10 | A: text extraction reference |
| 09.07 | PDFium [N] | Native Chromium PDF engine, rendering, text, forms and PDF manipulation; commercial-friendly source but native assets and build review. | Commit-based; NV | A-native* | [Official / source](https://pdfium.googlesource.com/pdfium/) | 7.5/10 | A: native renderer/parser reference |
| 09.08 | MuPDF [N] | Fast native PDF/XPS/e-book renderer, extraction and forms; AGPL or commercial licensing, isolate evaluation. | NV | A-native | [Official / source](https://mupdf.com/) | 6.5/10 | X: licence-sensitive native fallback |

## 27.11 10. Standards parsing and identity intelligence

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 10.01 | GS1 Barcode Syntax Engine [B] | Official GS1 AI element strings/Digital Link, syntax dictionary, validation and conversion, narrow C ABI; no image scanning. | 1.4.1 | A-native; mobile bindings documented | [Official / source](https://github.com/gs1/gs1-syntax-engine/releases) | 9.8/10 | S: GS1 semantics native bridge; dictionary updates |
| 10.02 | mrz [B] | ICAO TD1/TD2/TD3 and visa MRZ parser/emitter with check digits; not document authenticity verification. | 0.9.1 | P | [Official / source](https://crates.io/crates/mrz) | 9/10 | S: MRZ parser and check digits |
| 10.03 | aamva [B] | US/Canadian DL/ID PDF417 payload parser and scanning route; avoid redundant rxing if parse-only extraction possible. | 0.3.5 | P | [Official / source](https://crates.io/crates/aamva) | 8.5/10 | S: AAMVA parser trial; avoid duplicate scanning |
| 10.04 | aadhaar-offline-kyc [B] | UIDAI Secure QR v2, paperless offline ZIP/XML and signature verification; certificate/consent/privacy handling and jurisdictional qualification. | 0.3.5 | P | [Official / source](https://crates.io/crates/aadhaar-offline-kyc) | 8.5/10 | S: Aadhaar parser trial; trust roots and consent |
| 10.05 | quick-xml [N] | Streaming XML parser/serializer, useful for bounded e-KYC XML processing; not an identity validator. | 0.42.0 | P | [Official / source](https://crates.io/crates/quick-xml) | 8/10 | C: bounded XML processing |
| 10.06 | nom [N] | Composable byte/string parsers for bespoke VIN and regional document formats; enforce resource limits and tests. | 8.0.0 | P | [Official / source](https://crates.io/crates/nom) | 8/10 | C: parser combinator for missing formats |
| 10.07 | mrz (cheminfo JS) [N] | Reference JS MRZ parser for travel documents; useful independent conformance comparison. | NV | JS host | [Official / source](https://github.com/cheminfo/mrz) | 6.5/10 | X: JS MRZ reference, not native dependency |
| 10.08 | VIN parser (unselected) [B] | 17-character VIN format/check digit/region rules; use independently verified standards; no external crate selected. | No selected release | P (implementation target) | [Official / source](https://www.nhtsa.gov/vin-decoder) | 6/10 | Q: unselected implementation; custom/validated rules |
| 10.09 | South African driver's licence codec (unselected) [B] | Deferred static codec and regional field mapping; no qualified dependency selected, legal/specification review needed. | No selected release | U | [Official / source](https://www.gov.za/services/driving-licence) | 5/10 | Q: unselected implementation; authorized specs/key provenance |

## 27.12 11. Serialization, configuration and diagnostics

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 11.01 | serde [B] | Typed generic serialization/deserialization, derive macros, no_std options; shared config and results. | 1.0.230 | P | [Official / source](https://crates.io/crates/serde) | 10/10 | S: typed workflow/result serialization |
| 11.02 | serde_json [B] | JSON encoding/decoding, typed and dynamic values, streaming, result/config interchange. | 1.0.157 | P | [Official / source](https://crates.io/crates/serde_json) | 9.9/10 | C: JSON interchange |
| 11.03 | thiserror [B] | Derived typed errors and error source chains; stable public Rust error mapping. | 2.0.21 | P | [Official / source](https://crates.io/crates/thiserror) | 9.7/10 | C: stable typed errors |
| 11.04 | tracing [B] | Structured events and spans, timing, correlation and diagnostics; redact sensitive data. | 0.1.44 | P | [Official / source](https://crates.io/crates/tracing) | 9.5/10 | C: redacted diagnostic spans |
| 11.05 | schemars [N] | Generate JSON Schema from Rust types and Serde metadata; optional schema tooling. | 1.2.3 | P | [Official / source](https://crates.io/crates/schemars) | 8.5/10 | Q: schema generation |
| 11.06 | base64 [N] | RFC 4648 base64/base64url encoding/decoding for binary results and token payloads; enforce sizes. | 0.23.1 | P | [Official / source](https://crates.io/crates/base64) | 8.5/10 | C: binary payload representation only where needed |
| 11.07 | tracing-subscriber [N] | Configurable tracing filters, formatters and subscribers; prefer host-controlled logging. | 0.3.23 | P | [Official / source](https://crates.io/crates/tracing-subscriber) | 8.3/10 | Q: host diagnostic subscriber |
| 11.08 | anyhow [N] | Context-rich application errors; suitable for tooling, not replacement for typed public errors. | 1.0.105 | P | [Official / source](https://crates.io/crates/anyhow) | 8/10 | T: application/CLI errors, not public API |
| 11.09 | postcard [N] | Compact binary Serde format, embedded/no_std use; only if wire contract needs it. | 1.2 series observed; patch NV | P | [Official / source](https://crates.io/crates/postcard) | 7.5/10 | Q: optional versioned binary format |
| 11.10 | bytes [N] | Reference-counted byte buffers and efficient buffer slicing; validate against existing ownership layer. | 1.12.2 (observed) | P | [Official / source](https://crates.io/crates/bytes) | 7.5/10 | Q: buffer sharing if measured |

## 27.13 12. Concurrency and execution

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 12.01 | Rust std (shared) [B] | Threads, locks, atomics, Arc and scoped execution; central resource policy. | Matches rustc | A | [Official / source](https://doc.rust-lang.org/std/sync/) | 10/10 | S: owned workers and synchronization |
| 12.02 | crossbeam-channel [B] | Bounded/unbounded MPMC queues, select, timeouts; use bounded channels for backpressure. | 0.5.17 | P | [Official / source](https://crates.io/crates/crossbeam-channel) | 9.8/10 | C: bounded pipeline queues |
| 12.03 | Rayon [B] | Data-parallel iterators and work stealing; controlled worker pools for measured CPU loops. | 1.12.0 | P | [Official / source](https://crates.io/crates/rayon) | 9/10 | Q: measured CPU kernels; avoid nested pools |
| 12.04 | parking_lot [N] | Alternative mutex/RwLock/Condvar primitives; benchmark and avoid unnecessary synchronization layer. | 0.13.0 | P | [Official / source](https://crates.io/crates/parking_lot) | 8.5/10 | A: synchronization primitive alternative |
| 12.05 | flume [N] | MPMC bounded channels and async integration; alternative, not additional queue runtime. | 0.12.0 | P | [Official / source](https://crates.io/crates/flume) | 8/10 | A: channel alternative |
| 12.06 | Tokio [N] | Async I/O, networking, task scheduling, timers and cancellation patterns; optional activation/service layer, not recognition baseline. | 1.54.1 | P; features vary | [Official / source](https://crates.io/crates/tokio) | 7.5/10 | Q: optional asynchronous host transport |

## 27.14 13. Cryptography, security and licensing

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 13.01 | ed25519-dalek [B] | Ed25519 key and signature verification/signing; manifests and offline entitlements. Audit underlying curve25519 version/advisories. | 3.0.0 | P | [Official / source](https://crates.io/crates/ed25519-dalek) | 9.8/10 | S: entitlement and manifest signatures |
| 13.02 | sha2 [B] | SHA-224/256/384/512 hashing, content integrity and digest verification. | 0.11.3 | P | [Official / source](https://crates.io/crates/sha2) | 9.8/10 | C: SHA-256 content integrity |
| 13.03 | zeroize [N] | Explicit sensitive-buffer erasure primitives; minimizes residual secrets but not a general privacy guarantee. | 1.9.2 | P | [Official / source](https://crates.io/crates/zeroize) | 9/10 | C: secret erasure when secrets actually owned |
| 13.04 | Host-provided transport [B] | Host integration for explicit activation/renewal; keeps recognition offline and minimizes SDK networking. | N/A interface | A (host implementation) | [Official / source](https://doc.rust-lang.org/std/) | 8.8/10 | S: host transport preferred for explicit activation |
| 13.05 | rustls [B] | TLS client/server, certificate verification and provider abstraction for explicit activation only. | 0.23.48 | P/native crypto provider | [Official / source](https://crates.io/crates/rustls) | 8.8/10 | A: native TLS transport if required |
| 13.06 | ring [N] | Cryptographic primitives including signatures, hashes and AEAD; native assembly/build requirements. | 0.17.14 | A-native* | [Official / source](https://crates.io/crates/ring) | 8/10 | A: alternate crypto implementation |
| 13.07 | jsonwebtoken [N] | JWT/JWS handling and validation; verify EdDSA provider and pin algorithm, no untrusted key selection. | 12.0.0 | P/native provider | [Official / source](https://crates.io/crates/jsonwebtoken) | 7.8/10 | Q: JWS adapter; strict algorithms and claims |
| 13.08 | libsodium [N] | Native cryptography library including Ed25519, AEAD and password hashing; optional FFI fallback, not needed with approved Rust primitives. | 1.0.22 | A-native | [Official / source](https://libsodium.gitbook.io/doc/) | 7/10 | A: native crypto alternative |

## 27.15 14. Foreign function interfaces and language bindings

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 14.01 | C ABI [B] | Stable foreign boundary, opaque handles, versioned structs, explicit lifetimes and buffer ownership; no Rust ABI exposure. | N/A; REA ABI version TBD | A | [Official / source](https://doc.rust-lang.org/nomicon/ffi.html) | 10/10 | S: stable native distribution contract |
| 14.02 | cbindgen [B] | Generate C/C++ headers from Rust exports and types; build-time only. | 0.29.4 | H→A | [Official / source](https://crates.io/crates/cbindgen) | 9.8/10 | C: generate public C headers |
| 14.03 | C++ RAII [B] | Thin C++ resource-owning wrapper for native handles, move semantics and lifetime management. | C++ standard dependent | A | [Official / source](https://isocpp.org/) | 9.5/10 | C: C++ RAII wrappers |
| 14.04 | .NET Native Interop [B] | P/Invoke/LibraryImport, native handles, marshaling, callbacks and per-platform runtime packaging. | .NET target dependent; NV | A* | [Official / source](https://learn.microsoft.com/dotnet/standard/native-interop/) | 9/10 | C: .NET host wrapper |
| 14.05 | .NET SafeHandle [B] | Managed safe native handle lifetime and finalization; use wrapper not raw pointer ownership. | Framework bundled | A* | [Official / source](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.safehandle) | 9/10 | C: safe native handle lifetime |
| 14.06 | PyO3 [B] | Native Python extension modules, Python/Rust conversions, GIL management and wheel packaging. | 0.30.1 | D; mobile not baseline | [Official / source](https://crates.io/crates/pyo3) | 8.8/10 | Q: Python binding route |
| 14.07 | JNI / jni [B] | Java/Kotlin native integration, JNI objects, byte buffers, callbacks and Android packaging. | jni crate 0.22.4 | Android/L/M/W; iOS not typical | [Official / source](https://crates.io/crates/jni) | 8.8/10 | Q: Java/Android bridge |
| 14.08 | UniFFI [B] | Generate Kotlin/Swift/Python bindings, typed foreign API and object lifetime; separate profile. | 0.33.0 | H→iOS/Android/D* | [Official / source](https://crates.io/crates/uniffi) | 8.7/10 | A: Swift/Kotlin binding route |
| 14.09 | Dart FFI [B] | Dart calls native C ABI, structs and callbacks; Flutter package architecture integration. | Dart SDK bundled | A | [Official / source](https://dart.dev/interop/c-interop) | 8.5/10 | Q: Dart binding route |
| 14.10 | Flutter [B] | Cross-platform app/UI packaging, native plugins and host capture integration; not SDK core dependency. | NV | A-official | [Official / source](https://docs.flutter.dev/release/archive) | 8.3/10 | Q: Flutter UI integration |
| 14.11 | bindgen [N] | Generate Rust declarations from C/C++ headers; build time, libclang required. | 0.73.2 (Exa observed) | H→A | [Official / source](https://crates.io/crates/bindgen) | 8.3/10 | Q: generate inbound foreign bindings |
| 14.12 | flutter_rust_bridge [N] | Generated Dart/Rust bindings, async calls and data conversion; evaluate against thin C ABI. | NV | A* | [Official / source](https://github.com/fzyzcjy/flutter_rust_bridge/releases) | 8/10 | A: Flutter bridge alternative |
| 14.13 | maturin [N] | Build and publish Python Rust extension wheels; PyO3/CFFI packaging support. | NV | H→D | [Official / source](https://github.com/PyO3/maturin/releases) | 7.8/10 | T: Python wheel packaging |

## 27.16 15. Build and compiler tooling

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 15.01 | Cargo [B] | Rust builds, features, dependency resolution, workspace, lockfiles and offline vendoring. | Matches pinned toolchain | H→A | [Official / source](https://doc.rust-lang.org/cargo/) | 10/10 | T: locked Rust builds |
| 15.02 | rustup [B] | Pin Rust toolchains, targets and components. | NV | H→A | [Official / source](https://rustup.rs/) | 9.8/10 | T: reproducible toolchain |
| 15.03 | rustc [B] | Compile native target slices, optimization and target feature control. | NV | H→A | [Official / source](https://doc.rust-lang.org/rustc/) | 9.8/10 | T: target compiler |
| 15.04 | rustfmt [B] | Consistent source formatting for Rust code. | Toolchain component | H | [Official / source](https://github.com/rust-lang/rustfmt) | 9.5/10 | T: formatting |
| 15.05 | Clippy [B] | Static Rust lints, correctness, performance and style checks. | Toolchain component | H | [Official / source](https://github.com/rust-lang/rust-clippy) | 9.5/10 | T: lint gates |
| 15.06 | MSVC [B] | Windows compiler/linker/toolset, C/C++ ABI and UCRT integration. | VS toolset dependent; NV | W→W | [Official / source](https://learn.microsoft.com/cpp/build/) | 9/10 | T: Windows native build |
| 15.07 | Native C compiler [B] | Compile C parsers/codecs, static and dynamic native dependencies. | Compiler dependent | H→A | [Official / source](https://gcc.gnu.org/) | 9/10 | T: C shim build |
| 15.08 | Native C++ compiler [B] | Build ZXing-C++, PDFium or consumers and native exception modules. | Compiler dependent | H→A | [Official / source](https://clang.llvm.org/) | 9/10 | T: C++ wrapper/reference build |
| 15.09 | cc [N] | Cargo build-script helper for C/C++/assembly compilation and target flags. | 1.13.0 | H→A | [Official / source](https://crates.io/crates/cc) | 8.8/10 | T: build native shims |
| 15.10 | CMake [N] | Native build configuration, dependency discovery, toolchain files and packaging for C/C++ libraries. | NV | H→A | [Official / source](https://cmake.org/download/) | 8.7/10 | T: C/C++ dependencies/examples |
| 15.11 | cargo-ndk [N] | Rust Android NDK cross-builds and JNI library packaging. | 4.1.2 | H→Android | [Official / source](https://crates.io/crates/cargo-ndk) | 8.5/10 | T: Android ABI builds |
| 15.12 | cross [N] | Container-based Rust cross-compilation and target testing; useful Linux/CI build tool. | 0.2.5 | H→supported targets | [Official / source](https://crates.io/crates/cross) | 8/10 | T: desktop cross-target builds |
| 15.13 | Meson [N] | Native build orchestration, cross files and dependency integration. | NV | H→A* | [Official / source](https://mesonbuild.com/) | 7.5/10 | T: optional native build alternative |
| 15.14 | Bazel [N] | Hermetic/multi-language build orchestration; more complex than Cargo for baseline. | NV | H→A* | [Official / source](https://bazel.build/) | 7/10 | T: optional monorepo build alternative |

## 27.17 16. Testing and verification

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 16.01 | cargo-nextest [B] | Parallel Rust test runner, repeatable reports, retries, profiles and CI partitioning. | 0.9.152 | H | [Official / source](https://crates.io/crates/cargo-nextest) | 9.8/10 | T: test runner |
| 16.02 | proptest [B] | Property testing, generated inputs and shrinking for parsers, geometry and invariants. | 1.12.0 | P; host execution | [Official / source](https://crates.io/crates/proptest) | 9.7/10 | T: generative invariants |
| 16.03 | cargo-fuzz [B] | libFuzzer-based Rust fuzz harnesses for malformed inputs, decoder boundaries and parsers. | 0.13.2 | L/M primarily; target constraints | [Official / source](https://crates.io/crates/cargo-fuzz) | 9.7/10 | T: malformed input fuzz |
| 16.04 | Miri [B] | Interpret Rust to detect classes of undefined behavior, aliasing and memory violations; nightly tool. | Nightly component | H; limited targets | [Official / source](https://github.com/rust-lang/miri) | 9.3/10 | T: Rust unsafe/FFI boundary tests |
| 16.05 | loom [B] | Model concurrent interleavings, atomics and synchronization invariants. | 0.7.3 | P; host tests | [Official / source](https://crates.io/crates/loom) | 9/10 | T: concurrency state tests |
| 16.06 | Native sanitizers [B] | ASan/UBSan/TSan/MSan as supported, memory and concurrency testing for C/C++ boundaries. | LLVM/compiler dependent | H→target-specific | [Official / source](https://clang.llvm.org/docs/AddressSanitizer.html) | 9/10 | T: native memory/race tests |
| 16.07 | cargo-llvm-cov [B] | Rust LLVM code coverage and reports for critical branches. | 0.9.4 | H | [Official / source](https://crates.io/crates/cargo-llvm-cov) | 8.8/10 | T: coverage evidence |
| 16.08 | Zint [B] | Test-only barcode encoder for independent payload and format fixture generation; not decoding proof. | NV | H | [Official / source](https://github.com/zint/zint/releases) | 8.7/10 | T: independent barcode fixtures |
| 16.09 | insta [N] | Snapshot tests for OCR text, layouts, structured results and regression diffs. | 1.49.0 | P; host execution | [Official / source](https://crates.io/crates/insta) | 8.5/10 | T: semantic/geometry snapshots |
| 16.10 | Catch2 [N] | C++ unit/integration tests and consumer ABI verification. | NV | H | [Official / source](https://github.com/catchorg/Catch2/releases) | 8/10 | T: native wrapper tests |
| 16.11 | Valgrind [N] | Native memory checking and instrumentation on supported platforms, extra coverage beyond Rust tests. | NV | L; other ports vary | [Official / source](https://valgrind.org/) | 7.5/10 | T: Linux native memory diagnostics |

## 27.18 17. Benchmarking and performance measurement

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 17.01 | Criterion [B] | Statistical Rust microbenchmarks, latency distributions, regression detection and throughput. | 0.8.2 | H | [Official / source](https://crates.io/crates/criterion) | 9.7/10 | T: kernel latency benchmarking |
| 17.02 | End-to-end CLI harness [B] | Measure full capture workflow, timeouts, correct reads, RSS and p50/p95/p99 on matched corpus. | Internal; TBD | A (target runner) | [Official / source](https://doc.rust-lang.org/cargo/commands/cargo-run.html) | 9.7/10 | T: full pipeline comparative harness |
| 17.03 | Dynamsoft Capture Vision C++ [B] | Competitive reference for feature coverage and matched latency/accuracy; proprietary, not linked into production. | Blueprint inspected 3.6.5000.261029; latest NV | Vendor matrix NV | [Official / source](https://www.dynamsoft.com/capture-vision/docs/core/introduction/) | 9/10 | X: licensed competitive baseline only |
| 17.04 | iai-callgrind [N] | Instruction-level regression measurement and Callgrind-based profiling; best on supported Linux hosts. | NV | L primarily | [Official / source](https://github.com/iai-callgrind/iai-callgrind/releases) | 8.8/10 | T: instruction count regression |
| 17.05 | Google Benchmark [N] | C++ microbenchmarks for native provider comparisons, counters and timing. | NV | H | [Official / source](https://github.com/google/benchmark/releases) | 8.5/10 | T: native reference microbenchmarks |
| 17.06 | perf [N] | Linux hardware counters, sampling, cache misses and CPU profiling. | Kernel/tool version | L | [Official / source](https://perf.wiki.kernel.org/) | 8.5/10 | T: Linux profiling |
| 17.07 | Instruments [N] | Apple CPU, allocations and energy profiling for macOS and iOS applications. | Xcode dependent | M→iOS/M | [Official / source](https://developer.apple.com/xcode/) | 8.5/10 | T: macOS profiling |
| 17.08 | OmniDocBench [B] | Document parsing benchmark corpus and evaluation metrics; not executable production dependency. | Dataset snapshot NV | Data | [Official / source](https://github.com/opendatalab/OmniDocBench) | 8/10 | T: document OCR benchmark corpus |

## 27.19 18. Supply-chain security and DevSecOps

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 18.01 | cargo-deny [B] | Crate advisory, license, ban and allowed source checks; enforce selected dependency policy. | 0.22.3 | H | [Official / source](https://crates.io/crates/cargo-deny) | 9.8/10 | T: license/advisory policy |
| 18.02 | cargo-vet [B] | Record reviewed dependency versions, audit criteria and exemptions; separate from vulnerability scans. | 0.10.4 | H | [Official / source](https://crates.io/crates/cargo-vet) | 9.7/10 | T: dependency review |
| 18.03 | cargo-auditable [B] | Embed Rust dependency information in executable for inspection. | 0.7.8 | H→target-dependent | [Official / source](https://crates.io/crates/cargo-auditable) | 9.3/10 | T: binary dependency inventory |
| 18.04 | CycloneDX Rust Cargo (cargo-cyclonedx) [B] | Generate CycloneDX SBOM for Cargo dependencies; supplement native and model inventory. | 0.5.10 | H | [Official / source](https://crates.io/crates/cargo-cyclonedx) | 9.3/10 | T: Rust SBOM |
| 18.05 | GitHub Actions [B] | CI workflows, build matrices, tests, release signing and attestations; pin action revisions. | Hosted service; per action revision | Hosted runners L/M/W | [Official / source](https://docs.github.com/actions) | 9/10 | T: reproducible CI |
| 18.06 | Sigstore [B] | Artifact signing, identities, verification and transparency log ecosystem. | Component dependent | H/hosted | [Official / source](https://docs.sigstore.dev/) | 9/10 | T: signing ecosystem |
| 18.07 | Cosign [B] | Sign/verify release artifacts and attestations; offline bundle verification where appropriate. | NV | H | [Official / source](https://github.com/sigstore/cosign/releases) | 9/10 | T: release attestation/signing |
| 18.08 | cargo-audit [N] | Scan Cargo.lock against RustSec advisories; overlap with cargo-deny but useful dedicated reporting. | 0.23.0 | H | [Official / source](https://crates.io/crates/cargo-audit) | 8.9/10 | T: advisory check |
| 18.09 | Managed signing infrastructure [B] | Protect issuer keys with controlled signing access, key rotation and audit logs; no specific vendor selected. | Service/implementation TBD | Service | [Official / source](https://docs.sigstore.dev/) | 8.8/10 | T: key custody and signer operations |
| 18.10 | OSV-Scanner [N] | Scan source/lockfiles and supported artifacts against OSV vulnerability data. | NV | H | [Official / source](https://github.com/google/osv-scanner/releases) | 8.5/10 | T: advisory coverage |
| 18.11 | Syft [N] | Inventory packages and files in artifacts/images, additional SBOM evidence for native distributions. | NV | H | [Official / source](https://github.com/anchore/syft/releases) | 8.5/10 | T: native/system SBOM supplement |
| 18.12 | SLSA [N] | Build provenance and supply-chain integrity specification; target documented evidence levels. | 1.2 | Spec | [Official / source](https://slsa.dev/spec/v1.2/) | 8.5/10 | T: build provenance target |

## 27.20 19. Native platform and system dependencies

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 19.01 | Linux / glibc [B] | Initial Linux x86-64 and ARM64 SDK targets; verify distribution and glibc floor, not just compile success. | Kernel/distro/glibc-specific; NV | L | [Official / source](https://www.gnu.org/software/libc/) | 10/10 | T: primary Linux ABI target |
| 19.02 | Windows / UCRT [B] | Initial Windows x64 native deployment; modern MSVC runtime and Windows 10/Server 2016 baseline per blueprint. | OS/SDK-specific; NV | W | [Official / source](https://learn.microsoft.com/cpp/windows/universal-crt-deployment) | 10/10 | T: Windows ABI target |
| 19.03 | macOS [B] | Initial ARM64/x64 slices, dylib loading, signing, notarization and minimum OS validation. | OS target-specific; NV | M | [Official / source](https://developer.apple.com/macos/) | 9.7/10 | T: macOS ABI target |
| 19.04 | x86-64 [B] | Desktop/server 64-bit CPU architecture; scalar baseline with detected SIMD. | ISA, N/A version | L/M/W; Android variants | [Official / source](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) | 9.7/10 | T: desktop CPU target |
| 19.05 | ARM64 [B] | Arm 64-bit CPU, mobile and Apple/server targets; NEON and optional CPU feature detection. | ISA, N/A version | A* | [Official / source](https://developer.arm.com/Architectures/A-Profile%20Architecture) | 9.7/10 | T: ARM64 target |
| 19.06 | Android NDK [N] | Android native libraries, arm64-v8a and other ABI builds, JNI, Clang and libc integration. | NV | H→Android | [Official / source](https://developer.android.com/ndk/downloads) | 8.8/10 | T: Android toolchain/ABI |
| 19.07 | iOS / Xcode SDK [N] | Native Apple mobile build/packaging, Swift/C ABI integration, device/simulator slices and signing. | NV | M→iOS | [Official / source](https://developer.apple.com/ios/) | 8.8/10 | T: iOS SDK/signing |
| 19.08 | NEON [B] | Arm SIMD acceleration; use runtime/target features and scalar fallback as applicable. | ISA extension | ARM64 targets | [Official / source](https://developer.arm.com/Architectures/Neon) | 8.8/10 | Q: ARM SIMD dispatch |
| 19.09 | AVX2 [B] | x86 SIMD acceleration for CPU kernels; never assume all x64 CPUs support it. | ISA extension | x86-64 targets | [Official / source](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) | 8.8/10 | Q: x86 SIMD dispatch |
| 19.10 | musl [N] | Alternative Linux C runtime for static-friendly deployments; validate native libraries and resolver behavior. | NV | L | [Official / source](https://musl.libc.org/) | 8/10 | Q: alternate Linux ABI; native deps gate |
| 19.11 | rustix [N] | Rust Unix-like system calls, resource limits and process/file controls; optional worker isolation implementation aid. | 1.1.6 | L/M/Android/iOS*; no general W support | [Official / source](https://crates.io/crates/rustix) | 7.8/10 | Q: system calls only if needed |
| 19.12 | WASM / WebAssembly [B] | Separate portable sandbox/browser target, SIMD optional; no implicit native feature parity. | Specification/target dependent | Browser/host | [Official / source](https://webassembly.org/) | 7/10 | Q: isolated browser profile |
| 19.13 | Mobile platforms (profile) [B] | Distinct iOS/Android packages and device/runtime qualification, host camera integration; not initial release promise. | Profile TBD | iOS/Android | [Official / source](https://doc.rust-lang.org/rustc/platform-support.html) | 7/10 | Q: separately qualified mobile distribution |
| 19.14 | Windows x86 [B] | Deferred 32-bit Windows compatibility; separate memory limits, build and QA profile. | Profile TBD | W (x86) | [Official / source](https://doc.rust-lang.org/rustc/platform-support/windows-msvc.html) | 5.5/10 | Q: deferred legacy target |

## 27.21 20. Hardware acceleration technologies

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 20.01 | CPU inference [B] | Default deterministic deployment, threading and vectorized kernels without GPU runtime distribution. | Provider-specific | A | [Official / source](https://github.com/robertknight/rten) | 10/10 | S: CPU default |
| 20.02 | SIMD [B] | Vectorized pixel and tensor operations; NEON, SSE/AVX, optional WASM SIMD; scalar fallback. | ISA-specific | A* | [Official / source](https://doc.rust-lang.org/std/arch/) | 9.7/10 | C: portable runtime dispatch |
| 20.03 | XNNPACK [N] | Optimized inference operators for x86/Arm and mobile, useful via ONNX Runtime or other qualified provider. | Commit/release NV | A-native* | [Official / source](https://github.com/google/XNNPACK) | 8.7/10 | Q: optional optimized inference kernels/provider |
| 20.04 | Apple Accelerate [N] | Apple optimized vector/matrix/image processing (vDSP, BLAS, vImage); system framework. | OS bundled | iOS/M | [Official / source](https://developer.apple.com/accelerate/) | 8.5/10 | Q: Apple math backend |
| 20.05 | Core ML [N] | Apple on-device ML inference, CPU/GPU/Neural Engine selection; optional EP or native route. | OS bundled | iOS/M | [Official / source](https://developer.apple.com/documentation/coreml) | 8.5/10 | Q: Apple inference provider |
| 20.06 | WebGPU [B] | Portable GPU compute/graphics API via native/browser implementations; provider and device coverage varies. | Spec/implementation dependent | A* | [Official / source](https://www.w3.org/TR/webgpu/) | 8/10 | Q: browser/native GPU profile |
| 20.07 | wgpu [N] | Rust WebGPU abstraction, compute shaders, native Vulkan/Metal/DX12 and browser WebGPU; optional compute backend. | 31.0.1 | A* | [Official / source](https://crates.io/crates/wgpu) | 8/10 | Q: Rust WebGPU implementation |
| 20.08 | Metal [B] | Apple GPU compute/graphics API; optional hardware-accelerated OCR path. | OS bundled | iOS/M | [Official / source](https://developer.apple.com/metal/) | 8/10 | Q: Apple GPU backend |
| 20.09 | CUDA [B] | NVIDIA GPU inference and kernels, cuDNN/TensorRT integration; driver and SDK redistribution obligations. | Toolkit/driver NV | L/W; supported NVIDIA devices | [Official / source](https://developer.nvidia.com/cuda-toolkit) | 7.8/10 | Q: NVIDIA GPU profile |
| 20.10 | Vulkan [N] | Cross-platform GPU compute; optional backend for ncnn/wgpu; Apple via portability layers. | Spec/driver dependent | Android/L/W; iOS/M via portability | [Official / source](https://www.vulkan.org/) | 7.8/10 | Q: GPU backend |
| 20.11 | oneDNN [N] | Optimized CPU/GPU neural primitives, convolutions, matrix multiplication and quantization. | NV | D-native* | [Official / source](https://github.com/uxlfoundation/oneDNN/releases) | 7.5/10 | Q: optimized CPU primitives |
| 20.12 | DirectML [N] | Windows ML acceleration using DirectX 12, optional provider on supported GPUs. | SDK/runtime dependent | W | [Official / source](https://learn.microsoft.com/windows/ai/directml/dml) | 7.5/10 | Q: Windows inference backend |
| 20.13 | Intel IPP [N] | Optimized native image/signal processing and primitives; vendor distribution terms and target-specific benefits. | NV | L/W; verify editions | [Official / source](https://www.intel.com/content/www/us/en/developer/tools/oneapi/ipp.html) | 7/10 | Q: native Intel imaging/math kernels |

## 27.22 21. Evaluation datasets and reference assets

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 21.01 | Rights-cleared physical captures [B] | Real-world barcode/OCR, glare, low contrast, small modules, motion, DPM, curves and negatives; independent labels and holdout. | Internal dataset revision | Data | [Official / source](https://github.com/zint/zint) | 10/10 | T: representative real captures; rights and splits |
| 21.02 | Independent standards test vectors [B] | Exact payload, variants, checksums, ECI and syntax conformance; independently generated and validated. | Per standard revision | Data | [Official / source](https://ref.gs1.org/) | 10/10 | T: conformance vectors |
| 21.03 | BarBeR [B] | Photographic barcode localization, 18 symbologies per blueprint; independent payload labels needed. | Dataset snapshot | Data | [Official / source](https://ditto.ing.unimore.it/barber/) | 9.5/10 | T: barcode localization corpus |
| 21.04 | SmartDoc Challenge 1 [B] | Video document quadrilateral detection and geometric tracking; sequence-level split. | 2015 Challenge 1 | Data | [Official / source](http://smartdoc.univ-lr.fr/smartdoc-2015-challenge-1/smartdoc-2015-challenge-1-dataset/) | 9.2/10 | T: document geometry |
| 21.05 | MIDV-2020 [B] | Mock identity documents, images/video, text and geometry; not proof of document authenticity. | 2020 dataset | Data | [Official / source](https://l3i-share.univ-lr.fr/MIDV2020/midv2020.html) | 9.2/10 | T: identity fields and crops |
| 21.06 | Industrial Data Matrix dataset [B] | Industrial/damaged barcode evaluation and DPM; verify exact rights and payload labels. | Dataset snapshot | Data | [Official / source](https://github.com/HIT-HanCG/Industrial-DM-code-dataset) | 9/10 | T: industrial DPM corpus |
| 21.07 | ArTe-Lab [B] | Linear barcode real imagery, localization and decoding tests. | Dataset snapshot | Data | [Official / source](https://artelab.dista.uninsubria.it/downloads.html) | 8.8/10 | T: linear symbols |
| 21.08 | Münster barcode dataset [B] | Linear barcode angles, scale and blur; rights and exact archive version must be confirmed. | NV | Data | [Official / source](https://ditto.ing.unimore.it/barber/) | 8.5/10 | T: linear symbols alternate corpus |
| 21.09 | Karrach et al. DPM research [B] | DPM detection and damaged mark research, benchmark method reference; not automatically licensed corpus. | 2021 paper | Data/reference | [Official / source](https://doi.org/10.3390/jimaging7090163) | 8.5/10 | T: DPM condition research |
| 21.10 | SmartDoc Challenge 2 [B] | Document capture/recognition evaluation; separate rights and task verification. | 2015 challenge | Data | [Official / source](http://smartdoc.univ-lr.fr/) | 8.5/10 | T: document capture alternate corpus |
| 21.11 | OmniDocBench [B] | Document parsing, OCR/layout/table evaluation and reading order; corpus terms review. | Snapshot NV | Data | [Official / source](https://github.com/opendatalab/OmniDocBench) | 8.5/10 | T: document OCR quality |
| 21.12 | Hayro regression PDF corpus [B] | Regression PDF raster fidelity and edge cases; inspect individual fixture rights. | Per Hayro commit | Data | [Official / source](https://github.com/LaurenzV/hayro) | 8.5/10 | T: PDF visual regressions |
| 21.13 | Rights-cleared generated text [B] | Controlled OCR character/word/field accuracy, fonts, language and degradation variation. | Internal revision | Data | [Official / source](https://github.com/tesseract-ocr/tesstrain) | 8.5/10 | T: OCR text cases |
| 21.14 | Independently authored PDFs [B] | Ground-truth page geometry, glyphs, vector paths, images, transformations and hidden text cases. | Internal revision | Data | [Official / source](https://github.com/LaurenzV/krilla) | 8.5/10 | T: PDF native/raster edge cases |
| 21.15 | DocLayNet [N] | Human annotated document layout regions, diverse document types; verify usage/redistribution terms. | Dataset release NV | Data | [Official / source](https://github.com/DS4SD/DocLayNet) | 8.3/10 | T: document layout |
| 21.16 | PubTables-1M [N] | Table detection and structure annotations from scientific documents; evaluation for advanced profile. | Dataset snapshot | Data | [Official / source](https://github.com/microsoft/table-transformer) | 8.2/10 | T: table structure |
| 21.17 | ICDAR Robust Reading datasets [N] | Scene-text detection/recognition and difficult text benchmarks; registration and rights may vary. | Per challenge | Data | [Official / source](https://rrc.cvc.uab.es/) | 8.2/10 | T: scene text |
| 21.18 | MIDV-500 [N] | Mobile identity documents in video, mock ID recognition and geometry; validate dataset terms. | 2018 dataset family | Data | [Official / source](https://arxiv.org/abs/1807.05786) | 8/10 | T: identity video alternate corpus |
| 21.19 | FUNSD [N] | Scanned form understanding, words/boxes and entity links; supplemental field extraction benchmark. | Dataset snapshot | Data | [Official / source](https://guillaumejaume.github.io/FUNSD/) | 7.8/10 | T: forms/key-value research |

## 27.23 22. Standards and specification dependencies

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 22.01 | GS1 Barcode Syntax Resource / reference dictionary [B] | Application identifiers, data constraints, test syntax and dictionary; pin resource snapshot. | Versioned resource; NV | Spec | [Official / source](https://ref.gs1.org/tools/gs1-barcode-syntax-resource/) | 10/10 | T: GS1 field rules |
| 22.02 | GS1 Digital Link [B] | GS1 identifiers represented as web URIs, parsing and normalization rules; recognition remains offline. | Standard revision NV | Spec | [Official / source](https://ref.gs1.org/standards/digital-link/) | 9.8/10 | T: URI semantics |
| 22.03 | ICAO Doc 9303 [B] | Machine-readable travel documents, MRZ layouts/check digits, document types. | Applicable part/edition NV | Spec | [Official / source](https://www.icao.int/publications/pages/publication.aspx?docnum=9303) | 9.8/10 | T: MRZ format and checks |
| 22.04 | ISO/IEC barcode standards [N] | Symbology-specific QR (18004), Data Matrix (16022), PDF417 (15438), Code 128 (15417) and other conformance requirements. | Per standard edition | Spec | [Official / source](https://www.iso.org/standards.html) | 9.8/10 | T: symbology conformance |
| 22.05 | AAMVA DL/ID [B] | North American driver-license payload layouts and issuer/card rules. | 2026 v1.0 observed | Spec | [Official / source](https://www.aamva.org/identity/driver-license-identification-card) | 9.5/10 | T: DL/ID schema |
| 22.06 | Aadhaar Secure QR / offline e-KYC [B] | UIDAI offline identity data formats and signature/verification requirements; distinguish QR from ZIP/XML. | Format revision-specific | Spec | [Official / source](https://uidai.gov.in/en/my-aadhaar/about-your-aadhaar/secure-qr-code-reader-beta.html) | 9.3/10 | T: Aadhaar schema and trust policy |
| 22.07 | PDF ISO 32000 [N] | PDF document structure, content streams, graphics, fonts and rendering semantics. | ISO 32000-2:2020 base; amendments separate | Spec | [Official / source](https://pdfa.org/resource/iso-32000-pdf/) | 9.3/10 | T: PDF semantics and security |
| 22.08 | ONNX [B] | Model interchange, operator sets, tensor definitions and version compatibility. | 1.23.2 observed in ORT release; verify ONNX release | Spec/runtime format | [Official / source](https://onnx.ai/) | 9.2/10 | T: model exchange/operator contract |
| 22.09 | JSON [B] | Result and configuration interchange syntax. | RFC 8259 | Spec | [Official / source](https://www.rfc-editor.org/rfc/rfc8259) | 9.2/10 | T: workflow encoding |
| 22.10 | JWS [B] | Signed token serialization and protected header validation. | RFC 7515 | Spec | [Official / source](https://www.rfc-editor.org/rfc/rfc7515) | 9.2/10 | T: signed entitlement envelope |
| 22.11 | EdDSA JOSE [B] | EdDSA algorithm identifiers and key types for JOSE; review newer fully specified identifiers. | RFC 8037; see current updates | Spec | [Official / source](https://www.rfc-editor.org/rfc/rfc8037) | 9.2/10 | T: JOSE algorithm identifier |
| 22.12 | RFC 8032 EdDSA [N] | Ed25519/Ed448 signature primitives and test vectors. | RFC 8032 | Spec | [Official / source](https://www.rfc-editor.org/rfc/rfc8032) | 9.2/10 | T: primitive signature definition |
| 22.13 | VIN standards [B] | VIN structure and check digits, ISO 3779/3780 and jurisdictional rules. | Per standard edition | Spec | [Official / source](https://www.iso.org/standards.html) | 8.8/10 | T: VIN rules by jurisdiction |
| 22.14 | Base64 [B] | Binary-to-text encoding and URL-safe alphabet. | RFC 4648 | Spec | [Official / source](https://www.rfc-editor.org/rfc/rfc4648) | 8.8/10 | T: binary encoding |
| 22.15 | JSON Schema [B] | Optional schema for configuration validation and generation. | Draft 2020-12 (published dialect) | Spec | [Official / source](https://json-schema.org/) | 8.5/10 | T: workflow schema validation |
| 22.16 | ISO/IEC print quality [N] | Barcode print grading (15415/15416, DPM 29158); certified grading deferred by blueprint. | Per standard edition | Spec | [Official / source](https://www.iso.org/standards.html) | 7.5/10 | T: barcode print quality reference |

## 27.24 23. Explicitly excluded or non-selected dependencies (reference-only rankings)

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 23.01 | OpenCV [P] | Reference for broad CV algorithms and YuNet source; do not import framework by default. | NV; Rust binding 0.102.0 | A-native | [Official / source](https://github.com/opencv/opencv/releases) | 8/10 | X: native CV reference |
| 23.02 | Tract [P] | Alternative ONNX/TensorFlow inference; reconsider only if default fails; no duplicate default inference. | 0.23.11 | P | [Official / source](https://crates.io/crates/tract-onnx) | 8/10 | A: alternate inference evaluation, not default shipment |
| 23.03 | Candle [P] | Rust inference/tensor alternative, especially specialist models; outside baseline unless justified. | 0.11.1 | P | [Official / source](https://crates.io/crates/candle-core) | 7.8/10 | X: nonselected runtime reference |
| 23.04 | Burn [P] | Rust ML framework; benchmark reference/alternative not required for fixed OCR. | 0.22.1 | P/backend-dependent | [Official / source](https://crates.io/crates/burn) | 7.5/10 | X: nonselected runtime reference |
| 23.05 | Dynamsoft proprietary runtime [B] | Competitive reference only; no production linkage without separately approved commercial strategy. | Inspected 3.6.5000.261029; latest NV | Vendor matrix NV | [Official / source](https://www.dynamsoft.com/capture-vision/) | 7.5/10 | X: competitor only |
| 23.06 | Docling / generative document models [N] | Alternative document parsing reference; Python or VLM footprint and output qualification, not baseline. | NV | D* / Mdl | [Official / source](https://github.com/docling-project/docling) | 5/10 | X: separate generative evaluation |
| 23.07 | Indra model weights [B] | OCR model family with restricted terms noted in blueprint; excluded from commercial baseline until cleared. | Per checkpoint; NV | Mdl | [Official / source](https://crates.io/crates/rusto-rs) | 3/10 | X: restricted model weights; exclude |
| 23.08 | Large generative VLMs [B] | Document/vision language generation; latency, hallucination, memory and licensing make them inappropriate for deterministic baseline. | Per checkpoint | Mdl | [Official / source](https://huggingface.co/models?pipeline_tag=image-text-to-text) | 3/10 | X: heavy models outside baseline |
| 23.09 | PaddleOCR-VL [N] | Generative document parsing and structured outputs; research-only alternative under present baseline scope. | Per checkpoint; NV | Mdl | [Official / source](https://github.com/PaddlePaddle/PaddleOCR) | 3/10 | X: separate generative model evaluation |

## 27.25 24. Engineering and research tools

| ID | Dependancy | Purpose + Full Capabilities | Latest stable version (source snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 24.01 | Competitive intelligence report [B] | Project-specific requirements and competitor feature targets; not publicly linked or executable. | Internal document revision | Data/reference | Internal source (no public URL) | 10/10 | T: baseline report and capability inventory |
| 24.02 | Engineering knowledge map [B] | Project evidence of competitive artifacts and capabilities; traceability and requirement mapping. | Internal document revision | Data/reference | Internal source (no public URL) | 10/10 | T: dependency/evidence traceability |
| 24.03 | Boring Engineering Skill [B] | Engineering principles: small coherent composition, avoid redundant dependencies, prove requirements and performance. | Repository commit; NV | Data/reference | [Official / source](https://github.com/alvindemesadev/boring-engineering/blob/main/SKILL.md) | 9/10 | T: engineering principles |
| 24.04 | Exa [B] | Web research, candidate discovery, package metadata and source enrichment; research-only service. | Hosted API; NV | Service | [Official / source](https://exa.ai/) | 9/10 | T: public research service |
| 24.05 | Context7 [B] | Current upstream library documentation and API retrieval; used here for Kornia, ONNX Runtime and PaddleOCR. | Hosted API; NV | Service | [Official / source](https://context7.com/) | 9/10 | T: documentation lookup |
| 24.06 | crates.io / docs.rs [N] | Registry releases, package versions, dependencies, features, MSRV and published Rust documentation. | Hosted service | Service | [Official / source](https://crates.io/) | 9/10 | T: registry and API verification |
| 24.07 | GitHub Releases [N] | Upstream release tags, notes, source archives and platform binaries; compare registry metadata and release dates. | Hosted service | Service | [Official / source](https://github.com/) | 9/10 | T: release evidence |
| 24.08 | RustSec Advisory Database [N] | Rust crate security advisories and mitigation/version evidence. | Continuously updated | Data/service | [Official / source](https://rustsec.org/) | 9/10 | T: Rust vulnerability evidence |
| 24.09 | Software Heritage [N] | Source-code preservation and archival references for provenance; supplement pinned release evidence. | Hosted service | Service | [Official / source](https://www.softwareheritage.org/) | 7.5/10 | T: archive source provenance |

# 28. Research reconciliation and confirmed constraints

This section supplements the original report without rewriting it, and updates the interpretation of the ranked catalogue where new upstream evidence is more precise. Catalogue rows remain source quotations with their original ratings and descriptions; the added disposition and evidence here control actual selection.

| Finding | Engineering consequence | Primary evidence |
|---|---|---|
| Tapirscan's Rust adapter supports borrowed grayscale input with a stride; scanner instances can be reused per worker and inspection exposes unread regions and diagnostics. Its documented engine uses no neural model. | Make Tapirscan the inexpensive first trial; do not invent candidate-level scheduling inside its opaque call or label it AI. | [Rust adapter documentation](https://github.com/kleinicke/tapirscan/blob/main/bindings/rust/README.md), [upstream](https://github.com/kleinicke/tapirscan) |
| Barry exposes a separate region-finding/supplied-region route, family/subtype selection and specific linkage contracts. It marks Micro QR M1 detection-only and documents partial GS1 Composite linkage (CC-A/CC-B); full carrier/CC-C/ECI coverage is not established. | Use Barry as a targeted, qualified complementary engine. Match library and peer ABI versions, check Rust MSRV, recheck yanked versions, and test all subtypes. | [Barry upstream](https://github.com/S1artie/barry), [registry](https://crates.io/crates/barry) |
| ZXing-C++ lists Micro QR and MicroPDF417. Do not assume rxing inherits every C++ feature. | Use ZXing-C++ as an independent native comparator; test exact pinned format support. | [ZXing-C++](https://github.com/zxing-cpp/zxing-cpp), [MicroPDF417 history](https://github.com/zxing-cpp/zxing-cpp/issues/385), [rxing](https://github.com/rxing-core/rxing) |
| AnyDCode publishes distinct structural encode/decode and image-detection status. Postal detection is unimplemented in the retrieved table; curved QR sampling has an explicit route. | Use it for sampled-grid and nonplanar recovery, not as an unqualified replacement for all postal camera decoders. | [AnyDCode status matrix](https://github.com/KarpelesLab/anydcode) |
| The datamatrix crate is a sampled symbol codec, not a visual localizer; detailed decoder metadata/ECI are not established. | Keep detector/sampler and ECC decoder separate; test byte preservation. | [datamatrix-rs](https://github.com/jannschu/datamatrix-rs) |
| qrcode-ai-rxing is an rxing fork; the package name does not establish a neural barcode model. | Reclassify as a fork experiment, not a dedicated trained decoder; compare exact diffs. | [Fork upstream](https://github.com/qrcode-ai-com/rxing) |
| DPMRead documents optional ML support for Data Matrix symbol detection and difficult module classification. Plain and ML-enabled builds differ. | Candidate for industrial profile, with feature/model licence and size gates. Do not import the entire application blindly. | [DPMRead releases](https://github.com/aharjajarvi/dpmread/releases) |
| Kornia provides typed images, color, morphology, contours, resize and perspective transforms including a direct u8 path. | Shared kernels and homographies are credible; zero-copy across all engines is not guaranteed and requires adapter measurements. | [Kornia image](https://docs.rs/kornia-image/latest/kornia_image/), [warp](https://docs.rs/kornia/latest/kornia/imgproc/warp/fn.warp_perspective_u8.html) |
| RustO! supports PP-OCR model routes and pluggable inference; upstream model defaults can change, including Indra. RTen supports ONNX and optional RTen model formats with operator constraints. | Explicitly provision rights-cleared PP-OCR weights and dictionaries; select backend, disable unintended downloads/default models, retain ONNX for portability. | [RustO!](https://github.com/byrizki/rusto-rs), [releases](https://github.com/byrizki/rusto-rs/releases), [RTen formats](https://github.com/robertknight/rten/blob/main/docs/model-formats.md), [quantization](https://github.com/robertknight/rten/blob/main/docs/quantization.md) |
| Ocrs and OAR-OCR cover distinct recognition/document roles; their model sets and backends are separate. | Compare Ocrs as an OCR/geometry fallback, use OAR as an optional advanced profile only. Never assume feature parity or universal multilingual coverage. | [Ocrs](https://github.com/robertknight/ocrs), [OAR features](https://github.com/GreatV/oar-ocr/blob/main/docs/features.md) |
| PP-OCRv6 variants and dictionaries differ by language; the Tiny tier in a documented MNN route excludes Japanese. | Qualify each model artifact and language; do not extrapolate generic PP-OCR multilingual claims to all tiers. | [PP-OCRv6 architecture](https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/version3.x/algorithm/PP-OCRv6/PP-OCRv6.en.md), [ocr-rs](https://github.com/zibo-chen/ocr-rs), [RapidOCR models](https://rapidai.github.io/RapidOCRDocs/main/en/model_list/) |
| PDF Oxide exposes native text, image and path extraction; Hayro renders PDF pages; pdfium-render is a native PDFium wrapper. | Combine complementary operations; keep exact coordinate system and raster fallback. Do not infer extraction/rendering fidelity from project benchmarks. | [PDF Oxide API](https://pdf.oxide.fyi/rust/docs/reference/rust-api), [Hayro](https://github.com/LaurenzV/hayro), [pdfium-render](https://github.com/ajrcarey/pdfium-render/) |
| GS1 Syntax Engine processes AI element strings and Digital Link URIs; identity-crates includes AAMVA and Aadhaar modules. | Visual decode, schema validation and signature validation are separate steps. Pin dictionaries/trust roots and require authorized data. | [GS1](https://github.com/gs1/gs1-syntax-engine), [identity-crates](https://github.com/wearekesk/identity-crates), [mrz](https://docs.rs/mrz/latest/mrz/) |
| Dynamsoft 3.6.1000 introduced multimodal PDF, separate localization/decoding works, and grid inference. | These are first-party architecture requirements, not automatic benefits of parallelism or parsing crates. | [DCV C++ release notes](https://www.dynamsoft.com/capture-vision/docs/server/programming/cplusplus/release-notes/cpp-3.html), [PDF modes](https://www.dynamsoft.com/capture-vision/docs/core/parameters/reference/image-source-options/pdf-reading-mode.html) |
| A bounded channel is not a camera SDK or a memory pool. | Bound bytes, slots and in-flight jobs; platform-specific focus, torch and zoom must be implemented separately. | [crossbeam-channel](https://docs.rs/crossbeam-channel/latest/crossbeam_channel/), [flume](https://docs.rs/flume/latest/flume/), [Rayon pool](https://docs.rs/rayon/latest/rayon/struct.ThreadPoolBuilder.html) |
| Native GPU and mobile support depends on exact binary, model ops, feature flags, OS and device. | CPU-only baseline; no forced SIMD instruction or automatic runtime selection. | [RTen](https://github.com/robertknight/rten), [ORT](https://ort.pyke.io/), [OAR feature matrix](https://github.com/GreatV/oar-ocr/blob/main/docs/features.md) |

## 28.1 Hard gaps and required decisions

| Gap | Immediate implementation | Alternative / escalation | Ship gate |
|---|---|---|---|
| Trained Code128/Code39/ITF/EAN13 decoders and 1D/2D blur recovery | Classical decoder cascade and real optical samples | Rights-cleared trained sequence/module model using RTen or alternate runtime | Show incremental exact-byte recall at fixed false-positive budget; otherwise omit |
| Rare postal, Patch/Pharmacode, legacy Data Matrix, QR Model 1 | Build a subtype-specific conformance inventory; enable only verified variants | Custom detector/sampler or qualify a further licensed specialist | All advertised variants tested; explicit unsupported format status |
| GS1 Composite | Barry supported component cases, verified raw linkage metadata | Independent linked-component implementation; no speculative assembly | CC-A/B/C and carrier combinations validated; explicit partial result if incomplete |
| South African driver’s licence | Authorized parser design; first-party format/version validation | Qualified locally authorized specialist, not currently a named crate | Lawful access, valid spec/test vectors, key provenance where needed, privacy review |
| VIN / national ID variants | First-party standards parser and test vectors | Independent reference implementation | Jurisdiction-specific checks, ambiguity and invalid input handled |
| Camera SDK | Platform capture adapters, including controls as capabilities | Separately qualify camera library outside catalogue (e.g. nokhwa only on supported backends; iOS not official) | Physical device tests, permissions, focus, exposure, torch, orientation, power |
| TIFF/GIF/compression/ECI and binary serialization internals | Use codec/runtime-owned implementations | Direct specialist crates (e.g. flate2/miniz_oxide, gif, encoding_rs, prost) only if independently ranked and justified | Dependency closure, limits and byte semantics tested; not silently add to catalogue |
| Per-character confidence and geometry | Nullable fields with source evidence | Calibrated specialized OCR model or alignment | Calibration on held-out samples and measured alignment quality |
| Generic dewarp, searchable PDFs and layout | Document profile with optional models | Native/reference profile or separate advanced model pack | Quality, document fidelity, model licence and resource budgets |

# 29. Connecting the candidates into a coherent SDK

## 29.1 Recommended first implementation — CPU-first, minimal and replaceable

This is the proposed trial composition, not an approved manifest. All code remains REA-owned except explicit third-party adapters. Select one implementation for each interchangeable responsibility after testing; the same source library referenced in multiple categories remains one dependency. Do not ship the 271-entry research catalogue.

| Layer | First implementation trial | Alternate / conditional | Interface and ownership |
|---|---|---|---|
| Core | Rust std, typed REA Frame/Geometry | kornia-image internal adapter | Shared immutable owner plus view metadata; no engine-specific public types |
| Codec | image + tiff; existing zune-jpeg path | zune-image / native JPEG if measured | Encoded bytes → bounded Page/Frame iterator |
| Vision | kornia-imgproc | imageproc adaptive threshold/connected components; one resize specialist if justified | Frame view → artifact plus transform and provenance |
| Router | Rust std + crossbeam-channel + serde/serde_json | flume; Rayon only for measured hot loops | Workflow DAG → bounded stage jobs; custom scheduler |
| Barcode | Tapirscan first pass + Barry targeted complement | AnyDCode structural recovery; rxing or ZXing-C++ comparator/optional fallback | Gray view → candidates → raw payload, source geometry, optional metadata |
| OCR | RustO! + PP-OCRv6 Tiny FP32 + rusto-rten/RTen trial | rusto-nn; Ocrs; INT8 or Small FP32 escalation | ROI/tensor → text lines, glyph evidence, model ID |
| Inference | RTen, explicitly selected | rusto-nn or native ORT profile | Model registry, one runtime per default; validated artifacts |
| Document | doc-quad + Kornia | DocAligner; UVDoc optional | Candidate quad → normalized image + forward and inverse map |
| PDF | PDF Oxide + Hayro | pdfium-render profile | Page object graph → native observations + rendered ROI fallback |
| Semantic | GS1 Syntax Engine + mrz + aamva + aadhaar-offline-kyc | nom / quick-xml for independent custom parsers | Payload → structured fields, checksum/signature status; never infer authenticity |
| Temporal | REA custom tracker and bounded queues | alternate channel backend | Per-stream state and accepted observations → stable events |
| Security | ed25519-dalek + sha2 | host transport; ring/rustls only when justified | Signed manifests and offline entitlements |
| API and diagnostics | thiserror, tracing, C ABI, cbindgen | host wrappers via PyO3, JNI, UniFFI, .NET SafeHandle, Dart FFI | Stable owned opaque handles, explicit release, errors and version negotiation |

## 29.2 Logical architecture (not separate runtime binaries)

```mermaid
flowchart TD
    A[Host camera / file / PDF / raw buffer] --> B[Validated frame and page source]
    B --> C[Bounded ingress and admission control]
    T[Typed JSON workflow and entitlement] --> R[REA Capture Router]
    C --> R
    R --> P[Shared image / ROI cache]
    B --> PDF[PDF native extraction]
    PDF --> P
    PDF --> RAST[Selective rasterizer]
    RAST --> P
    P --> D[Document quads and transforms]
    P --> L[Cheap barcode localization and decode]
    P --> O[OCR detect and recognize]
    D --> P2[Rectified ROI with transform]
    P2 --> L
    P2 --> O
    L --> J{Unresolved candidate within budget?}
    J -->|Yes| K[Targeted structural / alternate / model recovery]
    J -->|No| V[Validation and merge]
    K --> V
    O --> V
    V --> S[Semantic parsers]
    S --> F[Temporal verification and deduplication]
    F --> OUT[Owned structured results / image export]
    M[Signed model registry and inference service] --> O
    M --> K
    M --> D
    P -. Typed intermediate events .-> E[Diagnostics]
    K -. Stage trace .-> E
    OUT --> H[Stable C ABI and language wrappers]
```

**One native core, not 20 libraries:** use a Cargo workspace for compile-time modularity, then deliver a consolidated native binary per target/profile where licence and static linking permit. Keep a small feature-specific model/resource directory or bundle, and generate an SBOM for each actual build. Avoid a microservice architecture and mandatory network activity for recognition. Do not bundle mutually redundant OCR runtimes or every optional GPU provider.

## 29.3 Contracts between components

| Contract | Required fields / invariants |
|---|---|
| Frame descriptor | Stable frame/page/source IDs, monotonic timestamp, width/height, plane offsets/strides, pixel format, orientation, color matrix/range, owner token, resource limits; reject invalid spans before conversion |
| Image view | Borrow/retain explicit lifetime; ROI bounds, pixel-to-original transform, coordinate convention, exact pixel format; no mutable sharing |
| Intermediate artifact | Type, algorithm/backend version, parameter hash, parent frame/ROI ID, source transform, byte size and expiration; read-only views |
| Candidate | ROI quad, proposed symbology or text task, quality indicators, stage budget, hypotheses, detector provenance; candidate is not a successful result |
| Model manifest | ID, version, architecture, SHA-256, signature, license, alphabet/dictionary, input tensor layout/dtype/normalization, output schema, runtime/opset, allowed platforms and max resource budget |
| Result envelope | Original bytes, interpreted text, symbology/subtype, optional ECI, source quad, frame/page, engine provenance, raw score and score kind, nullable calibrated confidence, validation states, transform, warnings; no fabricated metadata |
| Workflow template | Version, task IDs, typed inputs/outputs, ROI expressions, enabled formats, settings, resource budget, deadlines, failure/fallback policy; validate DAG and all references before capture |
| Session | Explicit start/pause/drain/cancel/stop states, stream ID, bounded queues, callbacks, dedup scope, result ordering, error state; no concurrent mutable calls unless documented |
| FFI | Fixed-width types, ABI version, opaque handles, validated pointer/length/stride, status codes, exact allocator/free matching, panic containment; callbacks invoked outside locks and never after stop/join completion |

## 29.4 Scheduling strategy: cheap first, evidence-directed escalation

1. Classify source and validate encoded headers or frame descriptor. Reject oversize input before allocation; stream pages and restrict decompressed bytes, nesting, image dimensions and total jobs.
2. Acquire a single owner for the frame. Borrow its luma plane when suitable; convert RGB/YUV once when needed. Build only the pyramid/threshold/warp variants demanded by the active workflow.
3. Compile configured tasks into a DAG. Cache derived images by source ID, ROI, transform, algorithm version and parameters. Evict by byte budget; no unbounded cache of historical frames.
4. Run cheap localization and configured primary barcode scan. Emit only valid decoded results; retain unresolved geometry with provenance. Reuse one worker-owned scanner where the API allows it.
5. For candidate-separable APIs (Barry/AnyDCode paths), enqueue cheap decode jobs across all localized candidates before expensive recovery. For opaque scanners, control retries at cropped ROI/stage boundaries rather than assuming an internal preemptible API.
6. Prioritize by deadline, missing result, expected incremental gain and estimated cost. Limit work per frame and per candidate. Use targeted polarity/scale/adaptive threshold/warp, structural sampled-grid recovery, then a qualified specialist model only if budget and evidence justify it. Never blindly run every engine on every full frame.
7. Run OCR and document stages as separate DAG branches sharing transforms and pixel artifacts. A rectified document ROI may feed barcode/OCR; text boxes may feed semantic parsing. Prevent cycles and duplicate OCR in PDF libraries when REA already handles OCR.
8. Validate raw bytes/check digits/format semantics. Distinguish legal payload syntax from proof of authenticity. When engines disagree, preserve conflicting evidence, attempt a bounded independent decode or return ambiguous—not an invented consensus.
9. Fuse source geometry and payloads using spatial overlap and exact bytes, preserving identical payloads at different physical locations. Grid inference yields missing ROI candidates, never guessed payloads.
10. Apply multi-frame verification only to continuous streams, keyed by stream, physical track, symbology, bytes and monotonic time; use independent observations, expiration and a separate emission cache. Reset on source change. Do not suppress two nearby labels merely because their bytes match.
11. Return owned results, including partial status and error/warning details. In video allow early first valid result events; document page output can remain ordered. Cancellation is cooperative with stage boundaries; isolate potentially noninterruptible native calls if hard deadlines are required.

**Thread budget:** one bounded scheduler owns CPU concurrency. Avoid nesting Rayon, inference threads and decoder-owned workers indiscriminately; benchmark backend thread counts as a joint resource budget. Use scalar paths for unsupported CPUs and runtime-dispatched SIMD, not compile-time requirements that crash older devices. A slow pathological candidate may use a capped low-priority recovery lane; if it cannot be cancelled safely, admit fewer such jobs rather than promising hard timeout.

## 29.5 Multimodal PDF route

| Step | REA implementation | Key gate |
|---|---|---|
| Open page | PDF Oxide, bounded and lazy | Page counts, input limits, rotation/crop boxes, encrypted/error status |
| Extract evidence | Native text spans, embedded images, vector paths | Preserve original page coordinates and avoid invisible/hidden text errors |
| Plan ROIs | REA geometric heuristics / barcode candidate regions | Vector bars, nested transforms and raster regions may coexist |
| Decode | Native text parse when appropriate, embedded image barcode/OCR | Do not treat native text as visually verified barcode |
| Render only needed areas | Hayro page renderer; ROI crop/render optimization if supported | If renderer cannot render ROI directly, measure whole-page cost; fallback native PDFium profile |
| Fuse | Page-space geometry plus payload validation | Deduplicate native/raster evidence; verify correct origin and page identity |
| Export | PDF/image writers and typed results | Image-to-PDF separate from searchable PDF; qualify output before advertising |

## 29.6 Product profiles

| Profile | Contents | Exclusions / constraints |
|---|---|---|
| REA Core | Typed router, bounded source, image codecs, vision, C ABI, diagnostics | No mandatory inference, camera UI or network client |
| Barcode | Core + selected barcode engines and limited semantic dependencies | No duplicate full-frame cascade; rare variants gated |
| Capture Standard | Barcode + selected OCR model/runtime + document quad/warp + PDF/identity modules as required | CPU default; explicit model assets only |
| Industrial | Standard or barcode base + DPM specialist and qualified neural models | No blanket damage recovery claims; trained weights separately licensed |
| Document Advanced | Standard + optional OAR layout/table and UVDoc/learned corner profile | Possible separate inference provider/build; no duplicated default runtime |
| Mobile | Qualified selected native profiles plus camera/session wrappers | iOS/Android device qualification, power, package sizes, permissions |
| Accelerated | CPU-compatible core plus one qualified provider per target | Separate artifact; no unconditional GPU requirement |

# 30. How to prove REA outperforms Dynamsoft

The goal is not to copy an engine list. The opportunity is to exploit a smaller coherent CPU-first build, shared preprocessing, candidate-level recovery, early validated results, explicit semantic verification, broader OCR/document profiles and transparent resource limits. Dynamsoft already implements candidate-level breadth-first scheduling, local execution, multi-frame intelligence and multimodal PDFs. Therefore these are parity requirements; the potential advantage comes from a better measured implementation, not merely implementing the same feature.

## 30.1 Hypotheses to test

| Potential advantage | Design mechanism | Evidence required before making the claim |
|---|---|---|
| Faster common-barcode capture | Format-restricted primary scan, borrowed luma and cached preprocessing, early verified output | Lower paired p95 time-to-first-correct result at equal or better recall/false positives |
| Better difficult-case recall | Spatially targeted fallback, AnyDCode structural recovery, Barry complement and DPM/model profile | Statistically supported exact-byte recall gains at fixed false-positive rate per condition |
| Better dense-grid completeness | Fit row/column layout; target gaps rather than rescanning all pixels | Increased correct symbol recall per grid; no extra hallucinated cells or duplicate events |
| Better multi-frame performance | Track-aware consensus, latest-frame policy, adaptive quality scoring and stable dedup | Correct event latency/recall, fewer duplicates and fewer dropped valid reads; no conflation of identical payloads |
| Lower memory / distribution size | Single shared pixel owner, bounded cache, one inference engine, minimal feature flags | Measured peak RSS/retained bytes and complete installed artifact size including models/dependencies |
| Faster mixed PDF | Native extraction then selective raster and geometry-aware fusion | Equivalent or better page-level recall, lower latency/peak memory; same pages and feature coverage |
| Broader document OCR | Language-specific PP-OCR packs, OAR optional layout/cells, UVDoc optional | Verified language coverage, CER/WER, reading order, table/cell metrics; avoid comparing unlicensed/unavailable competitor functions |
| Easier integration / reliability | Safe Rust internal ownership, explicit stable C ABI, strict contracts, offline manifest and signed entitlements | Crash-free soak, malformed input fuzz, ABI tests, reproducible SBOM and true offline tests |

## 30.2 Comparative experimental design

Freeze Dynamsoft C++ 3.6.6000 archive identity, settings, enabled symbologies, licence, feature profile, machine, CPU/GPU, thread budgets, and test environment. Obtain lawful access and review benchmark publication terms. Freeze REA commit, resolved lockfile, build flags, backend/provider, model/dictionary hashes and corpus hash. Run both with equivalent task scope and acceptance criteria, including all requested symbols, outputs and validation. Measure warm and cold start separately; measure both camera-to-result and engine-only workloads, not one against the other.

| Workload | Metrics | Corpus candidates from catalogue |
|---|---|---|
| Standard 1D/2D | Exact raw-byte symbol recall, subtype correctness, precision, p50/p95/p99 first and all correct reads | Rights-cleared captures, Zint fixtures, BarBeR, ArTe-Lab, Münster |
| Hard barcode / DPM | Recall and false decode per blur, module pitch, polarity, perspective, curvature, glare, marking/surface | Industrial DM, Karrach research, real independent captures |
| Rare variants | Conformance, bytes/ECI, linked component flags, explicit unsupported status | Independent standards test vectors, physical fixture set |
| Multi-symbol/grid | Per-symbol and per-grid exactness, missing-region recall, duplicate event rate | Authored grids; withheld physical labels |
| OCR / MRZ / VIN | CER/WER, exact field accuracy, whole MRZ validity and false acceptance, geometry | MIDV-2020/MIDV-500, rights-cleared text, ICDAR |
| Documents | Quad IoU/corner error, warp quality, residual curvature, downstream OCR gain | SmartDoc, physical captures |
| Layout / tables | Reading order accuracy, region mAP, cell exactness, TEDS | DocLayNet, PubTables-1M, FUNSD, OmniDocBench |
| PDF | Exact page result, geometry consistency, native/raster dedup, visual fidelity, time and RSS per page | Independent authored PDFs, Hayro regression corpus, scanned/mixed corpus |
| Streaming | Accepted result p95, missed/dropped frames, duplicate rate, power/thermal, shutdown behavior | Physical replay with separate video splits and live camera trials |
| Security / malformed data | Crash/hang count, bounded memory, fail-closed checks, invalid signature/expired entitlement | Fuzz and property tests, standards vectors, adversarially generated malformed inputs |

Split by physical symbol/document/device or capture session (not adjacent frames) to prevent leakage. Keep a separate calibration corpus and blind held-out test. Report sample count by subgroup, paired differences with confidence intervals and error taxonomy; avoid selecting a library on the same held-out test used to claim advantage. Control CPU power/temperature and repeat on Linux x86-64, Windows x86-64, macOS ARM64, Android ARM64 and iOS ARM64. Verify x86/ARM/Linux ABI minimums separately if advertised. Benchmark licensing/network operations separately from recognition; test true offline first launch and long-running offline with the correct entitlements.

## 30.3 Proposed measurable acceptance thresholds (engineering targets, not observed results)

These initial targets are illustrative decisions pending the user's product priorities and measured baseline. Use matched profiles, raw exact bytes and identical acceptance conditions. A single global average is not sufficient.

| Gate | Proposed success criterion |
|---|---|
| Mandatory parity | No claimed format/parser ships without exact conformance tests; no unsupported subtype quietly counted as success |
| Standard accuracy | REA exact-byte recall non-inferior to DCV by no more than 0.5 percentage point on mandatory standard cases; false-positive rate no worse within agreed statistical margin |
| Fast path | At least 20% lower p95 time to first correct result on a preregistered standard workload, with standard accuracy gate passed |
| Hard cases | At least 5 percentage points absolute recall gain on preregistered difficult workload at no worse false-decode budget, or explicit no-claim result if evidence fails |
| PDF | At least 20% lower p95 per-page latency or 20% lower peak memory on matched hybrid PDFs, with equivalent exact results and geometry quality |
| OCR | No worse CER/WER for overlapping supported languages/tasks; additional language/layout coverage measured independently |
| Runtime footprint | At least 20% lower installed bytes or peak RSS in matched CPU profile; count complete native libraries, models, fonts, and runtime dependencies |
| Robustness | No unresolved critical/high security findings for shipped profile, no crashes in release test corpus or agreed soak, bounded resources under stress, no unapproved network in offline mode |
| Cross-platform | Same mandatory suite passes on every supported OS/CPU target; no extrapolation from desktop to mobile |

Set sample sizes after observing baseline prevalence and paired discordance; include confidence intervals, report rare-format results even if underpowered, and avoid making a universal superiority claim on statistically inconclusive differences. A benchmark can pass one hypothesis and fail another. A library is included only if its incremental contribution justifies binary/model size, maintenance, and latency costs.

## 30.4 Implementation order and release gates

| Phase | Work | Required exit evidence |
|---|---|---|
| 0 — Freeze and conformance | Baseline archive/licence, source ranks, actual dependency resolution, feature/ABI matrix, test corpus | Reproducible baseline, lawful fixtures, exact version/MSRV, hashes and dependency licences |
| 1 — Shared core | Frame descriptors, codec limits, ROI transforms, workflow validation, bounded scheduler, FFI | Geometry invariants, fuzz limits, ownership and stop/drain tests; no engine duplication |
| 2 — Barcode | Primary scan, complement/fallback shootout, exact raw-byte result and grid/temporal state | Core symbology conformance, paired end-to-end benchmarks, selected complement justified |
| 3 — OCR, PDF and document | Select runtime/model, typed OCR, document rectification, native PDF + fallback | CER/field accuracy, artifact verification, hybrid page tests, bounded memory |
| 4 — Semantic identity | GS1/MRZ/AAMVA/Aadhaar, then lawful VIN/SA custom gaps | Field conformance and signature/checksum semantics, privacy and regulatory gates |
| 5 — Specialist recovery | DPM, missing postal/Composite, learned barcode models, nonplanar and advanced layout | Incremental gain per specialist, no false-decode increase, model rights and per-platform budgets |
| 6 — Distribution | Native ABI, mobile/web profiles, release SBOM, signed artifacts, offline entitlement | Device and ABI tests, reproducible release, licence/security audit, independently repeatable comparative report |

# 31. Final decision and remaining blockers

**Recommended architecture:** REA-owned capture router and bounded scheduler + shared Kornia image transforms + Tapirscan primary trial with Barry for qualified complementary formats and region recovery + AnyDCode structural extension only when justified + RustO! with an explicitly selected PP-OCRv6 model and RTen trial + doc-quad + PDF Oxide/Hayro + standards parsers + a stable C ABI. Keep alternate native engines as qualification references or optional profiles, not redundant mandatory dependencies. The most meaningful improvement will come from measuring the complete capture-to-validated-result path, not choosing the most crates.

The ranking source is not a lockfile; no exact features, transitive graph, model redistribution clearance, mobile build, native artifact audit or measured superiority has been completed. This extension deliberately preserves the original report as a separate, append-only baseline. The precise newly uploaded path was not mounted, so the readable project catalogue copy was used; its 271 entries and ranks are reproduced with traceable IDs, without asserting the missing file is byte-identical. Context7 resolved Tapirscan and Kornia successfully; the RTen resolution returned unrelated libraries, so RTen was verified using its upstream documentation and internet research instead. Context7 was not used to individually audit all 271 candidates. Exa multi-step research and direct public web searches support specific API and capability checks, but remaining catalogue rows are source-derived screening entries, not an independent audit of every library.

**Outperformance is a hypothesis until measured.** Neural barcode-family models, rare postal image detection, full GS1 Composite, some identity formats, confidence calibration, camera integration and first-party grid/scheduling logic remain the principal parity risks. Do not market blanket superiority until the matched comparative gates in Section 30 pass. The proposed phase order, profiles and numeric targets are engineering choices made for this extension, not user-approved requirements.


---

# REA Capture Vision SDK — mobile engineering resolution and dependency audit

**Date:** 10 December 2026. **Base:** the uploaded `REA-Dynamsoft-Competitive-Architecture-Addendum.md`, sections 26–31, including the 271 ranked catalogue entries. **Scope:** offline Android and iOS, ARM64 first; Rust-owned architecture; minimal native adapters acceptable when a better candidate justifies them. **Decision status:** proposed implementation and qualification plan, not completed implementation or certification.

# 32. Executive decisions

The architecture does not need ten new bespoke subsystems. Existing code covers substantial portions of the requested work. The recommended approach is to retain the original catalogue as a traceable candidate inventory, narrow the shipping profile, and add small adapters around proven upstream capabilities. The important new finding is that some ostensibly complementary candidates introduce incompatible or duplicate dependency branches; the ranking must not be treated as a bill of materials.

| Gap | Preferred reuse | Smallest additional REA implementation | Status |
|---|---|---|---|
| Specialized neural barcode decoding | Barry region decoder; Tapirscan optical scan; ZXing-C++ reference | Bounded format/ROI cascade, metadata and validation | Functional route ready to prototype; neural payload parity unverified |
| Barcode-specific deblurring | DPMRead ECC200 recovery; WeChat QR detector/SR; AnyDCode recovery | Recovery dispatch, sharp-frame selection, artifact adapter | Partial model/recovery reuse; universal trained deblur not found |
| Legacy Data Matrix | Reuse geometry only from existing ECC200 engines | Historical standards-based codec or licensed compatible provider | BLOCKER if mandatory |
| Patch Code | CodeGlyphX encoder/reference; Kornia/imageproc | Narrow optical run-pattern reader | Small custom implementation; needs test |
| Rare postal formats | Tapirscan postal optical source; AnyDCode sampled-symbol fallback | Explicit format flags, parser normalization, test corpus | Strong existing implementation; qualify |
| South African driving licence | Optical PDF417 using current engines; authorized parser contract | Raw-byte adapter, privacy and validation | BLOCKER for semantic payload until rights and vectors verified |
| Unified capture router | petgraph + existing serde/crossbeam/std | Typed stage dispatch and bounded scheduling | Design resolved; implement |
| Multi-frame verification | AnyDCode hints, optional mot-rs | Track-to-observation association and policy | Design resolved; implement |
| Dense grid recovery | projective-grid + existing nalgebra | Barcode center/axis adapter, missing-cell ROI retry | Design resolved; qualify |
| Commercial offline licensing | Existing ed25519-dalek + SHA-256; optional pasetors | Entitlement schema, issuer service, platform secure-storage bridge | Design resolved; security/operations qualification |

**Keep out of the base SDK:** unverified trained weights, desktop GUI pipelines, unneeded runtimes, restricted assets, automatic model downloads, and competitor SDKs. A commercially licensed specialist can be offered as a separately gated plugin only when an open-source replacement is not credible and the licence permits the intended mobile/offline distribution.

# 33. Resolution of all ten engineering gaps

## 33.1 Specialized neural barcode decoding

### What the source actually establishes

| Candidate | Evidence and limitation | Decision |
|---|---|---|
| Barry 1.1.0 | Region discovery and supplied-region/quad decode paths; `linear/code128.rs` implements run widths, pair-sum templates, ink-bias fitting, ambiguity and checksum handling. Repository also includes `pointpose.pt` and `widecorners.pt`; these are not evidence of neural payload reading for every 1D family. | First complementary region-recovery trial. Do not describe Code128 as a neural decoder. |
| Tapirscan 1.7.0 | Optical format-specific scanning, geometric results, explicitly selected rare formats, unread regions. | Primary Rust trial. |
| ZXing-C++ 3.2.2 / Rust wrapper 0.5.6 | Mature image decoder with format/position/raw bytes, ECI, inversion/orientation, explicit image stride. Android and iOS wrapper source provides luminance access examples. | Independent correctness and native performance reference; optional production winner/fallback. |
| AnyDCode 0.3.1 | Structural readers, curved/deformed QR recovery and detection hints; not a universal trained model. | Targeted recovery only, if incremental gain. |
| DPMRead | Specialized Data Matrix optical recovery and optional learned detector/module classifier. | Relevant to matrix recovery; not a linear neural payload model. |
| Gallo/Manduchi, BarBeR | Deformable-template UPC-A reading and detection research respectively; not a drop-in pretrained multiformat neural decoder. | Offline research and benchmark evidence only. |

Barry source: [Code128](https://github.com/S1artie/barry/blob/main/src/rust/src/linear/code128.rs), [repository, licences and tests](https://github.com/S1artie/barry), [source inventory](https://api.github.com/repos/S1artie/barry/git/trees/main?recursive=1). Preserve root MIT terms and applicable third-party terms, including the Code128 MIT AND Apache-2.0 header, LICENSE-Code128 and NOTICE-Code128. Review selected model artifacts separately. ZXing: [upstream](https://github.com/zxing-cpp/zxing-cpp), [Rust wrapper](https://crates.io/crates/zxing-cpp). [AnyDCode](https://github.com/KarpelesLab/anydcode).

**Recommended implementation:** use the primary decoder for broad localization and successful reads; retain candidates that did not decode; supply their original-image ROI/quad to a complementary decoder, with a bounded attempt count and deadline. Use an independent engine only when its improvement is measured. Do not run three complete scanners over every preview frame. Keep raw bytes, ECI, symbology, geometry and provenance separately from presentation text. Validate checksum/ECC where applicable; some linear formats have optional check digits, so do not claim universal checksum confirmation. Compare disagreements explicitly. Do not choose a payload merely because a neural score is high.

**Neural requirement:** no verified, commercially redistributable pretrained payload decoder for all four requested linear families (Code128, Code39, ITF, EAN13) was established in this research. If the objective is higher decode recall rather than reproducing Dynamsoft's architecture, the cascade above is the preferred first solution. If direct neural decoding is a contractual requirement, retain a separately gated model project: generate rights-cleared module/bar-width labels using independent Zint fixtures and physical captures; train only for the measured failure mode, export to the selected runtime, and validate on unseen real devices. A detector or geometric network does not replace payload semantics.

**Acceptance:** per-format exact-byte recall and wrong-payload rate; ECI and binary content; skew, blur, quiet-zone damage, small modules, checksum variants, negative images; compare incremental p95 latency, energy and memory. No neural parity claim until this passes.

## 33.2 Barcode-specific neural deblurring and module fidelity

| Candidate | Verified useful capability | Selection |
|---|---|---|
| DPMRead | Source for damaged/direct-part-marked ECC200 Data Matrix; grid drift, confidence and erasure-aware correction, optional learned detection/module classification. Author's published 188/191 result used a 60-second budget, not a mobile latency demonstration. | Extract narrow recovery component behind an opt-in profile; omit GUI and desktop pipeline. Verify weight rights and native graph. |
| WeChat QR | OpenCV contrib neural QR detector and super-resolution model, with separately published weights and Apache-2.0 licence. | QR-only candidate, preferably converted and run through selected inference backend after numeric verification. |
| wxscan-weights | Converted ONNX/TFLite weights and hash records associated with WeChat QR; provenance and conversion parity must be independently checked. | Candidate model delivery route, not a second scanner. |
| AnyDCode | Curved QR geometry/recovery and sampled-symbol paths. | Reuse before expensive learned restoration. |
| qr-deblur | Author repository v1.2.0, reports MIT code and MIT checkpoint assets, CC BY 4.0 benchmark; two models total about 35.2 MB. Python/GPU and iterative restoration are not established mobile production paths. | Host research comparator only. |
| Deblurrinator / ACRES | Classical inverse optimization or research restoration; no qualified cross-family real-time mobile implementation. | Host reference, not default shipment. |

Evidence: [DPMRead](https://github.com/aharjajarvi/dpmread), [WeChat QR module](https://github.com/opencv/opencv_contrib/tree/4.x/modules/wechat_qrcode), [weights](https://github.com/WeChatCV/opencv_3rdparty/tree/wechat_qrcode), [weight licence](https://github.com/WeChatCV/opencv_3rdparty/blob/wechat_qrcode/LICENSE), [licence discussion](https://github.com/opencv/opencv/issues/23903), [converted model candidate](https://github.com/wilinz/wxscan-weights), [QR-specific motion deblur research](https://github.com/zengzhi2015/qr-deblur), [Deblurrinator](https://github.com/coltonomous/deblurrinator), [ACRES](https://github.com/vvolhejn/acres). `libblur` applies blur kernels; it is not a solution to inverse blur recovery. A general image-enhancement model is not proven to preserve barcode modules.

**Recovery ladder:** (1) choose the sharpest recent observation of the same candidate; (2) crop at native resolution, test polarity/threshold and rectify geometry; (3) invoke the complementary supplied-region reader; (4) use Data Matrix module/grid recovery or QR-specific SR only for the relevant format; (5) optionally align and combine multiple stable observations of the same ROI; (6) accept only validated decoded data, and use independent frame agreement when needed. Never synthesize a payload from an ambiguous enhanced image. Retain original observation and restoration provenance.

**Minimal glue:** bounded `RecoveryProvider` registration, model ID/hash, ROI transform, output geometry, result validation and fallback. Use the same model runtime where conversion and operators are supported. Otherwise isolate the narrow specialist in a separately measured profile; do not pull full OpenCV just for one QR model unless its net benefit justifies that footprint.

**Remaining limitation:** these candidates address QR SR and ECC200 module recovery, not complete trained QR/Data Matrix/PDF417/linear deblurring parity. Collect actual failure samples before investing in another network. Optimize exact decoded bytes and false-read rate rather than PSNR/SSIM alone; verify model integrity and compare restored module error rates against ground truth.

## 33.3 Legacy Data Matrix ECC000, 050, 080, 100 and 140

Modern ECC200 is not the older ECC family. The existing catalogue's `datamatrix`, DPMRead, libdmtx and standard ZXing paths do not establish a legacy decoder. [libdmtx decoder source](https://github.com/dmtx/libdmtx/blob/master/dmtxdecode.c) and [ZXing-C++ legacy discussion](https://github.com/zxing-cpp/zxing-cpp/issues/611) support that distinction. Historical versions use different placement and error correction; treating ECC200 Reed-Solomon correction as interchangeable is incorrect. The [ISO historical edition record](https://www.iso.org/standard/44230.html) and [historical preview](https://webstore.ansi.org/preview-pages/ISO/preview_ISO%2BIEC%2B16022-2006.pdf) are starting points, not permission to copy proprietary implementations.

**Decision:** retain existing optical geometry and grid sampling where appropriate, but do not add another modern Data Matrix library and claim legacy support. Obtain the applicable historical normative text and independently generated vectors. If mandatory, implement a separate legacy decoder for the correct placement, encodation, convolutional error correction and checks. Alternatively procure a compatible licensed mobile provider with explicit redistribution rights and offline behavior; desktop proprietary products are not proof of mobile compatibility.

**Minimal-code boundary:** geometric reuse is credible; a standards-conformant legacy codec is not guaranteed to be a tiny adapter. This remains a release blocker for an exhaustive legacy-format promise. Ship ECC200 independently and return explicit unsupported-format status for unqualified legacy cases.

**Gate:** distinct fixtures for all five levels, independently encoded payloads, dimensions, rotation/mirror handling as specified, damage/correction boundaries, checksum/CRC checks, false positives against ECC200 and unrelated symbols, Android/iOS conformance. Do not treat QR Model 1 as a related Data Matrix variant.

## 33.4 Patch Code

The apparent Patch-T support in NAPS2 is not reliable evidence of a general optical Patch Code library: its [BarcodeDetector.cs](https://raw.githubusercontent.com/cyanfish/naps2/master/NAPS2.Sdk/Scan/BarcodeDetector.cs) sets `PATCH_T_FORMAT` to `CODE_39`. Its [import tests](https://github.com/cyanfish/naps2/blob/cbf4f195/NAPS2.Sdk.Tests/ImportExport/ImageImporterTests.cs) are useful reference fixtures, not a six-pattern recognizer. Do not import the NAPS2 desktop stack. [CodeGlyphX PatchCodeEncoder](https://github.com/EvotecIT/CodeGlyphX/blob/master/CodeGlyphX/PatchCode/PatchCodeEncoder.cs) provides a six-pattern encoder reference (I, II, III, IV, T, VI); its [root licence](https://raw.githubusercontent.com/EvotecIT/CodeGlyphX/master/LICENSE) is Apache-2.0. It is an encoder, not a verified optical decoder. Validate the pattern definitions against the applicable specification and preserve notices where code or derived fixture generators are reused. [Format reference](https://help.accusoft.com/BarcodeXpress/v13.6/BxNet/patch-code.html).

**Decision:** implement a small Rust PatchCode reader on already selected Kornia/imageproc kernels. Threshold candidate document regions, find long parallel bars, rectify orientation, measure run widths and spaces over multiple scanlines, normalize scale, and compare to the six supported patterns. Reject short/incomplete/ambiguous runs and insufficient surrounding geometry; do not infer arbitrary codes. Because Patch Code lacks a checksum, multi-line consistency, physical geometry and optional frame corroboration are important.

**Boundary:** host-only CodeGlyphX for independent fixture generation if needed, no .NET runtime in mobile. Reuse existing image adapters, result type and tests. Document separators should not trigger business actions without the configured confidence/context policy.

**Gate:** independent printed specimens for all patterns and near-misses, false positives on text, graphics, Code39 and form lines, scale/perspective/cropping, rotation and both mobile platforms. No claim of implemented support until the reader exists and passes.

## 33.5 Rare postal optical recognition and GS1 Composite

This is a major improvement over the original gap list. Tapirscan has an actual optical postal dispatch path, not just names in a format enum. [postal.rs](https://github.com/kleinicke/tapirscan/blob/main/multiformat/src/postal.rs) implements image-based detection and dispatch, [postnet.rs](https://github.com/kleinicke/tapirscan/blob/main/multiformat/src/postnet.rs) implements POSTNET/PLANET decoding and validation, and [FORMATS.md](https://github.com/kleinicke/tapirscan/blob/main/docs/FORMATS.md) documents explicit opt-ins. `each_format_reads_only_when_selected` uses rendered vectors. Candidate formats include USPS IMb, POSTNET, PLANET, Royal Mail RM4SCC, KIX, Australia Post, Japan Post, Mailmark and KoreaPost. Do not assume the `all` selector enables them. Main-branch documentation must be reconciled with the exact 1.7.0 release, especially inconsistent MicroPDF417 descriptions. Synthetic tests do not prove physical-mail robustness.

AnyDCode provides structural postal decoding from sampled symbols. It is not a verified image detector for every postal format. [Tapirscan Composite source](https://github.com/kleinicke/tapirscan/blob/main/multiformat/src/composite.rs), [Rust format binding](https://github.com/kleinicke/tapirscan/blob/main/bindings/rust/src/formats/composite.rs) and [round-trip tests](https://github.com/kleinicke/tapirscan/tree/main/writer/roundtrip/tests) establish an implementation lead for GS1 Composite; they do not independently establish every CC-A, CC-B, CC-C and linear carrier combination.

**Decision:** promote postal and Composite qualification of existing Tapirscan, no new general postal localization dependency. Add explicit per-format configuration and normalized geometry/payload adapter; use AnyD sampled decoding only if an optical candidate is already available and improvement is proven. GS1 Syntax Engine validates the semantic element string after optical assembly; it does not supply Composite optical decoding.

**Gate:** real postal mail, all legal lengths and character classes, state-bar height and baseline distortion, missing/extra bars, orientation and polarity, optical false positives, independent encoder/standards vectors, GS1 carrier + component linkage and payload ordering. Report every unsupported format explicitly. KoreaPost and other synthetic-only evidence need particular care.

## 33.6 South African driving licence

Separate the PDF417 optical carrier from the protected semantic payload. Existing scanner candidates can return raw PDF417 bytes; do not convert arbitrary binary to lossy text. Public reverse-engineered repositories and open source licences alone do not establish authorization to use a protected key, issuer approval, or commercial redistribution rights. No verified authorized open-source semantic decoder with a current issuer-supported format matrix was established.

**Decision:** implement the generic raw-byte capture interface now; expose a separately authorized `ZaDlParser` provider boundary. Obtain written confirmation of permitted processing, key/material provenance, supported card revisions, mobile redistribution, offline operation and test vectors from the relevant rights holder/issuer or an authorized supplier. [barKoder parser](https://barkoder.com/barcode-scanner-sdk/data-parsers/sa-dl-parser) is a commercial lead; [its FAQ](https://barkoder.com/faq) requires checking activation/check-in constraints. [VantageID developer information](https://vantageid.advannosmart.co.za/developers) is another procurement lead; offline activation is not proof of continuous offline SDK operation on both mobile platforms. Neither is selected as a dependency or proven to supply an authorized standalone parser-only SDK. The [DLCA procurement document](https://www.etenders.gov.za/home/Download/?blobName=7c589fcf-a395-4343-8ba2-6ed8754238bd.pdf&downloadedFileName=ToR+-+Provision+of+Personalisation+Smart+Diriving+Licence+Cards+and+Price+List.pdf) is an institutional research lead, not a grant of access. [POPIA](https://justice.gov.za/legislation/acts/2013-004.pdf) must be considered for lawful data processing and safeguards.

**Privacy:** process on device; disclose purpose, retain only required fields, avoid logging raw identifiers or card images, restrict access, use authorized anonymized fixtures and deletion policies. Optical OCR of visible fields can be a separate consent-based fallback; it is not decryption or verification of the protected payload. Parsing success is not document authenticity or issuer status verification.

**Gate:** signed authorization/redistribution agreement, supported card versions and lawful expected-output vectors, mobile offline test including renewals, field validity, unknown version/malformed payload errors, no accidental sensitive diagnostics. This is a legal/provenance blocker as well as an engineering dependency gap. No private keys or decryption implementation are included in this report.

## 33.7 Unified capture router

Add **petgraph 0.8.3** (MIT OR Apache-2.0, [registry](https://crates.io/crates/petgraph), [toposort API](https://docs.rs/petgraph/latest/petgraph/algo/fn.toposort.html)). Context7 returned the actual cycle-rejecting topological sort contract. `daggy` 0.9.0 wraps petgraph; do not add both. [dag_exec](https://github.com/reymom/rust-dag-executor) and [taski](https://github.com/romnn/taski) are research alternatives, not necessary for the default. A graph crate does not by itself implement camera backpressure or job execution.

**Reuse:** serde/serde_json for versioned workflow descriptions, petgraph for dependency validation and topological order, Rust std and crossbeam-channel 0.5.17 for bounded workers, thiserror and tracing for typed errors/redacted diagnostics. Retain the C ABI. Compile a workflow once with known stage types, required inputs and result types; reject cycles, invalid references, invalid transforms and unsupported capabilities at configuration time. Runtime executes only ready nodes, shares immutable frame/ROI views, and accounts for queue slots, bytes, deadlines and attempt budgets. Permit independent stages to run concurrently only within one measured CPU budget. Avoid general-purpose asynchronous infrastructure in the capture loop.

**Minimal code:** stage registry, typed job/frame/result handles, graph compilation, ready-queue dispatch, bounded admission, explicit error/completion semantics and stop/drain behavior. For live preview use latest-frame/drop policy; for file/batch use lossless backpressure. Cancellation of an opaque synchronous native decoder cannot be guaranteed mid-call; restrict input size and attempt count and treat stage boundaries as cooperative cancellation. Do not free a buffer while a native call is in flight.

**Gate:** DAG cycles and self-loops, malformed configuration, deterministic dependency ordering, ROI transform composition, bounded queue and memory, worker failures, cancellation/stop/drain, concurrency and FFI lifetimes. Use loom, proptest and native sanitizers on representative components. Context7 source: `/petgraph/petgraph`.

## 33.8 Multi-frame verification

[AnyDCode](https://github.com/KarpelesLab/anydcode) offers `detect::FrameDetector`, `pipeline::Hints` and a live pipeline test; ink fingerprints and location provide a reusable observation-matching lead. Barry's internal scan/closed tracks should not be interpreted as temporal tracking without evidence. [mot-rs 0.6.6](https://crates.io/crates/mot-rs) (MIT, [source](https://github.com/LdDl/mot-rs)) offers object association/tracking including IoU, centroid and assignment-based tracking. Its additional dependencies and box-centric assumptions warrant a benchmark; it does not verify a barcode payload. Prefer reuse of AnyD hints and a small REA policy before adding generic tracking. If many overlapping candidates require assignment, evaluate mot-rs or a narrow assignment component.

**Minimal code:** track record with format, source-frame ID/time, polygon, fingerprint, payload observation history, confidence and lifecycle. States: tentative, decoded, confirmed, lost. Match spatial geometry and fingerprint with a motion-compensated transform where reliable. Confirm using distinct physical frame exposures, not multiple passes over the same frame. Do not copy stale text into an undecoded region. Same payload at two different physical locations is two tracks; optional event deduplication TTL is a separate policy. For conflicting raw bytes, keep ambiguity and wait for evidence or return unconfirmed. Track expiry and bounded history limit memory. Use a single accepted result policy across engines.

**Gate:** two identical labels side by side, crossing/occlusion, camera pan/zoom, fast replacements at the same position, duplicate frames, stale frames, intermittent decode, false-positive rejection, bounded state and time to confirmation. Compare time-to-first-valid result separately from time-to-confirmed event. Default confirmation policy is a proposed choice, not an imposed universal requirement: e.g. two consistent distinct frames for uncertain live results, immediate validated results in appropriate single-image workflows.

## 33.9 Dense barcode grid recovery

Add **projective-grid 0.15.0** as a targeted candidate ([registry](https://crates.io/crates/projective-grid), MIT OR Apache-2.0; registry MSRV 1.91). Its documented role is inferring projective lattices from points/orientations and assigning grid coordinates, not finding or decoding barcodes. The earlier published [0.14.0 source](https://docs.rs/crate/projective-grid/0.14.0/source/) includes square-position, placeholder and determinism tests; verify the exact 0.15.0 API and feature graph before locking. Registry metadata shows nalgebra range compatible with the candidate 0.35.0; confirm resolution. Ring-grid/marker detection is not generic barcode grid recovery and is not selected.

**Minimal code:** convert detected barcode centers and optional axes into grid observations, estimate a candidate planar lattice, check residuals/inlier support/geometry, map inferred missing cells into source-image ROIs and call a supplied-region decoder. A missing cell is a search hypothesis, never a fabricated barcode payload. Separate unrelated grids; reject clutter, highly nonplanar surfaces, ambiguous spacing and insufficient evidence. Fall back to independent scanner results on failure. Reuse nalgebra for transforms and robust fit if a simpler known-layout workflow suffices. This avoids a bespoke general grid solver.

**Gate:** dense printed arrays, missing cells, partial rows, arbitrary view perspective, duplicate payloads, two grids, distractors, poor corner estimates and non-grid inputs. Measure incremental exact recall and extra decode attempts at a fixed latency budget. No grid support claim before candidate is built and tested on both platforms.

## 33.10 Commercial offline licensing

Reuse **ed25519-dalek 3.0.0**, SHA-256 (`sha2` 0.11.3), serde/serde_json and base64 as needed; [registry](https://crates.io/crates/ed25519-dalek), [upstream](https://github.com/dalek-cryptography/ed25519-dalek), [signature verification documentation](https://docs.rs/ed25519-dalek/latest/ed25519_dalek/struct.VerifyingKey.html). Context7 resolved `/dalek-cryptography/ed25519-dalek` and verified strict signature-validation behavior. Pin the transitive curve25519-dalek security floor after actual graph/advisory resolution (5.1.0 is the observed fixed version for the researched issue). SHA-256 provides artifact integrity, not authentication by itself. Do not invent custom cryptographic primitives.

**Preferred route:** one versioned, signed entitlement envelope; use the existing JWS design with a fixed approved Ed25519 algorithm/header contract and a small reviewed verifier, or choose PASETO v4.public if the format is still open and interoperability requirements prefer it. [pasetors 0.8.1](https://crates.io/crates/pasetors) (MIT) is a candidate, not required alongside JWS. [Keygen Rust licence files](https://github.com/keygen-sh/example-rust-cryptographic-license-files) show an offline-file approach; [server licence](https://github.com/keygen-sh/keygen-api/blob/master/LICENSE.md) is source-available FCL for relevant versions, not unconditional permissive open source. Do not bundle Keygen or require cloud check-ins for an offline base profile. Use the original host-provided transport interface only for explicit activation/renewal when configured.

**Minimal code:** issuer service outside the client signs license schema containing version, issuer, key ID, product/feature grants, validity policy and optional deployment binding. App embeds public verification keys only. Verify exact signed bytes, strict algorithm/key allowlist, issuer, product, validity policy and bounded claim sizes before any grant; never use a user-supplied key path. Secure storage uses small Android Keystore/iOS Keychain adapters where appropriate; [keyring 4.2.0](https://crates.io/crates/keyring) is an optional feature-selected alternative, not mandatory. Protect local activation state as far as platform guarantees allow. Sign model manifests separately or use an explicit domain-separated artifact signature contract. Keep production private signing keys in managed issuer infrastructure, not mobile binaries or test repos. Define rotation and recovery procedures.

**Offline limitations:** a device without a trusted online time/revocation source cannot guarantee immediate revocation or defeat arbitrary clock rollback and tampering. Use perpetual grants or explicit signed renewal periods with a documented policy for clock uncertainty; do not advertise perfect anti-tamper. Activation and runtime verification are separate; no hidden licence heartbeat in offline profile.

**Gate:** valid/expired/wrong product/wrong key/wrong algorithm/tampered/malformed/oversized entitlement, key rotation, secure-storage failure/reinstall, documented rollback behavior, no-network operation, feature gating and licence recovery. Independent security review is required before commercial release.

# 34. Directed dependency and integration audit

The 271 entries are catalogue rows, not 271 required libraries. They include repeats, model artifacts, standards, hardware, research, and exclusions. The new dispositions in §38 screen every row for the mobile target without changing the original rating or claimed version. The following high-risk dependencies received directed upstream source/manifest checks. This is not a resolved Cargo.lock or comprehensive security audit. Registry observations are snapshots as of 10 December 2026; exact release/source alignment, licences, and build results remain gates.

| Original ID / component | Audit finding | Required action |
|---|---|---|
| 01.02 / rustc | Barry 1.1.0 requires Rust 1.99.1; 1.0.0 yanked. Rust 1.99.1 and subsequent 1.100 are released. | Pin one supported stable toolchain at or above every selected MSRV, e.g. verified 1.100 patch release, and lock toolchain/targets. [Rust releases](https://blog.rust-lang.org/releases/) |
| 02.01–03 / image, tiff, zune-jpeg | image 0.25.10, tiff 0.11.3 and zune-jpeg 0.5.15 observed; general codecs may already bring specialist implementations. | Disable unnecessary default formats, bounded decode and page iteration; don't add a second JPEG route without a demonstrated need. [image manifest](https://docs.rs/crate/image/0.25.10/source/Cargo.toml), [tiff](https://crates.io/crates/tiff) |
| 03.01–03 / Kornia, imageproc | Kornia 0.2.0 crates depend on Rayon; imageproc 0.27.0 has its own geometry/parallel dependency path. | Keep one image ownership contract, Kornia shared kernels, add imageproc only for missing functionality. Measure/control thread pools, don't assume disabling one feature removes Rayon. [Kornia](https://github.com/kornia/kornia-rs), [imageproc manifest](https://docs.rs/crate/imageproc/0.27.0/source/Cargo.toml) |
| 04.01 / Tapirscan | 1.7.0 observed; MIT/Apache, MSRV 1.91, optional image ^0.25.10. Effort and image feature selection require testing. | Primary trial; explicit format switches, verify tag source/test match. [registry](https://crates.io/crates/tapirscan) |
| 04.02 / Barry | 1.1.0, MIT with third-party notices; wasm-bindgen =0.2.130 nonoptional, optional JNI jni-sys =0.3.1 and rayon =1.11 branch. | Test minimal features, avoid competing JNI exports, inspect runtime footprint and actual lock resolution. Preserve notices. [manifest](https://docs.rs/crate/barry/1.1.0/source/Cargo.toml) |
| 04.03 / ZXing-C++ | Native 3.2.2; Rust wrapper 0.5.6 explicitly observed, 0.5.5 yanked. Bundled native CMake build and optional image integration. | Separate native profile/reference, or qualified production fallback. Inspect exact wrapper build controls, ARM64 link, Android page alignment, native notices. [wrapper](https://crates.io/crates/zxing-cpp) |
| 04.04 / rxing | 0.9.4 pins optional image =0.25.8; Tapirscan image feature requests ^0.25.10. Also older optional imageproc branch. | Potential Cargo resolution conflict if both image features enabled. Prefer luma adapters or separate profiles; resolve exact graphs before recommending coexistence. [manifest](https://docs.rs/crate/rxing/0.9.4/source/Cargo.toml) |
| 04.05 / AnyDCode | 0.3.1, format/feature-specific implementation. | Target structural/temporal recovery; enable only demonstrated reader paths. [registry](https://crates.io/crates/anyd) |
| 04.08–10 / Data Matrix specialists | ECC200 only established; DPMRead optional ML and host components. | Gate specialized recovery; avoid duplicating a full scanner. No legacy codec claim. [datamatrix](https://crates.io/crates/datamatrix), [DPMRead](https://github.com/aharjajarvi/dpmread) |
| 05.01, 06.01–03 / RustO!/RTen | RustO! 0.4.1 has mandatory rusto-core and rusto-nn; core manifest includes rusto-nn. rusto-rten 0.4.1 requires RTen ^0.27, rten-tensor ^0.27. | **Change initial OCR choice:** qualify RustO! with rusto-nn first, avoiding optional RTen adapter by default. Investigate feature surgery/upstream patch only if another backend wins. Do not call RTen 0.28 a drop-in single-runtime replacement. [RustO!](https://crates.io/crates/rusto-rs), [core manifest](https://docs.rs/crate/rusto-core/0.4.1/source/Cargo.toml), [adapter manifest](https://docs.rs/crate/rusto-rten/0.4.1/source/Cargo.toml) |
| 05.02 / Ocrs | Ocrs 0.14.0 depends on RTen 0.28, differs from rusto-rten's 0.27 branch. Weight rights separate from library code. | Compare Ocrs/RTen as isolated alternative OCR profile. Do not ship both OCR stacks without explicit reason. [manifest](https://docs.rs/crate/ocrs/0.14.0/source/Cargo.toml), [models](https://github.com/robertknight/ocrs) |
| 05.03, 06.06 / OAR-OCR | OAR-OCR 0.11.2 requires ort =2.0.0-rc.15; native runtime and model delivery need review. RC not stable. | Advanced profile only; pin native assets and prevent automatic downloads. [manifest](https://docs.rs/crate/oar-ocr/0.11.2/source/Cargo.toml) |
| 07 / model artifacts | PP-OCRv6 variants and dictionary sizes/claims are not actual model hashes, licences or demonstrated supported languages. Indra restricted, exclude. | Select local model pair/dictionary; record source licence, derivative/weight licence, artifact size and hash, input/normalization ops, quantization and model accuracy. Benchmark Tiny FP32 against INT8/Small only if compatible. |
| 09.01 / PDF Oxide | 0.3.78 registry observation; optional OCR uses ort =2.0.0-rc.13 (different from OAR); mandatory office_oxide dependency observed. Default features not a guarantee of smallest graph. | Parser-only evaluation with explicitly audited features, no built-in OCR/ML/ORT/online timestamping unless needed. Test encrypted/unsupported PDF behavior. [manifest](https://docs.rs/crate/pdf_oxide/0.3.78/source/Cargo.toml) |
| 09.02 / Hayro | 0.10.0, MSRV 1.92, pic-scale and rendering/font dependencies. | Separate page raster fallback; quantify assets, memory, unsupported rendering. Reuse transitive scaler rather than bringing alternatives blindly. [manifest](https://docs.rs/crate/hayro/0.10.0/source/Cargo.toml) |
| 10.01 / GS1 Syntax Engine | Existing C bridge; parsing semantics distinct from optical decoding. | Keep as a narrow standards parser, verify dictionary version/NOTICE and native builds. [source](https://github.com/gs1/gs1-syntax-engine) |
| 10.02 / mrz | 0.9.1 optional zeroize >=1.8.1,<1.9; conflicts potentially with 1.9.2 direct requirement. | Resolve compatible secure erase policy, update upstream if necessary; do not claim erasure if feature disabled. [manifest](https://docs.rs/crate/mrz/0.9.1/source/Cargo.toml) |
| 10.03–04 / AAMVA, Aadhaar | 0.3.5 manifests both have unconditional rxing ^0.8 and image ^0.25.8; Aadhaar includes additional crypto/XML/ZIP and old sha2/base64 branches. | Identity-only profile; extract existing licensed parser-only code or request upstream scanner-optional feature rather than ship extra optical engine. Keep required signature/trust validation. [AAMVA manifest](https://docs.rs/crate/aamva/0.3.5/source/Cargo.toml), [Aadhaar manifest](https://docs.rs/crate/aadhaar-offline-kyc/0.3.5/source/Cargo.toml) |
| 11.02 / serde_json | 1.0.157 retained. Earlier versions implicated by researched 2026 advisories. | Require resolved patched release, size/depth limits and current advisory scan. [RustSec 0649](https://rustsec.org/advisories/RUSTSEC-2026-0649.html), [0650](https://rustsec.org/advisories/RUSTSEC-2026-0650.html), [0659](https://rustsec.org/advisories/RUSTSEC-2026-0659.html) |
| 12 / concurrency | Crossbeam and std suffice; dependencies themselves may create parallel pools. | One budgeted scheduler; measure nested pools, avoid default Tokio/flume/parking_lot duplicates. |
| 13.01–03 / crypto | ed25519-dalek 3.0.0, curve25519-dalek 5.1.0, sha2 0.11.3 observed; exact transitive graph unknown. | Patched versions, strict verification, no client signing key; scan both host and mobile graphs. [curve registry](https://crates.io/crates/curve25519-dalek) |
| 14.07–08 / JNI and UniFFI | jni 0.22.4 uses jni-sys ^0.4.1; Barry optional JNI pins 0.3.1. UniFFI 0.33.0 MPL-2.0; RustO! may bring older binding generation. | One public bridge, avoid engine JNI features. C ABI + small Kotlin/Swift wrappers as default; UniFFI only if measured savings justify bindings and licence obligations. [jni](https://crates.io/crates/jni), [UniFFI](https://crates.io/crates/uniffi) |
| 19 / platform | Earlier list desktop-first. | Promote Android/iOS ARM64 to primary targets. Desktop only development/benchmark unless a separate business decision. |

These are actual dependency edges/observations where cited, not evidence that a Cargo resolver was run. Some incompatible requirements can be fixed by feature selection or small upstream patches. Some may coexist as distinct versions and increase footprint. In particular, ORT, JNI and native-library linking require an actual resolver and link test, not just a semver comparison.

## 34.1 New candidates, narrowly scoped

| Proposed ID | Candidate | Observed release / licence | Decision |
|---|---|---|---|
| 12.07 | petgraph | 0.8.3; MIT/Apache-2.0 | Add for router graph validation. |
| 03.13 | projective-grid | 0.15.0; MIT/Apache-2.0 | Add targeted grid inference trial. |
| 12.08 | mot-rs | 0.6.6; MIT | Optional only if tracking/assignment complexity warrants it. |
| 04.13 | zxing-cpp Rust wrapper | 0.5.6; Apache-2.0 | Track separately from native 3.2.2 library; qualified fallback/reference. |
| 05.11 | rusto-core | 0.4.1; verify exact manifest licence | Required transitive traceability for RustO!, not an additional independent OCR provider. |
| 07.20 | WeChat QR detector/SR | Artifact snapshot; Apache-2.0 with applicable notices | Optional verified QR recovery model pack; no general deblurring claim. |
| 07.21 | DPMRead detector/module classifier | Per artifact; rights/hash gate | Optional ECC200 specialist; existing DPMRead entry retained. |
| 07.22 | qr-deblur | 1.2.0 observed; author MIT code/model, CC BY 4.0 benchmark | Host research only. Verify individual asset terms. |
| 16.12 | CodeGlyphX | Exact commit/release NV; Apache-2.0 root | Host fixture/reference, never a mobile C# dependency. |
| 13.09 | pasetors | 0.8.1; MIT | Optional alternative token format, not alongside chosen verifier by default. |
| 13.10 | keyring | 4.2.0 observed; verify exact feature/licence | Optional secure-storage adapter, native platform bridge preferred. |
| 19.15 | CameraX (AndroidX) | Pin current compatible release after SDK matrix; Apache-2.0 | Android acquisition, exposure/torch/focus/zoom, lifecycle. |
| 19.16 | AVFoundation | OS SDK, proprietary platform API, not OSS | iOS capture and camera controls. |
| 19.17 | Android Keystore / iOS Keychain | OS APIs; no crate required | Store activation state with platform protection. |

New IDs are proposed additions, not original catalogue IDs or invented ratings. The added software and assets are not all selected for shipment. No new neural checkpoint may ship without evidence of commercial rights and a reproducible artifact.

# 35. Revised Android/iOS architecture and proposed bill of materials

**One shared implementation, multiple feature profiles, not one oversized default distribution.** ARM64 Android (`aarch64-linux-android`) and iOS (`aarch64-apple-ios`) primary. Simulator/testing targets are separate. No desktop runtime dependency. Keep Android acquisition in CameraX, iOS acquisition in AVFoundation. Consume luminance plane with checked dimensions, stride, crop and lifetime; convert chroma only when a workflow truly needs color. Do not require an owned RGB conversion each frame. C ABI calls borrow synchronously or retain a validated owner until processing finishes. Copy when asynchronous ownership cannot be guaranteed. Normalize all geometry to a defined source coordinate space.

```mermaid
flowchart TD
    A[CameraX / AVFoundation / file] --> B[Validated frame and ROI views]
    B --> C[REA typed router and bounded scheduler]
    C --> D[Tapirscan primary trial]
    D --> E[Validated candidate results]
    D --> F[Unresolved ROIs and optional grid fit]
    F --> G[Selected complementary decoder]
    G --> H[Format-specific recovery if needed]
    G --> E
    H --> E
    C --> I[Optional RustO OCR / document / PDF]
    I --> E
    E --> J[Raw bytes and semantic parsers]
    J --> K[Temporal verification and event policy]
    K --> L[Owned results via C ABI]
    M[Signed entitlement and artifact verifier] --> C
```

| Profile | Proposed runtime composition | Do not include by default |
|---|---|---|
| Scan core | Rust/std, validated luma, Tapirscan primary trial, selected Kornia kernels, serde/serde_json/thiserror/tracing, crossbeam-channel, petgraph, ed25519-dalek/sha2, C ABI; camera OS adapters | OCR runtimes, PDF stacks, all barcode alternatives, GPU frameworks, network client |
| Scan recovery | One justified complement (Barry or ZXing-C++), optional AnyD structural path, projective-grid/nalgebra when grid workflow selected, DPMRead component and/or WeChat QR only if measurable | Desktop DPM GUI, unconditional full-frame fallback, universal model claims |
| Document and OCR | RustO! + mandatory rusto-core/rusto-nn, chosen local model/dictionary, doc-quad, shared geometry; PDF Oxide parser + Hayro raster only for PDF profile, tiff iterator | Ocrs and RTen 0.28 simultaneously with default RustO adapter, PDF Oxide built-in OCR/ORT, OAR by default |
| Identity | GS1 Syntax Engine, MRZ, parser-only AAMVA/Aadhaar where possible, authorized SA plugin only once gated | Unnecessary duplicate rxing optical scanner, unverified keys/assets, online identity service |
| Advanced optional | One independently qualified runtime/model path for layout/table/OCR escalation or accelerated devices | Mandatory OAR/ORT RC or multiple inference providers just for flexibility |

Do not claim a fixed exact dependency count or installed MB until feature resolution, native link and model packaging. Prefer direct use of an already selected transitive capability where stable public API warrants it; avoid relying on accidental transitive APIs. Before adding an engine, show distinct contribution and footprint. If ZXing-C++ wins the representative mobile trial, use it as primary rather than being bound to the prior qualitative rank. Barry may win particular supplied-region tasks; that does not make it automatically the primary scanner.

## 35.1 Mobile distribution requirements

Android: AAR with a single public JNI bridge and selected native `.so` libraries; test ARM64, camera lifecycle and memory limits. Follow [Android 16 KB page-size guidance](https://developer.android.com/guide/practices/page-sizes); current research surfaced a further dated release-policy transition, but confirm the applicable Play requirements for the actual target API and distribution date. NDK r28+ is an appropriate starting point for default flexible page-size alignment. Verify all native dependencies, ELF segments and package ZIP alignment; test an actual 16 KB environment, not just the app's own `.so`. iOS: XCFramework/static C ABI + small Swift adapter, proper device/simulator slices, privacy manifest and platform packaging checks as applicable. Test camera buffer locking and retention across callbacks. Avoid claiming simulator builds equal device qualification. App offline tests must cover initial installation with local provisioned assets, runtime, expiry policy and failed activation. Host-only signing/build tooling stays off-device.

## 35.2 Minimal original engineering inventory

| Component | Why unavoidable | Scope |
|---|---|---|
| Image/ROI and result contracts | Different upstream data ownership and geometry | Checked view, transform and metadata adapters |
| Capture router | No candidate directly provides REA workflow semantics | Typed dispatch and bounded state around petgraph/channels |
| Recovery selection | Engines expose different format/region/effort options | Small provider adapters and failure/budget policy |
| Patch Code | Encoder exists; no qualified optical reader found | Narrow scanline classifier using shared kernels |
| Temporal confirmation | Generic trackers do not validate decoded data | Short state machine and event policy |
| Grid integration | Lattice inference expects detected features | Point/axis adapter and missing ROI retries |
| Entitlement verification | Crypto does not encode commercial feature policy | Signed schema, platform storage, issuer operations |
| Mobile bridges | Camera lifecycle and memory ownership are platform-specific | Small Kotlin/Swift wrappers; one ABI |
| Legacy Data Matrix (if demanded) | No verified reusable historical codec | Distinct codec workstream, not assumed small |
| SA semantic payload (if demanded) | Authorization and versioned payload handling | Contract/provider adapter; no unauthorized extraction |

# 36. Qualification sequence and competitive gates

1. **Source freeze:** resolve exact published releases, toolchain, per-profile features, all direct/transitive/native/model licences, artifact hashes. Generate lockfiles per workspace/profile and inspect duplicate branches, enabled features and native link directives. Check RustSec, OSV and SBOM; cargo-deny, cargo-vet, cargo-audit, cargo-cyclonedx and binary inventory are host evidence, not guarantees. No restricted model or unlicensed dataset.
2. **Mobile foundation:** validate CameraX/AVFoundation strided image adapters, ROI geometry, bounded queues, byte/result lifetimes, cancellation, 16 KB Android and physical iOS. Build/install every selected profile. Test no network. No actual build or runtime test was performed for this report.
3. **Broad barcode shootout:** Tapirscan, Barry and ZXing-C++ on identical frames with matched format sets; choose primary and at most the justified complements. Prioritize postal and Composite real fixtures, wrong-byte rejection, rotations and small modules. Add projective-grid, temporal policy and Patch Code. Measure stage contributions via ablation.
4. **Recovery:** DPMRead code extraction and QR model conversion/rights checks; compare against sharp-frame selection and conventional recovery. Do not invest in neural training until incremental improvement is required and evidence shows an appropriate model gap.
5. **OCR and documents:** RustO/rusto-nn vs isolated Ocrs/RTen profile; qualify language/field accuracy, artifact hashes, PDF native extraction and visual fallback. Identity parsing independently tested; SA gated by authorization. Add advanced layout only if requested and qualified.
6. **Commercial release:** strict signed-entitlement policy, key management, audit of offline behavior, tested build artifacts with provenance and SBOM, physical-device soak, fuzz/adversarial input handling. Any unsupported format is explicitly documented.

Compare the same *mobile* Dynamsoft edition and feature configuration on the same devices, not the older C++ baseline as if it were an Android or iOS benchmark. Preserve the original §30 targets (standard exact-byte recall non-inferiority margin 0.5 percentage points; fast-path p95 at least 20% lower; hard-case recall +5 points or explicit no-claim; matched equivalent PDF/footprint targets). Add live-frame time-to-confirmation, energy per valid result, sustained thermal behavior and cold-start time. Compare wrong reads separately from missed reads; report confidence intervals, paired outcomes and rare-format underpowering. These are proposed preregistered targets, not outcomes or guarantees. Test real printed mail, direct part marks and other rights-cleared physical captures, not only synthetic round-trips. Use current competitor licensing terms, and report feature differences rather than calling unsupported features slower.

# 37. Evidence methodology and residual blockers

**Research performed:** Exa agent completed 60 searches with an iteration-limit stop; additional direct Exa source/registry fetches and public internet research were used. Context7 resolved and queried three libraries: petgraph, ed25519-dalek, ZXing-C++. Its source excerpts support graph validation, strict signatures and raw-byte/stride-aware barcode APIs. Other candidates were investigated through upstream source, releases, manifests and documentation; Context7 was not independently used for all 271 rows. The exact attached addendum was recovered via file service and read directly. The full catalogue screen below preserves its IDs, ranks, versions and previous dispositions; it is not a line-by-line code review of 271 projects.

**Hard remaining gates:** legacy ECC000–140 if mandatory; authorized SA semantic decode and processing rights; full trained linear/PDF417/matrix deblur parity if expressly required; exact release/source matching, compiled mobile feature graph and redistribution rights, physical-device benchmarks, offline entitlement security audit. Patch Code reader and first-party integration code are designs, not completed deliverables. Postal implementation evidence substantially improves the original gap assessment but not all carrier variants have been qualified. No dependency or model is certified safe or faster than Dynamsoft based solely on this research. No source licences were treated as blanket rights for model weights, data or protected materials. The selection of RustO/rusto-nn as initial OCR path, mobile-first profiles, selected new candidate IDs, bounded scheduling policy and optional commercial specialist route are engineering decisions proposed here for verification. 

# 38. Complete catalogue disposition audit (271 original rows)

Original source order, IDs, version strings and qualitative ratings retained. **CORE** = mobile base qualification; **PROFILE** = only feature-specific qualification; **ALT** = mutually competing candidate/reference to evaluate; **REUSE** = shared/transitive/platform contract, no redundant independent runtime; **HOST** = development/benchmark/tool/standard/dataset only; **HOLD** = unresolved, defer until evidence or need; **OUT** = exclude from default mobile shipment. The classifications describe proposed deployment roles, not passed tests. Original rank/rating is not changed. Directed source checks are in §33–34; all other rows are architecture screening only.

**Disposition totals:** CORE: 19; PROFILE: 28; ALT: 37; REUSE: 10; HOST: 98; HOLD: 45; OUT: 34. Total 271.

## 38.1 Catalogue category 01

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 01.01 | Rust (Edition 2024) [B] | Edition 2024; compiler NV | 10/10 | S: primary language | CORE | Primary mobile qualification; feature and device gates. |
| 01.02 | rustc [B] | NV | 10/10 | C: pin stable compiler; check maximum MSRV | CORE | Pin actual stable toolchain meeting Barry 1.99.1 and every selected MSRV. |
| 01.03 | Rust std [B] | Matches rustc | 10/10 | C: allocation, ownership and synchronization | REUSE | Use existing shared/transitive capability or contract; avoid duplicate provider. |
| 01.04 | C++ [N] | C++23 standard; compiler dependent | 7/10 | Q: isolated native bridges | PROFILE | Feature-specific trial; include only if required and qualified. |
| 01.05 | C [N] | C23 standard; compiler dependent | 7/10 | C: stable C ABI and GS1 bridge | CORE | Primary mobile qualification; feature and device gates. |
| 01.06 | Zig [N] | NV | 5/10 | Q: cross-toolchain alternative | HOLD | Defer pending evidence, workload need or rights. |

## 38.2 Catalogue category 02

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 02.01 | image [B] | 0.25.10 | 10/10 | S: canonical general codec entry point | CORE | Minimal codec features; check limits and image version constraints. |
| 02.02 | tiff [B] | 0.11.3 | 9.5/10 | C: bounded TIFF page iterator | PROFILE | Feature-specific trial; include only if required and qualified. |
| 02.03 | zune-jpeg [B] | 0.5.15 | 9/10 | C: JPEG specialist; reuse existing transitive route | REUSE | Reuse transitive JPEG path before direct specialist. |
| 02.04 | png [N] | 0.18.1 | 8.5/10 | A: direct PNG only if a missing control warrants it | ALT | Compare against selected route; no default duplicate shipment. |
| 02.05 | zune-image [B] | 0.5.0 | 8.5/10 | A: alternate codec framework | ALT | Compare against selected route; no default duplicate shipment. |
| 02.06 | image-webp [N] | 0.2.4 | 8/10 | Q: WebP profile | PROFILE | Feature-specific trial; include only if required and qualified. |
| 02.07 | libjpeg-turbo [N] | NV | 8/10 | A: native JPEG comparison/fallback | ALT | Compare against selected route; no default duplicate shipment. |
| 02.08 | jxl-oxide [N] | 0.12.6 | 7.5/10 | Q: JPEG XL decode extension | HOLD | Defer pending evidence, workload need or rights. |
| 02.09 | jpegxl-rs [N] | 0.17.0+libjxl-0.13.0 | 7/10 | Q: JPEG XL native extension | HOLD | Defer pending evidence, workload need or rights. |
| 02.10 | rimage [N] | 0.14.0 | 6.5/10 | T: offline conversion tooling | HOST | Development/reference only. |
| 02.11 | libheif [N] | NV | 6.5/10 | Q: HEIC profile; patent/license review | HOLD | Defer pending evidence, workload need or rights. |

## 38.3 Catalogue category 03

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 03.01 | kornia-image [B] | 0.2.0 | 10/10 | S: typed vision adapter, avoid duplicate canonical ownership | CORE | Adapter, not duplicate canonical ownership. |
| 03.02 | kornia-imgproc [B] | 0.2.0 | 10/10 | S: shared kernels and transforms | CORE | Shared kernels; account for mandatory Rayon. |
| 03.03 | imageproc [B] | 0.27.0 | 9/10 | C: adaptive threshold and connected-components gaps | PROFILE | Only missing adaptive threshold/connected components or Patch Code kernels. |
| 03.04 | yuvutils-rs [B] | 0.8.3 | 9/10 | C: camera YUV conversion if needed | PROFILE | Feature-specific trial; include only if required and qualified. |
| 03.05 | pic-scale [B] | 0.7.16 | 8.8/10 | A: scaling shootout | ALT | Compare against selected route; no default duplicate shipment. |
| 03.06 | fast_image_resize [B] | 6.2.0 | 8.8/10 | A: scaling shootout | ALT | Compare against selected route; no default duplicate shipment. |
| 03.07 | libblur [B] | 0.24.3 | 8.5/10 | Q: blur hot-kernel specialist, not inverse deblur | HOLD | Defer pending evidence, workload need or rights. |
| 03.08 | nalgebra [N] | 0.35.0 | 8/10 | C: homography/geometry solver if necessary | PROFILE | Reuse for projective-grid and geometry; verify version convergence. |
| 03.09 | libyuv [N] | NV | 8/10 | A: native YUV fallback | ALT | Compare against selected route; no default duplicate shipment. |
| 03.10 | wide [N] | 1.7.1 | 7.5/10 | Q: isolated SIMD kernels | HOLD | Defer pending evidence, workload need or rights. |
| 03.11 | OpenCV / opencv-rust [P] | Binding 0.102.0; OpenCV NV | 7.5/10 | X: native CV reference/optional exception | ALT | Compare against selected route; no default duplicate shipment. |
| 03.12 | vision-rs [N] | 0.1.3 | 4.5/10 | X: limited-target detection research | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |

## 38.4 Catalogue category 04

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 04.01 | Tapirscan [B] | 1.7.0 (Dec 8) | 9.5/10 | S: primary scanner trial, inspect unread regions | CORE | First broad trial; explicit postal/Composite flags; validate exact release. |
| 04.02 | Barry [B] | 1.1.0 (Dec 8) | 9.3/10 | C: complementary scanner trial; yanked prior release/MSRV gate | ALT | Supplied-region complement or alternate winner; MSRV and notice gate. |
| 04.03 | ZXing-C++ [B] | 3.2.2 (Exa release observation) | 9/10 | A: established native fallback/reference | ALT | Independent comparator or qualified fallback; wrapper 0.5.6 tracked separately. |
| 04.04 | rxing [N] | 0.9.4 | 8.8/10 | A: Rust broad fallback against ZXing-C++ | ALT | Avoid optional image pin conflict and parser-driven extra scanner. |
| 04.05 | AnyDCode (anyd) [B] | 0.3.1 | 8.7/10 | C: structural/curved recovery, feature-select | PROFILE | Structural/curved recovery and temporal hints only when justified. |
| 04.06 | qrcode-ai-rxing [N] | 0.10.0 | 7.8/10 | Q: rxing fork comparison; name is not evidence of a neural decoder | HOLD | Defer pending evidence, workload need or rights. |
| 04.07 | rqrr [N] | 0.11.0 | 7.8/10 | Q: QR specialist if corpus gain | HOLD | Defer pending evidence, workload need or rights. |
| 04.08 | datamatrix-rs (datamatrix) [B] | 0.3.3 | 7.7/10 | C: sampled ECC200 matrix codec | PROFILE | ECC200 codec, not legacy. |
| 04.09 | quircs [N] | 0.10.3 | 7.3/10 | Q: QR specialist alternate | HOLD | Defer pending evidence, workload need or rights. |
| 04.10 | DPMRead [B] | NV | 7/10 | Q: DPM specialist with optional ML path; qualify model rights, footprint and release features | PROFILE | Extract bounded ECC200 recovery; no GUI; optional weight rights. |
| 04.11 | ZBar [N] | 0.23.95 (observed) | 6.3/10 | X: LGPL/native alternative only after legal review | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 04.12 | bardecoder [N] | 0.5.0 | 5.5/10 | X: low priority fallback | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |

## 38.5 Catalogue category 05

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 05.01 | RustO! (rusto-rs) [B] | 0.4.1 | 9.5/10 | S: first OCR trial; explicit PP model and backend | PROFILE | Use rusto-nn initial path, no optional RTen by default. |
| 05.02 | Ocrs [B] | 0.14.0 | 9/10 | C: alternate text/character geometry | ALT | Separate OCR/RTen 0.28 trial; weight rights. |
| 05.03 | OAR-OCR [B] | 0.11.2 | 8.8/10 | Q: advanced document OCR profile | PROFILE | Advanced profile, ORT rc.15 conflict/asset gate. |
| 05.04 | PaddleOCR [B] | 3.8.0 reported; verify official release | 8.7/10 | T: training/export/reference, not default Python runtime | HOST | Development/reference only. |
| 05.05 | ocr-rs [N] | 2.4.1 | 8/10 | A: alternate MNN pipeline | ALT | Compare against selected route; no default duplicate shipment. |
| 05.06 | RapidOCR [N] | NV | 7.8/10 | A: reference alternative; native packaging qualification | ALT | Compare against selected route; no default duplicate shipment. |
| 05.07 | Tesseract [N] | NV | 7.6/10 | A: classical OCR fallback | ALT | Compare against selected route; no default duplicate shipment. |
| 05.08 | tesseract-rs [N] | 0.6.1 | 7.4/10 | Q: native Tesseract wrapper trial | HOLD | Defer pending evidence, workload need or rights. |
| 05.09 | leptess [N] | 0.14.0 | 6.8/10 | Q: alternate native Tesseract wrapper | HOLD | Defer pending evidence, workload need or rights. |
| 05.10 | EasyOCR [N] | NV | 5.5/10 | X: Python-heavy reference | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |

## 38.6 Catalogue category 06

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 06.01 | RTen [B] | 0.28.0 | 9.7/10 | S: CPU inference trial | ALT | RTen 0.28 separate Ocrs profile, not RustO adapter 0.27. |
| 06.02 | rusto-rten [N] | 0.4.1 | 9.5/10 | C: RustO RTen adapter, not second runtime | ALT | RustO adapter requires 0.27; mandatory rusto-nn remains. |
| 06.03 | rusto-nn [B] | 0.4.1 | 9/10 | A: RustO native default alternative | PROFILE | Promoted initial RustO backend; mandatory transitive dependency. |
| 06.04 | ONNX Runtime [B] | 1.32.0 | 8.9/10 | A: native inference/compatibility trial | ALT | Compare against selected route; no default duplicate shipment. |
| 06.05 | Tract [P] | 0.23.11 | 8.8/10 | A: alternative pure-Rust model runtime | ALT | Compare against selected route; no default duplicate shipment. |
| 06.06 | ort [B] | Stable NV; 2.0.0-rc.15 observed | 8.7/10 | C: ORT Rust wrapper, not a separate runtime; RC gate | PROFILE | Pin exact ORT RC only in advanced profile; no implicit download. |
| 06.07 | MNN [N] | NV | 8.2/10 | A: mobile/edge alternative | ALT | Compare against selected route; no default duplicate shipment. |
| 06.08 | Candle [P] | 0.11.1 | 8/10 | Q: tensor/model research | HOLD | Defer pending evidence, workload need or rights. |
| 06.09 | LiteRT (TensorFlow Lite) [N] | NV | 8/10 | Q: mobile alternative | HOLD | Defer pending evidence, workload need or rights. |
| 06.10 | ncnn [N] | NV | 7.9/10 | Q: mobile alternative | HOLD | Defer pending evidence, workload need or rights. |
| 06.11 | Burn [P] | 0.22.1 | 7.8/10 | Q: alternate ML framework | HOLD | Defer pending evidence, workload need or rights. |
| 06.12 | OpenVINO [N] | NV | 7.3/10 | Q: Intel/platform accelerator profile | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 06.13 | tch-rs [N] | NV | 6/10 | X: libtorch footprint | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 06.14 | mistral.rs [N] | NV | 4.5/10 | X: transformer/LLM focus | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |

## 38.7 Catalogue category 07

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 07.01 | PP-OCRv6 Tiny FP32 [B] | PP-OCRv6; artifact hash NV | 9.7/10 | S: initial OCR artifact | PROFILE | Local hashed FP32 baseline; model/dictionary rights and languages. |
| 07.02 | PP-OCRv6 Tiny INT8 [B] | PP-OCRv6; artifact hash NV | 9.3/10 | A: quantized OCR variant | ALT | Quantization only after compatible runtime/accuracy check. |
| 07.03 | PP-OCRv6 Tiny FP16 [B] | PP-OCRv6; artifact hash NV | 9/10 | A: precision alternative | ALT | Compare against selected route; no default duplicate shipment. |
| 07.04 | PP-OCRv6 Small FP32 [B] | PP-OCRv6; artifact hash NV | 8.9/10 | A: accuracy escalation variant | ALT | Compare against selected route; no default duplicate shipment. |
| 07.05 | PP-OCRv5 mobile [N] | PP-OCRv5; artifact hash NV | 8.5/10 | A: earlier mobile reference | ALT | Compare against selected route; no default duplicate shipment. |
| 07.06 | OCR dictionaries/language packs [B] | Per artifact | 8.5/10 | C: explicit language/charset assets | PROFILE | Feature-specific trial; include only if required and qualified. |
| 07.07 | UVDoc [B] | NV; artifact hash required | 8.5/10 | Q: nonplanar dewarp artifact | HOLD | Defer pending evidence, workload need or rights. |
| 07.08 | Ocrs model weights [B] | Per artifact | 8.4/10 | C: alternate OCR model assets | ALT | Separate OCR profile; model licence independent of code. |
| 07.09 | PP-LCNet document/textline orientation [N] | PP-LCNet family; artifact hash NV | 8.3/10 | C: orientation classification artifact | PROFILE | Feature-specific trial; include only if required and qualified. |
| 07.10 | DocAligner [B] | NV; artifact hash required | 8.2/10 | A: learned quadrilateral model | ALT | Compare against selected route; no default duplicate shipment. |
| 07.11 | YuNet ONNX [B] | Model snapshot; hash NV | 8.2/10 | Q: portrait localizer, not biometric verification | HOLD | Defer pending evidence, workload need or rights. |
| 07.12 | SLANet [B] | Model family; hash NV | 8/10 | Q: table structure model | HOLD | Defer pending evidence, workload need or rights. |
| 07.13 | SLANeXt [B] | Model family; hash NV | 8/10 | Q: table structure alternative | HOLD | Defer pending evidence, workload need or rights. |
| 07.14 | OAR-OCR layout weights [B] | Per artifact | 8/10 | Q: layout profile model | HOLD | Defer pending evidence, workload need or rights. |
| 07.15 | OAR-OCR table/cell weights [B] | Per artifact | 8/10 | Q: table/cell profile model | HOLD | Defer pending evidence, workload need or rights. |
| 07.16 | PicoDet [N] | Model family; hash NV | 7.8/10 | Q: region detector research, not trained barcode model | HOST | Development/reference only. |
| 07.17 | DBNet / CRNN [N] | Research families; per artifact | 7.7/10 | Q: text detection/recognition architecture research | HOST | Development/reference only. |
| 07.18 | Table Transformer [N] | Per checkpoint | 7/10 | Q: table structure alternative | HOLD | Defer pending evidence, workload need or rights. |
| 07.19 | OCR-B specialist [B] | No selected artifact | 6.5/10 | Q: missing specialist checkpoint/training work | HOLD | No qualified OCR-B specialist checkpoint. |

## 38.8 Catalogue category 08

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 08.01 | doc-quad [B] | 0.1.1 | 9/10 | S: classical document quad detector trial | PROFILE | Feature-specific trial; include only if required and qualified. |
| 08.02 | Kornia (shared) [B] | 0.2.0 crates | 9/10 | C: rectification and enhancement | REUSE | Same Kornia dependency as category 3. |
| 08.03 | DocAligner (shared) [B] | NV | 8.5/10 | A: learned corner detector | ALT | Compare against selected route; no default duplicate shipment. |
| 08.04 | OAR-OCR [B] | 0.11.2 | 8.5/10 | Q: advanced layout/reading-order extension | REUSE | Same OAR entry, advanced profile. |
| 08.05 | UVDoc (shared) [B] | NV | 8.4/10 | Q: nonplanar correction | HOLD | Defer pending evidence, workload need or rights. |
| 08.06 | OpenCV document pipeline [N] | OpenCV NV | 7.5/10 | A: native reference pipeline | ALT | Compare against selected route; no default duplicate shipment. |
| 08.07 | DocTr [N] | NV | 7/10 | Q: learned rectification research | HOLD | Defer pending evidence, workload need or rights. |
| 08.08 | Docling [N] | NV | 6.8/10 | X: separate heavy document profile/reference | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |

## 38.9 Catalogue category 09

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 09.01 | PDF Oxide (pdf_oxide) [B] | 0.3.78 | 9.4/10 | S: native PDF content extraction | PROFILE | Parser-only trial; optional ORT rc.13 conflict with OAR rc.15. |
| 09.02 | Hayro [B] | 0.10.0 (Dec 7) | 9.3/10 | C: visual render fallback | PROFILE | Visual fallback only; pic-scale/fonts and assets in footprint. |
| 09.03 | tiff (shared) [B] | 0.11.3 | 9/10 | C: multipage TIFF path | REUSE | Same TIFF dependency as category 2. |
| 09.04 | pdfium-render [N] | 0.9.7 | 8.5/10 | A: native PDFium binding fallback | ALT | Compare against selected route; no default duplicate shipment. |
| 09.05 | lopdf [N] | 0.48.0 | 8/10 | A: object-level parsing/editing alternative | ALT | Compare against selected route; no default duplicate shipment. |
| 09.06 | pdf-extract [N] | 0.12.1 | 7.5/10 | A: text extraction reference | ALT | Compare against selected route; no default duplicate shipment. |
| 09.07 | PDFium [N] | Commit-based; NV | 7.5/10 | A: native renderer/parser reference | ALT | Compare against selected route; no default duplicate shipment. |
| 09.08 | MuPDF [N] | NV | 6.5/10 | X: licence-sensitive native fallback | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |

## 38.10 Catalogue category 10

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 10.01 | GS1 Barcode Syntax Engine [B] | 1.4.1 | 9.8/10 | S: GS1 semantics native bridge; dictionary updates | PROFILE | Narrow C parser; current dictionary and notices. |
| 10.02 | mrz [B] | 0.9.1 | 9/10 | S: MRZ parser and check digits | PROFILE | Optional zeroize range below 1.9; resolve. |
| 10.03 | aamva [B] | 0.3.5 | 8.5/10 | S: AAMVA parser trial; avoid duplicate scanning | PROFILE | Mandatory rxing ^0.8; seek parser-only extraction/feature. |
| 10.04 | aadhaar-offline-kyc [B] | 0.3.5 | 8.5/10 | S: Aadhaar parser trial; trust roots and consent | PROFILE | Mandatory rxing ^0.8 and crypto/ZIP/XML; preserve trust checks. |
| 10.05 | quick-xml [N] | 0.42.0 | 8/10 | C: bounded XML processing | PROFILE | Feature-specific trial; include only if required and qualified. |
| 10.06 | nom [N] | 8.0.0 | 8/10 | C: parser combinator for missing formats | PROFILE | Feature-specific trial; include only if required and qualified. |
| 10.07 | mrz (cheminfo JS) [N] | NV | 6.5/10 | X: JS MRZ reference, not native dependency | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 10.08 | VIN parser (unselected) [B] | No selected release | 6/10 | Q: unselected implementation; custom/validated rules | HOLD | No selected verified rules/provider. |
| 10.09 | South African driver's licence codec (unselected) [B] | No selected release | 5/10 | Q: unselected implementation; authorized specs/key provenance | HOLD | Authorized parser and rights unresolved; raw PDF417 capture only. |

## 38.11 Catalogue category 11

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 11.01 | serde [B] | 1.0.230 | 10/10 | S: typed workflow/result serialization | CORE | Primary mobile qualification; feature and device gates. |
| 11.02 | serde_json [B] | 1.0.157 | 9.9/10 | C: JSON interchange | CORE | Keep patched 1.0.157 floor subject to current advisory check. |
| 11.03 | thiserror [B] | 2.0.21 | 9.7/10 | C: stable typed errors | CORE | Primary mobile qualification; feature and device gates. |
| 11.04 | tracing [B] | 0.1.44 | 9.5/10 | C: redacted diagnostic spans | CORE | Primary mobile qualification; feature and device gates. |
| 11.05 | schemars [N] | 1.2.3 | 8.5/10 | Q: schema generation | HOST | Development/reference only. |
| 11.06 | base64 [N] | 0.23.1 | 8.5/10 | C: binary payload representation only where needed | PROFILE | Feature-specific trial; include only if required and qualified. |
| 11.07 | tracing-subscriber [N] | 0.3.23 | 8.3/10 | Q: host diagnostic subscriber | HOST | Development/reference only. |
| 11.08 | anyhow [N] | 1.0.105 | 8/10 | T: application/CLI errors, not public API | HOST | Development/reference only. |
| 11.09 | postcard [N] | 1.2 series observed; patch NV | 7.5/10 | Q: optional versioned binary format | HOLD | Defer pending evidence, workload need or rights. |
| 11.10 | bytes [N] | 1.12.2 (observed) | 7.5/10 | Q: buffer sharing if measured | HOLD | Defer pending evidence, workload need or rights. |

## 38.12 Catalogue category 12

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 12.01 | Rust std (shared) [B] | Matches rustc | 10/10 | S: owned workers and synchronization | REUSE | Use existing shared/transitive capability or contract; avoid duplicate provider. |
| 12.02 | crossbeam-channel [B] | 0.5.17 | 9.8/10 | C: bounded pipeline queues | CORE | Bounded capture scheduler; add petgraph. |
| 12.03 | Rayon [B] | 1.12.0 | 9/10 | Q: measured CPU kernels; avoid nested pools | REUSE | Transitive for selected kernels; avoid nested pools. |
| 12.04 | parking_lot [N] | 0.13.0 | 8.5/10 | A: synchronization primitive alternative | ALT | Compare against selected route; no default duplicate shipment. |
| 12.05 | flume [N] | 0.12.0 | 8/10 | A: channel alternative | ALT | Compare against selected route; no default duplicate shipment. |
| 12.06 | Tokio [N] | 1.54.1 | 7.5/10 | Q: optional asynchronous host transport | HOLD | Defer pending evidence, workload need or rights. |

## 38.13 Catalogue category 13

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 13.01 | ed25519-dalek [B] | 3.0.0 | 9.8/10 | S: entitlement and manifest signatures | CORE | Strict public-key-only verification; verify curve security floor. |
| 13.02 | sha2 [B] | 0.11.3 | 9.8/10 | C: SHA-256 content integrity | CORE | Primary mobile qualification; feature and device gates. |
| 13.03 | zeroize [N] | 1.9.2 | 9/10 | C: secret erasure when secrets actually owned | PROFILE | Actual secret ownership and mrz feature constraints. |
| 13.04 | Host-provided transport [B] | N/A interface | 8.8/10 | S: host transport preferred for explicit activation | REUSE | Explicit activation/renewal transport only; none for offline recognition. |
| 13.05 | rustls [B] | 0.23.48 | 8.8/10 | A: native TLS transport if required | HOLD | Defer pending evidence, workload need or rights. |
| 13.06 | ring [N] | 0.17.14 | 8/10 | A: alternate crypto implementation | ALT | Compare against selected route; no default duplicate shipment. |
| 13.07 | jsonwebtoken [N] | 12.0.0 | 7.8/10 | Q: JWS adapter; strict algorithms and claims | ALT | Compare against selected route; no default duplicate shipment. |
| 13.08 | libsodium [N] | 1.0.22 | 7/10 | A: native crypto alternative | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |

## 38.14 Catalogue category 14

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 14.01 | C ABI [B] | N/A; REA ABI version TBD | 10/10 | S: stable native distribution contract | CORE | Primary mobile qualification; feature and device gates. |
| 14.02 | cbindgen [B] | 0.29.4 | 9.8/10 | C: generate public C headers | HOST | Generate C headers at build time. |
| 14.03 | C++ RAII [B] | C++ standard dependent | 9.5/10 | C: C++ RAII wrappers | PROFILE | Feature-specific trial; include only if required and qualified. |
| 14.04 | .NET Native Interop [B] | .NET target dependent; NV | 9/10 | C: .NET host wrapper | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 14.05 | .NET SafeHandle [B] | Framework bundled | 9/10 | C: safe native handle lifetime | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 14.06 | PyO3 [B] | 0.30.1 | 8.8/10 | Q: Python binding route | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 14.07 | JNI / jni [B] | jni crate 0.22.4 | 8.8/10 | Q: Java/Android bridge | CORE | One JNI boundary; avoid Barry JNI feature duplication. |
| 14.08 | UniFFI [B] | 0.33.0 | 8.7/10 | A: Swift/Kotlin binding route | ALT | Alternative bindings, MPL-2.0 and version review. |
| 14.09 | Dart FFI [B] | Dart SDK bundled | 8.5/10 | Q: Dart binding route | HOLD | Defer pending evidence, workload need or rights. |
| 14.10 | Flutter [B] | NV | 8.3/10 | Q: Flutter UI integration | HOLD | Defer pending evidence, workload need or rights. |
| 14.11 | bindgen [N] | 0.73.2 (Exa observed) | 8.3/10 | Q: generate inbound foreign bindings | HOST | Development/reference only. |
| 14.12 | flutter_rust_bridge [N] | NV | 8/10 | A: Flutter bridge alternative | HOLD | Defer pending evidence, workload need or rights. |
| 14.13 | maturin [N] | NV | 7.8/10 | T: Python wheel packaging | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |

## 38.15 Catalogue category 15

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 15.01 | Cargo [B] | Matches pinned toolchain | 10/10 | T: locked Rust builds | HOST | Build tool only. |
| 15.02 | rustup [B] | NV | 9.8/10 | T: reproducible toolchain | HOST | Build tool only. |
| 15.03 | rustc [B] | NV | 9.8/10 | T: target compiler | HOST | Build tool only. |
| 15.04 | rustfmt [B] | Toolchain component | 9.5/10 | T: formatting | HOST | Build tool only. |
| 15.05 | Clippy [B] | Toolchain component | 9.5/10 | T: lint gates | HOST | Build tool only. |
| 15.06 | MSVC [B] | VS toolset dependent; NV | 9/10 | T: Windows native build | OUT | Not required for primary mobile builds. |
| 15.07 | Native C compiler [B] | Compiler dependent | 9/10 | T: C shim build | HOST | Build tool only. |
| 15.08 | Native C++ compiler [B] | Compiler dependent | 9/10 | T: C++ wrapper/reference build | HOST | Build tool only. |
| 15.09 | cc [N] | 1.13.0 | 8.8/10 | T: build native shims | HOST | Build tool only. |
| 15.10 | CMake [N] | NV | 8.7/10 | T: C/C++ dependencies/examples | HOST | Build tool only. |
| 15.11 | cargo-ndk [N] | 4.1.2 | 8.5/10 | T: Android ABI builds | HOST | Build tool only. |
| 15.12 | cross [N] | 0.2.5 | 8/10 | T: desktop cross-target builds | OUT | Not required for primary mobile builds. |
| 15.13 | Meson [N] | NV | 7.5/10 | T: optional native build alternative | HOLD | Not required for primary mobile builds. |
| 15.14 | Bazel [N] | NV | 7/10 | T: optional monorepo build alternative | HOLD | Not required for primary mobile builds. |

## 38.16 Catalogue category 16

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 16.01 | cargo-nextest [B] | 0.9.152 | 9.8/10 | T: test runner | HOST | Host tests/fixtures; do not bundle in runtime. |
| 16.02 | proptest [B] | 1.12.0 | 9.7/10 | T: generative invariants | HOST | Host tests/fixtures; do not bundle in runtime. |
| 16.03 | cargo-fuzz [B] | 0.13.2 | 9.7/10 | T: malformed input fuzz | HOST | Host tests/fixtures; do not bundle in runtime. |
| 16.04 | Miri [B] | Nightly component | 9.3/10 | T: Rust unsafe/FFI boundary tests | HOST | Host tests/fixtures; do not bundle in runtime. |
| 16.05 | loom [B] | 0.7.3 | 9/10 | T: concurrency state tests | HOST | Host tests/fixtures; do not bundle in runtime. |
| 16.06 | Native sanitizers [B] | LLVM/compiler dependent | 9/10 | T: native memory/race tests | HOST | Host tests/fixtures; do not bundle in runtime. |
| 16.07 | cargo-llvm-cov [B] | 0.9.4 | 8.8/10 | T: coverage evidence | HOST | Host tests/fixtures; do not bundle in runtime. |
| 16.08 | Zint [B] | NV | 8.7/10 | T: independent barcode fixtures | HOST | Host tests/fixtures; do not bundle in runtime. |
| 16.09 | insta [N] | 1.49.0 | 8.5/10 | T: semantic/geometry snapshots | HOST | Host tests/fixtures; do not bundle in runtime. |
| 16.10 | Catch2 [N] | NV | 8/10 | T: native wrapper tests | HOST | Host tests/fixtures; do not bundle in runtime. |
| 16.11 | Valgrind [N] | NV | 7.5/10 | T: Linux native memory diagnostics | HOST | Host tests/fixtures; do not bundle in runtime. |

## 38.17 Catalogue category 17

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 17.01 | Criterion [B] | 0.8.2 | 9.7/10 | T: kernel latency benchmarking | HOST | Host or licensed comparative benchmark only. |
| 17.02 | End-to-end CLI harness [B] | Internal; TBD | 9.7/10 | T: full pipeline comparative harness | HOST | Host or licensed comparative benchmark only. |
| 17.03 | Dynamsoft Capture Vision C++ [B] | Blueprint inspected 3.6.5000.261029; latest NV | 9/10 | X: licensed competitive baseline only | HOST | Licensed benchmark only; use matched mobile edition for final comparison. |
| 17.04 | iai-callgrind [N] | NV | 8.8/10 | T: instruction count regression | HOST | Host or licensed comparative benchmark only. |
| 17.05 | Google Benchmark [N] | NV | 8.5/10 | T: native reference microbenchmarks | HOST | Host or licensed comparative benchmark only. |
| 17.06 | perf [N] | Kernel/tool version | 8.5/10 | T: Linux profiling | HOST | Host or licensed comparative benchmark only. |
| 17.07 | Instruments [N] | Xcode dependent | 8.5/10 | T: macOS profiling | HOST | Host or licensed comparative benchmark only. |
| 17.08 | OmniDocBench [B] | Dataset snapshot NV | 8/10 | T: document OCR benchmark corpus | HOST | Host or licensed comparative benchmark only. |

## 38.18 Catalogue category 18

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 18.01 | cargo-deny [B] | 0.22.3 | 9.8/10 | T: license/advisory policy | HOST | Host supply-chain evidence; not shipped. |
| 18.02 | cargo-vet [B] | 0.10.4 | 9.7/10 | T: dependency review | HOST | Host supply-chain evidence; not shipped. |
| 18.03 | cargo-auditable [B] | 0.7.8 | 9.3/10 | T: binary dependency inventory | HOST | Host supply-chain evidence; not shipped. |
| 18.04 | CycloneDX Rust Cargo (cargo-cyclonedx) [B] | 0.5.10 | 9.3/10 | T: Rust SBOM | HOST | Host supply-chain evidence; not shipped. |
| 18.05 | GitHub Actions [B] | Hosted service; per action revision | 9/10 | T: reproducible CI | HOST | Host supply-chain evidence; not shipped. |
| 18.06 | Sigstore [B] | Component dependent | 9/10 | T: signing ecosystem | HOST | Host supply-chain evidence; not shipped. |
| 18.07 | Cosign [B] | NV | 9/10 | T: release attestation/signing | HOST | Host supply-chain evidence; not shipped. |
| 18.08 | cargo-audit [N] | 0.23.0 | 8.9/10 | T: advisory check | HOST | Host supply-chain evidence; not shipped. |
| 18.09 | Managed signing infrastructure [B] | Service/implementation TBD | 8.8/10 | T: key custody and signer operations | HOST | Host supply-chain evidence; not shipped. |
| 18.10 | OSV-Scanner [N] | NV | 8.5/10 | T: advisory coverage | HOST | Host supply-chain evidence; not shipped. |
| 18.11 | Syft [N] | NV | 8.5/10 | T: native/system SBOM supplement | HOST | Host supply-chain evidence; not shipped. |
| 18.12 | SLSA [N] | 1.2 | 8.5/10 | T: build provenance target | HOST | Host supply-chain evidence; not shipped. |

## 38.19 Catalogue category 19

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 19.01 | Linux / glibc [B] | Kernel/distro/glibc-specific; NV | 10/10 | T: primary Linux ABI target | HOST | Development/reference only. |
| 19.02 | Windows / UCRT [B] | OS/SDK-specific; NV | 10/10 | T: Windows ABI target | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 19.03 | macOS [B] | OS target-specific; NV | 9.7/10 | T: macOS ABI target | HOST | Development/reference only. |
| 19.04 | x86-64 [B] | ISA, N/A version | 9.7/10 | T: desktop CPU target | HOLD | Defer pending evidence, workload need or rights. |
| 19.05 | ARM64 [B] | ISA, N/A version | 9.7/10 | T: ARM64 target | CORE | Primary Android/iOS architecture. |
| 19.06 | Android NDK [N] | NV | 8.8/10 | T: Android toolchain/ABI | HOST | Verify NDK and 16 KB alignment for every linked native library. |
| 19.07 | iOS / Xcode SDK [N] | NV | 8.8/10 | T: iOS SDK/signing | HOST | Device/simulator targets, signing and packaging. |
| 19.08 | NEON [B] | ISA extension | 8.8/10 | Q: ARM SIMD dispatch | REUSE | Use existing shared/transitive capability or contract; avoid duplicate provider. |
| 19.09 | AVX2 [B] | ISA extension | 8.8/10 | Q: x86 SIMD dispatch | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 19.10 | musl [N] | NV | 8/10 | Q: alternate Linux ABI; native deps gate | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 19.11 | rustix [N] | 1.1.6 | 7.8/10 | Q: system calls only if needed | HOLD | Defer pending evidence, workload need or rights. |
| 19.12 | WASM / WebAssembly [B] | Specification/target dependent | 7/10 | Q: isolated browser profile | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 19.13 | Mobile platforms (profile) [B] | Profile TBD | 7/10 | Q: separately qualified mobile distribution | CORE | Promoted to primary distribution, not deferred. |
| 19.14 | Windows x86 [B] | Profile TBD | 5.5/10 | Q: deferred legacy target | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |

## 38.20 Catalogue category 20

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 20.01 | CPU inference [B] | Provider-specific | 10/10 | S: CPU default | CORE | CPU default, profile actual device performance. |
| 20.02 | SIMD [B] | ISA-specific | 9.7/10 | C: portable runtime dispatch | REUSE | Use existing shared/transitive capability or contract; avoid duplicate provider. |
| 20.03 | XNNPACK [N] | Commit/release NV | 8.7/10 | Q: optional optimized inference kernels/provider | HOLD | Defer pending evidence, workload need or rights. |
| 20.04 | Apple Accelerate [N] | OS bundled | 8.5/10 | Q: Apple math backend | HOLD | Defer pending evidence, workload need or rights. |
| 20.05 | Core ML [N] | OS bundled | 8.5/10 | Q: Apple inference provider | HOLD | Defer pending evidence, workload need or rights. |
| 20.06 | WebGPU [B] | Spec/implementation dependent | 8/10 | Q: browser/native GPU profile | HOLD | Defer pending evidence, workload need or rights. |
| 20.07 | wgpu [N] | 31.0.1 | 8/10 | Q: Rust WebGPU implementation | HOLD | Defer pending evidence, workload need or rights. |
| 20.08 | Metal [B] | OS bundled | 8/10 | Q: Apple GPU backend | HOLD | Defer pending evidence, workload need or rights. |
| 20.09 | CUDA [B] | Toolkit/driver NV | 7.8/10 | Q: NVIDIA GPU profile | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 20.10 | Vulkan [N] | Spec/driver dependent | 7.8/10 | Q: GPU backend | HOLD | Defer pending evidence, workload need or rights. |
| 20.11 | oneDNN [N] | NV | 7.5/10 | Q: optimized CPU primitives | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 20.12 | DirectML [N] | SDK/runtime dependent | 7.5/10 | Q: Windows inference backend | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 20.13 | Intel IPP [N] | NV | 7/10 | Q: native Intel imaging/math kernels | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |

## 38.21 Catalogue category 21

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 21.01 | Rights-cleared physical captures [B] | Internal dataset revision | 10/10 | T: representative real captures; rights and splits | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.02 | Independent standards test vectors [B] | Per standard revision | 10/10 | T: conformance vectors | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.03 | BarBeR [B] | Dataset snapshot | 9.5/10 | T: barcode localization corpus | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.04 | SmartDoc Challenge 1 [B] | 2015 Challenge 1 | 9.2/10 | T: document geometry | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.05 | MIDV-2020 [B] | 2020 dataset | 9.2/10 | T: identity fields and crops | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.06 | Industrial Data Matrix dataset [B] | Dataset snapshot | 9/10 | T: industrial DPM corpus | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.07 | ArTe-Lab [B] | Dataset snapshot | 8.8/10 | T: linear symbols | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.08 | Münster barcode dataset [B] | NV | 8.5/10 | T: linear symbols alternate corpus | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.09 | Karrach et al. DPM research [B] | 2021 paper | 8.5/10 | T: DPM condition research | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.10 | SmartDoc Challenge 2 [B] | 2015 challenge | 8.5/10 | T: document capture alternate corpus | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.11 | OmniDocBench [B] | Snapshot NV | 8.5/10 | T: document OCR quality | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.12 | Hayro regression PDF corpus [B] | Per Hayro commit | 8.5/10 | T: PDF visual regressions | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.13 | Rights-cleared generated text [B] | Internal revision | 8.5/10 | T: OCR text cases | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.14 | Independently authored PDFs [B] | Internal revision | 8.5/10 | T: PDF native/raster edge cases | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.15 | DocLayNet [N] | Dataset release NV | 8.3/10 | T: document layout | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.16 | PubTables-1M [N] | Dataset snapshot | 8.2/10 | T: table structure | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.17 | ICDAR Robust Reading datasets [N] | Per challenge | 8.2/10 | T: scene text | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.18 | MIDV-500 [N] | 2018 dataset family | 8/10 | T: identity video alternate corpus | HOST | Rights-cleared benchmark data only; verify splits and licence. |
| 21.19 | FUNSD [N] | Dataset snapshot | 7.8/10 | T: forms/key-value research | HOST | Rights-cleared benchmark data only; verify splits and licence. |

## 38.22 Catalogue category 22

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 22.01 | GS1 Barcode Syntax Resource / reference dictionary [B] | Versioned resource; NV | 10/10 | T: GS1 field rules | HOST | Normative/reference material; version and rights gate, not runtime. |
| 22.02 | GS1 Digital Link [B] | Standard revision NV | 9.8/10 | T: URI semantics | HOST | Normative/reference material; version and rights gate, not runtime. |
| 22.03 | ICAO Doc 9303 [B] | Applicable part/edition NV | 9.8/10 | T: MRZ format and checks | HOST | Normative/reference material; version and rights gate, not runtime. |
| 22.04 | ISO/IEC barcode standards [N] | Per standard edition | 9.8/10 | T: symbology conformance | HOST | Normative/reference material; version and rights gate, not runtime. |
| 22.05 | AAMVA DL/ID [B] | 2026 v1.0 observed | 9.5/10 | T: DL/ID schema | HOST | Normative/reference material; version and rights gate, not runtime. |
| 22.06 | Aadhaar Secure QR / offline e-KYC [B] | Format revision-specific | 9.3/10 | T: Aadhaar schema and trust policy | HOST | Normative/reference material; version and rights gate, not runtime. |
| 22.07 | PDF ISO 32000 [N] | ISO 32000-2:2020 base; amendments separate | 9.3/10 | T: PDF semantics and security | HOST | Normative/reference material; version and rights gate, not runtime. |
| 22.08 | ONNX [B] | 1.23.2 observed in ORT release; verify ONNX release | 9.2/10 | T: model exchange/operator contract | HOST | Normative/reference material; version and rights gate, not runtime. |
| 22.09 | JSON [B] | RFC 8259 | 9.2/10 | T: workflow encoding | HOST | Normative/reference material; version and rights gate, not runtime. |
| 22.10 | JWS [B] | RFC 7515 | 9.2/10 | T: signed entitlement envelope | HOST | Normative/reference material; version and rights gate, not runtime. |
| 22.11 | EdDSA JOSE [B] | RFC 8037; see current updates | 9.2/10 | T: JOSE algorithm identifier | HOST | Normative/reference material; version and rights gate, not runtime. |
| 22.12 | RFC 8032 EdDSA [N] | RFC 8032 | 9.2/10 | T: primitive signature definition | HOST | Normative/reference material; version and rights gate, not runtime. |
| 22.13 | VIN standards [B] | Per standard edition | 8.8/10 | T: VIN rules by jurisdiction | HOST | Normative/reference material; version and rights gate, not runtime. |
| 22.14 | Base64 [B] | RFC 4648 | 8.8/10 | T: binary encoding | HOST | Normative/reference material; version and rights gate, not runtime. |
| 22.15 | JSON Schema [B] | Draft 2020-12 (published dialect) | 8.5/10 | T: workflow schema validation | HOST | Normative/reference material; version and rights gate, not runtime. |
| 22.16 | ISO/IEC print quality [N] | Per standard edition | 7.5/10 | T: barcode print quality reference | HOST | Normative/reference material; version and rights gate, not runtime. |

## 38.23 Catalogue category 23

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 23.01 | OpenCV [P] | NV; Rust binding 0.102.0 | 8/10 | X: native CV reference | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 23.02 | Tract [P] | 0.23.11 | 8/10 | A: alternate inference evaluation, not default shipment | ALT | Compare against selected route; no default duplicate shipment. |
| 23.03 | Candle [P] | 0.11.1 | 7.8/10 | X: nonselected runtime reference | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 23.04 | Burn [P] | 0.22.1 | 7.5/10 | X: nonselected runtime reference | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 23.05 | Dynamsoft proprietary runtime [B] | Inspected 3.6.5000.261029; latest NV | 7.5/10 | X: competitor only | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 23.06 | Docling / generative document models [N] | NV | 5/10 | X: separate generative evaluation | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 23.07 | Indra model weights [B] | Per checkpoint; NV | 3/10 | X: restricted model weights; exclude | OUT | Restricted model weights excluded; no shipment. |
| 23.08 | Large generative VLMs [B] | Per checkpoint | 3/10 | X: heavy models outside baseline | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |
| 23.09 | PaddleOCR-VL [N] | Per checkpoint; NV | 3/10 | X: separate generative model evaluation | OUT | Exclude from base mobile shipment; reconsider only as separate justified profile. |

## 38.24 Catalogue category 24

| ID | Dependency | Original version | Original rating | Original disposition | Mobile audit | Decision note |
|---|---|---|---|---|---|---|
| 24.01 | Competitive intelligence report [B] | Internal document revision | 10/10 | T: baseline report and capability inventory | HOST | Research/provenance only, not runtime. |
| 24.02 | Engineering knowledge map [B] | Internal document revision | 10/10 | T: dependency/evidence traceability | HOST | Research/provenance only, not runtime. |
| 24.03 | Boring Engineering Skill [B] | Repository commit; NV | 9/10 | T: engineering principles | HOST | Research/provenance only, not runtime. |
| 24.04 | Exa [B] | Hosted API; NV | 9/10 | T: public research service | HOST | Research/provenance only, not runtime. |
| 24.05 | Context7 [B] | Hosted API; NV | 9/10 | T: documentation lookup | HOST | Research/provenance only, not runtime. |
| 24.06 | crates.io / docs.rs [N] | Hosted service | 9/10 | T: registry and API verification | HOST | Research/provenance only, not runtime. |
| 24.07 | GitHub Releases [N] | Hosted service | 9/10 | T: release evidence | HOST | Research/provenance only, not runtime. |
| 24.08 | RustSec Advisory Database [N] | Continuously updated | 9/10 | T: Rust vulnerability evidence | HOST | Research/provenance only, not runtime. |
| 24.09 | Software Heritage [N] | Hosted service | 7.5/10 | T: archive source provenance | HOST | Research/provenance only, not runtime. |

**End of audit.** The original source is preserved unmodified in the combined deliverable; this appendix supersedes only the proposed deployment decisions, not the historic source ratings.
