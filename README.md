# Every Strict CHSH Violation Certifies Linear-Rate One-Way Distillation for Memoryless Devices

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Zenodo DOI (latest version):** [10.5281/zenodo.25166295](https://doi.org/10.5281/zenodo.25166295)  
**Hexagon:** [hexagonmath.org/2612.01805](https://hexagonmath.org/2612.01805)

## Paper (v3)

- **Version 3 (33 pages, dated December 20, 2026):** adds the Palomar registry link (`PALOMAR-2026-12-18-000036`); mathematics unchanged ([https://doi.org/10.5281/zenodo.25451938](https://doi.org/10.5281/zenodo.25451938)).
- **Version 2 (33 pages, dated December 17, 2026):** adds a Lean 4 formalization (see below) to the Abstract and Page 1. The statements, proofs and numbering of all results are unchanged from version 1.06.
- **Version 1.06 (32 pages, dated December 13, 2026):** [https://doi.org/10.5281/zenodo.25166296](https://doi.org/10.5281/zenodo.25166296)

Every strict violation of the Clauser–Horne–Shimony–Holt (CHSH) inequality is known to certify two-way distillable entanglement for independent copies, yet adaptive non-i.i.d. rate bounds vanish across the weak-violation gap between 2 and roughly 2.2. For separated-site measurement devices whose effects on each arriving system are fixed by public classical history (with no hidden cross-round memory), we prove that every strict CHSH violation certifies linear-rate, strictly one-way (feedback-free) entanglement distillation against arbitrary correlated, sequentially adaptive finite-dimensional sources with no common dimension bound. We also establish matching `Θ(δ^(-1/2))` dimension and query bounds for reflection compression at gap `δ > 0`, certify explicit few-excitation witnesses inside the gap, and prove explicit private-memory attacks showing why forbidding hidden cross-round device memory is necessary. The dimension bounds for reflection compression and supporting steps of the other proofs are verified in Lean.

## Lean 4 Formalization

- Palomar registry entry: [`PALOMAR-2026-12-18-000036`](https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000036&version=1)
- Lean source (tag `v2.01`): [https://github.com/david44hello/paper_chsh-violation-one-way-distillation/tree/v2.01/lean](https://github.com/david44hello/paper_chsh-violation-one-way-distillation/tree/v2.01/lean)
- Zero custom axioms; checked locally with `lake comparator` using `nanoda 0.4.32`. The compared theorem proves both register-dimension bounds of Theorem 1.3 (Lemma 2.1 and Proposition 2.2) for channels given by an explicit finite isometry. Twelve supporting declarations cover selected steps of the other proofs. The scope is described in `lean/README.md` and `lean/CLAIM_MAP.tsv` at that tag.

## Contents

- `paper/chsh_violation_one_way_distillation_v3.pdf` — version 3 (33 pages, MD5 `e9afa3cac705f6727a917f5291136e20`).
- `paper/chsh_violation_one_way_distillation_v3.tex` — single-source LaTeX file for version 3 (MD5 `5ee2bd6849bd4fb31440f72e86db6f15`).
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

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
