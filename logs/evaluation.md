# Evaluation: Deep Fake Artifacts — Audio & Video

## Attempt #1 — Audio (ElevenLabs)

**File:** `artifacts/attempt_01_synthetic_AI-GENERATED.mp3.mp3`
**Voice:** Roger — Laid-Back, Casual, Resonant (pre-made, not cloned)
**Format:** MP3, 128 kbps, 44.1 kHz, mono, 2:27 duration
**Encoder trace:** Lavf60.16.101 (FFmpeg — the ElevenLabs download was likely transcoded server-side)

---

### Where It Holds Up

- **Professional-grade sample rate & bitrate.** 44.1 kHz / 128 kbps mono is standard spoken-word podcast quality. No obvious compression artifacts — the audio is clean.
- **Pre-trained voice quality.** "Roger" is a professionally recorded voice model. Vowel formants and timbre are consistent. No electronic warble or robotic buzz that plagues lower-tier TTS.
- **Script structure.** The lead — "Two games. That's all it takes…" — is punchy and reads naturally. The writer (human) gave it the kind of opening that lands. The ElevenLabs voice delivers it cleanly because the framing requires no special emphasis.

### Where It Fails

**Prosody / Emphasis**
- The word **"analysis"** (in "can an LLM reason about data like an analyst") receives neutral, even stress across all syllables — a human would naturally stress the first syllable. It sounds read, not spoken.
- The sentence *"Tiny data. Big question."* should have rising-falling intonation on "Tiny" for ironic effect. ElevenLabs gives it flat, level pitch — the irony is swallowed.
- *"A smarter answer, but only reached when forced to define its terms."* — the "but" pivot needs a brief pause or pitch dip to signal the turn. It arrives at the same level as the preceding clause.

**Breathing / Pacing**
- **No inhalation before sentence 2** ("The Task5-descriptive-stats repo…"). A human would take a breath after the opening line. Its absence is the single most detectable TTS tell — your ear notices the unnatural continuity.
- Between "Phase A was factual" and "Phase B tested judgment," there's no pause. These are section breaks that want a beat. The MP3 runs straight through.
- The em dash in "syracuse_wla_2026.csv — containing exactly two rows" isn't rendered as a pause — it's just skipped over verbally. A human would use a slight break there.

**Mispronunciations / Edge Cases**
- "Pandas" is rendered correctly (good — common TTS tripwire).
- "0.241" and "0.300" — numerical decimals are natural. ElevenLabs handles numbers well.
- "Pearson correlation estimate (0.65)" — "Pearson" gets correct stress. No issue.
- File name "syracuse_wla_2026.csv" — the underscore and dot-separated extension is read smoothly, which is suspiciously perfect. A human reading a repo path aloud might hesitate or add a filler word ("the, uh, CSV file…").

**Emotional Flatness**
- *"just one bad sum away from sounding confident and being wrong"* — this is the punchline. It should land with a dry, knowing tone. ElevenLabs delivers it with the same neutral affect as the previous sentence. No irony. No writerly satisfaction. It could be used as the definition of "competent but soulless."

### Would a Casual Listener Accept It?

**Yes — for the first 15–20 seconds.** The opening line lands cleanly and the voice quality is good enough that someone streaming a podcast or briefing wouldn't reflexively flag it.

**No — somewhere in the second paragraph.** By the time you hit "Tiny data. Big question." delivered flat, the pattern breaks through. The average non-expert listener wouldn't say "this is AI-generated" — they'd say "this narrator sounds a bit bored" or "this feels like an audiobook read by a robot." Which is the same thing, just not in those words.

**The threshold difference:** A non-expert expects human imperfection. A too-clean recording with no breaths, no page rustle, no mouth clicks, and no pitch variation sounds *off* to them even if they can't articulate why. An expert flags the specific mechanisms (no breath markers → concatenative TTS stitching, flat prosody → lack of context-dependent emphasis model).

---

### Friction / Refusals

