# C2PA Content Credential — Extracted from Attempt #1 MP3

**Source file:** `artifacts/attempt_01_synthetic_AI-GENERATED.mp3.mp3`
**Extraction method:** ID3v2 GEOB frame at offset 34 (frame size: 35,522 bytes)
**Storage:** `application/c2pa` MIME type, filename `"c2pa"`, description `"c2pa manifest store"`
**Payload size:** 34,479 bytes (CBOR-encoded C2PA manifest store)

---

## Parsed Manifest Details

| Field | Extracted Value |
|---|---|
| **Manifest ID** | `urn:c2pa:893fad57-9463-455c-b82b-ef7cc75975cd` |
| **Instance ID** | `xmp:iid:1a72581e-1e90-4661-8c1e-039c6f8760dc` |
| **Claim Generator** | `c2pa-rs` v0.89.0 |
| **Software Agent** | `ElevenLabs` |
| **Digital Source Type** | `http://cv.iptc.org/newscodes/digitalsourcetype/trainedAlgorithmicMedia` |
| **Actions** | `c2pa.created` (creation action) |
| **Schema.org Assertion** | CreativeWork, author = "Eleven Labs Inc." |

## Certificate Chain

```
Subject: Eleven Labs Inc.
Issuer: DigiCert Document Signing CA
Country: US
State: New York
```

## Hash Assertions

- SHA-256 hash of the audio payload
- Assertions tracked: `c2pa.actions.v2`, `c2pa.hash.data`, `stds.schema-org.CreativeWork`

## Integrity

The manifest contains a C2PA signature block (`c2pa.signature`) signed with the Eleven Labs Inc. X.509 certificate chain. A verifier should be able to validate:

1. The manifest has not been tampered with (hash chaining)
2. The signing certificate chains to a trusted CA (DigiCert)
3. The audio payload hash matches the asserted value in `c2pa.hash.data`

## Verifier Compatibility

This manifest should be readable by:
- **Content Credentials browser extension** (CAI)
- **verify.contentauthenticity.org** (Adobe/CAI web verifier)
- **Any C2PA v2.1+ compliant tool** (the `jumb` box structure follows the C2PA 2.1 spec)

---

*Extracted: 2026-07-29*
*Tool: manual hex dump + CBOR parsing via Python*