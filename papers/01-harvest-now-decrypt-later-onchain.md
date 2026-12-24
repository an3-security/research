# Harvest-now, decrypt-later on public chains and in digital-asset custody

AN3 Research  
AN3 Security  
December 2026

## Abstract

Harvest-now, decrypt-later is usually described as the recording of encrypted traffic for later decryption. On a public blockchain the same adversary does not need to break a session key. The ledger already publishes the material a later quantum computer needs: public keys, signatures from which public keys can be recovered, and a permanent history of both. This paper separates confidentiality harvest from authenticity harvest, states what is exposed on Bitcoin and Ethereum today, and ties the timing problem to NIST's published transition schedule and to cited estimates of the quantum resources required to solve the elliptic-curve discrete logarithm on secp256k1. The operational consequence for custody is that a key whose public half is already on chain remains a standing target for as long as value sits behind it, including keys held in multisig and in cold storage.

## 1. Two harvest problems

NIST IR 8547 defines the harvest-now, decrypt-later threat as the collection of encrypted data now, with decryption deferred until a cryptographically relevant quantum computer exists. The report treats that threat as a principal reason to migrate key establishment before such a machine is built, because sensitive data often remains valuable for years. [1]

That definition is about confidentiality. A recorded TLS session, an encrypted backup, or a key-establishment transcript protected only by finite-field Diffie-Hellman, elliptic-curve Diffie-Hellman, or RSA can be stored and attacked later. The quantum algorithm for discrete logarithms and factoring solves integer factorization and discrete logarithms, including elliptic-curve discrete logarithms, in polynomial time on a quantum computer. [2] Once the long-term key or the ephemeral shared secret is recovered, the recorded ciphertext is readable.

Public ledgers add a second harvest, which is about authenticity rather than confidentiality. Bitcoin and Ethereum do not encrypt the chain. They publish transactions, and in many cases they publish the public keys that authorize those transactions. An adversary can copy the chain today, wait, and later derive private keys from public keys that were already visible. The asset is then spent by a forged signature. No ciphertext needs to have been collected. The "harvest" is the public key itself, and the "later" is the first machine that can run the quantum algorithm for discrete logarithms and factoring against that key.

Quantum search is a different and weaker concern. It searches an unstructured space of size \(N\) in about \(\sqrt{N}\) steps. [3] Applied to a hash preimage, it reduces the query complexity, but the concrete cost of a reversible hash circuit is far above the query count alone. NIST's transition report states that approved symmetric primitives with at least 128 bits of classical security are believed to meet at least Category 1 in the post-quantum security categories. [1] Hash-based address hiding therefore remains meaningful against a quantum adversary. It does not hide a public key that has already been revealed by a spend, a reused address, or an output that stores the key in the locking script.

```mermaid
flowchart TD
  A[Public chain or recorded session] --> B{What was published?}
  B -->|Ciphertext under ECDH, DH, or RSA| C[Confidentiality harvest]
  B -->|Public key or recoverable signature| D[Authenticity harvest]
  C --> E[Later CRQC recovers the shared secret]
  D --> F[Later CRQC recovers the private key]
  E --> G[Recorded plaintext becomes readable]
  F --> H[Funds behind that key can be spent]
```

## 2. What is already on the ledger

### 2.1 Bitcoin output types

A pay-to-public-key output places the secp256k1 public key in the locking script. Anyone reading the chain can copy that key. Early coinbase outputs used this form, and a large stock of those coins has never moved. A pay-to-public-key-hash output, and the later pay-to-witness-public-key-hash form, commit only to a hash of the public key. The key appears when the output is spent. If the same address later receives further coins, those coins sit behind a key that is already public. [4] [5]

Pay-to-multisig, in the legacy bare form, likewise places the participant public keys in the locking script. Pay-to-script-hash and pay-to-witness-script-hash hide the redeem script, and the keys inside it, until the spend. Pay-to-Taproot stores a tweaked public key in the output. The Google Quantum AI cryptocurrency analysis treats P2PK, bare multisig, and P2TR as exposed at rest, and treats hashed output types as exposed at rest only after the key has been revealed by a prior spend or by reuse. [5]