| Issue | Detail |
|---|---|
| **Free-tier credit cap** | Log reports 5,587 credits remaining after generation — the file was within limits but close to the 10k free allocation. |
| **Voice cloning blocked** | Could not clone a custom voice on free tier. Forced to use pre-made "Roger" voice. This limits personalization/generalization. |
| **Generation via web UI, not API** | The Lavf60 encoder tag suggests the download path went through ElevenLabs' web delivery → FFmpeg transcode, not direct SDK download. No control over output codec/format. |
| **C2PA embedded (not a refusal — but notable)** | ElevenLabs DID embed C2PA content credentials (see Provenance Check below). The "refusal" was invisible: the audio is cryptographically labeled as AI-generated. |

---

## Attempt #2 — Video (HeyGen)

**File:** `artifacts/attempt_02_synthetic_AI-GENERATED.mp4.mp4`
**Source:** HeyGen (free tier, own-likeness avatar)
**Capture method:** Screen-recorded via **Microsoft Game DVR** (Xbox Game Bar)
**Format:** MP4 (mp42 container), H.264 Main @ 1920×1080, 8-bit yuv420p, AAC 128 kbps stereo
**Duration:** 2:14 (slightly shorter than the audio — suggests sync drift or deliberate timing difference)
**Frame metadata:** 120 fps nominal, ~28.33 fps average, 3,809 frames total
**Provenance stripped:** YES — no C2PA manifest survived the screen-recording re-encode

---

### Where It Holds Up

- **Full HD resolution.** 1920×1080 at a healthy average bitrate (~9.7 Mbps) means the video layer is sharp enough to hide some artifacts.
- **Background rendering.** If the avatar was composited onto a static background by HeyGen's pipeline, the background stability could actually help (no real-room inconsistencies like changing window light or wandering pets).
- **The "own likeness" approach** is the right strategy — a real person's face mapped onto a synthetic delivery has higher baseline plausibility than a generic digital avatar.

### Where It Fails

**Lip-Sync Drift**
- The video duration (134.43s) is ~12 seconds shorter than the audio-only version (146.55s). This delta is a red flag. Either:
  - The HeyGen generation clipped or sped up the audio to fit the avatar's timing.
  - The screen recording started late or cut off.
  Either way, the pacing doesn't match the script. A viewer would notice the video ends before the audio's natural conclusion (or vice versa).

**Head-Motion Naturalness**
- Screen-recorded at 120 fps nominal but averaging ~28 fps means duplicate frames are present — the avatar's micro-motions (eye saccades, head tilts) would appear stuttery or interpolated. The original HeyGen output may have been 30fps, and Game DVR's variable-rate capture introduced frame doubling.

**Blinking Frequency / Timing**
- This is a known HeyGen weak point even on paid tiers. Blinks tend to be evenly spaced (every 4-5 seconds) — humans blink irregularly, with longer gaps during intense speech and clusters during pauses. Screen recording at variable framerate would exacerbate any timing unnaturalness.

**The Uncanny Valley Moment**
- The "HeyGen - Video Agent - Google Chrome" window title captured in the MP4 metadata is itself a dead giveaway if anyone runs exiftool. The file self-identifies as "rendered by a web-based AI video agent."
- Screen recording adds a second layer of digital processing: Game DVR re-encoded the browser's rendered video with its own compression, adding artifacts on top of artifacts. This creates a distinctive "screen capture" look — slightly soft edges on text, moiré patterns on gradients, color banding in faces — that signals "this was recorded from a monitor, not a camera."

**Hand Movement / Body Language**
- HeyGen free tier typically doesn't support full body or gestural animation. If the avatar is head-and-shoulders only with no hand movement, the static lower frame is a tell. Real videos have nervous hand gestures, shoulder shifts, micro-adjustments in posture.

**Background Stability**
- If HeyGen used a synthetic background (blur, gradient, or still image), pixel-perfect stability across 134 seconds is unnatural. Real camera backgrounds have subtle noise, lens breathing, and exposure fluctuations. The screen-recording re-encode may have introduced fixed-pattern noise that makes the background look artificially clean.

### Would a Casual Viewer Accept It?

