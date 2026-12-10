# REA Capture Vision SDK
## Final Implementation Architecture and Dependency Qualification Specification

| Document control | Value |
|---|---|
| Specification | REA-SDK-IAQ-001 |
| Revision | 1.0 |
| Evidence cutoff | 2026-12-10 |
| Status | Approved direction; implementation specification; qualification pending |
| Competitive baseline | Dynamsoft Capture Vision C++ 3.6.6000 (2026-11-26), archive candidate 3.6.6000.261126 |
| Supersedes | REA-SDK-BP-004 and competitive addendum for implementation decisions |
| Audience | SDK engineers, AI implementation agents, reviewers, release engineers |

> **Authority:** Sections 1–15 are the normative implementation specification. Appendices are research traceability, not installation instructions. No candidate is production-qualified until its gates pass. No measured competitive superiority is asserted.

## 1. Mission, scope and decision rules

REA SHALL deliver a commercially distributable, local-first Rust-native capture intelligence SDK. One canonical API SHALL coordinate image acquisition, barcode recognition, OCR, document normalization, multimodal PDF/TIFF processing, semantic/identity parsing, temporal verification and structured output. Host applications own presentation and persistence.

Normative words: MUST/SHALL = required; SHOULD = default unless a documented decision justifies deviation; MAY = optional; DEFERRED = explicitly unsupported until qualified. Every requirement has a stable identifier. Release profiles advertise only capabilities with passing evidence.

| ID | Decision | Requirement |
|---|---|---|
| SYS-01 | Rust core | Edition 2024; proposed toolchain 1.100.1, subject to locked target build and advisory review [E01]. No nightly runtime dependency. |
| SYS-02 | Minimal composition | Reuse existing engines. One default provider per interchangeable responsibility; complements only for distinct measured value or required coverage. |
| SYS-03 | Local execution | No recognition-path networking, implicit model download, telemetry upload or external URI dereference. |
| SYS-04 | Stable contract | Rust canonical API; stable versioned C ABI; thin language bindings. No upstream engine types in public API. |
| SYS-05 | Evidence | A published capability is not a qualified capability. Pin exact package, commit, checksum, features, model and target; attach tests and approvals. |
| SYS-06 | Claim policy | Parity means all applicable approved requirements pass. Superiority is workload-specific, paired, statistically supported and at matched correctness. |
| SYS-07 | Engineering scope | No new generic ML runtime, cryptography, distributed platform, plugin marketplace or duplicate vision framework. Use simplest correct abstraction. |

### 1.1 Profiles and release scope

| Profile | Required functionality | Distribution gate |
|---|---|---|
| `barcode-cpu` | Common and declared extended barcode variants, image source, ROI, exact payload and geometry | G1–G2 |
| `capture-cpu` | Barcode + OCR + document + PDF/TIFF + workflow + stream + semantic capabilities as qualified | G1–G6 |
| `identity` | MRZ, AAMVA, Aadhaar, VIN, portrait where individually qualified | G4, privacy/legal gates |
| `industrial` | DPM, structural nonplanar and specialist barcode recovery | Corpus ablation and model rights |
| `document-advanced` | Layout, reading order, tables/cells, nonplanar correction and optional searchable output | Separate model/runtime budget and accuracy |
| `accelerated` | Specific qualified execution provider/device | Same quality gates plus measurable benefit |
| `mobile` | Android/iOS native bridges, acquisition adapters and on-device inference | Physical-device and offline qualification |
| `legacy` / `web` | Legacy Windows/x86 or WASM, respectively | Separate acceptance; deferred |

Initial qualification targets: Linux x86-64/ARM64, Windows x64, macOS x64/ARM64. Mobile is an explicit later profile, not an implicit promise of initial delivery. All profile names above are REA names, not vendor APIs. Do not claim full successor parity while any applicable mandatory capability is deferred.

### 1.2 Evidence and source hierarchy

Use release-tagged source and registry metadata before moving README branches; official standards and licence text before summaries; verified test evidence before author claims. If sources conflict, record both and fail closed. Evidence levels: `DOC` = upstream documentation observed; `DESIGN` = proposed REA contract; `BUILD` = actual target build; `TEST` = actual conformance; `BENCH` = actual comparative results; `LEGAL` = approved rights review. At publication, provider rows are DOC/DESIGN only. The initial source blueprint, ranked catalogue and addendum are local research inputs; their historical ratings remain unmodified in Appendix A. The original Dynamsoft chat report is summarized in section 2; it is not represented as a byte-identical archival copy.

## 2. Competitive reference and coverage

Dynamsoft is a template-driven local capture framework, not only a decoder. Its router composes ROI tasks, shared preprocessing, barcode/OCR/document engines, semantic interpretation, intermediate observation and multi-frame filters. Its July 2026 release describes one barcode localization work item plus multiple decoding work items, multimodal PDF extraction, and missing-grid inference. [E02–E04] Its November release adds inversion metadata and macOS libraries. Freeze an authorized reference binary and settings before testing; the earlier October 3.6.5000 baseline is historical.

### 2.1 Competitive responsibilities

| ID | Dynamsoft module / capability | REA owner | Initial route | Comparator / conditional route |
|---|---|---|---|---|
| C01 | Core, image I/O, acquisition | core/source | std + image + tiff | zune-image; host camera APIs |
| C02 | Capture Vision Router | capture | typed DAG + crossbeam-channel | flume + custom stage scheduler |
| C03 | Image Processing | imaging | Kornia | imageproc + measured specialists |
| C04 | Barcode Reader | barcode | Tapirscan | Barry, ZXing-C++, rxing; AnyDCode structural |
| C05 | Label Recognizer | text | RustO! | Ocrs; MNN-based OCR trial |
| C06 | Neural Network | inference | RTen via compatible adapter | rusto-nn; native ORT/Tract as alternatives |
| C07 | Document Normalizer | document | doc-quad + Kornia | DocAligner; UVDoc nonlinear |
| C08 | DynamicPdf | pdf | PDF Oxide + Hayro | pdfium-render + PDFium |
| C09 | Code Parser | semantic | GS1 Syntax Engine + domain parsers | independent standards implementation |
| C10 | Code Parser Dedicator | semantic | bounded format-specific dispatch | explicit parser registry; vendor internal role undisclosed |
| C11 | Identity Utility | identity | MRZ + document geometry + YuNet optional | independent regional geometry/localizer |
| C12 | Utility / temporal / layout | temporal/layout | first-party logic | alternative association/grid algorithms; no ready equivalent claimed |
| C13 | License | trust | Ed25519 verification + SHA-2 | reviewed JWS implementation; host activation |
| C14 | Camera Enhancer (family, not all desktop binaries) | bindings/source | CameraX/AVFoundation/host frames | desktop qualified acquisition adapters |

Official native sample directories list 13 binary modules, including DynamicPdf, Core, Router, Barcode Reader, Label Recognizer, Document Normalizer, Code Parser, Code Parser Dedicator, Identity Utility, Image Processing, Neural Network, License and Utility. [E05] They are not a verified transitive loader graph for the pinned ZIP. The native legal notice attributes 19 third-party projects; the 21 named `.data` resources comprise nine barcode and twelve OCR/identity model assets. [E05–E06] Neither attribution nor filenames prove model architectures or link mode. Appendix B contains historical detailed capability mapping and corrections.

### 2.2 Attributed third-party stack

| Vendor attribution | REA candidate route | Relationship |
|---|---|---|
| Zlib | flate2/miniz_oxide via codecs; alternative native zlib | Same compression responsibility; format conformance required |
| LibTIFF | tiff; native LibTIFF if independently approved | Direct codec route; image TIFF feature may share tiff |
| libjpeg-turbo | image/zune-jpeg; native libjpeg-turbo comparator | Decode specialist is not an encoder |
| LibPNG | image/png | Shared implementation possible |
| Giflib | image GIF route; native codec alternative | Do not assume Zune supports GIF |
| ZXing | Tapirscan/Barry/rxing/ZXing-C++ | Recognition alternatives; lineage audit |
| OpenCV | Kornia/imageproc | Partial CV replacement, not entire OpenCV |
| JsonCpp | serde_json | JSON replacement; postcard is not JSON |
| Libcurl | host transport or qualified HTTP client | rustls provides TLS, not HTTP |
| OpenSSL | ed25519-dalek/sha2; rustls transport | Complementary primitives; not full OpenSSL equivalent |
| PDFium | PDF Oxide + Hayro or pdfium-render | Complementary extraction/render; native wrapper alternate |
| protobuf | prost if required | Wire-format replacement must be verified; not ONNX itself |
| ONNX Runtime | RTen/Tract or native ORT | Operator and model-specific gate |
| pytorch_cpuinfo | std CPU feature detection; topology custom only if needed | Partial capability; SIMD alone is not topology |
| FlatBuffers | flatbuffers | Same format; postcard is different |
| Abseil C++ | std and measured helpers | Partial replacement of used responsibilities |
| ONNX | model export/import support in qualified runtime | Format, not an interchangeable crate |
| google_nsync | std/crossbeam, parking_lot if necessary | Synchronization responsibility |
| libzueci | encoding_rs + standards-based ECI mapping | Explicit segment/byte conformance |

## 3. Architecture and repository boundaries

```mermaid
flowchart TD
    HOST[Host / Rust API / C ABI] --> ADMIT[Admission and resource governor]
    CFG[Validated workflow snapshot] --> ROUTER[Capture router / DAG]
    ADMIT --> ROUTER
    ROUTER --> SOURCE[Bounded source / page iterator]
    SOURCE --> CACHE[Canonical artifact cache]
    SOURCE --> PDF[PDF native extraction and bounded rendering]
    PDF --> CACHE
    CACHE --> VISION[Shared vision operations]
    VISION --> BAR[Barcode provider adapters]
    VISION --> OCR[OCR provider adapters]
    VISION --> DOC[Document geometry and normalization]
    DOC --> CACHE
    BAR --> REC[Evidence-directed recovery]
    MODELS[Verified model registry / inference] --> REC
    MODELS --> OCR
    REC --> AGG[Observation aggregation]
    BAR --> AGG
    OCR --> AGG
    DOC --> AGG
    PDF --> AGG
    AGG --> SEM[Semantic validation]
    SEM --> TIME[Optional temporal filter]
    TIME --> OUT[Owned results and bounded dispatch]
```

The arrows represent data/control responsibilities, not a cyclic task graph. Rectification creates a new artifact node; compiled workflows remain acyclic. Every path, including PDF parse, page render, OCR and callback retention, is governed by admission and quotas. No private vendor code or models are used.

```text
rea-capture-vision/
  Cargo.toml                     # workspace, resolver 3
  Cargo.lock                     # generated and reviewed at G0; never fabricated
  rust-toolchain.toml             # candidate 1.100.1, exact approved version
  deny.toml
  crates/rea/                    # safe core; modules below
    src/{core,source,imaging,barcode,text,inference,document,pdf,semantic,identity,layout,temporal,capture,trust,result,diagnostics}/
  crates/rea-ffi/                # stable C ABI, generated header, audited unsafe
  crates/rea-worker/             # isolated untrusted work, only when first needed
  bindings/{cpp,python,dotnet,java,mobile}/
  schemas/{workflow-v1,result-v1,model-manifest-v1,evidence-v1}.json
  models/manifests/
  tests/{fixtures,contracts,conformance,consumer}/
  benches/{providers,end_to_end,competitor}/
  fuzz/
  supply-chain/
  docs/{requirements,decisions,evidence}/
```

Logical modules are not separate crates or binaries unless isolation, packaging or independent reuse justifies it. Core has no reverse dependency on FFI, bindings, benchmark or worker executable. The worker shares contracts, not live pointers. The host owns platform UI. The candidate workspace uses resolver 3 and edition 2024 [E01]. Feature profiles map to explicit, tested build recipes; do not build or distribute `all-features` as a default. `barcode`, `ocr`, `pdf`, `identity`, `industrial`, `advanced-document`, `accelerator-*` are proposed feature groups; exact dependency feature names are verified by G0. Build scripts never fetch runtime/model assets in the release build.

