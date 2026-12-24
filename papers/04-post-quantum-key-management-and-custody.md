# Post-quantum key management and custody

AN3 Research  
AN3 Security  
December 2026

## Abstract

A custodian does not become post-quantum secure by changing the signature algorithm on a public chain. The signing key lives in an HSM, a threshold protocol, a backup ceremony, a firmware root of trust, and a set of admin keys that never appear in a customer withdrawal. NIST has standardized ML-KEM, ML-DSA, and SLH-DSA. Those standards do not, by themselves, specify threshold signing, HSM state management, or the retirement of a classical chain key. This paper places the NIST algorithms where they fit in custody infrastructure, states where they do not fit, and gives a readiness checklist tied to NIST IR 8547, SP 800-208, FIPS 140 validation practice, PKCS #11, and the CNSA 2.0 dates in CNSSP 15.

## 1. What custody has to protect

A digital-asset custodian holds several different keys, and they do not share one migration path.

Customer asset keys authorize movement of bitcoin, ether, or tokens. Their public halves may already be on chain. Compromise of the private key is theft of the assets behind it.

Policy and admin keys authorize contract upgrades, bridge releases, minting, and allowlist changes. They are often few, long-lived, and more valuable than any single customer account.

Infrastructure keys protect the custody system itself: TLS service keys, code-signing keys, HSM firmware verification keys, backup encryption keys, and the keys that wrap other keys. Some of these protect confidentiality. A recorded ciphertext under a quantum-vulnerable key-establishment scheme is a harvest-now, decrypt-later target even if no chain signature is involved. NIST IR 8547 treats that confidentiality threat as a reason to migrate key establishment early. [1]

Consensus and staking keys are a fourth class on proof-of-stake networks. Ethereum validators use BLS signatures. A custody review that inventories only withdrawal addresses will miss the keys that attest and that authorize exits.

The classical custody controls still matter. An HSM that never exports a secp256k1 private key still holds a key whose public half may already be public. Threshold signing still produces a classical signature. Post-quantum migration changes the algorithms those controls protect. It does not replace the controls.

## 2. Where the NIST standards fit

FIPS 203 specifies ML-KEM for key establishment. Encapsulation keys are 800 bytes for ML-KEM-512, 1,184 bytes for ML-KEM-768, and 1,568 bytes for ML-KEM-1024. Shared secrets are 32 bytes. [2] IR 8547 recommends ML-KEM-768 as the default parameter set. [1] CNSA 2.0 requires ML-KEM-1024. [3] ML-KEM belongs in custody channels that today use RSA or elliptic-curve Diffie-Hellman: operator access, backup transport, inter-site links, and any envelope that must remain confidential for years. It does not authorize a Bitcoin or Ethereum spend.

FIPS 204 specifies ML-DSA. Public keys are 1,312, 1,952, and 2,592 bytes, and signatures are 2,420, 3,309, and 4,627 bytes, for ML-DSA-44, ML-DSA-65, and ML-DSA-87. [4] FIPS 205 specifies SLH-DSA, with public keys of 32, 48, or 64 bytes and signatures from 7,856 to 49,856 bytes depending on the parameter set. [5] These are the general-purpose signature replacements. They fit code signing, API authentication, internal approval workflows, and, once a chain verifies them, asset movement. CNSA 2.0 requires ML-DSA-87 for signatures, including firmware and software. [3]

SP 800-208 specifies LMS, HSS, XMSS, and XMSS-MT. NIST states that these schemes are not suitable for general use, because security depends on never reusing a one-time key, and that key and signature generation must occur in hardware cryptographic modules that do not allow secret keying material to be exported, even in encrypted form. [6] NSA recommends LMS with SHA-256/192 for software and firmware signing, and requires the state-management and hardware conditions in SP 800-208. [7] A firmware root of trust on an HSM or a signing appliance is the custody use that matches this profile. A customer withdrawal key that must sign many times, from more than one site, is not.

FN-DSA is not yet a FIPS. IR 8547 says NIST is developing a signature standard derived from Falcon. [1] Custody procurement should not treat a Falcon implementation as a NIST-approved substitute for ML-DSA or SLH-DSA.