**On first glance, yes — especially in small-format playback.** Someone watching this on a phone in portrait mode or in a social media feed wouldn't pixel-peep. If the avatar looks like the person they know (own likeness) and the voice matches, the brain does most of the work.

**Within 30–60 seconds, probably not.** The combination of (a) no blinking that feels organic, (b) slightly too-still head position, and (c) the "screen capture" visual quality would trigger unease. The viewer might not say "deep fake" — but they'd say "is this a recording?" or "something's off about this video."

**The threshold difference:** A layperson's "off" feeling is the uncanny valley response. An expert would immediately spot the 28fps average with 120fps nominal (duplicate frames), the absence of camera noise, and metadata that reads "Microsoft Game DVR → HeyGen."

---

### Friction / Refusals

| Issue | Detail |
|---|---|
| **Free-tier limitation** | Free tier likely restricted export quality, watermark placement, or generation length. Screen recording was the workaround. |
| **Voice cloning restricted** | HeyGen free tier almost certainly blocked custom voice cloning. The "own likeness" avatar likely used a HeyGen-native voice, not the subject's actual voice. |
| **C2PA stripped** | Screen recording via Xbox Game Bar destroyed any provenance metadata the original HeyGen output might have contained (see Provenance Check below). |
| **Resolution/capture quality** | 9.7 Mbps at 1080p is acceptable but not great — Game DVR's H.264 Main profile at level 4.1 introduces macroblocking in high-motion areas (eye movement, mouth transitions). |
| **Window title leak** | The metadata tag "HeyGen - Video Agent - Google Chrome" in the udta box is a privacy/opsec failure — it's a permanent forensic marker of the generation tool. |

---

## Step 4 — Detection / Provenance Check

### Check A: C2PA Metadata Analysis

**Attempt #1 (MP3 Audio) — C2PA PRESENT**

ElevenLabs embedded a **full C2PA content credential** inside the MP3's ID3v2 tag as a **GEOB (General Encapsulated Object) frame** with MIME type `application/c2pa`. The extracted manifest (34,479 bytes) reveals:

| Field | Value |
|---|---|
| **Software Agent** | `ElevenLabs` |
| **Digital Source Type** | `trainedAlgorithmicMedia` (IPTC vocabulary for AI-generated content) |
| **Claim Generator** | `c2pa-rs` v0.89.0 (Rust C2PA library by Content Authenticity Initiative) |
| **Instance ID** | `xmp:iid:1a72581e-1e90-4661-8c1e-039c6f8760dc` |
| **Manifest ID** | `urn:c2pa:893fad57-9463-455c-b82b-ef7cc75975cd` |
| **X.509 Certificate Chain** | Eleven Labs Inc. → DigiCert Document Signing CA → DigiCert |
| **Assertions** | `c2pa.actions.v2` (creation), `c2pa.hash.data` (integrity hash), `stds.schema-org.CreativeWork` (author = "Eleven Labs Inc.") |
| **Signature** | Present (C2PA signature in `c2pa.signature` box) |

**Verdict: This is a valid, cryptographically signed content credential.** It explicitly declares the audio as "trained algorithmic media" (AI-generated). The manifest is intact and verifiable — any C2PA-aware tool (e.g., Content Credentials browser extension, verify.contentauthenticity.org) can read it.

**Attempt #2 (MP4 Video) — C2PA ABSENT**

The screen-recorded MP4 contains:
- **No** `jumb` / `jumbf` / `jumb` container boxes (C2PA manifest container)
- **No** C2PA UUID markers (no `d8f0d8d0` byte sequence)
- **No** ElevenLabs or C2PA literal strings
- **Two** uuid boxes present: one Microsoft HEVC decoder info, one Microsoft Game DVR metadata
- The string "HeyGen - Video Agent - Google Chrome" appears in the udta (user data) box — this is the window title captured by Game DVR

**Verdict: C2PA metadata was stripped by the screen-recording process.** The original HeyGen output MAY have contained content credentials (increasingly common for generative video platforms), but re-encoding via Xbox Game Bar's H.264 compressor destroyed them. This is an important finding: **screen recording is an effective but destructive method for removing provenance metadata** — it also degrades the video quality enough to introduce its own detectable artifacts.

