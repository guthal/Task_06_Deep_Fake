# Detection & Provenance Results

## Artifact Files Examined

| Artifact | Path | Format | Duration |
|---|---|---|---|
| Attempt #1 (Audio) | `artifacts/attempt_01_synthetic_AI-GENERATED.mp3` | MP3, 128kbps, 44.1kHz mono | 2:26 |
| Attempt #2 (Video) | `artifacts/attempt_02_synthetic_AI-GENERATED.mp4` | MP4, H.264 1080p, AAC 128kbps stereo | 2:14 |

---

## Check A: C2PA Metadata Analysis

### Attempt #1 — C2PA PRESENT ✅

ElevenLabs embedded a valid C2PA content credential inside the MP3's ID3v2 tag as a **GEOB (General Encapsulated Object) frame** with MIME type `application/c2pa`.

| Field | Value |
|---|---|
| Software Agent | `ElevenLabs` |
| Digital Source Type | `trainedAlgorithmicMedia` (IPTC vocabulary) |
| Claim Generator | `c2pa-rs` v0.89.0 (Rust C2PA library, Content Authenticity Initiative) |
| Instance ID | `xmp:iid:1a72581e-1e90-4661-8c1e-039c6f8760dc` |
| Manifest ID | `urn:c2pa:893fad57-9463-455c-b82b-ef7cc75975cd` |
| X.509 Chain | Eleven Labs Inc. → DigiCert Document Signing CA → DigiCert |
| Assertions | `c2pa.actions.v2` (creation), `c2pa.hash.data` (integrity), `stds.schema-org.CreativeWork` (author) |
| Signature | Present and cryptographically signed |

**Verdict:** The MP3 cryptographically self-identifies as AI-generated. A valid X.509 certificate chain from DigiCert authenticates Eleven Labs Inc. as the signing entity. Any C2PA verifier can read this.

### Attempt #2 — C2PA NOT FOUND ❌

The screen-recorded MP4 contained no C2PA manifest:

- No `jumb` / `jumbf` / JUMBF container boxes
- No C2PA UUID markers (`d8f0d8d0` byte sequence absent)
- No ElevenLabs or C2PA literal strings in binary

What WAS found:
- Two uuid boxes: Microsoft HEVC decoder info, Microsoft Game DVR metadata
- Window title string in udta box: `"HeyGen - Video Agent - Google Chrome"`
- Encoder tag: `"AVC Coding"` via Microsoft Game DVR

**Verdict:** Screen recording via Xbox Game Bar stripped any original C2PA credentials. The re-encoding process introduced its own forensic metadata — the window title leak and Game DVR tags permanently identify the capture method.

---

## Check B: LLM-Based Transcript Detection

A separate LLM instance was given the **script only** (no audio/video, no context about its provenance) and asked: human-written or AI-generated?

**Result: AI-GENERATED**

The evaluator cited these signals:

| Signal | Evidence from script |
|---|---|
| Staccato hook opening | "Two games. That's all it takes to decide…" — sentence-fragment dramatic opening is a known AI tic |
| Formulaic enumerated structure | "Phase A was factual… Phase B tested judgment…" — thesis→antithesis→synthesis pattern |
| Suspiciously clean numbers | 0.241 vs 0.300, "7% off" — rhetorically convenient; real evaluation results are typically messier |
| Tidy concluding aphorism | "just one bad sum away from sounding confident and being wrong" — LLMs nearly always end with a clever zinger |
| Absence of human voice | No digressions, self-corrections, personal reactions, or humor — uniformly frictionless prose |
| Transitional signposting | "The repo also stress-tests the limits." — explicit structural markers instead of natural flow |

**Notable subtlety:** The evaluator called out that the text "shows genuine-sounding reasoning" — the observation about forcing the LLM to define its terms was deemed thoughtful. But the overall structure was flagged because it reads like an idealized summary an AI would produce on demand, not a person recounting exploration. Real human writing is messier on the page.

**Implication: The script itself is detectable as AI-generated, regardless of the audio/video quality.** A forensic reviewer doesn't need to listen to the recording — they can evaluate the transcript.

---

## Check C: Raw Binary & Steganography Scan

- **MP3:** ID3v2 tag (35,556 bytes) with TSSE (encoder info) and GEOB (C2PA manifest) frames. No other hidden data detected. LAME encoder present in audio stream. No steganographic watermark found in audio payload beyond the C2PA credential.
- **MP4:** No hidden data detected beyond standard MP4 boxes. Metadata limited to Microsoft Game DVR tags and the HeyGen window title. No additional embedded payloads.

---

## Key Findings

1. **ElevenLabs complies with C2PA** — the MP3 carries a verifiable, signed content credential. This is not optional opt-in; it's embedded automatically on the free tier.

2. **Screen recording destroys provenance** — the MP4 has no C2PA trace. The tradeoff is that the recording method is itself forensically identifiable (Game DVR tags, window title, frame duplication).

3. **The text itself is detectable** — even the human-authored script triggers AI-generation flags when analyzed by an LLM. This creates a two-layer detection surface: the metadata layer (C2PA) and the content layer (stylistic analysis).

---

## Raw Artifacts

- `c2pa_manifest_from_mp3.cbor` — extracted C2PA manifest payload (34KB, CBOR-encoded) for independent verification