```mermaid
flowchart TD
  A[Custody cryptographic inventory] --> B[Confidential channels and backups]
  A --> C[Firmware and software signing]
  A --> D[Asset and admin signatures]
  B --> E[ML-KEM, hybrid with classical KEM during transition]
  C --> F[LMS or XMSS under SP 800-208, or ML-DSA where state is hard to keep]
  D --> G[ML-DSA or SLH-DSA once the verifier accepts them]
  D --> H[Classical chain keys remain until the ledger and the custodian both retire them]
```

## 3. HSMs and cryptographic agility

An HSM migration fails in predictable places.

The module must generate the new key type, enforce non-export, and sign inside the boundary. PKCS #11 version 3.2 defines ML-DSA key-pair generation and the CKM_ML_DSA signing and verification mechanisms, including context strings and a choice between hedged and deterministic signing. [8] An application that still speaks an older PKCS #11 profile cannot assume those mechanisms exist on a deployed token. The inventory question is concrete: which production partitions can generate and use ML-DSA, ML-KEM, and SLH-DSA, and which can only verify a signature produced elsewhere.

FIPS 140 validation is the usual procurement gate for HSMs. IR 8547 says NIST will accommodate hybrid key establishment and dual signatures in FIPS 140 validation when they are suitably combined with a NIST-approved scheme. [1] A validated classical module is not a validated post-quantum module. Revalidation follows the algorithm and the firmware, not the logo on the appliance.

Key sizes change operational limits that custody systems hard-code. A 32-byte seed is not an ML-DSA private key. FIPS 204 private keys are 2,560, 4,032, or 4,896 bytes, although an implementation may store a 32-byte seed and expand it. [4] Backup formats, quorum smartcards, database columns, and ceremony scripts that assume a 32-byte secret will truncate or reject the new keys. Public-key distribution changes as well: a 1,312-byte ML-DSA-44 public key does not fit in fields and QR payloads built for a compressed secp256k1 key.

Agility also means the verifier can be changed. A custodian that can sign ML-DSA, while the chain, the exchange matching engine, and the withdrawal approver still require ECDSA, has not migrated the asset. Dual control should cover the algorithm identifier as well as the destination address. An approval screen that shows an address and hides the signature scheme will approve the wrong migration.

Firmware is the slowest HSM dependency. NSA's December 2026 advisory tells National Security System owners to prioritize quantum-resistant firmware signatures and hardware roots of trust, because those algorithms may be difficult or impossible to update after acquisition. [9] A custody HSM whose boot chain verifies only RSA or ECDSA can remain a classical root even after the application partition learns ML-DSA. SP 800-208 exists for that root, with the state and hardware constraints noted above. [6]

## 4. Threshold and MPC custody

Most institutional custody of chain assets uses multiparty computation or threshold ECDSA, or a multisig in which each participant key sits in a separate device. The chain verifies one classical public key, or a small set of them. The private key is never assembled in one place. That property is about insider theft and device compromise. It is independent of the quantum algorithm for discrete logarithms.

A threshold scheme is useful after migration only if the signature it produces verifies under the same public algorithm the chain or the internal approver uses. NIST's first call for multi-party threshold schemes, IR 8214C, asks for threshold schemes whose outputs can be used interchangeably with a reference primitive. The signing category includes ECDSA, EdDSA, ML-DSA, SLH-DSA, and the stateful hash-based schemes. [10] The call is a collection and analysis process. It is not a NIST threshold standard, and it does not certify any implementation.

Research threshold constructions for ML-DSA exist, including protocols that aim to emit signatures accepted by an unmodified ML-DSA verifier. Those papers also describe limits: rejection sampling and nonce handling do not thresholdize as directly as Schnorr signing, and some designs bound the number of signatures per key. [11] AN3 Research has not evaluated those implementations. The custody conclusion does not depend on a particular paper. A vendor claim of "post-quantum MPC" is incomplete unless it states the output signature format, the parameter set, the corruption threshold, whether the public key matches a FIPS 204 or FIPS 205 key, and whether the chain or the internal verifier has been tested against that format.

