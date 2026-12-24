# Migrating chain and wallet signatures to post-quantum cryptography

AN3 Research  
AN3 Security  
December 2026

## Abstract

Bitcoin and Ethereum authorize spends with ECDSA or Schnorr signatures over secp256k1. Ed25519 is the other common wallet signature. These are discrete-logarithm signatures. NIST lists ECDSA and EdDSA among the algorithms to be deprecated after 2030 and disallowed after 2035. The replacements that are standardized today are ML-DSA in FIPS 204 and SLH-DSA in FIPS 205. Both are much larger than the signatures chains verify now. This paper sets out the sizes, converts those sizes into Ethereum calldata gas and Bitcoin witness weight using the published fee rules, and separates the migration paths that already exist: account abstraction and delegated execution on Ethereum, script and witness changes on Bitcoin, and hybrid verification during the transition. FN-DSA is not treated as a deployable standard, because NIST had not published FIPS 206 as of December 2026.

## 1. What has to be replaced

FIPS 186-5 specifies RSA, ECDSA, and EdDSA. [1] secp256k1 is the curve used by Bitcoin and by Ethereum externally owned accounts. It is not one of the NIST-recommended curves in SP 800-186, but the quantum attack is the same elliptic-curve discrete logarithm. Ed25519 public keys are 32 bytes and signatures are 64 bytes. [2] A compressed secp256k1 public key is 33 bytes; an uncompressed key is 65 bytes, and Ethereum hashes the 64-byte coordinate pair without the SEC prefix. [3] [4] BIP 340 Schnorr signatures are a fixed 64 bytes, and BIP 340 notes that DER-encoded ECDSA signatures are variable and up to 72 bytes. [5]

NIST IR 8547 places ECDSA at 112 bits of classical security or above, and EdDSA at 128 bits or above, on the same transition: deprecated after 2030, disallowed after 2035. [6] The post-quantum signature standards named in that report are ML-DSA, SLH-DSA, and the stateful hash-based schemes in SP 800-208. Stateful schemes are a poor fit for wallet signing, because each one-time key must be used once and NIST requires key and signature generation in hardware modules that do not export the secret key. [7] Wallet and chain migration therefore centers on ML-DSA and SLH-DSA.

The lattice signatures rest on module learning with errors and related module problems. The 2005 learning-with-errors paper is the source of the learning-with-errors problem and of the reduction from worst-case lattice problems. [8] SLH-DSA rests on the security of the underlying hash functions. Neither family is known to fall to the quantum algorithm for discrete logarithms.

## 2. Sizes

FIPS 204 Table 2 gives the ML-DSA sizes in bytes. [9]

| Parameter set | NIST category | Private key | Public key | Signature |
| --- | --- | --- | --- | --- |
| ML-DSA-44 | 2 | 2,560 | 1,312 | 2,420 |
| ML-DSA-65 | 3 | 4,032 | 1,952 | 3,309 |
| ML-DSA-87 | 5 | 4,896 | 2,592 | 4,627 |

IR 8547 lists the classical security strengths of these sets as 128, 192, and 256 bits, with a note that ML-DSA-44 falls to Category 1 if the random-bit generator used with it has less than 192 bits of security. [6] CNSA 2.0 requires ML-DSA-87. [10]

FIPS 205 Table 2 gives SLH-DSA public-key and signature sizes. The SHA2 and SHAKE variants of the same parameter set have the same sizes. [11]

| Parameter set | Category | Public key | Signature |
| --- | --- | --- | --- |
| SLH-DSA-128s | 1 | 32 | 7,856 |
| SLH-DSA-128f | 1 | 32 | 17,088 |
| SLH-DSA-192s | 3 | 48 | 16,224 |
| SLH-DSA-192f | 3 | 48 | 35,664 |
| SLH-DSA-256s | 5 | 64 | 29,792 |
| SLH-DSA-256f | 5 | 64 | 49,856 |

The "s" sets make smaller signatures and slower signing. The "f" sets sign faster and produce larger signatures. FIPS 205 states that a key pair may sign up to \(2^{64}\) messages. [11]

Against the classical baselines, the ratios are large. An ML-DSA-44 signature is 2,420 bytes, against 64 bytes for Ed25519 or BIP 340 Schnorr, and against at most 72 bytes for DER ECDSA. An ML-DSA-44 public key is 1,312 bytes, against 32 or 33 bytes. SLH-DSA public keys stay small, 32 to 64 bytes, but even the smallest SLH-DSA signature in FIPS 205 is 7,856 bytes.

