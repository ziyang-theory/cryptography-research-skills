# MPC implementation source guide

The July 24, 2026 revision of awesome-mpc lists 79 software entries. Each row points to a representative file inspected for the November 29, 2026 survey. The project revisions were selected separately from the index revision. For projects that package other software, the row identifies the component, example or integration script inspected. “Retired software” is the index’s heading. [Pinned software index](https://github.com/rdragos/awesome-mpc/blob/e510a4991d81e49d51a3dae70dd5ae733bd11805/readme.md#software)

For the techniques derived from this survey and their cost assumptions, see the [MPC implementation examples](../implementation/crypto-protocol-implementation/references/mpc-implementation-examples.md). The survey inspected source code. It did not run upstream benchmarks or audit the implementations’ security.

## Apps

| Index entry | Source inspected |
| --- | --- |
| 2PC is for Lovers | [EMP-WASM application call for a one-gate circuit](https://github.com/privacy-ethereum/2pc-is-for-lovers/blob/77c451db4bcbd16676a50bfc8b62aeaddafb9c29/src/runProtocol.ts) |
| MPC Hello | [Client-to-client example and circuit setup](https://github.com/privacy-ethereum/mpc-hello/blob/a94221b60920e02781c8976d725b961c0067c1ab/client-client/src/generateProtocol.ts) |
| TLS Notary | [Shared-key GHASH for TLS records](https://github.com/tlsnotary/tlsn/blob/40a069565a2eaecbb5e691dbc634be20e8498daf/crates/mpc-tls/src/record_layer/aead/ghash.rs) |

## Frameworks

| Index entry | Source inspected |
| --- | --- |
| ABY3 | [Replicated integer multiplication and matrix multiplication](https://github.com/ladnir/aby3/blob/e52b1d441b9456ffe1315862f22edb8280d42efd/aby3/sh3/Sh3Evaluator.cpp#L72-L114) |
| Carbyne Stack | [Castor tuple reservation, retrieval and consumption](https://github.com/carbynestack/castor/blob/efd57578f74bc7ae4faaaf06a35f38da7afacda9/castor-service/src/main/java/io/carbynestack/castor/service/download/DefaultTuplesDownloadService.java#L60-L114) |
| EMP-toolkit | [Half-gate garbling and evaluation](https://github.com/emp-toolkit/emp-tool/blob/3d1094a30eda5f4c320092b794efb1d35ec36633/emp-tool/runtime/execution/half_gate.h) |
| FRESCO | [Round-by-round evaluation of a batch](https://github.com/aicis/fresco/blob/f8383e6aead6b44d44b798553aaf0bcaccd81dab/core/src/main/java/dk/alexandra/fresco/framework/sce/evaluator/BatchedStrategy.java#L34-L56) |
| HPMPC | [Shared matrix multiplication kernel](https://github.com/chart21/hpmpc/blob/a6a4a6ad9a7f3fea59e568e8825741b75077f79d/programs/functions/GEMM.hpp#L7-L37) |
| JIFF | [Preprocessing task scheduler](https://github.com/multiparty/jiff/blob/f5a22d8e84e1585cf368baa7aaa2f7ffd0fee3b4/lib/client/preprocessing/daemon.js#L222-L247) |
| MP-SPDZ | [Replicated dot-product accumulator](https://github.com/data61/MP-SPDZ/blob/f5f0cd2433c61d464666cbae19da16ac197d7a75/Protocols/Replicated.hpp#L357-L384) |
| MPC | [Streaming garbling of compiled subcircuits](https://github.com/markkurossi/mpc/blob/9c484ce016a767e5eebabe6a1de173d42a25f7b8/compiler/ssa/streamer.go) |
| MPC Framework | [Circuit and backend interface](https://github.com/privacy-ethereum/mpc-framework/blob/71f29bc17f7bd29725e68523e395044072a999cc/src/Protocol.ts) |
| MPZ | [Carry-less multiplication backend selection in the redirected MPZ repository](https://github.com/tlsnotary/mpz2/blob/6a1864d0b4425bfc81abdec42ec4b3f5a3ffced2/crates/clmul/src/backend/autodetect.rs) |
| MPyC | [Dot products and Shamir resharing](https://github.com/lschoe/mpyc/blob/dbfffdb808519f9a171a2054c043dbe2fd78c2d2/mpyc/runtime.py#L2044-L2081) |
| ORQ | [Composition and application of secret sorting permutations](https://github.com/CASP-Systems-BU/orq/blob/d2c1094b4ba053ad3a555ce8954d14c03b1ef39e/include/core/operators/sorting.h#L498-L545) |
| SecretFlow-SPU | [Compiler rewrite that pushes numeric conversions through shape operations](https://github.com/secretflow/spu/blob/826537d90d60c1a94286852c5ba13c8eb470a785/src/libspu/dialect/pphlo/transforms/convert_push_down.cc#L27-L82) |
| Sharemind | [Sorting in the Sharemind SDK standard library](https://github.com/sharemind-sdk/secrec-stdlib/blob/9a519d1240aad08cf9251874f5c43c5adaf1845c/lib/shared3p_sort.sc#L527-L546) |
| swanky | [Garbler implementation in the fancy-garbling component](https://github.com/GaloisInc/swanky/blob/7e6b0286d9339d695b7f8f1f75d1043b2829783f/edge/fancy-garbling/src/garble/garbler.rs) |
| Stoffel | [Batch opening in the virtual machine](https://github.com/Stoffel-Labs/stoffel/blob/015d8fbed7e3bb2256476e62fd7d8eaf159e40d0/crates/stoffel-vm/src/net/open_registry/instance.rs#L66-L132) |
| TNO-MPC | [Message buffering in TNO’s communication component](https://github.com/TNO-MPC/communication/blob/beff1edae013988c2d285ad8c8f142c949f4ae31/src/tno/mpc/communication/buffer.py#L36-L51) |
| Velox | [Online protocol execution](https://github.com/akhilsb/Velox-MPC/blob/c30dab1ad392278989664a1ae35b403f70012ece/protocol/mpc/src/protocol/online_phase/online_phase.rs#L104-L124) |
| Zama KMS | [Ordered triple production in Zama’s archived threshold-FHE component](https://github.com/zama-ai/threshold-fhe/blob/c668fdd32a33270fc3ad2fd92b49267b734463dd/src/execution/online/preprocessing/orchestration/producers/triples_producer.rs#L26-L53) |

## Primitives

| Index entry | Source inspected |
| --- | --- |
| aes-prng | [AES-based pseudorandom generator](https://github.com/tf-encrypted/aes-prng/blob/94aed74cfd0ed0d8fe391a06ef3eaf2dcd6126d0/src/lib.rs) |
| APRICOT | [Matrix operations in OT extension](https://github.com/bristolcrypto/apricot/blob/3760dda51b0080ee0fb79c7184cbe2c00762c2b8/OT/OTExtensionWithMatrix.cpp) |
| Distributed Vector-OLE | [GGM tree expansion for distributed vector OLE](https://github.com/schoppmp/distributed-vector-ole/blob/a09b255885668ec5e22301af073fc08b15563e60/distributed_vector_ole/ggm_tree.cpp) |
| LibOTe | [Silent OT receiver-choice corrections](https://github.com/osu-crypto/libOTe/blob/2b65fa3ed8e29e7e65cc324d5c37118df73b2740/libOTe/TwoChooseOne/Silent/SilentOtExtReceiver.cpp) |
| OT Extension | [IKNP receiver matrix operations](https://github.com/encryptogroup/OTExtension/blob/a9aa1ac94b7b3f171424af26c211c13dd342f712/ot/iknp-ot-ext-rec.cpp) |
| SCAPI | [Half-gate Boolean garbling](https://github.com/cryptobiu/libscapi/blob/1f70a88548501eaca5fb635194443e7a2b871088/src/circuits/HalfGatesGarbledBooleanCircuit.cpp) |
| SplitCommit | [Commitment receiver](https://github.com/AarhusCrypto/SplitCommit/blob/cb818dd36ec044166f7f314791f9970a9e30c9e3/src/split-commit/split-commit-rec.cpp) |
| TSS | [Packed secret sharing](https://github.com/snipsco/rust-threshold-secret-sharing/blob/b6d110fba65d632e7dc83a21af56a62f6f2ef624/src/packed.rs) |

## Protocols

| Index entry | Source inspected |
| --- | --- |
| BaRK-OPRF | [Batching the online OPRF/PSI corrections](https://github.com/osu-crypto/BaRK-OPRF/blob/9535bc0e7ddc5865b5f538980a6739216c43da5c/bOPRFlib/PSI/BopPsiReceiver.cpp#L186-L245) |
| Blockchain-Crypto-MPC | [Boolean arithmetic circuit construction](https://github.com/unbound-tech/blockchain-crypto-mpc/blob/f86f72fc00444eedbc7ab994030c68a55b3770e8/src/mpc_protocols/garbled_circuit.cpp#L460-L484) |
| Fireblocks MPC | [Storage of ECDSA presigning material](https://github.com/fireblocks/mpc-lib/blob/00ae08b7f1bdbb887aedece384aca2f942aae432/src/common/cosigner/cmp_ecdsa_offline_signing_service.cpp#L241-L286) |
| LibPSI | [KKRT receiver handling of occupied and empty bins](https://github.com/osu-crypto/libPSI/blob/1159df1fecad06570ec384d64ab0724d05b6905b/libPSI/PSI/Kkrt/KkrtPsiReceiver.cpp#L151-L190) |
| Linreg | [Data ownership in first-phase regression](https://github.com/schoppmp/linreg-mpc/blob/e7a675a3dc3488ed40ad47d25d0240152f34e717/src/phase1.c#L551-L585) |
| Geppetri | [QAP prover polynomial computation](https://github.com/meilof/geppetri/blob/af91b0a468a18d6bbaae9fd143827f74c949e4f3/libqap/prove.cpp#L147-L194) |
| MPECDSA | [Multiparty multiplication rounds](https://gitlab.com/neucrypt/mpecdsa/-/blob/cd1ac3cebf8f7d9a5700f594380e308adeb4424a/src/mpmul.rs#L25-75) |
| ORAM (Obliv-C) | [Square-root ORAM lookup, stash and refresh](https://github.com/samee/sqrtOram/blob/9865598228f66936a9759b2221a06b2b1b0263f9/oram/sqrtoram.oc#L303-L329) |
| Prio | [Seeded data and proof coordinates in client reports](https://github.com/mozilla/libprio/blob/b9de0de37e9103421f7088ab8d9e7e6beb789197/prio/client.c#L207-L226) |
| PSI | [Hashing inputs into bins for OT-based PSI](https://github.com/encryptogroup/PSI/blob/fdf375779326d12d31bceeb00c8c13ee3e379004/src/ot-based/ot-psi.cpp#L366-L402) |
| ROOM | [Oblivious merging of sorted key-value pairs](https://github.com/schoppmp/room-framework/blob/9b8778fbe1a9b16bab14cacdc5ba1761a70e1eba/sparse_linear_algebra/oblivious_map/sorting_oblivious_map.oc#L82-L117) |

## Tools

| Index entry | Source inspected |
| --- | --- |
| CBMC-GC | [Ripple-carry and prefix adder circuits](https://gitlab.com/securityengineering/CBMC-GC-2/-/blob/e57333b194840f2109f08281b5bd2e837508de6e/src/cbmc-gc/building_blocks.cpp) |
| CipherCompute | [Millionaires example linked by the platform maintainers](https://github.com/Cosmian/mpc_millionaires/blob/478833cca33f2c1c1191a479ed79e38e399cd3cb/src/main.rs) |
| Circom 2 Arithc | [Topological ordering of the circuit](https://github.com/namnc/circom-2-arithc/blob/21cb02af2ab7d9dfb2c091b2f089f02c335bcb06/src/topological_sort.rs) |
| Conclave | [Splitting and combining grouped aggregations](https://github.com/multiparty/conclave/blob/6edd21c65be8937bb528198896fb6e912011594a/conclave/comp.py) |
| Garble-Lang | [Conditional swap circuit](https://github.com/sine-fdn/garble-lang/blob/1b9379095cfd3f79613728cac41ed57106422309/src/circuit.rs) |
| HyCC | [Combining input bits at the hybrid circuit boundary](https://gitlab.com/securityengineering/HyCC/-/blob/839763c1a9ec286d0cf7341886ff15f3b281d266/aby-hycc/circuit_converter.cpp) |
| MPC-SoK | [ABY inner-product example in the framework harness](https://github.com/MPC-SoK/frameworks/blob/2af8f22273e2b9699b7c2fbc501e7f2ddbbf8244/aby/source/innerprod/common/innerproduct.cpp) |
| Private Benchmarking | [EzPC integration script in the benchmark driver](https://github.com/microsoft/private-benchmarking/blob/acb04ab614c749aaac60e5a8569fd4617d066f8b/Local_tests/EzPC.sh) |
| Summon | [Bristol circuit depth calculation](https://github.com/privacy-ethereum/summon/blob/d67ae93536c8cfc33612700ef07137c6e2ede641/compiler/src/bristol_depth.rs) |
| Tiny-Garble | [Low-memory garbled-circuit execution](https://github.com/esonghori/TinyGarble/blob/ffaa9ff0191ba83aaf00569316da0cd1f4750d05/garbled_circuit/garbled_circuit_low_mem.cpp) |
| UC Compiler | [Size calculation for hybrid universal circuits](https://github.com/encryptogroup/UC/blob/befdd63b69337dcbed3d67bdd03412c49e3c662d/src/Gamma/util/hybrid_size.cpp) |

## Retired software

| Index entry | Source inspected |
| --- | --- |
| ABY | [AND-gate construction by sharing type](https://github.com/encryptogroup/ABY/blob/167f5d518a3f47c3a407053e8e900f2d30e715cc/src/abycore/circuit/booleancircuits.cpp#L100-L116) |
| BatchDualEx | [Half-gate tables and storage sizing](https://github.com/osu-crypto/batchDualEx/blob/ffb7508342fc6d3e9288d6a79a74afbda0bd51d2/libBDX/Circuit/HalfGtGarbledCircuit.cpp#L58-L74) |
| CrypTen | [Specialized Beaver squaring](https://github.com/facebookresearch/CrypTen/blob/775868a02d6dac50774ce376a55b01fbd8bd85b6/crypten/mpc/primitives/beaver.py#L113-L126) |
| Duplo | [Evaluator preprocessing](https://github.com/AarhusCrypto/DUPLO/blob/0d14ad0a225d8f2355549d64eac6330ceba1f47c/src/duplo/duplo-evaluator.cpp#L85-L101) |
| EzPC | [Secure fixed-point truncation](https://github.com/mpc-msri/EzPC/blob/f24bf3e022dde3493cf0ffe3ebd92dd73936b734/SCI/src/BuildingBlocks/truncation.cpp#L156-L172) |
| Fancy-Garbling | [Evaluation in the historical garbling library](https://github.com/spaceships/fancy-garbling/blob/f61dba7b41a3f944d16d7811e78edee29d87321d/src/garble/evaluator.rs#L104-L120) |
| FairPlayMP | [BGW share generation](https://github.com/FaiplayMP/FairplayMP/blob/394c586dbf741cfe66de04c25e9fd0044472e211/runtime/src/BGW/BGW.java#L37-L53) |
| Frigate | [Wire-pool reclamation](https://bitbucket.org/bmood/frigaterelease/src/4ef001bc40ad4001c68a9ff104346a40aa8c3c67/src/wirepool.cpp#lines-82:109) |
| HoneyBadgerMPC | [Two-stage batched reconstruction](https://github.com/initc3/HoneyBadgerMPC/blob/f2a9ac58547bba2d4ed7d2f1a99a8aa97ef35b44/honeybadgermpc/batch_reconstruction.py#L157-L206) |
| libTMCG | [Mixing a stack of encrypted cards](https://github.com/HeikoStamer/libtmcg/blob/add910eaa3230f146d67fd9e77d573b1ed92817a/src/SchindelhauerTMCG.cc#L1208-L1225) |
| Moose | [Arithmetic kernels](https://github.com/tf-encrypted/moose/blob/dd8bcca92269043e01bc8d5f677fa4b4ec88acd3/moose/src/kernels/arithmetic.rs#L1-L17) |
| MOTION | [Parallel preprocessing and gate execution](https://github.com/encryptogroup/MOTION/blob/ffa76f82ace55c7ba49c0c89d97246b8827c52a9/src/motioncore/executor/gate_executor.cpp#L113-L145) |
| Myst | [JavaCard signature operation](https://github.com/OpenCryptoProject/Myst/blob/a75a14dde644e4aa5e7e5e1276599b8d878b5714/MPCApplet/src/mpc/MPCCryptoOps.java#L272-L292) |
| Obliv-C | [Party roles for dual-execution inputs](https://github.com/samee/obliv-c/blob/e02e5c590523ef4dae06e167a7fa00037bb3fdaf/src/ext/oblivc/dualex.c#L83-L99) |
| Obliv-Java | [Oblivious value types in the modified JVM](https://github.com/Calctopia-OpenSource/jdk10u/blob/8e9a01be0fe7492041fe0578175f54c7aee1d55e/hotspot/src/share/vm/utilities/obliv.hpp#L65-L84) |
| Rosetta | [Vectorized sign comparison](https://github.com/LatticeX-Foundation/Rosetta/blob/1126c95b4701ab1419fe47b0414aa2c2f9b38ad7/cc/modules/protocol/mpc/helix/src/internal/helix_internal_compare.cpp#L317-L333) |
| SCALE-MAMBA | [Opening counters and the open-check threshold](https://github.com/KULeuven-COSIC/SCALE-MAMBA/blob/c111516e3ebc1efd12a2bd47dd2122b160e13d1e/src/LSSS/Open_Protocol.cpp#L193-L223) |
| SDA | [Packed Shamir input batching](https://github.com/snipsco/sda/blob/8cf97f2056f9a466971d6e622676114b671dc28e/client/src/crypto/sharing/packed_shamir.rs#L40-L56) |
| SPDZ | [Batched openings in Bristol’s archived SPDZ-2 implementation](https://github.com/bristolcrypto/SPDZ-2/blob/721abfae849625a02ea49aabc534f9cf41ca643f/Auth/MAC_Check.cpp#L46-L62) |
| SPDZ-Yao | [Parallel garbling of AND gates](https://github.com/mkskeller/SPDZ-Yao/blob/1817edb1757317bc2474989fb483755a95395d6d/Yao/YaoGarbleWire.cpp#L43-L62) |
| Semi-honest BMR | [Work partitioning for BMR share computation](https://github.com/cryptobiu/Semi-Honest-BMR/blob/3406634d248d815c71fe29927af00ca7696b5110/OTExtnsion/BMR_BGW.cpp#L121-L137) |
| Tandem | [Hashing authenticated bits for leaky AND](https://github.com/sine-fdn/tandem/blob/4b3fe27190f20602dc3d9dbfcf36f72ca8b2c538/tandem/src/leakyand.rs#L19-L35) |
| Tasty | [PSI example written in TASTYL](https://github.com/encryptogroup/tasty/blob/63c23e526d438ba1ea5c0895ae50e947d7547bb0/tastyl/examples/set_intersection.py#L22-L38) |
| TF Encrypted | [Masked matrix multiplication in Pond](https://github.com/mortendahl/tf-encrypted/blob/bbc53ecc4d74e198edb29b6ceb71ffdcc417a778/tf_encrypted/protocol/pond/pond.py#L3239-L3261) |
| TinyLEGO | [Evaluator preprocessing](https://github.com/AarhusCrypto/TinyLEGO/blob/336e116e9f6db7430d3c56648d7fd9b7ed3e48f2/src/tiny/tiny-evaluator.cpp#L98-L114) |
| VIFF | [Scheduling callbacks with their program counters](https://github.com/mgeisler/viff/blob/4d2f0d7c979729169ee143644c14a82dc9feb405/viff/runtime.py#L707-L734) |
| Wysteria | [GMW multiplication routines](https://bitbucket.org/aseemr/wysteria/src/a0ef9b69b465fc88e7874edaac56227d2ce1b4d0/gmw/mpc/party.cpp#lines-1300:1320) |