Stateful hash-based signatures are especially awkward in MPC. The one-time index is global state. Two sites that restore the same backup can reuse a one-time key and destroy the security of the scheme. SP 800-208's insistence on controlled hardware signing is a warning against casual distribution of LMS or XMSS state across an MPC cluster. [6]

Until threshold post-quantum signing is specified, implemented, and reviewed, a custodian can still reduce quantum exposure without pretending the threshold layer is finished:

- Keep classical threshold signing for chains that still verify classical signatures, and stop publishing participant public keys where the script type allows them to stay hashed.
- Use ML-DSA or SLH-DSA for off-chain custody approvals, code signing, and operator authentication, where the verifier is under the custodian's control.
- Require that any new threshold product export a public verification procedure a third party can run, not only a vendor SDK.

Hybrid approvals are reasonable during this period. An internal withdrawal can require both a classical threshold signature and an ML-DSA signature, with the chain spend still classical until the ledger migrates. IR 8547 describes dual signatures as a transition technique and notes the added complexity. [1] The classical half remains quantum-vulnerable. The hybrid is a hedge against a flaw in a new implementation, and a way to keep existing policy engines working. It is not the end state.

## 5. Timelines that infrastructure buyers already face

NIST IR 8547, finalized in October 2026, deprecates quantum-vulnerable public-key cryptography after 2030 and disallows it after 2035. For federal high-value assets and high-impact systems, the report records earlier dates from Executive Order 14412 and OMB Memorandum M-26-15: post-quantum key establishment by 31 December 2030, and post-quantum signatures by 31 December 2031. [1] On 3 December 2026 NIST said it would soon publish a more aggressive deprecation timeline and did not publish new dates. [12] Custody programs that sell to regulated institutions should plan against the dated IR 8547 schedule and expect it to tighten, not against an unpublished replacement.

CNSA 2.0 is narrower and stricter. The October 2026 FAQ requires ML-KEM-1024 and ML-DSA-87, and records the CNSSP 15 dates: CNSA 2.0 in new National Security System acquisitions by 1 January 2027, phase-out of equipment that cannot support CNSA 2.0 by 31 December 2030, and mandatory use of CNSA 2.0 by 31 December 2031 unless otherwise noted. [3] A commercial exchange is not an NSS. The dates still matter for HSM roadmaps, because vendors that sell into that market are being asked for the same algorithms, at the highest parameter sets, on a fixed acquisition calendar.

NSA's software and firmware signing guidance is earlier than the general 2035 horizon: transition signing immediately, use CNSA 2.0 signing for new software and firmware, and move deployed signing to CNSA 2.0. [7] For a custodian, that maps to HSM firmware, wallet binaries, and the update channel that can replace a signing policy. An asset-key migration that leaves the update channel on a classical signature can be undone by a forged update.

## 6. Readiness checklist

The following checks are written for a custodian or an exchange. Each item can be answered from an inventory and a vendor attestation. None of them requires a quantum computer.

1. Inventory every key by purpose: asset, admin, consensus, backup, transport, code signing, and firmware verification. Record the algorithm, the parameter set, where the public key is published, and whether the private key can still sign.
2. Mark asset and admin keys whose public halves are already public. On Bitcoin, include P2PK, bare multisig, Taproot, and any reused hashed address that still holds value. On Ethereum, include every externally owned account and every contract admin key that has signed.
3. Separate confidentiality systems from signature systems. List every channel and backup that uses RSA, finite-field Diffie-Hellman, or elliptic-curve Diffie-Hellman, and assign an ML-KEM migration owner. Prefer ML-KEM-768 unless a CNSA 2.0 obligation requires ML-KEM-1024.
4. Identify firmware and software verification roots. If the root cannot be updated, record whether a replacement device with a hash-based or ML-DSA root is available before the current device is redeployed.
5. Ask each HSM vendor which partitions implement ML-KEM, ML-DSA, and SLH-DSA, which PKCS #11 mechanisms they expose, whether private keys are non-exportable, and what FIPS 140 validation covers the new algorithms.
6. Check backup, ceremony, and database formats against FIPS 204 and FIPS 205 key and signature lengths. Reject any path that assumes a 32-byte private key or a 33-byte public key.
7. For MPC and threshold products, require the output signature format, the parameter set, the threshold, and an independent verification procedure. Do not accept "quantum-safe shares" as a substitute for a post-quantum signature.
8. Keep classical chain signing only for as long as the ledger requires it, and stop creating new long-exposure outputs. A fresh hashed Bitcoin address, never reused, is an interim control. It is not a post-quantum key.
9. Put admin keys, bridge keys, and upgrade keys ahead of retail accounts in the migration order. A small exposed admin set can dominate the loss.
10. Define the retirement condition for each classical key: the date or the chain rule after which that key must no longer be sufficient to move assets or approve an update.
11. Track NIST IR 8547 and any replacement timeline NIST publishes, and track CNSSP 15 dates for any system that will be sold into National Security Systems.
12. Record what has not been tested. A paper migration plan is not evidence that a production signer, a chain verifier, and a backup restore all accept the same post-quantum object.

