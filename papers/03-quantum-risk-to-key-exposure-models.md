# Quantum risk and key-exposure models

AN3 Research  
AN3 Security  
December 2026

## Abstract

A quantum attack on Bitcoin or Ethereum begins with a public key, not with a hash. The urgency of that attack is therefore a property of the ledger's exposure model: whether the public key is written into the output, revealed only when coins are spent, or recovered from the first account signature and then reused for the life of the account. This paper compares those models, separates long-exposure theft from short-exposure theft of a spend in flight, and reports published estimates of exposed funds with the date and method of each estimate. The figures do not form a single time series. They do show that a large share of bitcoin already sits behind public keys, and that an Ethereum account which has transacted cannot hide its key again by ordinary user action.

## 1. The exposure test

The quantum algorithm for discrete logarithms recovers a private key from a public key for the elliptic-curve discrete logarithm. [1] It does not recover a public key from a hash of that key. Quantum search reduces the cost of a preimage search, but it does not make inversion of SHA-256, HASH160, or Keccak-256 a practical substitute for being given the public key. [2] The Google Quantum AI analysis of cryptocurrency makes the same distinction: a hashed output is immune to an at-rest attack while the public key stays hidden, and spending that output discloses the key. [3]

The exposure test for an unspent balance is therefore:

1. Can an observer read the public key today, from the chain or from a signature the owner has already published?
2. If not, when will the key become readable, and for how long will value remain behind it afterwards?

Long exposure means the key is already public and the attacker may take days or longer. Short exposure means the key appears only when a spend is broadcast, and the attacker must finish before confirmation. BIP 360 uses the same distinction, under the names long-exposure and short-exposure attacks. [4]

```mermaid
flowchart TD
  A[Unspent balance] --> B{Is the public key already readable?}
  B -->|Yes| C[Long exposure: attack can start now]
  B -->|No| D[Hidden behind a hash]
  D --> E{Does the owner spend or reuse?}
  E -->|No| F[At-rest attack lacks the public key]
  E -->|Spend in flight| G[Short exposure until confirmation]
  E -->|Address reused after a spend| C
```

## 2. Bitcoin

### 2.1 Output types

Bitcoin does not have one exposure model. The locking script decides whether the key is public.

| Output type | What the chain stores | Long-exposure status |
| --- | --- | --- |
| P2PK | The public key, in the locking script | Exposed from the moment the output is created |
| P2MS, bare multisig | Each participant public key, in the locking script | Exposed from creation; a threshold spend requires recovery of enough participant keys |
| P2PKH | HASH160 of the public key | Hidden until a spend reveals the key; reuse after that spend exposes later coins at the same address |
| P2WPKH | Witness program committing to the key hash | Same exposure rule as P2PKH |
| P2SH and P2WSH | Hash of the redeem or witness script | Hidden until the script is revealed; reuse of the same script hash can expose keys that the script contains |
| P2TR | A tweaked public key, not a hash of that key | Exposed at rest, because the output key is on chain |

The 2026 cryptocurrency analysis treats P2PK, bare multisig, and P2TR as fully vulnerable at rest, and treats the hashed types as vulnerable at rest when the address has appeared in an input and still holds unspent value. [3] Deloitte's earlier chain analysis made the same operational point for the two types that dominated the early ledger: P2PK publishes the key, and a P2PKH address that has ever spent should not receive coins again. [5]

Taproot is the case most often missed in older advice. A Taproot output was designed so that a key-path spend looks like an ordinary payment, and the output key is visible. That visibility is exactly what a long-exposure attacker needs. Draft BIP 360 proposes pay-to-Merkle-root outputs that remove the key path, so that the chain commits to a script-tree root rather than to a public key. The draft states that this resists long-exposure attacks and does not by itself stop a short-exposure attack on a key revealed in the mempool. [4]

### 2.2 Published estimates of exposed bitcoin

These estimates use different dates and different inclusion rules. They should not be added together.

Deloitte reported, from an analysis of the chain, that about 2 million BTC sat in P2PK outputs and about 2.5 million BTC sat in reused P2PKH addresses, for a total of over 4 million BTC, about 25 percent of the coins then in existence. The page presents that stock as potentially vulnerable if a sufficiently large quantum computer were available. [5] The analysis is a historical baseline. It predates widespread Taproot use and later changes in address reuse.

Chaincode Labs, in May 2025, summarized a wider range of about 20 to 50 percent of supply, or 4 to 10 million BTC, and cited a Project Eleven count of 6,262,905 BTC in addresses with a non-zero balance and an exposed public key. The same report gives Satoshi-era holdings as an estimated 600,000 to 1.1 million BTC in early P2PK outputs. [6] The Project Eleven figure is a dated census, not a permanent property of the supply.

