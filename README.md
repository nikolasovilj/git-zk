# git-zk

Privacy-preserving, Sybil-resistant human attribution for Git commits using government-issued electronic identities (eIDs) and zero-knowledge proofs.

`git-zk` integrates natively with Git as a custom subcommand (`git zk ...`) via Git's `PATH` extension mechanism.

---

## Currently Implemented (`git zk registry`)

The initial subcommand group (`git zk registry`) builds deterministic Merkle roots from accredited European eIDAS Qualified Trust Service Providers (QTSPs) and verifies citizen leaf certificates against those roots.

### Features
* **EU LOTL & UK TSL Aggregation (`git zk registry build`):** Fetches the official [EU List of Trusted Lists (LOTL)](https://ec.europa.eu/tools/lotl/eu-lotl.xml) (`ETSI TS 119 612`) and national Member State Trusted Lists (plus the UK ICO Trusted List) using sequential downloads with 3x retries and fail-fast error handling so partial trust data is never published.
* **Natural-Person QTSP Filtering:** Filters active (`granted`) Qualified Certificate Authorities (`CA/QC`) capable of issuing citizen electronic signatures (`ESig`), excluding organizational eSeal (`QCForESeal`) and website authentication (`QCForWSA`) issuers.
* **Deterministic Merkle Root Construction:** Hashes each CA's DER-encoded `SubjectPublicKeyInfo` (`SHA-256`), sorts leaf hashes lexicographically, and constructs an RFC 6962-style domain-separated binary Merkle tree:
  * `trust-roots.json`: Compact public manifest containing the 32-byte Merkle root, validity window, dynamic jurisdiction `scope`, and source XML checksums.
  * `merkle-tree.json`: Full CA leaf lookup table and sibling Merkle inclusion paths used locally when generating proofs.
* **Leaf Certificate Eligibility Verifier (`git zk registry verify-leaf`):** Inspects `.cer` (DER) or `.pem` citizen certificates to verify:
  1. `BasicConstraints` (`CA=FALSE`).
  2. EU eIDAS natural-person status via `CertificatePolicies` (`0.4.0.194112.1.2` `qcp-natural-qscd`, `0.4.0.194112.1.0` `qcp-natural`, `0.4.0.2042.1.2` `ncp-plus`) or `qcStatements` (`1.3.6.1.5.5.7.1.3` with `QcType = 0.4.0.1862.1.6.1` `esign`).
  3. Issuing CA membership and Merkle path validity up to the root in `merkle-tree.json`.

---

## Installation

Install directly from [crates.io](https://crates.io/crates/git-zk):

```bash
cargo install git-zk
```

Or build from source (requires Rust `edition = "2024"`):

```bash
git clone ssh://git@codeberg.org/nikolasovilj28/git-zk.git
cd git-zk
cargo install --path .
```

Cargo installs the `git-zk` binary into `~/.cargo/bin` (`%USERPROFILE%\.cargo\bin` on Windows), automatically enabling `git zk` subcommands anywhere on your system.

---

## Usage

### 1. Build the Trusted CA Merkle Root
Build across all EU/EEA Member States and the UK:
```bash
git zk registry build
```

Or filter to specific country codes (e.g., Croatia, Estonia, Germany):
```bash
git zk registry build --countries HR,EE,DE
```

### 2. Verify a Citizen eID Leaf Certificate
Check whether an exported `.cer` or `.pem` smart-card certificate chains to an accredited QTSP in `merkle-tree.json` and carries valid EU natural-person extensions:
```bash
git zk registry verify-leaf --cert path/to/citizen-sign.cer --tree merkle-tree.json
```

Optionally pass `--issuer-cert` to match the issuing CA directly by its `SubjectPublicKeyInfo` SHA-256 hash:
```bash
git zk registry verify-leaf --cert path/to/citizen-sign.cer --issuer-cert path/to/issuer-ca.cer --tree merkle-tree.json
```

---

## Roadmap

Upcoming work extends `git-zk` with local zero-knowledge proof generation (`git zk prove`) bound to eID smart-card signatures via PKCS#11 and offline Git commit verification (`git zk verify`).

---

## License

* **CLI & Prover Application (`git-zk`):** [GNU General Public License v3.0 (GPL-3.0-or-later)](https://www.gnu.org/licenses/gpl-3.0.html)
* **Core Verification Library & Wire Format:** [Apache License 2.0 (Apache-2.0)](https://www.apache.org/licenses/LICENSE-2.0)
* **Protocol Specification & Documentation:** [Creative Commons Attribution-ShareAlike 4.0 (CC-BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)