## 4. Canonical contracts

| ID | Type | Normative fields / behavior |
|---|---|---|
| API-01 | ImageView | Borrowed bytes/planes, width/height, strides, pixel format, orientation, range and color matrix, validated extent; synchronous only. |
| API-02 | Frame | Immutable owned backing, source ID, sequence, monotonic timestamp, image view; asynchronous submission retains/copies under a charge. |
| API-03 | DocumentPage | Document ID, zero-based page index, media/crop boxes, rotation, DPI, native/raster provenance and transform. |
| API-04 | Geometry | Named space; points/segments/quads/polygons, finite coordinates, clockwise quad starting at upright top-left when defined; unavailable otherwise. |
| API-05 | Transform | Source and destination IDs, affine/projective matrix and checked inverse, or separately identified nonlinear mapping; no fabricated inverse. |
| API-06 | Observation | Stable ID, source/page/region, type, provider/build/model, raw payload/text, optional geometry, validation and uncertainty. |
| API-07 | CaptureResult | Immutable owned observation set, ordered page/task results, coverage, warnings, timing, resource and revision metadata; survives session destruction. |
| API-08 | Workflow | Immutable validated compiled snapshot, revision and required capabilities. |
| API-09 | Job | Unique accepted operation; poll/wait/cancel; exactly one terminal publication per accepted job in live process. |
| API-10 | Capability | Stable capability ID, variant, provider/build, profile/target, status, limits, evidence IDs. Unsupported requests rejected before admission. |

Coordinates: source raster is x right/y down with pixel centers at integer positions. Transform composition maps ROI-local observations back to source; PDF coordinates remain in named point space. Preserve geometry outside image if legitimate, do not silently clip. Reject NaN, infinity, singular and degenerate geometry. Nonlinear UVDoc mappings are separate artifacts; when no inverse exists, geometry is explicitly unavailable in source space. Use independent analytic grids to test round-trip mappings.

Bytes: exact raw bytes, ECI segments and rendered text are separate. Do not reconstruct bytes from text. Use Base64 for binary JSON fields; 64-bit IDs are decimal strings. Missing metadata is null plus an availability reason (`not_provided`, `not_supported`, `invalid`, `redacted`), never invented. Native provider confidence retains scale and meaning; calibrated probability is nullable and separately validated. Observed, inferred and externally supplied facts are distinct.

Outcome model: `COMPLETE`, `PARTIAL`, `FAILED`, `CANCELLED`, `DEADLINE_EXCEEDED`, `RESOURCE_LIMIT`, `UNSUPPORTED`. COMPLETE means configured work finished, not proof that the image contains no symbol. PARTIAL retains valid observations and incomplete coverage/reasons. Admission failures return a status without a job. A cancellation or deadline suppresses late publications; resource charges remain until underlying work actually returns or isolated process is reaped.

### 4.1 Provider boundary (REA-owned design, not upstream signatures)

```text
ProviderDescriptor { id, version, formats, preferred_pixel_formats,
                     required_models, concurrency_cost, deadline_support,
                     supported_metadata, targets, evidence_ids }
ProviderFactory.prepare(profile, verified_assets, thread_budget) -> WorkerLocalProvider
WorkerLocalProvider.execute(request, borrowed_artifacts, budget, cancel) -> StageResult
StageResult { observations, new_artifacts, unread_regions, coverage,
              completion_reason, provider_diagnostics, resource_usage }
```

A provider must advertise only the methods supported by its pinned adapter. Optional detect/decode-region separation is capability-gated. Do not pretend an opaque scan is preemptible. Worker-local mutable providers are never shared concurrently unless exact upstream guarantees are proven. A provider may yield no useful unread geometry; the scheduler must then use bounded quality-guided tiles or mark incomplete, not fabricate candidates.

## 5. Dependency selection and qualification

### 5.1 Candidate pins for the first harness

All numeric pins below are **trial inputs**, not a resolved Cargo manifest or an approval to ship. Exact transitive constraints, yanks, advisories, licence files, feature names, package checksums and model hashes are a G0 deliverable. Scores and alternate versions remain in Appendix A. `TBD` means selection blocked until verified; never substitute a guessed latest. Source IDs point to §15.

| Responsibility | First trial | Secondary / complementary candidate | Disposition |
|---|---|---|---|
| Toolchain | Rust 1.100.1 [E01] | isolated older compatible stable only by ADR | Verify maximum MSRV and actual target builds |
| Codec | image 0.25.10 + tiff 0.11.3 | zune-jpeg 0.5.15 direct trial; native codec only if needed | One facade; avoid duplicate transitive codec |
| Vision | kornia-image + kornia-imgproc 0.2.0 [E09] | imageproc 0.27.0 | Adaptive binarization/connected components gap only |
| Camera | yuvutils-rs 0.8.3 | libyuv TBD | Optional pixel conversion; not camera acquisition |
| Resizing | Kornia built-in | pic-scale 0.7.16 OR fast_image_resize 6.2.0 | Only one extra if E2E gain |
| Blur | Kornia built-in | libblur 0.24.3 | Not neural restoration |
| Barcode | Tapirscan 1.7.0 [E07] | Barry 1.1.0 [E08] | Complement by exact feature/ablation |
| Barcode comparator | ZXing-C++ 3.2.2 | rxing 0.9.4 | Reference/fallback only after qualification |
| Structural barcode | anyd 0.3.1 | datamatrix 0.3.3 | Sampled-grid/curved recovery, not automatic full scan |
| DPM | DPMRead TBD | imageproc + verified Data Matrix decoder | Specialist experiment; model rights |
| OCR | rusto-rs 0.4.1 [E10] | ocrs 0.14.0 [E11] | Explicit PP-OCR model and backend, no implicit defaults |
| CPU inference | rusto-rten 0.4.1, RTen ^0.27.0 requirement; exact resolved patch TBD | rusto-nn 0.4.1 or Tract 0.23.11 | Pinned adapter manifest declares RTen and rten-tensor ^0.27.0; 0.28.0 standalone candidate, not assumed compatible |
| Advanced inference | ONNX Runtime TBD + ort (RC observed; stable pin TBD) | qualified MNN TBD | Optional only; no production RC without exception |
| Document | doc-quad 0.1.1 + Kornia | DocAligner checkpoint TBD | Separate detection and normalization |
| Nonplanar | UVDoc checkpoint TBD | classical planar correction | Not equivalent; nonlinear mapping gate |
| PDF | pdf_oxide 0.3.78 + hayro 0.10.0 [E12] | pdfium-render 0.9.7 + matching PDFium | Native extraction + visual render |
| GS1 | Syntax Engine 1.4.1 [E13] | independent standards parser | Audited narrow C exception |
| Identity | mrz 0.9.1; aamva 0.3.5; aadhaar-offline-kyc 0.3.5 [E14] | nom/quick-xml and independent parsers | Complementary domains; parse-only path |
| Portrait | YuNet ONNX checkpoint TBD | document-relative localization | No biometric identity claim |
| Config and diagnostics | serde 1.0.230; serde_json 1.0.157; thiserror 2.0.21; tracing 0.1.44 | schemars 1.2.3 (schema generation) | Stable typed contracts |
| Execution | std + crossbeam-channel 0.5.17 | flume 0.12.0; Rayon 1.12.0 for measured loops | One concurrency governor; inspect transitive pools |
| Security | ed25519-dalek 3.0.0; sha2 0.11.3 | reviewed JWS adapter; host transport or rustls 0.23.48 | Audit curve25519 resolved version; no capture network |
| FFI | cbindgen 0.29.4 (build only) + C ABI | UniFFI 0.33.0 for separate binding | One ABI contract |

### 5.2 Mandatory admission gates for a dependency

| Gate | Pass evidence |
|---|---|
| DQ-01 Identity | Exact source URL/tag/commit, registry version/checksum, MSRV, lock and feature graph; no yanked release or mutable Git ref. |
| DQ-02 Rights | Code, weights, dictionaries, native libraries, fonts, test data and patents/standards implications reviewed for intended distribution. |
| DQ-03 Security | Advisory check against resolved graph and native inventory; review unsafe, build scripts, proc macros, malformed input and isolation needs. |
| DQ-04 API | Contract tests demonstrate required bytes, geometry, coverage, ownership and errors; no undocumented fields. |
| DQ-05 Target | Offline locked build and independently installed consumer on every declared target. |
| DQ-06 Functional | Independent conformance, negatives, difficult inputs, model outputs and resource limits pass. |
| DQ-07 Value | Required missing capability or predeclared marginal gain versus simpler composition, at matched quality and budget. |
| DQ-08 Maintenance | Named owner, replacement plan, upgrade process, regression corpus and signed provenance. |

No weighted score can override a failed gate. Retain original catalogue fit scores (functionality 30%, Rust/footprint 25%, portability 20%, maturity/security 15%, licensing 10%) as historical screening only. Compare passing candidates using measured correctness 30%, latency 20%, difficult recall 15%, memory/package 10%, platform 10%, maintainability 10%, integration 5%. Normalize by predeclared workload-specific scales; store raw values and uncertainty. Missing measurements mean unscored, not zero or guessed. A reference-only candidate never becomes production through a high rating alone.

## 6. Imaging, barcode and recovery

### 6.1 Shared pixel representation

IMG-01: Validate raw plane extent with checked arithmetic (`(height-1)*stride + row_bytes` for a single plane; reject zero/overflow/undersized stride), plane offsets, subsampling and total length before creating views. Support JPEG/PNG/BMP/TIFF and raw Gray8/RGB/BGR/RGBA/BGRA/NV12/NV21 initially; additional formats only with evidence. Decode once. Preserve original colors and orientation; derive Gray8, RGBA and normalized tensors lazily according to provider preferences.

IMG-02: Cache artifacts per job by source ID, page/sequence, ROI, transform, format, color/range, operation parameters and model revision. Deduplicate in-flight computation; bound lifetime and charged bytes. Avoid mandatory grayscale: Tapirscan release docs say its retail path can favor packed RGBA; Barry accepts grayscale. [E07–E08] Test actual conversion and copy counts. An Arc copy constructor is not a zero-copy guarantee. [E01]

IMG-03: Kornia is first geometry/vision trial; imageproc fills concrete threshold/connected-component gaps. Use uint8 paths if correct; compare SIMD specialists only for measured kernels. Quality indicators (sharpness, clipping, contrast, module size, skew, glare, motion) are decision signals, not probabilities. Host feedback only when qualified. [E09]

### 6.2 Version-specific barcode matrix

BAR-01: Tapirscan 1.7.0 tagged format table, not an older moving/cached table, governs candidate coverage. [E07] Route A and B below are qualification alternatives/complements, not both mandatory. `DOC` means advertised, not conformance. Explicitly enable opt-in formats; even an `ALL` preset is not complete.

