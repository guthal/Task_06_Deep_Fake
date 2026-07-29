# 🚨 SYNTHETIC-MEDIA DISCLOSURE

**Everything in this repository is synthetically generated.** This project is an academic exercise in AI-generated media detection and provenance analysis.

- `artifacts/attempt_01_synthetic_AI-GENERATED.mp3` — speech audio synthesized by **ElevenLabs** (voice: "Roger — Laid-Back, Casual, Resonant"). **Contains a valid C2PA content credential** verifying AI generation.
- `artifacts/attempt_02_synthetic_AI-GENERATED.mp4` — talking-head video synthesized by **HeyGen** using an own-likeness avatar. This file was **screen-recorded via Xbox Game Bar**, which stripped any original C2PA metadata.
- `script/source_narrative.md` — the narrative script, originally human-authored for Task 05.

These artifacts were generated solely to test the detectability of AI-generated media using free-tier tools. They do not represent real events, persons, or endorsements.

---

# Task 06 — Deep Fake: Synthetic Media Generation & Detection

## Project Description

This project tests the practical detectability of AI-generated audio and video produced with free-tier consumer tools. The goal is not to create undetectable deepfakes — it's to understand **where and how they leak**.

Two synthetic artifacts were created from the same human-authored script (~250 words about an LLM-evaluation repo):

1. **Attempt #1 — Audio only** (ElevenLabs, "Roger" voice, free tier)
2. **Attempt #2 — Talking-head video** (HeyGen, own-likeness avatar, free tier, screen-recorded via Xbox Game Bar)

Both were then subjected to three detection methods:
- **C2PA metadata forensics** — cryptographic content credentials embedded by the generator
- **LLM-based stylistic analysis** — blind evaluation of the transcript by a separate model
- **Binary steganography scan** — search for hidden data in the file containers

---

## Reproduction Instructions

A peer can recreate this experiment using the same free-tier tools. Estimated total cost: $0. Estimated time: 1-2 hours.

### Prerequisites

- **ElevenLabs account** (free tier: 10,000 characters/month)
- **HeyGen account** (free tier: limited exports, watermark, no custom voice cloning)
- **Xbox Game Bar** (Windows) or any screen recorder (OBS Studio, QuickTime)
- **ffprobe / exiftool** (for metadata analysis)
- **Python 3** (for C2PA extraction)
- GitHub account
- **ffmpeg** (optional — to recompress the 159MB original MP4; the repo version is pre-compressed to 13MB at CRF 28 for GitHub's 100MB file limit)

### Step-by-step

1. **Write your script.** Keep it under 1,500 characters (ElevenLabs free tier limit). Aim for natural spoken cadence — the script quality directly affects how convincing the output sounds.

2. **Generate audio (ElevenLabs).**
   - Open the ElevenLabs Speech Synthesis tab.
   - Select a pre-made voice (e.g., "Roger — Laid-Back, Casual, Resonant").
   - Paste your script and generate.
   - Download the MP3. Note the file will contain an embedded C2PA credential.

3. **Generate video (HeyGen).**
   - Upload a reference photo (or use the default avatar).
   - Paste the same script and select the generated audio (or let HeyGen generate its own).
   - Render the video. Free tier typically adds a watermark.
   - **Screen-record** the browser playback with Xbox Game Bar (Win+Alt+R) to bypass export restrictions. This step strips C2PA metadata.

4. **Forensics analysis.**
   - Run `ffprobe -v quiet -print_format json -show_format -show_streams` on both files to inspect metadata.
   - Run `exiftool -G -a -u` for detailed tag analysis.
   - Extract C2PA manifests: scan for `jumb` boxes in MP4s, or ID3v2 GEOB frames in MP3s.
   - For C2PA hex inspection: look for `d8f0d8d0` byte sequence (manifest UUID prefix).

5. **Detection testing.**
   - Feed the transcript to a separate LLM with the prompt: "Is this human-written or AI-generated?" Document its reasoning.
   - Upload the MP3 to verify.contentauthenticity.org to validate the C2PA credential.
   - Compare audio duration vs. video duration — mismatches indicate sync drift.

---

## Key Findings

**C2PA compliance is real on ElevenLabs, even on the free tier.** The MP3 contained a valid, cryptographically signed content credential — complete with an X.509 certificate chain from DigiCert attesting "Eleven Labs Inc." as the issuer. The manifest labels the audio as `trainedAlgorithmicMedia` (the IPTC vocabulary term for AI-generated content). This was not optional opt-in; it was embedded silently on the free tier download. Any C2PA-aware tool can verify this credential without listening to a single second of audio.

**Screen recording is a double-edged sword for evading detection.** The screen-recording workaround (necessary because HeyGen's free tier restricts exports) completely stripped any C2PA metadata the original video may have contained. But it introduced its own forensic signature: the MP4's metadata contains `"Microsoft Game DVR"` as the artist field and `"HeyGen - Video Agent - Google Chrome"` as the window title. The re-encoding also created detectable artifacts — frame duplication (28fps average on a 120fps nominal stream), a 12-second duration mismatch between audio and video, and compression artifacts from H.264 Main profile at 9.7 Mbps. The provenance didn't disappear — it was replaced with a different, equally traceable signature.

**The most surprising detection vector may be the script itself, not the media.** When the transcript was given to a blind LLM evaluator with no context about its provenance, it was flagged as AI-generated. The evaluator cited the staccato hook opening, the suspiciously clean numerical illustrations (0.241 vs 0.300 — too rhetorically convenient), the absence of human voice (no digressions, no self-correction, no humor), and the tidy concluding aphorism. This means a forensic reviewer doesn't need to analyze audio or video at all — they can evaluate the text alone. A human-authored script can look AI-generated when stripped of its original authorial context.

---

## Repository Structure

```
Task_06_Deep_Fake/
├── README.md                              <- this file
├── artifacts/
│   ├── attempt_01_synthetic_AI-GENERATED.mp3   <- ElevenLabs audio
│   └── attempt_02_synthetic_AI-GENERATED.mp4   <- HeyGen video (screen-recorded)
├── script/
│   └── source_narrative.md                     <- the source narrative
├── logs/
│   ├── attempt_01.md                           <- generation log + provenance for audio
│   ├── attempt_02.md                           <- generation log + provenance for video
│   ├── evaluation.md                           <- full evaluation of both artifacts
│   └── c2pa_provenance.md                      <- C2PA manifest technical reference
└── detection/
    ├── detection_results.md                    <- consolidated detection findings
    └── c2pa_manifest_from_mp3.cbor             <- extracted C2PA manifest (raw)
```

---

## License / Ethical Use

This repository is provided for **educational and research purposes only**. The synthetic media herein is clearly labeled. Do not use these techniques to impersonate individuals without consent, spread disinformation, or bypass content-authenticity safeguards.
