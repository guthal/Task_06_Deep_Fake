Tool: HeyGen (free tier)
Voice source: HeyGen-native (custom voice clone likely blocked on free tier)
Avatar used: own likeness
Script: same as prior attempts
Capture method: Screen-recorded via Microsoft Game DVR (Xbox Game Bar)
Free-tier limits hit: Export restrictions forced screen-recording workaround
Time spent:50 mins
Output file: /artifacts/attempt_02_synthetic_AI-GENERATED.mp4.mp4
Format: 1920×1080, H.264 Main @ 9.7 Mbps, AAC 128kbps stereo
Duration: 2:14 (NOTE: ~12s shorter than audio-only — possible sync drift or clipping)
Frame rate: 120fps nominal / ~28.33fps average (duplicate frames from screen capture)
---
PROVENANCE: C2PA content credential NOT FOUND
  - No jumb/jumbf/JUMBF container boxes
  - No C2PA UUID markers
  - No ElevenLabs/C2PA literal strings in binary
  - Two uuid boxes present: Microsoft HEVC decoder info + Microsoft Game DVR metadata
  - Window title leak in udta: "HeyGen - Video Agent - Google Chrome"
---
Forensics note: Screen recording via Xbox Game Bar stripped any original C2PA metadata.
The re-encoding introduced its own forensic signature (Game DVR tags, window title).
This effectively removes the AI-watermark but creates detectable artifacts.
See /logs/evaluation.md for full assessment.
