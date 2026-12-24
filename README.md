# AN3 Research

AN3 Security is a Dubai firm focused on onchain and infrastructure security ([an3.io](https://an3.io)). This repository is the public research library of AN3 Research.

The current series examines the quantum threat to blockchains, wallets, and custody systems. The papers treat public-key exposure, signature migration, and key-management infrastructure as one problem: a cryptographically relevant quantum computer does not need to break a hash function to steal funds. It needs a public key that has already been published, and enough time to solve the elliptic-curve discrete logarithm.

## Papers

| Paper | Abstract |
| --- | --- |
| [01. Harvest-now, decrypt-later on public chains and in custody](papers/01-harvest-now-decrypt-later-onchain.md) | Applies the harvest-now-decrypt-later threat to ledgers that publish keys and signatures in the clear, and to the long-lived keys that custody and multisig systems cannot rotate without moving assets. |
| [02. Migrating chain and wallet signatures to post-quantum cryptography](papers/02-migrating-chain-and-wallet-signatures-to-pqc.md) | Compares ECDSA and EdDSA with ML-DSA and SLH-DSA on key and signature size, on-chain cost, and the hybrid and account-abstraction paths available to L1s and L2s. |
| [03. Quantum risk and key-exposure models](papers/03-quantum-risk-to-key-exposure-models.md) | Compares Bitcoin output types with the Ethereum account model, and separates long-exposure theft of already published keys from short-exposure attacks on spends in flight. |
| [04. Post-quantum key management and custody](papers/04-post-quantum-key-management-and-custody.md) | Places NIST post-quantum signatures and key establishment inside HSM, MPC, and custodian operations, with the CNSA 2.0 and NIST transition dates that infrastructure buyers already face. |

## Method

These documents are analysis and position research. They are grounded in published standards, protocol specifications, and peer-reviewed or otherwise primary technical literature. Figures for algorithm parameters, key and signature sizes, and transition dates are taken from those sources and cited in each paper.

AN3 Research did not run quantum hardware, did not measure a production chain for this series, and does not report proprietary benchmarks, client findings, or systems built by AN3. Where a paper quotes a qubit count, a runtime, or an estimate of exposed funds, the figure is attributed to the cited study and dated to that study. Counts of exposed coins move as outputs are spent and addresses are reused; a later census can differ from an earlier one without either census being a measurement by AN3.

If a figure could not be checked against a primary or otherwise citable source, it was left out.

## License

Copyright AN3 Security. This repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE).