## 7. What this paper does not claim

AN3 Research did not benchmark an HSM, did not implement threshold ML-DSA, and did not review a named custodian's production keys. The checklist is a control list derived from the standards cited above. Vendor support changes, and a mechanism listed in PKCS #11 is not proof that a given deployed module implements it. Chain verification of ML-DSA and SLH-DSA remains a protocol decision for each ledger. Until that decision is activated, custody migration of asset keys is necessarily partial: internal systems can move first, and the public chain key remains classical and, if already revealed, exposed.

## References

1. National Institute of Standards and Technology, "Transition to Post-Quantum Cryptography Standards," NIST IR 8547, October 2026. https://doi.org/10.6028/NIST.IR.8547
2. National Institute of Standards and Technology, "Module-Lattice-Based Key-Encapsulation Mechanism Standard," FIPS 203, 13 August 2024. https://doi.org/10.6028/NIST.FIPS.203
3. National Security Agency, "Commercial National Security Algorithm Suite 2.0 and Quantum Computing Frequently Asked Questions," version 2.2, October 2026. https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF
4. National Institute of Standards and Technology, "Module-Lattice-Based Digital Signature Standard," FIPS 204, 13 August 2024. https://doi.org/10.6028/NIST.FIPS.204
5. National Institute of Standards and Technology, "Stateless Hash-Based Digital Signature Standard," FIPS 205, 13 August 2024. https://doi.org/10.6028/NIST.FIPS.205
6. National Institute of Standards and Technology, "Recommendation for Stateful Hash-Based Signature Schemes," NIST SP 800-208, October 2020. https://doi.org/10.6028/NIST.SP.800-208
7. National Security Agency, "Announcing the Commercial National Security Algorithm Suite 2.0," September 2022. https://media.defense.gov/2025/May/30/2003728741/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS.PDF
8. OASIS, "PKCS #11 Cryptographic Token Interface Base Specification Version 3.2," ML-DSA mechanisms. https://docs.oasis-open.org/pkcs11/pkcs11-spec/v3.2/pkcs11-spec-v3.2.pdf
9. National Security Agency, "NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems," 2 December 2026. https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
10. National Institute of Standards and Technology, "First Call for Multi-Party Threshold Schemes," NIST IR 8214C, January 2026. https://csrc.nist.gov/pubs/ir/8214/c/final and https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8214C.pdf
11. "Quorus: Efficient, Scalable Threshold ML-DSA Signatures from MPC," USENIX Security 2026, preprint. https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_bienstock.pdf
12. National Institute of Standards and Technology, "NIST Statement on Implications of Recent Research on Cryptographic Security," 3 December 2026. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security
13. National Institute of Standards and Technology, "Post-Quantum Cryptography," project page updated 14 December 2026. https://csrc.nist.gov/projects/post-quantum-cryptography
14. "On lattices, learning with errors, random linear codes, and cryptography," STOC 2005. https://doi.org/10.1145/1060590.1060603
15. "Algorithms for Quantum Computation: Discrete Logarithms and Factoring," FOCS 1994. https://doi.org/10.1109/SFCS.1994.365700