| Capability | Route A | Route B / gap | Required conformance |
|---|---|---|---|
| EAN-8/13, UPC-A/E | Tapirscan | ZXing-C++/rxing | supplements, normalization, quiet zones |
| Code128/GS1-128, Code93 | Tapirscan | Barry/ZXing-C++ | FNC1, raw bytes, control characters |
| Code39 standard/extended, Code32 | Tapirscan explicit variants | Barry/ZXing-C++ or custom interpretation | full ASCII/check policy; preserve original |
| Code11, Codabar, MSI | Tapirscan | AnyDCode/ZXing-C++ where supported | checksum and valid-length constraints |
| ITF, industrial/matrix/IATA/Datalogic 2 of 5, Telepen | Tapirscan opt-in as applicable | Barry/AnyDCode by variant | distinguish similar symbol families |
| QR Model 2 | Tapirscan | Barry/ZXing-C++; rqrr/quircs only measured gain | ECI, structured append, masks, inversion |
| Micro QR | Tapirscan M1–M4 | Barry / ZXing-C++ | M1 detection vs successful decode separate |
| QR Model 1 | Barry | qualified ZXing-C++/AnyDCode route | not assumed in Tapirscan |
| rMQR | Tapirscan opt-in, 32 sizes | AnyDCode / qualified ZXing-C++ | M/H ECC and all sizes |
| Data Matrix ECC200/DMRE | Tapirscan | Barry/ZXing-C++ or datamatrix sampled-grid | square/rectangular, ECI, polarity |
| Legacy Data Matrix ECC | no established ready route | independent structural research | DEFERRED until verified |
| PDF417/Compact/Macro | Tapirscan | Barry/ZXing-C++ | row structure, macro metadata |
| MicroPDF417 | Tapirscan opt-in, 34 sizes | Barry/ZXing-C++ | all sizes, compaction and partial output |
| Aztec / Rune | Tapirscan | ZXing-C++/AnyDCode | Rune separately, no Barry Rune assumption |
| MaxiCode | Tapirscan | Barry/ZXing-C++ | modes 2–5; mode 6 extension |
| GS1 DataBar | Tapirscan variants as documented | Barry/ZXing-C++ | all 7 variants incl. truncated and Limited; preserve subtype |
| GS1 Composite CC-A/B/C | Tapirscan opt-in | Barry linked DataBar CC-A/B, partial; independent sampler research | linkage, carrier/component variants, ECI; GS1 parser is downstream |
| DotCode | Tapirscan opt-in, 1.7 addition | Barry/AnyDCode | mirrored/small/blur restrictions |
| Han Xin | Tapirscan opt-in | Barry/AnyDCode | modes and encoding limits |
| USPS IMb, POSTNET, PLANET | Tapirscan opt-in | AnyDCode codec + custom image sampler | exact routing, checksums; alternate detection unfilled |
| RM4SCC/KIX/Australia Post/Japan Post/Mailmark/Korea Post | Tapirscan opt-in | AnyDCode codec + custom image sampler by standard | each subtype/encoding independently |
| Pharmacode | Tapirscan one-track | AnyDCode structural route | weak checks, orientation, two-track gap |
| Patch Code | no established ready route | standards-based independent implementation | DEFERRED |
| DPM / curved / nonplanar | DPMRead for Data Matrix, AnyDCode structural | classical Kornia + general decoder | real markings and curved surfaces; no universal guarantee |

BAR-02: Stage 1 direct selected formats, engine-specific pixels and worker-local reuse. Stage 2 unresolved-region evaluation (actual unread region or explicit quality/coverage evidence). Stage 3 low-cost local transform/sampling, alternate compatible provider only if the condition predicts value. Stage 4 qualified neural recovery only for a measured residual failure cluster. Stop on time, attempt, candidate or byte budget. Preserve original observations and source coordinates. Do not run every decoder on every frame.

BAR-03: Use geometry plus exact payload and symbology to merge duplicates. Identical values at distinct positions are distinct physical observations. Preserve conflicting candidates and mark ambiguity. No read inferred from a partial scan. Preserve polarity, angle, module size, ECI, structured append, GS1 linkage and error correction only if exposed. Bound structured append and verify segment consistency. No certified print grading claim.

### 6.3 Neural specialist qualification

Dynamsoft's named models set research requirements, not required copies. All weights must be independently developed or separately licensed.

| Model responsibility (vendor files) | REA route A | Route B / gap |
|---|---|---|
| Code128Decoder, Code39ITFDecoder, EAN13Decoder | classical Tapirscan/Barry recovery | train independent sequence decoder only after ablation; no equivalent weights proven |
| OneDLocalization, OneDDeblur | classical ROI/quality routing | independently trained detector/restorer; runtime alone insufficient |
| DataMatrixQRCodeLocalization, DataMatrixQRCodeDeblur | DPMRead ML where applicable + matrix decoder | independent compact detector/restorer; QR coverage unfilled |
| PDF417Localization, PDF417Deblur | classical/region reader | family-specific trained detector/restorer if justified |
| LetterCharRecognition, LowercaseCharRecognition, UppercaseCharRecognition | constrained RustO! recognition | Ocrs/qualified character models |
| NumberCharRecognition, NumberLetterCharRecognition, NumberLowercaseCharRecognition, NumberUppercaseCharRecognition | constrained alphabet and field validation | dedicated character model if measured need |
| MRZCharRecognition, MRZTextLineRecognition | PP-OCR + MRZ line/character constraints | dedicated OCR-B/MRZ model deferred |
| MRZLocalization | doc-quad + layout/line detection | qualified learned region detector |
| VINCharRecognition | constrained OCR + applicable VIN validation | independent restricted-alphabet model |
| TextLineOrientationCls | PP-LCNet or spatial orientation | alternate model/geometry; verify angles |

BAR-04: Learned restoration never supplies a trusted payload by itself. Keep original image, structural/error-correction checks, negative and near-valid decoys, independently measured wrong-decode rates. Inference engines cannot substitute for trained weights. Do not use synthetic-only accuracy as evidence of industrial robustness.

## 7. OCR, document, PDF and semantic profiles

TXT-01: RustO! with explicit PP-OCRv6 Tiny FP32 is the first trial. Select RTen adapter only after lock/model graph compatibility; compare rusto-nn, then choose one default. The pinned 0.4.1 README identifies Tiny FP32 as default; explicit local model configuration is still mandatory. Prevent Indra weights from being selected or downloaded, including auxiliary reading-order assets. Small FP32 and quantized Tiny are candidates only; no assumed latency gain. Tiny language coverage is not Small/Medium coverage. [E10–E11]

TXT-02: Return text lines, words, available character geometry, scores, language and model revision. Character alternatives and sample clusters are not invented. Ocrs can contribute approximate CTC-aligned character rectangles if rights and accuracy pass; no assumed public n-best API. Constrain MRZ/VIN/digits/letters only through proven APIs or a small bounded adapter. Preserve raw OCR separately from suggested corrections. Checksums do not establish authenticity.

DOC-01: doc-quad proposes quads; Kornia performs validated rectification; allow caller-supplied quad with provenance. Preserve forward/inverse mapping. Test white-on-white, clutter, occlusion and skew. UVDoc and DocAligner are separate qualified optional models. Layout/grid inference is custom geometry: fit rows/columns, infer missing cells as hypotheses, target recovery, report measured vs inferred. Advanced OAR-OCR tables/layout separate from baseline; do not run a duplicate OCR pass by default if existing text reuse is possible.

PDF-01: Extract native text, embedded images and vector paths using PDF Oxide; preserve page transform and provenance. Hayro renders visual content when native coverage is insufficient. Neither embedded images nor hidden text proves visible completeness. Attempt region rendering only if exact API and measured savings pass; otherwise full bounded page render or bounded tiles. PDFium alternate requires native matching binaries. [E12] Distinguish native-only output, visual-only and combined modes. Match and deduplicate source-space observations without deleting contradictory hidden/visible values. Enforce page, pixel, DPI, decompression and timeout limits; no active content, network or automatic external files. Use caller password for supported encryption; reject otherwise.

SEM-01: Parse exact observed payload after recognition; do not invoke image scanners from parser layer. Qualified parser-only calls preferred, else isolate redundant transitive dependencies or use independently reviewed parser implementation. Retain unknown fields, field statuses, raw bytes, standard revision and validation evidence.

| Parser / capability | Trial | Independent route / disposition |
|---|---|---|
| GS1_AI / Digital Link | GS1 Barcode Syntax Engine | independent standards vectors and parser; no URI dereference |
| MRTD_TD1_ID, TD2_ID, TD3_PASSPORT | mrz | independent ICAO Doc 9303 vectors |
| MRTD_TD2_VISA, TD3_VISA | mrz MRV-B/A as appropriate | independent ICAO conformance |
| MRTD_TD2_FRENCH_ID | exact regional variant test | unsupported until evidence |
| AAMVA_DL_ID | aamva payload path | independently authored versioned parser tests |
| AAMVA_DL_ID_WITH_MAG_STRIPE | separate format | deferred until parser and acquisition scope approved |
| AADHAAR | aadhaar-offline-kyc | bounded XML/ZIP, certificate/signature and UIDAI requirements; consent |
| SOUTH_AFRICA_DL | unselected | lawful independent format/rights investigation; deferred |
| VIN | standards-driven local parser | independent regional applicability/check-digit vectors |
| Portrait | YuNet + document geometry | independent region localizer; not identity verification |

SEM-02: Domain standards and privacy rights are separate gates [E13–E14]. No external lookup, live UIDAI query, biometric matching, silent field repair or claim that a successful parse proves document validity.

## 8. Workflow, scheduling and streaming

WF-01: Versioned strict JSON. Reject duplicate keys before schema validation, unknown fields, cycles, missing references, excessive nesting/size, unsupported capability/profile, invalid geometry and resource-infeasible workflows. Compile once to immutable DAG. Atomically install new revisions for subsequent admitted jobs only.

WF-02: Initial workflow schema below is normative minimum v1. Extend only through reviewed versioned contracts. JSON Schema is structural; duplicate keys, reference existence, uniqueness, DAG cycles, type compatibility, supported capability and quotas are semantic validations. `source` is reserved. Node inputs may be upstream node IDs or `source`; multiple inputs are ordered. Source artifact types must match node signatures. Scope ROI uses normalized source percentages or explicit upstream geometry only when typed; no arbitrary script expressions. Presets compile to same tasks, not new engines.

