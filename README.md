# Quantum Security Development

**Independent research • Open collaboration • Chain-agnostic design**

Research and development of post-quantum cryptography, digital identity, programmable authorization and decentralized asset protection.

> **Status: research and design.** No production-ready security software, audited implementation, or mainnet upgrade is claimed. Do not use experimental designs to protect real assets.

## Mission

Develop adaptable security infrastructure that can evolve as cryptographic standards change, while investigating preservation of existing account addresses, assets, NFTs and smart contracts wherever technically feasible.

Vitruveo is an initial candidate for investigation, not a dependency or sponsoring organization. Other EVM and non-EVM networks are welcome. This independent project does not represent any blockchain's management.

## Research architecture

| Workstream | Objective |
| --- | --- |
| Cryptographic agility | Standardized post-quantum signatures, hybrid migration, replaceable credentials and chain-specific verification |
| Identity and recovery | Device-local authentication, distributed authorization, revocation and privacy-preserving recovery |
| Asset protection | Restricted vaults, independent permissions, monitoring, single-use authorizations, settlement delays and emergency recovery |
| Interoperability | Common interfaces with chain-specific adapters; evaluate account preservation and legacy bypass risks |
| Verification | Threat modeling, reproducible tests, performance measurements and independent review |

## Start here

- [Architecture and open questions](docs/architecture.md)
- [Research roadmap](docs/roadmap.md)
- [Contributing](CONTRIBUTING.md)
- [Security policy](SECURITY.md)
- [Research discussions and issues](../../issues)

## Technical principles

Use reviewed standards and implementations rather than inventing cryptographic primitives. Key rotation and monitoring are defense-in-depth, not substitutes for quantum-resistant signatures. No AI sentinel should independently release assets. Biometrics should remain on-device; recovery must not introduce an unprotected bypass. Account preservation is a research objective, not a guarantee.

## References

- [NIST post-quantum cryptography project](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [NIST FIPS 204: ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)
- [NIST FIPS 205: SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final)
- [ERC-4337 account abstraction](https://eips.ethereum.org/EIPS/eip-4337)
- [XRPL regular keys](https://xrpl.org/docs/concepts/accounts/cryptographic-keys)
- [Original Vitruveo research proposal](https://github.com/UNI-ASYNC/vitruveo-independent-development/issues/1)

## Collaboration

Researchers, engineers, validators and independent developers are welcome regardless of affiliation. Start with an issue, design critique or pull request. Claims should be evidence-based and reproducible.

License: proposed Apache-2.0; see licensing status before reuse.