The March 2026 Google Quantum AI whitepaper states that about 6.9 million BTC across script types were vulnerable at the time of writing, and that P2PK scripts secure over 1.7 million BTC. It also states that dormant quantum-vulnerable bitcoin may reach 2.3 million BTC when all script types are considered. [3] Draft BIP 361 states that, as of 1 March 2026, over 34 percent of all bitcoin had revealed a public key on chain. [7]

The direction of the published counts is consistent even though the totals differ: millions of bitcoin, not a marginal remainder, already sit behind keys that a later quantum computer could attack at leisure. Coins whose keys are still hidden are outside that at-rest total. They remain exposed for the confirmation interval when they are spent.

### 2.3 Why reuse and custody practice change the number

A wallet that derives a fresh address for each receipt, and that never pays back to a spent address, keeps hashed outputs in the hidden state until the owner chooses to spend. Many custodial systems do the opposite. Deposit addresses are reused, omnibus wallets consolidate, and a single operational key signs repeatedly. Each of those practices converts a hidden key into a long-exposure key, often for a balance much larger than a retail UTXO.

Lost keys make the exposure permanent. A P2PK output whose owner cannot sign cannot be moved to a hashed or post-quantum output. The 2026 analysis treats dormant assets as a fixed target, because a later upgrade that protects future transactions does not give a lost key the ability to migrate. [3] Draft BIP 361 discusses rescue protocols for some legacy wallets and states that the authors do not currently believe a rescue protocol can be built for P2PK outputs, because no knowledge asymmetry is known. [7] That is a draft observation, not an activated rule.

## 3. Ethereum and the account model

### 3.1 One key, revealed once, kept for life

An Ethereum externally owned account address is the rightmost 160 bits of the Keccak-256 hash of the public key. [8] The hash hides the key only until the account produces a recoverable ECDSA signature. The Yellow Paper specifies that recovery: the public key is a function of the message hash and the signature. [8] After the first outgoing transaction, the key is public, the account continues to use it, and later deposits to the same address sit behind a key that is already known.

User-level rotation does not repair this. A new key produces a new address. Positions, allowances, and identity attached to the old account do not move unless the owner sends further transactions, which the already revealed key must authorize. The Ethereum Foundation FAQ states that receiving ether does not reveal the key, that a signature reveals it, and that a hidden key is not a long-term defense once the account has to send. [9]

Smart-contract accounts are a different object. A contract address is not derived from a single externally owned key in the same way. The quantum exposure sits in whatever keys the contract accepts: an owner key, a set of multisig participants, a guardian, or an upgrade admin. If those keys are classical and have signed, they are exposed even though the contract address itself is not an ECDSA public key.

EIP-7702 lets an externally owned account delegate execution to code. The delegation is authorized by the existing ECDSA key. [10] The account can gain a new validation path and still remain spendable by the old key. Exposure of that key is therefore unchanged until the protocol stops accepting it.

### 3.2 What the account model does to urgency

On Bitcoin, a careful user can keep most future receipts behind unpublished hashes, and the short-exposure window is the confirmation time of a spend. On Ethereum, ordinary use publishes the key and then keeps using it. The long-exposure set is not a legacy residue. It is the set of accounts that have ever sent a transaction.

The March 2026 analysis estimates that a fast-clock quantum attacker could recover the keys of the 1,000 highest-value Ethereum accounts, holding about 20.5 million ETH at the time of writing, in less than nine days. [3] That figure is an attack-time estimate under the paper's hardware assumptions, applied to a concentrated set of already exposed accounts. It is not a measurement by AN3 Research, and it is not a claim that such a machine exists.

The same paper separates other Ethereum exposures that are easy to collapse into "the account model." Contract admin keys are counted separately, with an estimated 2.5 million ETH and about 200 billion USD in stablecoins and real-world assets associated with that admin class. Consensus is counted separately again: validators use BLS signatures on BLS12-381, and the paper associates about 37 million ETH of consensus stake with that class. Data-availability commitments are a further class, because a quantum break of the relevant binding or hiding property is not the same event as theft of a user account. [3] A custody review that inventories only externally owned account keys will miss admin keys and withdrawal credentials.

Ethereum's slot time also changes the short-exposure case. The same analysis gives about 12 seconds for Ethereum inclusion and about 10 minutes for Bitcoin, and estimates a primed secp256k1 attack on a superconducting machine at about 9 minutes. Under those assumptions, early fast-clock machines are a more immediate on-spend threat to Bitcoin than to Ethereum, while both chains remain exposed wherever the public key is already known. [3] The Ethereum Foundation FAQ adopts the narrower conclusion that early machines are unlikely to finish an Ethereum attack inside the inclusion window, so the main risk is to keys already revealed. [9]

