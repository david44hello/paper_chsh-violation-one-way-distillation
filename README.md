# Every Strict CHSH Violation Certifies Linear-Rate One-Way Distillation for Memoryless Devices

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** v4  
**Permanent record:** https://mathpreprints.org/YEWQI.BIDLK  
**Preprint (Zenodo, v4):** https://doi.org/10.5281/zenodo.25551199  
**Preprint (Zenodo, all versions):** https://doi.org/10.5281/zenodo.25166295  
**Preprint (Hexagon):** https://hexagonmath.org/2612.01805

## Paper

- **Version 4 (33 pages):** https://doi.org/10.5281/zenodo.25551199
- **Version 3:** https://doi.org/10.5281/zenodo.25451938
- **Version 2:** https://doi.org/10.5281/zenodo.25349577
- **Version 1.06 (32 pages, dated December 13, 2026):** [https://doi.org/10.5281/zenodo.25166296](https://doi.org/10.5281/zenodo.25166296)

Every strict violation of the Clauser–Horne–Shimony–Holt (CHSH) inequality is known to certify two-way distillable entanglement for independent copies, yet adaptive non-i.i.d. rate bounds vanish across the weak-violation gap between 2 and roughly 2.2. For separated-site measurement devices whose effects on each arriving system are fixed by public classical history (with no hidden cross-round memory), we prove that every strict CHSH violation certifies linear-rate, strictly one-way (feedback-free) entanglement distillation against arbitrary correlated, sequentially adaptive finite-dimensional sources with no common dimension bound. We also establish matching `Θ(δ^(-1/2))` dimension and query bounds for reflection compression at gap `δ > 0`, certify explicit few-excitation witnesses inside the gap, and prove explicit private-memory attacks showing why forbidding hidden cross-round device memory is necessary.

## Lean 4 Verification

Lean 4 source: https://github.com/david44hello/paper_chsh-violation-one-way-distillation/tree/v2.01/lean (checked with `lake comparator` using `nanoda` 0.4.32; registered on Palomar at https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000036&version=1 ). The one checked statement (the dimension bounds of Theorem 1.3 for channels given by an explicit isometry: in dimension 2L+1 one fixed pair of Hermitian contractions serves all pairs of reflections at contrast cos(π/(2L+2)), and contrast at least 1 − ε for all pairs of qubit reflections needs dimension at least π/(4 arccos(1 − ε)) for 0 < ε ≤ 1/64) is proved unconditionally using only Lean's three standard axioms. The query bounds of Theorem 1.3, Theorems 1.1, 1.2, and 1.4, Lemmas 4.1 and 5.1, Propositions 2.2, 6.1, 7.1, 9.1, 9.2, and B.1, and Corollary B.2 are not formalized as stated.

The Lean folder also holds a library of supporting statements outside this check, listed in `lean/CLAIM_MAP.tsv` at tag `v2.01`.

## Contents

- `paper/chsh_violation_one_way_distillation_v4.pdf` — preprint PDF (`v4`, 33 pages).
- `paper/chsh_violation_one_way_distillation_v4.tex` — LaTeX source (`v4`).
- `paper/chsh_violation_one_way_distillation_v1.06.pdf` and `.tex` — version 1.06, unchanged.
- `evidence/` — Self-contained Python 3.11+ standard-library verification archive (`14` files + `SHA256SUMS`, zero external dependencies) certifying all `280` directed-interval Gaussian-channel enclosures (`{0,1}` and `{5,16}` Fock-pair witnesses) and polynomial/Bell-unit identities.
- `SHA256SUMS` — SHA-256 checksums for all tracked repository files.
- The Lean 4 formalization lives at tag `v2.01` (see above).

## Deterministic Verification Replay

From inside `evidence/` (Python 3.11+ standard library only; no external packages required):

```sh
sha256sum -c SHA256SUMS
python3 -B compare_profiles.py --test
python3 -B replay.py --test
python3 -B verify_bell_compressor.py --test
```

See `evidence/README.md` for full details on each script and archived output file.

## Rights

- `paper/` and `evidence/`: Copyright © Dave Goel 2026–now. All rights reserved.
- The Lean 4 formalization at tag `v2.01` is licensed under the Apache License 2.0 (see `LICENSE` at that tag).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](timestamps/v3/SHA256SUMS.txt) (38 files: PDF, source archive, lean/) | RFC 3161 (DigiCert): `2026-12-20 14:06:48 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980939** (`2026-12-20 14:43:05 UTC`)
- **`v4`** — [`timestamps/v4/TIMESTAMP_PROOF.md`](timestamps/v4/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v4/SHA256SUMS.txt`](timestamps/v4/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-23 04:11:19 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981274** (`2026-12-23 04:28:17 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