```mermaid
flowchart LR
  A[Classical signature 64 to 72 bytes] --> B[ML-DSA-44 signature 2420 bytes]
  A --> C[SLH-DSA-128s signature 7856 bytes]
  D[Classical public key 32 or 33 bytes] --> E[ML-DSA-44 public key 1312 bytes]
  D --> F[SLH-DSA-128 public key 32 bytes]
```

## 3. On-chain cost

Size becomes a fee only after the chain's accounting rule is applied. The figures below are arithmetic on the published sizes and the published rules. They are not measurements of a live mempool.

### 3.1 Ethereum calldata

After EIP-2028, a non-zero calldata byte costs 16 gas and a zero byte costs 4 gas. [12] EIP-7623, activated with Pectra on 7 May 2025, keeps that standard price when execution gas is high enough, and applies a floor of 10 gas per zero byte and 40 gas per non-zero byte to transactions whose cost is dominated by data. [13] [14] EIP-7976, which would raise that floor to 64 gas per byte, is scheduled for Glamsterdam and was not active on mainnet at the time of writing. [15]

A post-quantum signature is effectively random, so treating every byte as non-zero is the right planning assumption. Under the standard 16-gas price, which applies when the transaction also does substantial verification work:

| Object | Bytes | Calldata gas at 16 per byte |
| --- | --- | --- |
| Ed25519 or Schnorr signature | 64 | 1,024 |
| DER ECDSA signature, upper bound | 72 | 1,152 |
| ML-DSA-44 signature | 2,420 | 38,720 |
| ML-DSA-65 signature | 3,309 | 52,944 |
| ML-DSA-87 signature | 4,627 | 74,032 |
| SLH-DSA-128s signature | 7,856 | 125,696 |
| ML-DSA-44 public key | 1,312 | 20,992 |
| ML-DSA-87 public key | 2,592 | 41,472 |

If the same ML-DSA-44 signature were priced entirely at the EIP-7623 floor of 40 gas per non-zero byte, the calldata charge would be 96,800 gas. Verification cost is additional and depends on the implementation: a precompile, a native opcode, or EVM bytecode. This paper does not assign a gas schedule to verification, because Ethereum had not activated a consensus rule that prices ML-DSA or SLH-DSA verification as of December 2026. The Ethereum Foundation's public roadmap describes post-quantum devnets and a later protocol upgrade; those items are plans, not a mainnet fee schedule. [16]

For a simple transfer, replacing a compact ECDSA signature with a 2,420-byte ML-DSA-44 signature adds tens of thousands of calldata gas before verification is counted. That cost is material, and it is still a poor reason to store the signature in contract storage.

### 3.2 Bitcoin weight

BIP 141 defines block weight as base size times 3 plus total size, with a limit of 4,000,000 weight units. Non-witness bytes weigh 4 units; witness bytes weigh 1. [17] A signature carried in the witness is therefore charged at one weight unit per byte.

| Witness object | Bytes | Weight units |
| --- | --- | --- |
| Schnorr signature | 64 | 64 |
| DER ECDSA signature, upper bound | 72 | 72 |
| ML-DSA-44 signature | 2,420 | 2,420 |
| ML-DSA-65 signature | 3,309 | 3,309 |
| ML-DSA-87 signature | 4,627 | 4,627 |
| SLH-DSA-128s signature | 7,856 | 7,856 |
| ML-DSA-44 public key, if revealed in the witness | 1,312 | 1,312 |

A block that contained nothing except ML-DSA-44 signatures could hold at most \(4{,}000{,}000 / 2{,}420 = 1{,}652\) such signatures. Real transactions also carry inputs, outputs, and other witness elements, so the practical capacity is lower. The bound is only a capacity illustration. It shows why a Bitcoin migration cannot treat signature size as a wallet-only problem. Fee markets, relay policy, and the incentive to fill witness space all change when the authorization data grows by more than an order of magnitude.

If a future output type commits to a hash of the post-quantum public key, the public key is revealed at spend time and is charged as witness data. For ML-DSA-44 that is another 1,312 weight units on top of the 2,420-byte signature. SLH-DSA avoids most of that public-key cost and pays for it in signature size.

## 4. Lattice and hash-based tradeoffs

ML-DSA is the general-purpose choice. Signing and verification are fast relative to SLH-DSA, signatures are a few kilobytes, and the public key is large. The security argument is lattice-based. Implementations must handle rejection sampling, and hedged signing is specified in FIPS 204 so that a weak random source does not by itself determine the nonce. [9] For a chain, the operational costs are bandwidth, verification time in every full node, and the need for a new sighash and encoding.

