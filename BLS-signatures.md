A secure implementation of BLS signature that supports aggregation would be required for the new blockchain or state agreement protocol.

The ideal implementation would be in native code (C or C++) with no dependencies, so it could be easily ported to microcontrollers.

Ethereum 2.0, Zcash and Chia intend to use it for short-medium term, and later migrate to STARKs.

The most common curve is the BLS12-381

A standard is being implemented by a working group:

https://github.com/pairingwg/bls_standard

Chia Network:

https://github.com/Chia-Network

Ethereum:

https://ethresear.ch/t/fast-verification-of-multiple-bls-signatures/

https://github.com/ethereum/eth2.0-specs/blob/dev/specs/bls_signature.md

https://github.com/ethereum/research/blob/master/beacon_chain_impl/bls.py

https://github.com/ewasm/ethereum-bls12.rs

https://github.com/ethereum/trinity/pull/708

https://github.com/ethereum/py_ecc/issues/73

Zcash:

https://github.com/zcash/librustzcash/tree/master/pairing

Other implementations

https://github.com/herumi/bls