The exposure is therefore not "Bitcoin uses ECDSA." It is "this unspent output is controlled by a public key that an observer can already read."

### 2.2 Ethereum accounts

An Ethereum externally owned account address is the rightmost 160 bits of the Keccak-256 hash of the 64-byte public key. The Yellow Paper specifies recoverable ECDSA on secp256k1: a signature carries a recovery identifier, and the public key can be recovered from the signature and the signed hash. [6] Receiving ether does not publish the public key. The first outgoing transaction does, because the signature is on chain and the key is recoverable from it. The same key continues to control the account. Address rotation is not a protocol feature of an externally owned account; moving to a fresh key means abandoning the account.

Off-chain signatures have the same effect for anyone who sees them. A signed message, including typed data used for permits and orders, lets the recipient recover the public key even if that signature never lands on chain. The Ethereum Foundation's post-quantum FAQ states this directly: once the key is known, a large enough quantum computer could recover the private key, and sending a transaction reveals the key from then on. [7]

### 2.3 What a custodian publishes without meaning to

Custody systems concentrate the same exposure.

A hot wallet that has signed even once has a public key that counterparties, chain observers, and the custodian's own logs may hold. A deposit address that was reused after a sweep leaves residual balance, or later deposits, behind a revealed key. A multisig whose participant keys were published in a bare script, or revealed by an earlier spend of a hashed script, gives a later attacker a set of discrete logarithms to solve. Threshold ECDSA and threshold EdDSA do not change the verification equation that the chain checks. The chain still verifies a classical signature under a classical public key. Splitting the private key across devices protects against theft of a share. It does not protect a public key that is already known.

Long-lived keys make the shelf life worse. An exchange cold wallet, a foundation treasury, a bridge admin key, and a validator withdrawal credential are often intended to remain valid for years. The shelf-life inequality is the usual planning form of that fact: if the time data or a key must remain secure, plus the time required to migrate, exceeds the time until a capable quantum computer, the asset is already at risk. [8] For a custody key, the shelf life is the remaining life of the assets behind the key, which for a dormant treasury can be indefinite.

## 3. Timelines that can be cited

No public source gives a date on which a cryptographically relevant quantum computer will exist. What can be cited is the policy schedule and the resource estimates.

NIST IR 8547, finalized in October 2026, states that NIST will deprecate quantum-vulnerable public-key cryptography after 2030 and disallow it under NIST standards and guidelines after 2035. ECDSA and EdDSA are listed among the signature algorithms on that schedule. The same report records that National Security Memorandum 10 set 2035 as the federal migration target, and that Executive Order 14412 and OMB Memorandum M-26-15 require high-value assets and high-impact federal systems to adopt post-quantum key establishment by 31 December 2030 and post-quantum signatures by 31 December 2031. [1] On 3 December 2026 NIST stated that it remains confident in its post-quantum standards and that it will soon release a revised and more aggressive deprecation timeline. The statement did not publish replacement dates. Until NIST publishes them, the dated schedule in force is the one in IR 8547. [9]

NSA's CNSA 2.0 FAQ, version 2.2 of October 2026, records the CNSSP 15 dates for National Security Systems: CNSA 2.0 required in new acquisitions by 1 January 2027, equipment that cannot support CNSA 2.0 phased out by 31 December 2030, and CNSA 2.0 mandated by 31 December 2031 unless otherwise noted. [10] Those dates bind NSS procurement. They are still the clearest official statement that signature infrastructure with a long replacement cycle is already inside a migration window.

Resource estimates have moved, and they should be read as estimates under stated hardware assumptions, not as a countdown.

| Source | Target | Cited resource claim |
| --- | --- | --- |
| ASIACRYPT 2017 resource estimates | ECDLP on a 256-bit prime field, illustrated on NIST P-256 | 2,330 logical qubits and about \(1.26 \times 10^{11}\) Toffoli gates for the full quantum discrete-logarithm algorithm [11] |
| AVS Quantum Science, 2022 | 256-bit elliptic-curve keys used by Bitcoin | 317 million physical qubits to finish within one hour, or 13 million within one day, under surface-code assumptions of 1 microsecond cycles and \(10^{-3}\) gate error [12] |
| 2026 secp256k1 resource estimates | ECDLP-256 on secp256k1 | At most 1,200 logical qubits and 90 million Toffoli gates, or at most 1,450 logical qubits and 70 million Toffoli gates; fewer than 500,000 physical qubits and a runtime of minutes on a superconducting architecture with \(10^{-3}\) error rates [5] [13] |