SLH-DSA is the conservative choice. Its security assumption is hash-function security, which has a longer public cryptanalytic history than module lattices. Public keys are small enough to sit in places where a 1,312-byte key does not. Signatures are large, and signing is expensive, especially for the "s" parameter sets. A high-throughput wallet or a consensus signer that must produce many signatures per second will feel that cost. A cold root key that signs rarely may prefer it.

Hash-based signatures also avoid a class of lattice implementation failures. They do not avoid side channels entirely, and they do not shrink the on-chain footprint. A chain that must keep blocks small may still choose ML-DSA for ordinary spends and reserve SLH-DSA for rare, high-value authorizations.

FN-DSA, the planned standard derived from Falcon, is often proposed because Falcon signatures are smaller than ML-DSA signatures. NIST IR 8547 says only that NIST is developing a FIPS for a signature algorithm derived from Falcon. [6] The NIST PQC project page, updated 14 December 2026, still lists Falcon as selected for ongoing standardization. [18] Until a FIPS is published, Falcon encodings and sizes from the submission documents are not a NIST standard, and this paper does not use them as migration parameters. NSA's CNSA 2.0 FAQ states that NSA does not anticipate adding FN-DSA to CNSA 2.0. [10]

## 5. Where verification can live

### 5.1 Ethereum

An externally owned account is verified by the protocol's ECDSA recovery. Changing that rule is a consensus change. Two existing mechanisms move verification into code without waiting for every account to become a native post-quantum account.

ERC-4337 account abstraction lets a smart account define its own validation function. A wallet can already deploy an account whose validation logic checks an ML-DSA or SLH-DSA signature, provided the implementation is correct and the gas is paid. The cost is the calldata computed above, plus the gas of the validation code or of any precompile the chain later adds. This path does not, by itself, retire the original externally owned account key if that key can still authorize transactions or ERC-1271 signatures.

EIP-7702, activated with Pectra, lets an externally owned account set a delegation indicator and execute code at another address. [19] The authorization is itself an ECDSA signature by the existing key. Delegation can add batching, sponsorship, and a new validation path. It does not revoke the classical key. A quantum attacker who recovers that key can still sign a new authorization, or a classical transaction, unless the protocol later restricts what the old key can do. The Ethereum Foundation FAQ states that EIP-7702 delegation alone leaves the original key's authority in place. [16]

A precompile or a new transaction type is the efficient end state. It prices verification in consensus, gives every client the same implementation, and avoids paying EVM gas for lattice arithmetic. It also freezes a parameter set into the protocol. Chains should expect to carry more than one post-quantum scheme, because a later break or a size improvement will otherwise require another hard fork.

### 5.2 Bitcoin

Bitcoin has no account abstraction. A new signature scheme requires new consensus rules for how a witness is parsed and checked. Draft BIP 360 proposes pay-to-Merkle-root outputs that keep Taproot-style script trees and remove the key-path spend, so that the output does not publish a quantum-vulnerable public key. The draft is explicit that this addresses long-exposure attacks, and that short-exposure protection may require post-quantum signatures. [20] Draft BIP 361 then proposes a later sunset of legacy ECDSA and Schnorr spends, after a post-quantum output type exists. [21] Both documents are drafts. Neither is an activated rule.

Witness discount helps post-quantum signatures more than a flat byte limit would, because witness bytes weigh one quarter of base bytes. It does not make a 2,420-byte signature cheap. Any deployment also has to decide standardness, signature hashing, and how a hybrid witness is relayed before activation.

### 5.3 Layer 2 systems

A rollup inherits the settlement chain's data costs if it posts signatures or public keys to Ethereum calldata or blobs. Larger signatures increase the bytes per user operation and can push a batch into the calldata floor. A rollup that verifies signatures in its own execution environment can adopt ML-DSA earlier than Ethereum L1, but withdrawals and forced transactions still depend on L1 authorization. If the L1 account or the bridge admin key remains classical and exposed, the L2 migration does not protect the assets at the boundary.

Bridges and multisig admin sets are the concentrated case. A small number of exposed classical keys can control a large locked balance. Those keys should be first in any migration inventory, ahead of retail accounts that have never signed.

## 6. Hybrid and dual signatures

NIST IR 8547 describes dual signatures as two or more signatures on the same message, verified together, and says existing NIST guidance can accommodate them when at least one component is NIST-approved. The report also says hybrid constructions add complexity and are typically temporary. [6]