### 8.1 Workflow v1 structural schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:rea:schema:workflow:1",
  "type": "object",
  "additionalProperties": false,
  "required": ["schemaVersion", "name", "limits", "tasks"],
  "properties": {
    "schemaVersion": {"const": 1},
    "name": {"type": "string", "minLength": 1, "maxLength": 64},
    "limits": {
      "type": "object",
      "additionalProperties": false,
      "required": ["deadlineMs", "maxParallelTasks"],
      "properties": {
        "deadlineMs": {"type": "integer", "minimum": 1, "maximum": 600000},
        "maxParallelTasks": {"type": "integer", "minimum": 1, "maximum": 64}
      }
    },
    "tasks": {
      "type": "array", "minItems": 1, "maxItems": 64,
      "items": {"$ref": "#/$defs/task"}
    }
  },
  "$defs": {
    "task": {
      "type": "object", "additionalProperties": false,
      "required": ["id", "type", "inputs"],
      "properties": {
        "id": {"type": "string", "pattern": "^[A-Za-z][A-Za-z0-9_-]{0,63}$", "not": {"const": "source"}},
        "type": {"enum": ["barcode.read", "ocr.lines", "document.detect", "document.normalize", "pdf.extract", "pdf.render", "parse.gs1", "parse.mrz", "parse.aamva", "parse.aadhaar", "parse.vin", "layout.grid", "identity.portrait", "export.image", "export.pdf"]},
        "inputs": {"type": "array", "minItems": 1, "maxItems": 8, "items": {"type": "string", "pattern": "^[A-Za-z][A-Za-z0-9_-]{0,63}$"}, "uniqueItems": true},
        "profile": {"type": "string", "minLength": 1, "maxLength": 64},
        "formats": {"type": "array", "minItems": 1, "maxItems": 128, "uniqueItems": true, "items": {"type": "string", "minLength": 1, "maxLength": 64}},
        "roi": {"type": "array", "minItems": 4, "maxItems": 4, "items": {"type": "number", "minimum": 0, "maximum": 1}}
      }
    }
  }
}
```

Example: mixed capture with a parser dependency. ROI, if provided, means `[x,y,width,height]` in normalized coordinates of the task's single spatial input; width/height > 0 and x+w/y+h ≤ 1. `formats` is legal only for barcode tasks; parser input must be the corresponding observation set. Profile and format names resolve through the capability registry. Actual host hard limits can be stricter than schema maxima. Semantic validation SHALL reject invalid combinations.

```json
{
  "schemaVersion": 1,
  "name": "mixed-label",
  "limits": {"deadlineMs": 300, "maxParallelTasks": 2},
  "tasks": [
    {"id": "codes", "type": "barcode.read", "inputs": ["source"], "profile": "balanced", "formats": ["Code128", "DataMatrix"]},
    {"id": "text", "type": "ocr.lines", "inputs": ["source"], "profile": "tiny"},
    {"id": "gs1", "type": "parse.gs1", "inputs": ["codes"]}
  ]
}
```

### 8.2 Task signatures and scheduler

| Task | Inputs → output |
|---|---|
| barcode.read | Raster → BarcodeSet |
| ocr.lines | Raster → TextSet |
| document.detect | Raster → QuadSet |
| document.normalize | Raster, QuadSet → RasterWithTransform |
| pdf.extract | DocumentPage → NativeObjectSet |
| pdf.render | DocumentPage → RasterWithTransform |
| parse.gs1 / parse.aamva / parse.aadhaar | BarcodeSet → FieldSet (format validation per observation) |
| parse.mrz / parse.vin | TextSet → FieldSet |
| layout.grid | BarcodeSet → GridHypotheses |
| identity.portrait | Raster, QuadSet → PortraitSet |
| export.image / export.pdf | RasterWithTransform or Raster → EncodedArtifact (PDF composition separately qualified) |

For multi-page capture, the source node resolves to the current page; process a bounded iterator and aggregate in original page order. An explicit composite PDF workflow can depend on both native and raster observations through the router's merge stage. More complex geometry references require an explicit v1 extension rather than ad hoc strings. A normalized raster is a raster subtype that carries provenance.

RUN-01: Compile dependency counts and typed inputs, topologically sort, create bounded ready queue. Admit each job only after atomic reservation of input, model/worker budget, estimate of output and callback slots. Worker-local providers receive immutable configuration snapshots. A failed independent task does not erase other valid results; dependents report dependency failure.

RUN-02: One governor owns job/byte/CPU admission. Choose fair round-robin across sessions, direct/cheap candidate work before expensive recovery within each job, and aging for deferred ready work; break ties by admission sequence and task ID. Use a finite deadline measured from successful admission. Before starting any work, check cancellation, deadline, queue capacity and resource lease. Separate cheap localization from decoding when a provider exposes it; opaque calls remain one work unit. Cap provider helper threads, inference threads and Rayon pools under total measured budget. Start no nested unbounded pool. Use an explicit `parallel=false` Tapirscan configuration where router-level parallelism wins. Barry call budgets are independent; account for elapsed time between calls. [E07–E08]

RUN-03: Soft deadlines cancel queued/new work and suppress late publications. Hard deadlines require a supported isolated worker or an independently demonstrated interruptible provider; an in-process synchronous Tapirscan call has no timeout. Never kill a thread or release an in-use buffer on logical cancellation. Publish exactly one terminal result, reclaim the charge only after physical completion. Worker crash is a classified failure and triggers bounded restart; no automatic retry of a terminal job.

RUN-04: Record admission, queue dwell, stage start/end, completion reason, bytes and thread budget. Deterministic output order is page, task topological order, source geometry then observation ID; callback arrival may differ, but terminal snapshots are ordered. No callback while state locks are held. Reentrant blocking wait/close on dispatcher thread must return a documented error.

### 8.3 Lifecycle and temporal behavior

| State | Permitted transitions |
|---|---|
| CREATED | READY (prepare succeeds), CLOSED |
| READY | RUNNING, CLOSED |
| RUNNING | PAUSED, DRAINING |
| PAUSED | RUNNING, DRAINING |
| DRAINING | READY (all workers and dispatch quiesced), CLOSED |
| CLOSED | None; releases of independently owned results remain legal |

Source outcomes distinguish temporary empty, terminal exhausted and failed. For live streams choose explicit drop-oldest or reject-new; report sequence gaps and dropped counts. Batch uses backpressure/rejection and never silently discards. Sync and async share the same engine; sync does not emit callbacks unless explicitly enabled by a separate contract. Configuration switch affects next admissions; results carry revision. Close is idempotent; destroy is exactly once for the retained handle. Cancel is idempotent and does not imply physical thread exit.

TEMP-01: Track by source, sequence, geometry association and format/payload. Use bounded independent-frame verification, expiry, latest observation and duplicate suppression as separate mechanisms. Preserve two same-valued physical labels at different positions. Never count multiple augmented scans of one frame as independent confirmation. Reset on stream, transform or configuration change. Expose per-frame and filtered events separately. No multi-frame mosaic default.

OBS-01: Subscribe to typed intermediate units (gray/binary, contours, candidates, text localization, normalized raster, model/parse observations) explicitly. Charge storage and apply bounded dispatcher. Controlled injection accepts typed known geometry, source raster or sampled-grid input with identity, transform, size, revision and provenance validation; never expose private engine state or arbitrary model execution.

## 9. Public result, ABI and platform contract

### 9.1 Result schema minimum v1

The serialized minimum below is a contract example; fields not available are explicit null plus reason. Structural schema is normative for this initial envelope; richer optional per-type metadata is in the `details` object and must be separately versioned before release. Validation semantics (finite geometry, valid Base64, decimal ID bounds, provider status and source-space identity) are checked in code, not merely by JSON Schema.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:rea:schema:result:1",
  "type": "object",
  "additionalProperties": false,
  "required": ["schemaVersion", "jobId", "workflowRevision", "outcome", "coverage", "observations", "taskStatuses"],
  "properties": {
    "schemaVersion": {"const": 1},
    "jobId": {"$ref": "#/$defs/id"},
    "workflowRevision": {"$ref": "#/$defs/id"},
    "outcome": {"enum": ["COMPLETE", "PARTIAL", "FAILED", "CANCELLED", "DEADLINE_EXCEEDED", "RESOURCE_LIMIT", "UNSUPPORTED"]},
    "coverage": {"enum": ["configured_work_finished", "incomplete", "not_started"]},
    "observations": {"type": "array", "items": {"$ref": "#/$defs/observation"}},
    "taskStatuses": {"type": "array", "items": {"type": "object", "additionalProperties": false, "required": ["taskId", "status"], "properties": {"taskId": {"type": "string"}, "status": {"type": "string"}, "diagnosticId": {"type": ["string", "null"]}}}},
    "timingMs": {"type": "object", "additionalProperties": {"type": "number", "minimum": 0}},
    "warnings": {"type": "array", "items": {"type": "string"}}
  },
  "$defs": {
    "id": {"type": "string", "pattern": "^(0|[1-9][0-9]{0,19})$"},
    "observation": {
      "type": "object", "additionalProperties": false,
      "required": ["id", "sourceId", "kind", "provider", "provenance", "rawBytes", "text", "geometry", "unavailable", "details"],
      "properties": {
        "id": {"$ref": "#/$defs/id"}, "sourceId": {"$ref": "#/$defs/id"},
        "pageIndex": {"type": ["integer", "null"], "minimum": 0},
        "kind": {"enum": ["barcode", "text", "document", "field", "portrait", "layout", "artifact"]},
        "provider": {"type": "string", "minLength": 1}, "modelId": {"type": ["string", "null"]},
        "provenance": {"enum": ["observed", "inferred", "supplied"]},
        "rawBytes": {"type": ["string", "null"], "contentEncoding": "base64"},
        "text": {"type": ["string", "null"]},
        "geometry": {"oneOf": [{"type": "null"}, {"type": "object", "additionalProperties": false, "required": ["spaceId", "points"], "properties": {"spaceId": {"type": "string"}, "points": {"type": "array", "minItems": 1, "items": {"type": "array", "minItems": 2, "maxItems": 2, "items": {"type": "number"}}}}}]},
        "unavailable": {"type": "object", "additionalProperties": {"enum": ["not_provided", "not_supported", "invalid", "redacted", "not_applicable"]}},
        "details": {"type": "object"}
      }
    }
  }
}
```

```json
{
  "schemaVersion": 1,
  "jobId": "42",
  "workflowRevision": "1",
  "outcome": "PARTIAL",
  "coverage": "incomplete",
  "observations": [{"id": "1", "sourceId": "9", "kind": "barcode", "provider": "tapirscan@1.7.0", "provenance": "observed", "rawBytes": "QUJD", "text": "ABC", "geometry": {"spaceId": "source:9", "points": [[1,1],[20,1],[20,8],[1,8]]}, "unavailable": {"eci": "not_provided"}, "details": {"format": "Code128"}}],
  "taskStatuses": [{"taskId": "codes", "status": "COMPLETE"}, {"taskId": "text", "status": "DEADLINE_EXCEEDED"}]
}
```

The example is synthetic, not a provider test result. PARTIAL is the mixed-job terminal outcome here because one independent task completed and another did not. A total deadline without valid results uses DEADLINE_EXCEEDED. Detailed barcode fields SHALL include format/subtype, ECI segments with offsets, raw bytes, text, polarity, geometry, provider score and availability when applicable. Detailed text fields SHALL include text/line/word/character evidence and alternatives only when available. Field and portrait records carry their source observation IDs and validation status. Keep artifacts as separately owned handles; serialize only on request.

### 9.2 Minimum C ABI v1 (proposed header contract)

These are REA-owned declarations, not existing implemented exports. Header syntax is independently checked as C and C++ in the document validation pass. Calling convention is C default (`cdecl` on Windows); build/export visibility and ABI layout are tested with actual consumers at G7. No Rust layout or exceptions cross the boundary.

```c
#ifndef REA_API_V1_H
#define REA_API_V1_H
#include <stdint.h>
#include <stddef.h>
#ifdef __cplusplus
extern "C" {
#endif

typedef struct rea_engine rea_engine;
typedef struct rea_session rea_session;
typedef struct rea_job rea_job;
typedef struct rea_result rea_result;
typedef int32_t rea_status;
#define REA_OK 0
#define REA_INVALID_ARGUMENT 1
#define REA_UNSUPPORTED 2
#define REA_RESOURCE_LIMIT 3
#define REA_BUSY 4
#define REA_DEADLINE_EXCEEDED 5
#define REA_CANCELLED 6
#define REA_NOT_READY 7
#define REA_INTERNAL 8
#define REA_INVALID_STATE 9
#define REA_BUFFER_TOO_SMALL 10
#define REA_ABI_MISMATCH 11

typedef struct rea_plane_v1 {
    const uint8_t *data;
    uint64_t length;
    uint64_t row_stride;
    uint64_t pixel_stride;
} rea_plane_v1;

typedef struct rea_image_v1 {
    uint32_t struct_size;
    uint32_t abi_version;
    uint32_t width;
    uint32_t height;
    uint32_t pixel_format;
    uint32_t orientation;
    uint32_t plane_count;
    uint32_t color_range;
    uint32_t color_matrix;
    uint32_t reserved;
    const rea_plane_v1 *planes;
} rea_image_v1;

uint32_t rea_abi_version(void);
rea_status rea_engine_create(const uint8_t *config, uint64_t length, rea_engine **out);
rea_status rea_session_create(rea_engine *engine, rea_session **out);
rea_status rea_session_set_workflow(rea_session *session, const uint8_t *json, uint64_t length);
rea_status rea_capture_image(rea_session *session, const rea_image_v1 *image, rea_result **out);
rea_status rea_submit_image_copy(rea_session *session, const rea_image_v1 *image, rea_job **out);
rea_status rea_submit_encoded_copy(rea_session *session, const uint8_t *data, uint64_t length, rea_job **out);
rea_status rea_job_wait(rea_job *job, uint64_t wait_ms, rea_result **out);
rea_status rea_job_cancel(rea_job *job);
rea_status rea_result_json(rea_result *result, uint8_t *dst, uint64_t capacity, uint64_t *required);
rea_status rea_session_close(rea_session *session);
void rea_result_release(rea_result *result);
void rea_job_release(rea_job *job);
void rea_session_release(rea_session *session);
void rea_engine_release(rea_engine *engine);
#ifdef __cplusplus
}
#endif
#endif
```

ABI-01: Assign ABI version 1 and fixed numeric pixel-format/orientation/color enums before first public release; do not expose enum layout as ABI. `struct_size` and version validated before reading fields. Unknown versions rejected, reserved fields zero. Validate caller lengths; valid pointer ranges remain caller responsibility. Convert uint64 lengths to `usize` with overflow check. Synchronous image borrows for call; async `*_copy` copies before return and charges memory. Future retained zero-copy uses a separately reviewed owner/release API.

