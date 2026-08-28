## Comparioson of Algorythms
> Below is a brief comparison table of popular encryption algorithm variations. As we know, each algorithm serves its own purpose, so this comparison is more of a synthetic test.

| Characteristic                        | QuarkDash (ChaCha20) | QuarkDash (Gimli) | AES-256-GSM       | ECDH/P-256 + AES | RSA-2048 + AES |
|---------------------------------------|----------------------|-------------------|-------------------|------------------|----------------|
| **Type**                              | Hybrid               | Hybrid            | Symmetric         | Asymmetric (KEX) | Hybrid         |
| **Quantum stability**                 | ✅ Ring-LWE           | ✅ Ring-LWE        | ❌ No              | ❌ No             | ❌ No           |
| **Encryption speed (1mb)**            | up to 2.5 GB/s       | up to 2.8 GB/s    | ~1.2 GB/s         | ~50 MB/s (ECIES) | ~10 MB/s       |
| **Decryption speed (1mb)**            | up to 2.5 GB/s       | up to 2.8 GB/s    | ~1.2 GB/s         | ~50 MB/s         | ~1 MB/s        |
| **Session speed**                     | ~2 ms                | ~2 ms             | 0 ms (pre-shared) | ~5 ms            | ~50 ms         |
| **Forward secrecy**                   | ✅                    | ✅                 | ❌                 | ⚠️ optional      | ❌              |
| **Out-of-box security**               | ✅                    | ✅                 | ⚠️ Partial        | ⚠️ Partial       | ❌              |
| **The Difficulty of Quantum Hacking** | 2^256                | 2^256             | 2^128 (Grover)    | 0 (Shor)         | 0 (Shor)       |

## Benchmark
Below I have described performance tests for QuarkDash Crypto Protocol.

> **Please, note**. This benchmark is launched at Intel i5-12700H, 16GB RAM, Node.js 24


| Operation                                                     | QuarkDash (ChaCha20) | QuarkDash (Gimli) |
|---------------------------------------------------------------|----------------------|-------------------|
| **Key generation**                                            | 0.6ms                | 0.7ms             |
| **Session (Handshake)** (KEM)                                 | 2ms                  | 1.95ms            |
| **Full Encryption with handshake** (1KB)                      | 0.4ms                | 0.18ms            |
| **Full Decryption with handshake** (1KB)                      | 0.58ms               | 0.1ms             |
| **Full Encryption with handshake** (1MB)                      | 32ms                 | 38ms              |
| **Full Decryption with handshake** (1MB)                      | 26ms                 | 37ms              |
| **Full Encryption with handshake (per-message nonce) (1KB)**  | 1.05ms               | 1.55ms            |
| **Full Encryption with handshake (per-message nonce) (64KB)** | 7.5ms                | 3.32ms            |
| **Full Encryption with handshake (per-message nonce) (1MB)**  | 35ms                 | 30ms              |
| **Full Decryption with handshake (per-message nonce) (1KB)**  | 0.35ms               | 1.28ms            |
| **Full Decryption with handshake (per-message nonce) (64KB)** | 2.23ms               | 3.75ms            |
| **Full Decryption with handshake (per-message nonce) (1MB)**  | 26ms                 | 35ms              |
| **Keystream** (2MB XOR)                                       | 26ms                 | 26ms              |
| **Key rotation**                                              | 0.07ms               | 0.07ms            |

You can run benchmark on your machine using `npm run bench`