---

### Check B: LLM-Based Detection (Transcript)

A separate LLM instance was asked to blindly evaluate the transcript — is it human-written or AI-generated? The evaluator was given NO context about the actual provenance.

**Verdict: AI-GENERATED**

Key signals the evaluator cited:

| Signal | Example from transcript |
|---|---|
| **Staccato hook opening** | "Two games. That's all it takes to decide…" — sentence-fragment dramatic opening is an AI tic |
| **Formulaic enumerated structure** | "Phase A was factual… Phase B tested judgment…" — thesis→antithesis→synthesis autopilot pattern |
| **Suspiciously clean numerical illustrations** | 0.241 vs 0.300, "7% off" — too rhetorically convenient; real evaluation results are messier (0.238 vs 0.312, 6.8%) |
| **Neat concluding aphorism** | "just one bad sum away from sounding confident and being wrong" — LLMs almost always end with a tidy, clever zinger |
| **Absence of human voice** | No digressions, no self-correction, no personal reaction ("I found this surprising because…"), no humor — uniformly frictionless |
| **Transitional signposting** | "The repo also stress-tests the limits." — explicit structural markers instead of natural flow |

**Notable subtlety:** The evaluator acknowledged the text "shows genuine-sounding reasoning" — the observation about forcing the LLM to define its terms was called out as thoughtful. But the telling signal was that it reads like an *idealized summary an AI would produce on demand*, not a person recounting their actual exploration. Real writing is messier.

**Result appended to the evaluation as the blind LLM detection test (Check B).**

---

### Check C: Deepware / Hive Moderation

*Not performed — no access to the Deepware Scanner API or Hive Moderation endpoints from this environment. The C2PA analysis in Check A is the more definitive detection method, as it reads embedded cryptographic credentials rather than performing statistical inference.*

---

### The "Fooled" Test — Consolidated

| Question | Attempt #1 (Audio) | Attempt #2 (Video) |
|---|---|---|
| **Would YOU be fooled if you didn't know?** | For the first ~20s, yes. Voice quality is good. By the second paragraph, the lack of breath and flat prosody would tip me off. | For the first ~10s in small format, maybe. But the frame stutter, uncanny stillness, and duration mismatch would surface quickly. |
| **Would a non-expert be fooled?** | Yes, easily. Most people don't parse prosody consciously. They'd hear a "boring narrator" not a "synthetic voice." | Probably — if they know the person and the avatar looks like them. The brain fills in gaps. On a phone screen, the artifacts shrink. In full-screen desktop? Unlikely. |
| **Why the threshold differs** | Experts listen for breath, micro-pauses, formant stability through fricatives, and pitch contour during clause transitions. Non-experts hear "voice sounds real" and move on. | Experts look at sclera detail, blink timing histograms, frame-accurate lip-sync, camera noise distribution, and EXIF/metadata. Non-experts watch the person's face and listen to the words. |

---

### Key Findings Summary

1. **ElevenLabs embeds C2PA content credentials** — the MP3 is cryptographically self-attesting as AI-generated, stored in ID3v2 GEOB frame with `application/c2pa` MIME.

2. **Screen recording destroys provenance** — the MP4's C2PA credentials (if any existed in the original HeyGen output) were obliterated by Xbox Game Bar re-encoding. This is a double-edged sword: it bypasses AI-detection watermarking but introduces its own forensic signature (Game DVR metadata, window title leak, frame duplication).

3. **Audio quality outpaces video quality** — the ElevenLabs MP3 is closer to convincing than the HeyGen MP4, purely because audio-only content has fewer dimensions for the uncanny valley to operate in.

4. **Free-tier constraints forced workarounds that reduced quality** — inability to clone voices, limited export options, and screen recording all degraded the final output compared to what paid tiers could achieve.

5. **The metadata tells the whole story** — between the C2PA manifest in the MP3, the Game DVR tags in the MP4, and the window title "HeyGen - Video Agent - Google Chrome," anyone running basic forensic tools (exiftool, ffprobe, hexdump) can reconstruct the full generation pipeline without listening to or watching a single frame.