ABI-02: Out pointers must be non-null; initialize `*out=NULL` before work. Successful waits return a new owned result reference; timeout of wait returns NOT_READY (job not cancelled). `rea_result_json` uses length query (`dst=NULL`, capacity=0) then copy; `required` excludes terminator; never write partial bytes on BUFFER_TOO_SMALL. Release functions accept NULL, exactly once for non-null valid handle. Child handles retain required backing; results survive session close/release. Job release does not cancel unless explicitly documented. Engine/session release cannot free active owned work. Session close drains/cancels per policy and must not block on callback thread. Callback registration/removal, capability query, structured typed getters and result retain APIs are G5/G7 additions; no promise of exports not implemented.

ABI-03: Use reviewed unsafe boundary code; no unwind across C. Trap recoverable provider panic only where sound, retire affected state; abort/OOM not recoverable in-process. Error diagnostics redacted. Native headers generated via cbindgen and compared to golden layout/symbols. Test C, C++ RAII and managed consumers on actual targets. Rust ABI is not public foreign ABI.

### 9.3 Platform and integration qualification

| Target | Scope | Gate |
|---|---|---|
| x86_64-unknown-linux-gnu | Initial | pin glibc floor after native dependency resolution; test lowest supported distribution |
| aarch64-unknown-linux-gnu | Initial | physical ARM64, libc and NEON paths |
| x86_64-pc-windows-msvc | Initial | modern Windows 10/Server 2016 baseline proposal, actual UCRT/loader test |
| aarch64-apple-darwin | Initial | macOS deployment floor, signing, clean consumer |
| x86_64-apple-darwin | Initial separate slice | actual Intel build/runtime evidence |
| aarch64-linux-android / x86_64-linux-android | Later mobile | pinned NDK, API floor, JNI and physical ARM64 plus emulator |
| aarch64-apple-ios / aarch64-apple-ios-sim | Later mobile | Xcode/SDK floor, static linkage, device and simulator |
| Windows x86/ARM64, other mobile ABIs, WASM | Deferred | independently scoped compatibility |

OS/CPU support in Rust or a crate README does not prove integrated native support. [E01] Build baseline without unconditional AVX2; dispatch only on supported CPU features, test scalar and NEON paths. Device acquisition via platform APIs, not image-conversion crates. Provide C++ RAII, Python (thin C ABI or PyO3), .NET SafeHandle, JNI, Swift/Kotlin and Dart FFI only when declared profile has tested binding. Thin wrappers preserve exact bytes, IDs, lifetimes and callback rooting; no engine duplication.

## 10. Safety, resource governance and licensing

### 10.1 Initial limits (provisional defaults from blueprint)

| Limit | Default | Enforcement |
|---|---:|---|
| Encoded image input | 32 MiB | pre-admission |
| Decoded image | 24 MP | checked header and decoded extent |
| Document input | 128 MiB | pre-admission / streamed length |
| Pages | 100 | bounded iterator |
| Raster page | 24 MP | DPI/extent reservation |
| Queued jobs | 4 | session/global admission |
| Active capture workers | 2 | measured concurrency cost includes provider workers |
| SDK-accounted owned memory | 256 MiB | reserve before allocation, retained models/results charged |
| Isolated worker RSS target | 512 MiB | OS-enforced where available; measure process peak |
| Candidate observations | 256 per job | explicit partial/resource status on exhaustion |
| Recovery attempts | 8 per job | per-candidate admission counters |
| Configuration JSON | 256 KiB | before parse |
| JSON nesting | 32 | parse-time validation |
| Temporal history | 8 frames/observations per track | bounded total tracks and bytes |

These are design targets, not measured provider bounds. Also cap live sources, total tracks, callback queue, retained result handles and decompressed model/document data in the host policy; their exact limits must be frozen in G0 after sizing (do not silently choose unbounded). Host overrides cannot exceed compiled hard policy without approved profile revision. Distinguish owned accounting from actual RSS; opaque provider internal memory requires conservative reservations and process measurement. Global allocator OOM is not reliably recoverable. No silent downscale or truncation. Unavailable hard-isolation on a target means hard-deadline/hostile-document profile is not advertised unless an equivalent tested control exists.

### 10.2 Trust boundaries

| ID | Boundary | Mandatory control |
|---|---|---|
| SEC-01 | Input and parser | checked arithmetic, quotas, decompression limits, explicit format allowlist, fuzzing and malicious fixtures |
| SEC-02 | Native/untrusted worker | restricted local process where supported; no network, minimal file access/handles, wall/CPU/memory controls; kill and reap on hard expiry |
| SEC-03 | Provider output | validate sizes, geometry, encodings, transforms and status before trusting |
| SEC-04 | Model resources | signature/hash before parsing, allowlist operators/shapes, local verified paths, no implicit downloads |
| SEC-05 | Configuration | strict parsing and DAG validation; bounded immutable snapshots |
| SEC-06 | Result / callbacks | bounded retention and dispatch; lock-free callback invocation in sense of no held state locks; quiescent close |
| SEC-07 | Privacy | no raw payload/image/identity logs by default; opt-in host persistence; synthetic/redacted fixtures |
| SEC-08 | Unsafe | safe core where possible, reviewed foreign boundary, fuzz/Miri/sanitizers and unsafe invariant review |
| SEC-09 | Supply chain | exact sources, lock, signed package, Rust/native/model SBOM, no unreviewed security/licence exceptions |

### 10.3 Model manifest v1

A manifest is signed independently of the model code; canonical signed bytes are specified as the exact UTF-8 manifest payload within the signed envelope, not reserialized JSON. Validate key/algorithm and bounded envelope first, verify signature, then parse the authenticated payload, verify hash/size before loading. Required fields:

| Field | Contract |
|---|---|
| schemaVersion, modelId, revision, minSdkVersion | immutable versioned identity |
| sourceUrl, sourceRevision, conversionRevision | provenance of source and conversion |
| artifacts[] | relative safe paths, SHA-256, length, kind (weights/dictionary/auxiliary), licence ID and notice digest |
| inputContract | dtype, shape bounds, layout, normalization, color/resize |
| outputContract | tensor names/shapes, semantics, decoding/alphabet and geometry |
| backend | exact compatible runtime/adapter range, operator allowlist and thread/workspace bounds |
| evidenceIds | conformance and benchmark fixture references |
| entitlement/profile | allowed profile and required capabilities |
| signer | pinned key ID, algorithm EdDSA/Ed25519, signature over exact bytes |

Reject paths outside the model directory, symlink escapes, unknown key/algorithm, mismatched bytes, unsupported operator/shape or missing assets before preparation. Retain only qualified assets in offline release. RustO pinned README reports PP-OCRv6 as default; upstream Indra weight licence has restrictions and differs from wrapper summaries, so exclude Indra and its auxiliary models from baseline. [E10] Ocrs model licence must be reviewed separately from code. Never infer licence from framework or checkpoint family.

### 10.4 Commercial entitlements

LIC-01: Independently issued signed offline entitlements, standard JWS EdDSA with strict algorithm allowlist and pinned keys; use reviewed library or narrow verifier, not homegrown crypto. [E15] Payload contains issuer, audience/product, entitlement revision, features, optional lawful binding, validity, key ID and format version. Verify exact signing input before claims; reject duplicate fields, untrusted key hints and wrong product. SHA-256 is integrity, not authentication. Issuer private keys never ship.

LIC-02: Explicit activation/renewal only through host transport or separately approved TLS client; recognition must run disconnected with approved local entitlement and models. Define expiry for new jobs vs admitted jobs, grace policy, rollback detection limits and inability to guarantee immediate offline revocation. No recognized data transmitted. Test wrong signature, altered model, expired entitlement, offline first run, corrupted cache, key rotation and clock rollback. Commercial redistribution and authorized benchmark publication require actual agreement/legal review; do not reuse competitor keys/assets.

## 11. Qualification and competitive performance specification

### 11.1 Corpus and protocol

| Corpus / reference | Use |
|---|---|
| BarBeR, ArTe-Lab, Münster (rights checked) | localization and linear recognition; add exact payload labels |
| Independent Zint-generated vectors + physically printed symbols | subtype, ECI, raw bytes, quiet zones, inversion, negatives; Zint test-only |
| Karrach and industrial Data Matrix datasets | etched/damaged DPM; verify data rights |
| SmartDoc Challenge 1 | document geometry; split by video sequence |
| MIDV-2020 and synthetic identities | text and region extraction; not authenticity |
| Rights-cleared printed/multilingual OCR and physical labels | CER/WER/exact field correctness |
| Hayro regression corpus and independent known-content PDFs | native/visual fidelity, vector barcodes, crop/rotation, malicious and oversized inputs |

Freeze source rights, checksums, independent ground truth, strata, seeds and held-out split by physical object/document/device/sequence (not augmented frame). Include no-symbol negatives, near-valid decoys, identical payloads at distinct positions, clipping, glare, blur, scale, perspective, curved/damaged labels, mixed formats, malformed input, missing models, callback and queue saturation. Synthetic data complements rather than substitutes real captures. No post-hoc threshold changes or exclusion of timeouts/failures. Personal identity data redacted and legally sourced.

### 11.2 Benchmark configurations

| Run | Purpose |
|---|---|
| B01 | Tapirscan alone, explicit per-format configuration |
| B02 | Tapirscan + Barry, only qualified distinct routing |
| B03 | Tapirscan + AnyDCode structural recovery |
| B04 | Tapirscan + Barry + AnyDCode (ablation, not shipping default) |
| B05 | ZXing-C++ and rxing independently |
| B06 | Classical vs DPM/learned specialist, each separately |
| B07 | RustO RTen vs rusto-nn; Tiny FP32 vs Small/INT8/FP16 at exact weights |
| B08 | PDF Oxide native-only, Hayro visual, combined, native PDFium comparator |
| B09 | Full REA workflow, with and without cache/recovery/temporal policies |
| B10 | Authorized Dynamsoft C++ 3.6.6000, matching capabilities and entitlement |

Benchmark provider-only and end-to-end separately; include conversion, copies, preprocessing, queue, model load, parsing, FFI and output. Equal hardware, OS, governor, CPU/thread/memory budget, input bytes, format allowlist, recognition mode and timing boundaries. Record exact archive/hash, license mode, settings, provider versions and target. Alternate run order; distinguish cold/warm and sustained thermals. p50/p95/p99 first correct and all-symbol completion, timeouts/drops, RSS, allocations, model/package bytes, throughput, CPU, battery/thermal on mobile. Compare geometry IoU/corner error, exact byte recall, wrong reads, ECI fidelity, OCR CER/WER and whole-field identity accuracy. Calibrate confidence separately. Report paired 95% intervals clustered by physical source, counts and strata. Ensure adequate statistical power before declaring wins; if insufficient, preregister independent follow-up corpus. No average that hides a mandatory subtype regression.

### 11.3 Acceptance criteria (proposed, freeze before holdout)

| ID | Metric | Target / gate |
|---|---|---|
| BEN-01 | Required capability | 100% applicable release-profile requirement records pass; deferred not counted as supported |
| BEN-02 | Clean barcode | ≥99% per-required-variant exact recall; zero wrong payloads in clean set (report CI/count) |
| BEN-03 | Difficult barcode | ≥2 percentage points recall gain OR ≥20% lower warm p95 time-to-correct vs reference, no >1 point required-stratum recall regression; +5 points is stretch, not base requirement |
| BEN-04 | Negatives | proposed absolute false-read noninferiority margin 0.25 percentage point, no unacceptable absolute wrong-read rate; set domain-specific ceiling before corpus freeze |
| BEN-05 | OCR | Latin clean CER ≤2%; no >0.5 point regression and ≥1 point CER gain OR ≥20% p95 reduction; exact field/WER reported |
| BEN-06 | Document geometry | median polygon IoU ≥0.90; +0.03 IoU OR ≥20% p95 gain with ≤0.02 IoU regression |
| BEN-07 | Identity | 100% independent standards fixture conformance; holdout exact field/record accuracy and false acceptance; no silent inferred fields |
| BEN-08 | Continuous capture | ≥25% throughput gain OR ≥20% lower first-correct latency, matched accuracy/duplicates/missed changes |
| BEN-09 | Absolute reference warm p95 | barcode ≤250 ms; document ≤500 ms; printed OCR page ≤2500 ms, freeze dimensions/hardware |
| BEN-10 | Resource | reference two-worker peak RSS ≤512 MiB; target 20% lower matched RSS; package size and memory separately measured; optional profile exceptions preapproved |
| BEN-11 | Safety | zero unresolved reproducible crashes, hangs, races, UB or security-critical defects in qualified profiles |

