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