### 3.3 Signatures that never reach the chain

An Ethereum signature does not have to be mined to reveal the key. The FAQ notes that a signed message, typed data, a permit, or an off-chain order lets the recipient recover the public key. [9] Custody workflows that sign login challenges, withdrawal allowlists, or exchange attestations with the same key that controls funds publish that key to every party that receives the signature. The chain history is not the only exposure log.

## 4. How the exposure window changes urgency

The two ledgers fail on different clocks.

For Bitcoin hashed outputs that have never spent, the urgent operational control is to avoid reuse and to treat the mempool interval as the remaining classical lifetime of the key. That control fails for P2PK, bare multisig, reused addresses, and Taproot outputs, because the key is already public. It also fails if a future machine can finish the discrete logarithm inside the confirmation window. Published resource estimates have moved from thousands of logical qubits in 2017, to hundreds of millions or tens of millions of physical qubits in the 2022 timing study, to fewer than half a million physical qubits and a runtime of minutes in the 2026 secp256k1 estimate. [3] [11] [12] Those are cited estimates under stated assumptions. They are enough to show that "the key is hidden until spend" is a temporary defense, not a migration.

For Ethereum, the urgent set is accounts and admin keys that have already signed. Waiting for a fast on-spend attack is the wrong planning assumption. The keys are already in the harvest. Migration has to give those accounts a way to authorize a move to a post-quantum verifier, and then has to stop the old key from remaining sufficient. Until that exists, moving funds to a fresh externally owned account helps only if the fresh account never signs and never leaks a signature off chain. That is not how exchange wallets, DeFi accounts, or treasury accounts are used.

Multisig does not equalize the two models. A Bitcoin P2SH multisig can keep participant keys hashed until the first spend. An Ethereum multisig contract exposes each participant key when that participant signs, and the contract address can remain in use afterwards. The exposure window is the window of the weakest published participant key required by the threshold.

## 5. What a reader should not conclude

A larger exposed-coin estimate is not evidence that theft is possible today. No public source reports a quantum computer that can solve secp256k1 discrete logarithms. The estimates measure how much value would become stealable if such a machine existed and the keys remained classical.

A smaller estimate is not evidence that the problem is confined to Satoshi-era coins. Reuse, Taproot, custodial consolidation, and the Ethereum account model all add exposed balances outside that historical set.

Hash hiding is not a post-quantum signature scheme. It is a delay, available only while the key stays unpublished. The durable control is a signature scheme that remains secure after the public key is known. That migration is the subject of the second paper in this series. The exposure model decides which balances cannot wait for it.

## References

1. "Algorithms for Quantum Computation: Discrete Logarithms and Factoring," FOCS 1994, pp. 124-134. https://doi.org/10.1109/SFCS.1994.365700
2. "A Fast Quantum Mechanical Algorithm for Database Search," STOC 1996. https://arxiv.org/abs/quant-ph/9605043
3. "Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations," PRX Quantum 7, 031001, 2026; whitepaper dated 30 March 2026. https://doi.org/10.1103/j3xf-bw18 and https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf
4. "Pay-to-Merkle-Root (P2MR)," BIP 360, draft. https://bitcoin.org/bip/360/
5. Deloitte, "Quantum computers and the Bitcoin blockchain." https://www.deloitte.com/nl/en/services/consulting-risk/perspectives/quantum-computers-and-the-bitcoin-blockchain.html
6. Chaincode Labs, "Bitcoin and Quantum Computing: Current Status and Future Directions," May 2025. https://chaincode.com/bitcoin-post-quantum.pdf
7. "Post Quantum Migration and Legacy Signature Sunset," BIP 361, draft. https://bitcoin.org/bip/361/
8. "Ethereum: A Secure Decentralised Generalised Transaction Ledger," Appendix F, Signing Transactions. https://ethereum.github.io/yellowpaper/paper.pdf
9. Ethereum Foundation, "Ethereum, quantum computing and AI: FAQ." https://pq.ethereum.org/faq/
10. "Set Code for EOAs," EIP-7702. https://eips.ethereum.org/EIPS/eip-7702
11. "Quantum Resource Estimates for Computing Elliptic Curve Discrete Logarithms," ASIACRYPT 2017. https://doi.org/10.1007/978-3-319-70697-9_9
12. "The impact of hardware specifications on reaching quantum advantage in the fault tolerant regime," AVS Quantum Science 4, 013801, 2022. https://doi.org/10.1116/5.0073075
13. National Institute of Standards and Technology, "Transition to Post-Quantum Cryptography Standards," NIST IR 8547, October 2026. https://doi.org/10.6028/NIST.IR.8547
14. "Taproot: SegWit version 1 spending rules," BIP 341. https://bitcoin.org/bip/341/