A performance target is not a result. Establish superiority only after gates pass and comparative confidence intervals support the predeclared effect. Require noninferiority across all mandatory overlapping dimensions before marketing a profile-level win. Distinguish standard acceptance thresholds from stretch targets and optional feature breadth.

### 11.4 How the composition can outperform Dynamsoft

| Hypothesis | Mechanism | Evidence needed |
|---|---|---|
| H01 Less conversion work | provider-specific pixel cache; original RGBA path where useful, direct luma for others | end-to-end copy/CPU/p95 ablation |
| H02 Faster common reads | selected formats, reused worker-local scanner, inexpensive direct pass | matched exact recall and first-correct latency |
| H03 Higher hard-case recall | candidate-local recovery and structural/industrial specialists instead of all-engine rescans | per-condition marginal recall and wrong-read CI |
| H04 Better resource use | one CPU inference runtime, lazy verified models, bounded pipeline and provider thread budget | cold/warm RSS, package size and sustained throughput |
| H05 Faster PDF workloads | native object extraction with bounded visual fallback, no unjustified full-page work | native/visual coverage and both latency/RSS metrics |
| H06 Broader document intelligence | qualified multilingual OCR, table/cell/layout/nonplanar profile | separate feature conformance and accuracy |
| H07 Robust streams | geometry-aware track verification and bounded backpressure | missed-change, duplicate, false accept and throughput |
| H08 Distribution quality | explicit capability manifest, thin bindings and offline signed model packs | independent clean consumers, SBOM, offline and security tests |

Dynamsoft already uses several analogous optimizations; REA must demonstrate actual gains rather than cite architectural resemblance. Do not make a universal faster-than claim. The biggest uncertain advantage is specialized neural barcode restoration; begin with measured classical residuals and fund models only when a material gap remains.

## 12. Build, DevSecOps and release gates

The target repository uses an exact approved stable toolchain, Cargo resolver 3, committed lock and feature-specific offline build. No actual Cargo.lock is supplied by this specification. Generate after provider harness resolves and audit every node. Capture exact target, feature graph, native artifacts and model rights in a dependency lock/evidence register. Resolve RustO 0.4.1 adapter compatibility separately from Ocrs RTen version; do not force incompatible versions into one runtime or bundle two inference engines unintentionally.

| Control | Candidate tools / evidence |
|---|---|
| Format and static checks | rustfmt, Clippy; feature/target-specific tests |
| Unit, property and concurrency | nextest, proptest, loom where applicable |
| Malformed input and unsafe | cargo-fuzz, Miri where supported, native sanitizers; ≥30 min per public boundary harness per RC plus scheduled long runs |
| ABI and package | generated header, symbol/layout tests, independently installed consumers |
| Benchmark | Criterion + end-to-end CLI, pinned corpus and raw logs |
| Advisory/licence/source review | cargo-deny, cargo-vet, cargo-audit; native and model manual evidence |
| Inventory/provenance | cargo-auditable, CycloneDX, native/model SBOM; signed manifests/Sigstore |
| CI | pinned actions, least privilege, no signing secrets in untrusted PR jobs |

