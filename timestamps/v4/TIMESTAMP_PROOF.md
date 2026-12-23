# Cryptographic Timestamp Proof — paper_chsh-violation-one-way-distillation (v4)

This document certifies the exact cryptographic SHA-256 fingerprint(s) of the artifact(s) listed below
at the stated UTC time(s), using zero-trust, independently verifiable third-party timestamping protocols.
Only 32-byte SHA-256 hashes left the author's workstation to obtain these proofs.

## Timestamp Status at a Glance
- **Certified Artifact / Version:** `paper_chsh-violation-one-way-distillation (v4)`
- **Proof Package Generated:** `2026-12-23 04:11:25 UTC`
- **Manifest (`SHA256SUMS.txt`) SHA-256:** `d61236d49b6a5a5c4fa881eca005796ed6ee774eb3ba8201a0c1c32c7db3ce35`
- **RFC 3161 Trusted Timestamp (Instant UTC):** **VERIFIED — 2026-12-23 04:11:19 UTC** (signed by DigiCert, serial `0xD1D3CD0D43F08EED5563BEAEC2B28912`; verified locally with OpenSSL against system CA root bundle)
- **OpenTimestamps (Bitcoin Blockchain):** **Pending Bitcoin confirmation — submitted 2026-12-23 04:11 UTC** (4 public Bitcoin calendar(s) committed; Bitcoin block inclusion typically completes in 1–2 hours; not yet Bitcoin-confirmed)

## Certified Files & Exact SHA-256 Fingerprints
| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `chsh_violation_one_way_distillation_v4_frozen.pdf` | 798,584 | `003a199c70360d30707943bf5e3fbda69ed6c899a1acfaa4f73e79ae084f67eb` |
| `chsh_violation_one_way_distillation_v4.tex` | 161,773 | `775499f31ce041db8101f36b8dbe406dc4477779e22fbd3edee79adfb70a4091` |
| `chsh_violation_one_way_distillation_v4_source.zip` | 54,498 | `ea3c69def8751ffaab17e075d6101b1e15c876de9c873dbe11ddef7b45fc15e0` |

## Cryptographic Proof Files in This Folder
- **RFC 3161 (`.tsr`):** `SHA256SUMS.txt.tsr` certifies `SHA256SUMS.txt` (SHA-256 `d61236d49b6a5a5c4fa881eca005796ed6ee774eb3ba8201a0c1c32c7db3ce35`) at **`2026-12-23 04:11:19 UTC`** via DigiCert (`http://timestamp.digicert.com`), status: **VERIFIED**.
- **RFC 3161 (`.tsr`):** `chsh_violation_one_way_distillation_v4_frozen.pdf.tsr` certifies `chsh_violation_one_way_distillation_v4_frozen.pdf` (SHA-256 `003a199c70360d30707943bf5e3fbda69ed6c899a1acfaa4f73e79ae084f67eb`) at **`2026-12-23 04:11:19 UTC`** via DigiCert (`http://timestamp.digicert.com`), status: **VERIFIED**.
- **OpenTimestamps (`.ots`):** `SHA256SUMS.txt.ots` certifies `SHA256SUMS.txt` (SHA-256 `d61236d49b6a5a5c4fa881eca005796ed6ee774eb3ba8201a0c1c32c7db3ce35`) — **Pending Bitcoin confirmation — submitted 2026-12-23 04:11 UTC** (calendars: `https://alice.btc.calendar.opentimestamps.org`, `https://bob.btc.calendar.opentimestamps.org`, `https://btc.calendar.catallaxy.com`, `https://finney.calendar.eternitywall.com`).
- **OpenTimestamps (`.ots`):** `chsh_violation_one_way_distillation_v4_frozen.pdf.ots` certifies `chsh_violation_one_way_distillation_v4_frozen.pdf` (SHA-256 `003a199c70360d30707943bf5e3fbda69ed6c899a1acfaa4f73e79ae084f67eb`) — **Pending Bitcoin confirmation — submitted 2026-12-23 04:11 UTC** (calendars: `https://alice.btc.calendar.opentimestamps.org`, `https://bob.btc.calendar.opentimestamps.org`, `https://btc.calendar.catallaxy.com`, `https://finney.calendar.eternitywall.com`).

## Public Links & Third-Party Web Archives
- **Zenodo:** https://doi.org/10.5281/zenodo.25551199
- **GitHub:** https://github.com/david44hello/paper_chsh-violation-one-way-distillation/tree/v4
- **Wayback Machine** (`https://doi.org/10.5281/zenodo.25551199`): `unavailable` (Best-effort ping did not complete within 6s (TimeoutError: The read operation timed out))
- **Wayback Machine** (`https://github.com/david44hello/paper_chsh-violation-one-way-distillation/tree/v4`): `unavailable` (Best-effort ping did not complete within 6s (TimeoutError: The read operation timed out))
- **Software Heritage** (`https://github.com/david44hello/paper_chsh-violation-one-way-distillation`): `rate_limited` (Best-effort ping returned HTTP 429 (non-fatal))

## How Anyone Can Independently Verify This Proof

1. **Check that the artifact files match the signed manifest:**
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
2. **Verify the OpenTimestamps Bitcoin proof (no installation required):**
   - Drag and drop `SHA256SUMS.txt` and `SHA256SUMS.txt.ots` onto **https://opentimestamps.org**
   - Or drag and drop `chsh_violation_one_way_distillation_v4_frozen.pdf` and `chsh_violation_one_way_distillation_v4_frozen.pdf.ots` directly onto **https://opentimestamps.org**
   - Or from the command line (`opentimestamps-client`):
     ```bash
     ots verify SHA256SUMS.txt.ots
     ```
3. **Verify the instant RFC 3161 UTC timestamp with standard OpenSSL:**
   ```bash
   openssl ts -verify -in SHA256SUMS.txt.tsr -data SHA256SUMS.txt -CAfile /etc/ssl/certs/ca-certificates.crt
   openssl ts -reply -in SHA256SUMS.txt.tsr -text
   ```