For a chain, a conservative hybrid requires both a classical signature and a post-quantum signature during the transition. Theft then requires breaking both, or breaking the post-quantum scheme and also holding the classical private key. The costs add. An ML-DSA-44 signature plus a 64-byte Schnorr signature is 2,484 bytes before public keys. The classical public key must still be handled so that the hybrid does not publish a key that a later quantum attacker can use after the post-quantum half is somehow bypassed. A hybrid that reveals the classical public key at rest recreates the long-exposure problem for that half.

A second hybrid, used by some protocol designs, accepts either signature during a transition window. That preserves availability if one verifier is not yet deployed. It does not preserve security against a quantum attacker, because the classical signature remains sufficient.

Hybrid verification also multiplies with multisig. A 2-of-3 of ML-DSA-44 signatures is 4,840 bytes of signatures before public keys and script overhead. Fee models and account gas limits written for 64-byte signatures will not survive that change.

## 7. Migration constraints for L1s and L2s

Full nodes must verify the new signatures at chain rate. A scheme that is acceptable in a wallet can still be too large for every node to check on every spend. Encodings must match FIPS 204 and FIPS 205 exactly, including the fixed public-key and signature lengths those standards require.

Lost keys cannot sign a migration. A rule that requires the old key leaves those coins behind. A later rule that refuses the old signature freezes them. Hiding a public key remains useful only while the key is unpublished, and only until a machine can attack the spend itself. Every Ethereum account that has already transacted has already published its key.

## References

1. National Institute of Standards and Technology, "Digital Signature Standard (DSS)," FIPS 186-5, 3 February 2023. https://doi.org/10.6028/NIST.FIPS.186-5
2. "Edwards-Curve Digital Signature Algorithm (EdDSA)," RFC 8032, January 2017. https://www.rfc-editor.org/rfc/rfc8032
3. Standards for Efficient Cryptography Group, "SEC 1: Elliptic Curve Cryptography," version 2.0, 2009. https://www.secg.org/sec1-v2.pdf
4. "Ethereum: A Secure Decentralised Generalised Transaction Ledger," Appendix F. https://ethereum.github.io/yellowpaper/paper.pdf
5. "Schnorr Signatures for secp256k1," BIP 340. https://bitcoin.org/bip/340/
6. National Institute of Standards and Technology, "Transition to Post-Quantum Cryptography Standards," NIST IR 8547, October 2026. https://doi.org/10.6028/NIST.IR.8547
7. National Institute of Standards and Technology, "Recommendation for Stateful Hash-Based Signature Schemes," NIST SP 800-208, October 2020. https://doi.org/10.6028/NIST.SP.800-208
8. "On lattices, learning with errors, random linear codes, and cryptography," STOC 2005, pp. 84-93. https://doi.org/10.1145/1060590.1060603
9. National Institute of Standards and Technology, "Module-Lattice-Based Digital Signature Standard," FIPS 204, 13 August 2024. https://doi.org/10.6028/NIST.FIPS.204
10. National Security Agency, "Commercial National Security Algorithm Suite 2.0 and Quantum Computing Frequently Asked Questions," version 2.2, October 2026. https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF
11. National Institute of Standards and Technology, "Stateless Hash-Based Digital Signature Standard," FIPS 205, 13 August 2024. https://doi.org/10.6028/NIST.FIPS.205
12. "Transaction data gas cost reduction," EIP-2028. https://eips.ethereum.org/EIPS/eip-2028
13. "Increase calldata cost," EIP-7623. https://eips.ethereum.org/EIPS/eip-7623
14. "Hardfork Meta - Pectra," EIP-7600. https://eips.ethereum.org/EIPS/eip-7600
15. "Increase Calldata Floor Cost," EIP-7976. https://eips.ethereum.org/EIPS/eip-7976
16. Ethereum Foundation, "Ethereum, quantum computing and AI: FAQ," and the Ethereum post-quantum roadmap page. https://pq.ethereum.org/faq/ and https://pq.ethereum.org/
17. "Segregated Witness (Consensus layer)," BIP 141. https://bitcoin.org/bip/141/
18. National Institute of Standards and Technology, "Post-Quantum Cryptography," project page updated 14 December 2026. https://csrc.nist.gov/projects/post-quantum-cryptography
19. "Set Code for EOAs," EIP-7702. https://eips.ethereum.org/EIPS/eip-7702
20. "Pay-to-Merkle-Root (P2MR)," BIP 360, draft. https://bitcoin.org/bip/360/
21. "Post Quantum Migration and Legacy Signature Sunset," BIP 361, draft. https://bitcoin.org/bip/361/
22. "Algorithms for Quantum Computation: Discrete Logarithms and Factoring," FOCS 1994. https://doi.org/10.1109/SFCS.1994.365700