Use the [Cargo resolver docs](https://doc.rust-lang.org/cargo/reference/resolver.html), [Rust Fuzz Book](https://rust-fuzz.github.io/book/cargo-fuzz.html), [cargo-vet](https://mozilla.github.io/cargo-vet/), [cargo-deny](https://github.com/EmbarkStudios/cargo-deny), [CycloneDX](https://github.com/CycloneDX/cyclonedx-rust-cargo), [Sigstore](https://docs.sigstore.dev/cosign/signing/signing_with_blobs/) and exact approved versions. No unreviewed critical advisories; exceptions require documented scope, owner, expiry and explicit release approval. Include native binaries, model weights, dictionaries, fonts and data licences. Rebuild twice and compare or explain nondeterministic metadata. Verify offline install and tamper rejection.

## 13. Implementation sequence and agent execution contract

| Gate | Deliverable | Exit evidence |
|---|---|---|
| G0 | Dependency/provider qualification harness and decision register | actual toolchain, exact lock/feature graph, licenses, model hashes, per-target build feasibility, baseline corpus |
| G1 | Native vertical slice | encoded/raw image → barcode bytes/geometry/status through Rust and experimental C ABI; malformed input/ownership tests |
| G2 | Recognition and adaptive recovery | version-specific variants, OCR/model tests, metadata, candidate ablations |
| G3 | Document/PDF/TIFF | geometry and visual/native coverage, bounded multipage, isolation |
| G4 | Semantics and identity | independent standards vectors, parser-only pathways, privacy/rights review |
| G5 | Router/streams | DAG/schema tests, cancellation, backpressure, snapshots, temporal and intermediate contracts |
| G6 | Hardening and optional profiles | fuzz/security/resource tests, qualified specialist gains |
| G7 | Commercial packaging | stable ABI, actual targets/bindings, offline entitlement/model install, complete SBOM |
| G8 | Release | frozen holdout evaluation, approved competitor comparison, signed artifacts, independent acceptance |

### 13.1 Machine-readable work items

Each agent task SHALL be small, bounded by a current requirement and have a test-first acceptance condition. A work item record has the following fields (schema to be materialized in repo at G0):

```json
{
  "id": "G1-IMG-01",
  "requires": ["IMG-01", "API-01", "SEC-01"],
  "dependsOn": ["G0"],
  "deliverable": "Validated single-plane borrowed frame input",
  "tests": ["valid_padded_stride", "reject_overflow", "reject_short_buffer", "reject_zero_dimension"],
  "evidence": [],
  "status": "planned"
}
```

Agent rules: (1) Read this normative specification and exact upstream release docs before implementation. (2) Implement one contract test first, then the simplest correct adapter or first-party code. (3) Never invent an upstream API, version, model hash, result field or benchmark. (4) If a gate fails, mark BLOCKED with evidence and evaluate next approved route; do not relax requirements or download unreviewed assets. (5) Record architectural decisions and changes to requirements; maintain traceability. (6) Do not build all optional providers merely because they appear in Appendix A. (7) No changes to historical source ratings without a separate audit record. (8) No performance claim without raw evidence and review.

### 13.2 Dependency and release evidence record

```json
{
  "requirementId": "BAR-01",
  "capabilityId": "barcode.microqr.m1",
  "profile": "barcode-cpu",
  "target": "x86_64-unknown-linux-gnu",
  "candidate": {"package": "tapirscan", "version": "1.7.0", "source": "https://crates.io/crates/tapirscan", "checksum": null, "features": []},
  "modelHashes": [],
  "contractTestIds": ["microqr_m1_exact_payload"],
  "evidenceLevel": "DOC",
  "status": "pending",
  "buildLog": null,
  "testLog": null,
  "benchmarkLog": null,
  "rightsApproval": null,
  "reviewer": null
}
```

Null and empty fields deliberately identify pending qualification, not fabricated proof. `passed` requires exact artifacts and BUILD/TEST/LEGAL evidence; competitive claim additionally BENCH evidence. Hash/version references identify immutable logs. Release inventory is generated from approved evidence only, not from catalogue or marketing text. Never treat `DOC` as `TEST`.

## 14. Risk and decision register

| ID | Risk / unresolved capability | Status | Required mitigation / owner role |
|---|---|---|---|
| R01 | Tapirscan and Barry recent releases; little independent maturity evidence | Open | recognition lead: pinned conformance, ablations and mature comparator |
| R02 | Barry MSRV 1.99.1, 1.0.0 yanked | DOC resolved; build pending | build lead: exact 1.1.0 on Rust 1.100.1; target proof |
| R03 | Tapirscan no in-process hard timeout | Open | runtime lead: isolated worker or soft deadline profile |
| R04 | GS1 Composite/postal advertised but variant correctness and metadata untested | Open | barcode lead: exact opt-ins, linkage and real-image conformance |
| R05 | Legacy ECC, Patch Code, two-track Pharmacode and unqualified variants | Deferred | research lead: independent documented route before advertisement |
| R06 | Neural barcode trained models missing | Open research | ML lead: residual corpus and independent rights-cleared training; runtime is not model |
| R07 | RustO/RTen exact graph and model licensing | Open | ML/release leads: explicit PP-OCR, compatible adapter, reject Indra; audit Ocrs weights |
| R08 | Regional SA licence, magstripe, French ID, OCR-B and VIN variants | Open/deferred by profile | semantic lead: standards/legal and conformance; no invented fields |
| R09 | PDF region-render actual savings and visual fidelity | Open | PDF lead: viewport/render tests; full bounded render fallback |
| R10 | Native and mobile build/platform parity | Open | integration lead: target matrix and clean installed consumers |
| R11 | Hostile input isolation and true RSS limits | Open | security lead: OS enforcement tests, refuse unsupported hard guarantees |
| R12 | Licence/benchmark rights and full vendor archive inventory | Open | legal/release leads: authorized copy, hash, terms and comparison permission |
| R13 | Confidence calibration, grid inference and temporal policies | Open | runtime/quality leads: own algorithms and held-out evidence |
| R14 | All 271 entries are not runtime candidates; some versions unverified | Known | release lead: retain research register, resolve only selected candidates |
| R15 | Full comparative superiority | Not established | performance lead: execute §11; independent review before claim |

**Go decision:** implement G0 and G1 now. **No-go:** production shipment, full parity claims and outperformance claims until relevant gates pass. Prefer scope reduction with explicit unsupported capability to unverifiable promises.

## 15. Evidence registry and document validation

| Evidence ID | Primary source(s) | Supports / limitation |
|---|---|---|
| E01 | [Rust 1.100.1 release](https://blog.rust-lang.org/2026/11/27/Rust-1.100.1/); [Cargo edition resolver](https://doc.rust-lang.org/stable/edition-guide/rust-2024/cargo-resolver.html); [platform support](https://doc.rust-lang.org/rustc/platform-support.html); [Arc](https://doc.rust-lang.org/stable/std/sync/struct.Arc.html) | Current stable candidate and target tiers, not dependency build proof |
| E02 | [Dynamsoft C++ releases](https://www.dynamsoft.com/capture-vision/docs/server/programming/cplusplus/release-notes/cpp-3.html); [download-bearing guide](https://www.dynamsoft.com/capture-vision/docs/server/programming/cplusplus/user-guide/document-scanner.html) | C++ 3.6.6000, July changes; archive not downloaded or hashed |
| E03 | [Architecture](https://www.dynamsoft.com/capture-vision/docs/core/architecture/); [Router](https://www.dynamsoft.com/capture-vision/docs/server/programming/cplusplus/api-reference/capture-vision-router/capture-vision-router.html); [parameters](https://www.dynamsoft.com/capture-vision/docs/core/parameters/file/) | Public orchestration contract, not private implementation |
| E04 | [Image source](https://www.dynamsoft.com/capture-vision/docs/server/programming/cplusplus/api-reference/core/basic-structures/image-source-adapter.html); [multi-frame filter](https://www.dynamsoft.com/capture-vision/docs/server/programming/cplusplus/api-reference/utility/multi-frame-result-cross-filter.html); [parser types](https://www.dynamsoft.com/code-parser/docs/server/programming/cplusplus/api-reference/code-type.html) | Streaming and semantic surface |
| E05 | [Linux x64 files](https://github.com/Dynamsoft/capture-vision-cpp-samples/tree/main/Dist/Lib/Linux/x64); [Windows x64 files](https://github.com/Dynamsoft/capture-vision-cpp-samples/tree/main/Dist/Lib/Windows/x64); [Legal.txt](https://raw.githubusercontent.com/Dynamsoft/capture-vision-cpp-samples/main/Legal.txt) | Observed filenames and code attributions in mutable repo, not archive linkage or exact versions |
| E06 | [Models](https://github.com/Dynamsoft/capture-vision-cpp-samples/tree/main/Dist/Models); [MRZ example](https://www.dynamsoft.com/capture-vision/docs/server/programming/cplusplus/user-guide/mrz-scanner.html) | Observed asset names, not weights or architectures |
| E07 | [Tapirscan v1.7.0 tag](https://github.com/kleinicke/tapirscan/releases/tag/v1.7.0); [pinned format matrix](https://github.com/kleinicke/tapirscan/blob/v1.7.0/docs/FORMATS.md); [pinned Rust README](https://docs.rs/crate/tapirscan/1.7.0/source/README.md) | Exact opt-ins, MSRV 1.91, synchronous no timeout, worker-local reuse and RGBA tradeoff. Composite CC-A/B/C documented but weak short CC-A rows, synthetic perspective limits; no independent recall proof. |
| E08 | [Barry registry](https://crates.io/crates/barry); [1.1.0 manifest](https://docs.rs/crate/barry/1.1.0/source/Cargo.toml); [GrayFrame](https://docs.rs/barry/1.1.0/barry/struct.GrayFrame.html); [RegionDecoder](https://docs.rs/barry/latest/barry/struct.RegionDecoder.html) | 1.0.0 yanked, 1.1.0 MSRV 1.99.1; grayscale strided views, separate budgets. Check pinned region API at build. |
| E09 | [Kornia 0.2.0 manifest](https://docs.rs/crate/kornia-imgproc/0.2.0/source/Cargo.toml); [Kornia processing](https://docs.rs/kornia/latest/kornia/imgproc/); [imageproc 0.27 manifest](https://docs.rs/crate/imageproc/0.27.0/source/Cargo.toml) | Kornia MSRV 1.89; imageproc 1.87.0; Context7 current docs not exact 0.2.0, so check signatures on pin |
| E10 | [RustO 0.4.1 README](https://docs.rs/crate/rusto-rs/0.4.1/source/README.md); [rusto-rten manifest](https://docs.rs/crate/rusto-rten/0.4.1/source/Cargo.toml); [Indra licence](https://huggingface.co/datalab-to/indra-ocr/blob/main/LICENSE) | Tiny FP32 default at pin; RTen ^0.27.0 adapter; local model setup; Indra restricted and excluded. Wrapper summary not authoritative for weights. |
| E11 | [Ocrs](https://github.com/robertknight/ocrs); [TextChar](https://docs.rs/ocrs/latest/ocrs/struct.TextChar.html); [OAR model matrix](https://github.com/GreatV/oar-ocr/blob/main/docs/models.md) | Character geometry and optional advanced profiles; exact licence/runtime/coverage pending |
| E12 | [PDF Oxide 0.3.78 API](https://docs.rs/pdf_oxide/0.3.78/pdf_oxide/document/struct.PdfDocument.html); [scoped extraction](https://pdf.oxide.fyi/rust/docs/guides/scoped-extraction); [Hayro 0.10.0](https://docs.rs/hayro/0.10.0/hayro/); [render_into](https://docs.rs/hayro/0.10.0/hayro/fn.render_into.html) | Native rectangle text filter is not raster crop; render_into viewport does not guarantee proportional work savings. |
| E13 | [GS1 engine](https://github.com/gs1/gs1-syntax-engine); [GS1 API](https://gs1.github.io/gs1-syntax-engine/); [GS1 standards](https://ref.gs1.org/standards/genspecs/); [syntax resource](https://ref.gs1.org/tools/gs1-barcode-syntax-resource/) | Syntax engine processes already-decoded data, not optical decoder or certification; version dictionary and tests |
| E14 | [ICAO 9303](https://www.icao.int/publications/pages/publication.aspx?docnum=9303); [mrz](https://docs.rs/crate/mrz/0.9.1); [AAMVA crate](https://crates.io/crates/aamva); [Aadhaar crate](https://crates.io/crates/aadhaar-offline-kyc); [UIDAI](https://uidai.gov.in/en/aadhaar-paperless-offline-e-kyc) | Domain parser candidates; legal and standards conformance pending |
| E15 | [JWS RFC 7515](https://www.rfc-editor.org/rfc/rfc7515); [EdDSA RFC 8037](https://www.rfc-editor.org/rfc/rfc8037); [Ed25519 verifier](https://docs.rs/ed25519-dalek/latest/ed25519_dalek/struct.VerifyingKey.html) | Proposed entitlement verification primitives; actual crypto implementation audit pending |
| E16 | [Dynamsoft licensing FAQ](https://www.dynamsoft.com/license-server/docs/about/licenseFAQ.html); [license types](https://www.dynamsoft.com/license-server/docs/about/licenseTypes.html) | Offline licensing modes, actual contract rights required |
| E17 | [AnyDCode](https://github.com/KarpelesLab/anydcode); [DPMRead](https://github.com/aharjajarvi/dpmread/releases); [ZXing-C++](https://github.com/zxing-cpp/zxing-cpp); [rxing](https://github.com/rxing-core/rxing); [datamatrix](https://github.com/jannschu/datamatrix-rs) | Structural decoding vs image localization, DPM specialist, comparator routes; variant-level conformance pending |
| E18 | [doc-quad](https://docs.rs/crate/doc-quad/0.1.1); [DocAligner](https://github.com/DocsaidLab/DocAligner); [YuNet](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet); [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | Document and optional model candidates, actual artifact rights pending |

Research performed: Exa multi-step agent and primary-source retrieval; Context7 resolved Tapirscan (`/kleinicke/tapirscan`, v1.7.0), Kornia (`/websites/rs_kornia`, latest served instead of requested 0.2.0), and Rust standard library (`/websites/doc_rust-lang_stable_std`). RustO lookup returned unrelated Rust entries; exact RustO docs/manifest were checked via Exa instead. Open internet search checked official Rust/Cargo and Dynamsoft material, and upstream GitHub release tags, source manifests and docs were used. Earlier research and local source documents were reconciled. No independent compilation of any candidate, model downloads, native binary inspection, licence clearance or runtime benchmarks were performed. Rust/Cargo were not available in the local review environment.

### 15.1 Validation performed on this document

| Check | Result |
|---|---|
| Source files opened directly | 3 Markdown files; file-search retrieval returned no results |
| Historical candidate rows preserved (six source columns) | 271/271, exact content and order |
| Historical candidate categories | 24; descending scores checked per category |
| Historical capability mapping rows | 165; 570 score/ID references checked; all matched source IDs and ratings |
| Direct mapping coverage | 128/271 distinct catalogue IDs; others are inventoried by disposition, not falsely called capability-level mappings |
| Workflow/result JSON | 2 Draft 2020-12 schemas checked; both examples validate; 6 structural negative examples rejected |
| C ABI header | C11 and C++17 syntax checked with local C/C++ compilers, warnings treated as errors; no ABI binary or linkage test |
| Provider build and runtime qualification | Not performed; Rust/Cargo absent |
| Comparative benchmark / licence clearance | Not performed |

Structural schema validation does not prove semantic DAG, model, ABI lifetime or runtime behavior. These remain implementation tests. Source hashes below identify the exact local research inputs, not approved release artifacts.

| Local source | SHA-256 |
|---|---|
| `REA-Capture-Vision-SDK-Final-Blueprint(1).md` | `f9386462a5ce78c27f2666dc5005922d09e051d41aa362ab4b3a530c0b98b583` |
| `REA-SDK-Expanded-Ranked-Dependency-Catalogue (1).md` | `70290cd7771df750e3bc483e0f748ec47a9119ea9b3bef89141d728f6cae4c24` |
| `REA-Dynamsoft-Competitive-Architecture-Addendum.md` | `71da7fe164baf3fe658a910f1f01f3627b59a35e64a8e90a29ce6b3f2b28caed` |

## Appendix A. Complete ranked candidate register (historical, non-normative)

Every original candidate is retained, including build/test tools, standards, data, excluded and reference-only items. This is the 10 December 2026 research snapshot, **not a lockfile or current licence approval**. Normative §§5–7 override outdated route assumptions. Rust 1.100.1 and explicit RTen compatibility decisions are in the main text. `S` selected trial, `C` complement, `A` alternative, `Q` research, `T` tool/standard/target, `X` excluded/reference. Original category ranking and rating are preserved. `[B]` blueprint/prior inventory, `[N]` new, `[P]` prior non-selected. `NV` latest stable not verified; `N/A` no software version; `P` portable Rust source expected to build but not verified; `A` all five OS (conditional); `D` Linux/macOS/Windows; `A-native` native toolchains required; `A-official` upstream documents OS coverage; `H` host tool; `Mdl` model; `U` unknown; `*` conditional; `L/M/W` Linux/macOS/Windows. Models, data, services and standards do not have crate-style versions. Architecture support is candidate evidence, never actual REA qualification.

### A.1 Core language and runtime

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 01.01 | Rust (Edition 2024) [B] | Rust ownership, memory safety, native ABI-compatible exports, static/dynamic libraries, SIMD and concurrency; primary engine language. | Edition 2024; compiler NV | A | [Official / source](https://doc.rust-lang.org/rustc/platform-support.html) | 10/10 | S: primary language |
| 01.02 | rustc [B] | Rust compiler; native code generation, target features and cross compilation. | NV | H→A | [Official / source](https://www.rust-lang.org/tools/install) | 10/10 | C: pin stable compiler; check maximum MSRV |
| 01.03 | Rust std [B] | Threads, synchronization, allocation, I/O, collections and platform abstraction. | Matches rustc | A | [Official / source](https://doc.rust-lang.org/std/) | 10/10 | C: allocation, ownership and synchronization |
| 01.04 | C++ [N] | Native high-performance kernels, existing CV libraries, SIMD and ABI adapters; use only for justified exceptions. | C++23 standard; compiler dependent | A | [Official / source](https://isocpp.org/) | 7/10 | Q: isolated native bridges |
| 01.05 | C [N] | Small portable native libraries, stable interface boundary, low-level codec or parser integration. | C23 standard; compiler dependent | A | [Official / source](https://www.open-std.org/jtc1/sc22/wg14/) | 7/10 | C: stable C ABI and GS1 bridge |
| 01.06 | Zig [N] | Cross-compilation, native C/C++ interop and potential isolated kernels; not a replacement for Rust baseline. | NV | H→A | [Official / source](https://ziglang.org/download/) | 5/10 | Q: cross-toolchain alternative |

### A.2 Image decoding and encoding

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.3 Image processing and computer vision

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.4 Barcode recognition and decoding

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.5 OCR and text recognition

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.6 Neural inference engines

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.7 Neural models and model assets

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.8 Document detection and normalization

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 08.01 | doc-quad [B] | Initial page quadrilateral detection and geometry; combine with Kornia perspective correction. | 0.1.1 | P | [Official / source](https://crates.io/crates/doc-quad) | 9/10 | S: classical document quad detector trial |
| 08.02 | Kornia (shared) [B] | Contours, perspective, remap, resize and morphology; reuse selected imaging dependency. | 0.2.0 crates | P | [Official / source](https://github.com/kornia/kornia-rs) | 9/10 | C: rectification and enhancement |
| 08.03 | DocAligner (shared) [B] | Neural corner detection for difficult pages; model runtime integration. | NV | Mdl | [Official / source](https://github.com/DocsaidLab/DocAligner) | 8.5/10 | A: learned corner detector |
| 08.04 | OAR-OCR [B] | Advanced layout, tables, cell structures, rectification and OCR integration. | 0.11.2 | P/native EPs | [Official / source](https://crates.io/crates/oar-ocr) | 8.5/10 | Q: advanced layout/reading-order extension |
| 08.05 | UVDoc (shared) [B] | Nonplanar dewarping; use only if geometry and recognition benefits justify cost. | NV | Mdl | [Official / source](https://github.com/tanguymagne/uvdoc) | 8.4/10 | Q: nonplanar correction |
| 08.06 | OpenCV document pipeline [N] | Contours, Canny, thresholding, Hough transforms, homography and perspective warp for custom page detection. | OpenCV NV | A-native | [Official / source](https://docs.opencv.org/) | 7.5/10 | A: native reference pipeline |
| 08.07 | DocTr [N] | Learned document geometric and illumination correction; export model, qualify speed and rights. | NV | Mdl | [Official / source](https://github.com/fh2019ustc/DocTr) | 7/10 | Q: learned rectification research |
| 08.08 | Docling [N] | Document conversion, page layout, tables and reading order; useful comparison/reference, Python/native stack not baseline. | NV | D* | [Official / source](https://github.com/docling-project/docling/releases) | 6.8/10 | X: separate heavy document profile/reference |

### A.9 PDF and multipage processing

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 09.01 | PDF Oxide (pdf_oxide) [B] | Native PDF text, glyphs, coordinates, images, paths, metadata and editing; feature-gated rendering/OCR; keep native extraction and visual truth separate. | 0.3.78 | P/native optional | [Official / source](https://crates.io/crates/pdf_oxide) | 9.4/10 | S: native PDF content extraction |
| 09.02 | Hayro [B] | Pure Rust CPU PDF rasterizer and interpretation, vector graphics, text, images; regression-based coverage; test encryption/fonts/blend edge cases. | 0.10.0 (Dec 7) | P | [Official / source](https://crates.io/crates/hayro) | 9.3/10 | C: visual render fallback |
| 09.03 | tiff (shared) [B] | Multipage TIFF/BigTIFF, incremental decoding and page processing. | 0.11.3 | P | [Official / source](https://crates.io/crates/tiff) | 9/10 | C: multipage TIFF path |
| 09.04 | pdfium-render [N] | Rust PDFium binding; render pages, text extraction, images, annotations and manipulation; native library per target. | 0.9.7 | A-native* | [Official / source](https://crates.io/crates/pdfium-render) | 8.5/10 | A: native PDFium binding fallback |
| 09.05 | lopdf [N] | Rust PDF object parsing, editing, writing, content streams and metadata; not a full rasterizer. | 0.48.0 | P | [Official / source](https://crates.io/crates/lopdf) | 8/10 | A: object-level parsing/editing alternative |
| 09.06 | pdf-extract [N] | Rust PDF text extraction; lighter alternative for text-only workloads; test reading order and geometry gaps. | 0.12.1 | P | [Official / source](https://crates.io/crates/pdf-extract) | 7.5/10 | A: text extraction reference |
| 09.07 | PDFium [N] | Native Chromium PDF engine, rendering, text, forms and PDF manipulation; commercial-friendly source but native assets and build review. | Commit-based; NV | A-native* | [Official / source](https://pdfium.googlesource.com/pdfium/) | 7.5/10 | A: native renderer/parser reference |
| 09.08 | MuPDF [N] | Fast native PDF/XPS/e-book renderer, extraction and forms; AGPL or commercial licensing, isolate evaluation. | NV | A-native | [Official / source](https://mupdf.com/) | 6.5/10 | X: licence-sensitive native fallback |

### A.10 Standards parsing and identity intelligence

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.11 Serialization, configuration and diagnostics

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.12 Concurrency and execution

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 12.01 | Rust std (shared) [B] | Threads, locks, atomics, Arc and scoped execution; central resource policy. | Matches rustc | A | [Official / source](https://doc.rust-lang.org/std/sync/) | 10/10 | S: owned workers and synchronization |
| 12.02 | crossbeam-channel [B] | Bounded/unbounded MPMC queues, select, timeouts; use bounded channels for backpressure. | 0.5.17 | P | [Official / source](https://crates.io/crates/crossbeam-channel) | 9.8/10 | C: bounded pipeline queues |
| 12.03 | Rayon [B] | Data-parallel iterators and work stealing; controlled worker pools for measured CPU loops. | 1.12.0 | P | [Official / source](https://crates.io/crates/rayon) | 9/10 | Q: measured CPU kernels; avoid nested pools |
| 12.04 | parking_lot [N] | Alternative mutex/RwLock/Condvar primitives; benchmark and avoid unnecessary synchronization layer. | 0.13.0 | P | [Official / source](https://crates.io/crates/parking_lot) | 8.5/10 | A: synchronization primitive alternative |
| 12.05 | flume [N] | MPMC bounded channels and async integration; alternative, not additional queue runtime. | 0.12.0 | P | [Official / source](https://crates.io/crates/flume) | 8/10 | A: channel alternative |
| 12.06 | Tokio [N] | Async I/O, networking, task scheduling, timers and cancellation patterns; optional activation/service layer, not recognition baseline. | 1.54.1 | P; features vary | [Official / source](https://crates.io/crates/tokio) | 7.5/10 | Q: optional asynchronous host transport |

### A.13 Cryptography, security and licensing

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 13.01 | ed25519-dalek [B] | Ed25519 key and signature verification/signing; manifests and offline entitlements. Audit underlying curve25519 version/advisories. | 3.0.0 | P | [Official / source](https://crates.io/crates/ed25519-dalek) | 9.8/10 | S: entitlement and manifest signatures |
| 13.02 | sha2 [B] | SHA-224/256/384/512 hashing, content integrity and digest verification. | 0.11.3 | P | [Official / source](https://crates.io/crates/sha2) | 9.8/10 | C: SHA-256 content integrity |
| 13.03 | zeroize [N] | Explicit sensitive-buffer erasure primitives; minimizes residual secrets but not a general privacy guarantee. | 1.9.2 | P | [Official / source](https://crates.io/crates/zeroize) | 9/10 | C: secret erasure when secrets actually owned |
| 13.04 | Host-provided transport [B] | Host integration for explicit activation/renewal; keeps recognition offline and minimizes SDK networking. | N/A interface | A (host implementation) | [Official / source](https://doc.rust-lang.org/std/) | 8.8/10 | S: host transport preferred for explicit activation |
| 13.05 | rustls [B] | TLS client/server, certificate verification and provider abstraction for explicit activation only. | 0.23.48 | P/native crypto provider | [Official / source](https://crates.io/crates/rustls) | 8.8/10 | A: native TLS transport if required |
| 13.06 | ring [N] | Cryptographic primitives including signatures, hashes and AEAD; native assembly/build requirements. | 0.17.14 | A-native* | [Official / source](https://crates.io/crates/ring) | 8/10 | A: alternate crypto implementation |
| 13.07 | jsonwebtoken [N] | JWT/JWS handling and validation; verify EdDSA provider and pin algorithm, no untrusted key selection. | 12.0.0 | P/native provider | [Official / source](https://crates.io/crates/jsonwebtoken) | 7.8/10 | Q: JWS adapter; strict algorithms and claims |
| 13.08 | libsodium [N] | Native cryptography library including Ed25519, AEAD and password hashing; optional FFI fallback, not needed with approved Rust primitives. | 1.0.22 | A-native | [Official / source](https://libsodium.gitbook.io/doc/) | 7/10 | A: native crypto alternative |

### A.14 Foreign function interfaces and language bindings

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.15 Build and compiler tooling

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.16 Testing and verification

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.17 Benchmarking and performance measurement

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
|---|---|---|---|---|---|---:|---|
| 17.01 | Criterion [B] | Statistical Rust microbenchmarks, latency distributions, regression detection and throughput. | 0.8.2 | H | [Official / source](https://crates.io/crates/criterion) | 9.7/10 | T: kernel latency benchmarking |
| 17.02 | End-to-end CLI harness [B] | Measure full capture workflow, timeouts, correct reads, RSS and p50/p95/p99 on matched corpus. | Internal; TBD | A (target runner) | [Official / source](https://doc.rust-lang.org/cargo/commands/cargo-run.html) | 9.7/10 | T: full pipeline comparative harness |
| 17.03 | Dynamsoft Capture Vision C++ [B] | Competitive reference for feature coverage and matched latency/accuracy; proprietary, not linked into production. | Blueprint inspected 3.6.5000.261029; latest NV | Vendor matrix NV | [Official / source](https://www.dynamsoft.com/capture-vision/docs/core/introduction/) | 9/10 | X: licensed competitive baseline only |
| 17.04 | iai-callgrind [N] | Instruction-level regression measurement and Callgrind-based profiling; best on supported Linux hosts. | NV | L primarily | [Official / source](https://github.com/iai-callgrind/iai-callgrind/releases) | 8.8/10 | T: instruction count regression |
| 17.05 | Google Benchmark [N] | C++ microbenchmarks for native provider comparisons, counters and timing. | NV | H | [Official / source](https://github.com/google/benchmark/releases) | 8.5/10 | T: native reference microbenchmarks |
| 17.06 | perf [N] | Linux hardware counters, sampling, cache misses and CPU profiling. | Kernel/tool version | L | [Official / source](https://perf.wiki.kernel.org/) | 8.5/10 | T: Linux profiling |
| 17.07 | Instruments [N] | Apple CPU, allocations and energy profiling for macOS and iOS applications. | Xcode dependent | M→iOS/M | [Official / source](https://developer.apple.com/xcode/) | 8.5/10 | T: macOS profiling |
| 17.08 | OmniDocBench [B] | Document parsing benchmark corpus and evaluation metrics; not executable production dependency. | Dataset snapshot NV | Data | [Official / source](https://github.com/opendatalab/OmniDocBench) | 8/10 | T: document OCR benchmark corpus |

### A.18 Supply-chain security and DevSecOps

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.19 Native platform and system dependencies

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.20 Hardware acceleration technologies

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.21 Evaluation datasets and reference assets

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.22 Standards and specification dependencies

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.23 Explicitly excluded or non-selected dependencies (reference-only rankings)

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

### A.24 Engineering and research tools

| ID | Dependency | Purpose + Full Capabilities | Version observed (historical snapshot) | Architecture support | Link | Rating | REA disposition |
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

## Appendix B. Historical capability mapping (non-normative traceability)

The original mapping is retained for auditability, including all 165 rows and their ranked references. It is intentionally **historical**, not an instruction to use a contradicted route. When consuming this document, use §§2, 5–11 and the following correction register first. Two routes in this appendix may be complementary, shared wrappers, first-party implementation, or research gaps rather than two verified independent substitutes. The full catalogue above provides all 271 entries; only a subset is directly mapped here.

| Correction | Superseding decision |
|---|---|
| B-ERR-01 | Tapirscan v1.7.0 tagged format matrix supersedes older cached format lists: direct Micro QR, MicroPDF417, postal, GS1 Composite CC-A/B/C, rMQR, DotCode and other advertised opt-ins. Primary route in §6.2; verify limits and actual conformance. |
| B-ERR-02 | Barry is justified by measurable region/recovery/metadata value, not automatically by Micro QR/MicroPDF417 coverage. Use 1.1.0 trial, not yanked 1.0.0. |
| B-ERR-03 | No mandatory grayscale conversion; original RGB/RGBA/luma selected by provider. |
| B-ERR-04 | Separate direct substitutes from complements and wrappers. Zlib/TIFF/PNG transitive sharing is not independence; rustls is not HTTP, postcard is not JSON or FlatBuffers, runtime is not protobuf or a trained model, SIMD is not CPU topology. |
| B-ERR-05 | RustO pinned default Tiny FP32 verified; explicit model still required. rusto-rten 0.4.1 declares RTen ^0.27.0; do not force standalone 0.28.0. |
| B-ERR-06 | PDF native scoped text filtering and viewport rendering are distinct; no assumed proportional region-render savings. |
| B-ERR-07 | Candidate scores are screening only; no release until mandatory gates. |
| B-ERR-08 | Resource defaults, soft vs hard deadline, retained buffer charges and noninterruptible providers follow normative §§8–10. |

### B.1 Capture, shared vision and orchestration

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

### B.2 Barcode coverage and difficult conditions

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

### B.3 OCR, neural assets and identity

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

### B.4 Documents, PDF, semantics and delivery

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

### B.5 All 21 Dynamsoft model artifacts — alternative routes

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

### B.6 All 19 attributed third-party projects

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

### B.7 All 13 observed native modules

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

---

**End of specification — REA-SDK-IAQ-001, revision 1.0.**