The 2017 and 2022 figures are logical or physical counts under the papers' own circuit and hardware models. The 2026 figures are the authors' compiled circuits, checked in that work by a zero-knowledge proof of the resource claim, and their physical-qubit and runtime numbers assume a fast-clock superconducting machine. A slower architecture can change the runtime without changing the fact that a published public key is the input to the attack. AN3 Research has not reproduced these circuits.

The 2026 analysis also distinguishes on-spend attacks from at-rest attacks. An on-spend attack must finish while a transaction is unconfirmed. The same paper gives approximate settlement windows of about 10 minutes for Bitcoin and about 12 seconds for Ethereum, and estimates that a primed superconducting attack on secp256k1 could take on the order of 9 minutes. Under that estimate, early fast-clock machines are a direct threat to Bitcoin spends and a weaker threat to Ethereum's shorter inclusion window, while at-rest attacks on keys that are already public do not depend on the block interval. [5] The Ethereum Foundation's FAQ draws the same operational conclusion: the main risk is to keys already revealed. [7]

## 4. Why exposed keys dominate the custody problem

A hashed address that has never spent is protected, against the quantum algorithm for discrete logarithms and factoring, by the preimage resistance of the hash. The attacker does not have the public key. That protection ends at the first spend, and it never applied to P2PK, bare multisig, or Taproot outputs.

For a custodian the practical classes are therefore:

1. Outputs and accounts whose public keys are already public, and that still hold value. These are at-rest targets. Confirmation time does not help.
2. Outputs whose keys are still hidden. These are safe at rest, and become short-exposure targets only during a spend, and only if the attacker can finish inside the confirmation window.
3. Keys that must remain valid after the owner can no longer migrate, because the private key is lost. Dormant P2PK coins are the Bitcoin example. The 2026 Google analysis states that P2PK scripts secure over 1.7 million BTC, and that dormant quantum-vulnerable bitcoin across script types may reach 2.3 million BTC. [5] Those coins cannot be moved by a later software upgrade unless the protocol changes the spending rules.

Multisig changes the attacker's work factor only while the participant keys stay hidden, or while the threshold is high enough that several independent discrete logarithms must be solved. Once each participant key is public, an \(m\)-of-\(n\) policy requires \(m\) successful key recoveries, not a break of the multisig construction itself. A 2-of-3 whose three public keys are on chain is three discrete-logarithm instances, of which any two suffice.

Cold storage does not remove a published key from the chain. An air gap protects the private key against network theft. It does nothing against an adversary who already has the public key and later obtains a quantum computer. The cold key is safe at rest only if its public key was never revealed and the eventual spend is not itself exposed for longer than the attacker needs.

## 5. What harvest-now means for a migration plan

Confidentiality harvest and authenticity harvest should be inventoried separately.

For confidentiality, the assets are backups, inter-site links, customer-data stores, and any channel that uses quantum-vulnerable key establishment. ML-KEM, specified in FIPS 203, is the NIST key-encapsulation standard for that migration. FIPS 203 gives encapsulation-key sizes of 800, 1,184, and 1,568 bytes for ML-KEM-512, ML-KEM-768, and ML-KEM-1024. [14] NIST IR 8547 recommends ML-KEM-768 as the default parameter set. [1] CNSA 2.0 requires ML-KEM-1024 for National Security Systems. [10]

For authenticity, the assets are every public key that authorizes funds, and every policy that decides when that key is revealed. The signature migration itself is the subject of the next paper in this series. The harvest analysis already constrains the order of work:

- Stop creating new long-exposure outputs. On Bitcoin that means no new P2PK, no bare multisig, no Taproot key-path outputs if the operational choice is to avoid publishing the key, and no address reuse. On Ethereum it means treating every account that has ever sent a transaction as exposed.
- Move value off keys that are already public, onto keys whose public halves are not published, as an interim control. This does not survive a machine fast enough to attack a spend in the mempool. It does remove the standing target that exists today.
- Do not treat a later protocol upgrade as a remedy for keys that can no longer sign. Lost keys cannot migrate themselves.
- Keep an inventory of admin keys, bridge keys, and withdrawal credentials with the same exposure test used for customer addresses. The 2026 Ethereum analysis separates account keys, contract admin keys, and consensus keys because each class fails differently. [5]

Hybrid signatures and post-quantum account schemes matter, and they are not a substitute for knowing which keys are already public. A hybrid spend still reveals a classical public key if the classical half of the scheme requires it. Until the classical key is retired, the harvest of that key remains useful to a later attacker.

## 6. Limits of this analysis

This paper does not estimate a date for a cryptographically relevant quantum computer. It does not recount the current UTXO set. Published exposure totals differ by date and by method; those censuses are compared in the third paper in this series. It does not claim that any named institution is currently harvesting chain data. The claim is narrower: the data a later attacker would want is already public, the algorithms that use it are known, and the keys that custody systems keep alive for years are exactly the keys for which the shelf-life inequality is hardest to satisfy.

## References

1. National Institute of Standards and Technology, "Transition to Post-Quantum Cryptography Standards," NIST IR 8547, October 2026. https://doi.org/10.6028/NIST.IR.8547
2. "Algorithms for Quantum Computation: Discrete Logarithms and Factoring," Proceedings of the 35th Annual Symposium on Foundations of Computer Science, 1994, pp. 124-134. https://doi.org/10.1109/SFCS.1994.365700
3. "A Fast Quantum Mechanical Algorithm for Database Search," Proceedings of the 28th Annual ACM Symposium on Theory of Computing, 1996. https://arxiv.org/abs/quant-ph/9605043
4. Deloitte, "Quantum computers and the Bitcoin blockchain," 2019. https://www.deloitte.com/nl/en/services/consulting-risk/perspectives/quantum-computers-and-the-bitcoin-blockchain.html
5. "Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations," PRX Quantum 7, 031001, 2026; whitepaper dated 30 March 2026. https://doi.org/10.1103/j3xf-bw18 and https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf
6. "Ethereum: A Secure Decentralised Generalised Transaction Ledger," Appendix F, Signing Transactions. https://ethereum.github.io/yellowpaper/paper.pdf
7. Ethereum Foundation, "Ethereum, quantum computing and AI: FAQ." https://pq.ethereum.org/faq/
8. "Cybersecurity in an Era with Quantum Computers: Will We Be Ready?," IEEE Security & Privacy, vol. 16, no. 5, 2018, pp. 38-41. https://doi.org/10.1109/MSP.2018.3761723
9. National Institute of Standards and Technology, "NIST Statement on Implications of Recent Research on Cryptographic Security," 3 December 2026. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security
10. National Security Agency, "Commercial National Security Algorithm Suite 2.0 and Quantum Computing Frequently Asked Questions," version 2.2, October 2026. https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF
11. "Quantum Resource Estimates for Computing Elliptic Curve Discrete Logarithms," ASIACRYPT 2017. https://doi.org/10.1007/978-3-319-70697-9_9
12. "The impact of hardware specifications on reaching quantum advantage in the fault tolerant regime," AVS Quantum Science 4, 013801, 2022. https://doi.org/10.1116/5.0073075
13. Google Quantum AI, "Safeguarding cryptocurrency by disclosing quantum vulnerabilities responsibly," 31 March 2026. https://research.google/blog/safeguarding-cryptocurrency-by-disclosing-quantum-vulnerabilities-responsibly/
14. National Institute of Standards and Technology, "Module-Lattice-Based Key-Encapsulation Mechanism Standard," FIPS 203, 13 August 2024. https://doi.org/10.6028/NIST.FIPS.203
15. National Institute of Standards and Technology, "Digital Signature Standard (DSS)," FIPS 186-5, 3 February 2023. https://doi.org/10.6028/NIST.FIPS.186-5
