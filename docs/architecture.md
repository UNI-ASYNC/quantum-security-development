# Preliminary architecture

This document records hypotheses for discussion, not approved specifications.

## 1. Cryptographic foundation

Evaluate ML-DSA and SLH-DSA signatures, hybrid authorization, algorithm identifiers, downgrade resistance, domain separation and revocation. ML-KEM is a key establishment mechanism, not a signature algorithm. Investigate native verification/precompiles and smart-account verification. Quantify signature size, verification cost, state growth and validator impact.

## 2. Identity and authorization

Separate durable account identity from replaceable credentials where supported. Explore threshold or distributed authorization without reconstructing a complete secret, device-local biometric unlocking and independently secured recovery. Existing WebAuthn signatures are not inherently post-quantum. Never publish biometric data. Evaluate whether legacy externally owned accounts can preserve addresses without leaving an ordinary signature bypass; some networks may require protocol changes or asset migration.

## 3. Layered asset protection

Initial community discussion proposed six layers:

1. Restricted vault: no routine unrestricted withdrawal path.
2. Sentinel: observes requests, anomalies and alerts; cannot release assets alone.
3. Independent enforcement: deterministic policy cannot be bypassed by ordinary signing credentials.
4. Temporary authorization: bind permission to chain, account, asset, amount, destination, nonce and expiration.
5. Expiration: reject replay and consume permission atomically.
6. Emergency lockdown and recovery: investigate owner-controlled or threshold recovery; identity checks are supplementary, not cryptographic proof.

Optional risk-tiered settlement: small transfers immediate, medium delayed, large delayed longer, anomalous requests independently reviewed. Example delays (10 minutes and 24 hours) are discussion inputs, not fixed policy. Evaluate cancellation authority, cumulative limits, denial-of-service risks, guardian compromise and emergency availability.

Dynamic/disposable signing keys and dormant accounts with unrevealed public keys may reduce some exposure under specific assumptions. They do not remove elliptic-curve vulnerabilities. Distinguish unpublished public keys from private keys, which must never be disclosed.

## 4. Chain adapters

Define common authorization semantics and evaluate native versus contract-based enforcement separately for each chain. No assumption that an EVM contract can override a legacy EOA signing path. Compare account-address preservation, migration feasibility, validator requirements and interoperability.

## 5. Threat model and verification

Assume ordinary signing key compromise, replay, compromised monitoring, guardian collusion, recovery abuse, downgrade attempts and malicious upgrades. Simulate these with local test accounts and synthetic assets. No quantum computer is required to test permission enforcement under assumed key compromise; actual cryptographic confidence requires standards, analysis and independent review. No live-chain attack testing without explicit authorization.

## Open decisions

Trust model, key lifecycle, recovery quorum, supported chains, protocol changes, cost budgets, compatibility limits, governance and audit criteria remain open.
