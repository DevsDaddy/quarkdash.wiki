## Installation
> You can use the **QuarkDash library** as a regular library for both Backend and Frontend applications without any additional dependencies.

**Installation using NPM:**
```bash
npm install quarkdash
```

**Or using GitHub:**
```bash
git clone https://github.com/devsdaddy/quarkdash
cd ./quarkdash
```

> **QuarkDash can be used at client and server**. The library is written on typescript.

## Library structure
```
/assembly/             # Assemblyscript implementation of Core modules
  shake.ts             # SHAKE implementation for assemblyscript
/benchmarks/           # Benchmarks folder
/src/                  # Source code folder
  /cipher/             # ChaCha and Gimli implementation
    chacha.ts          # ChaCha Implementation
    cipher.ts          # Ciphertext base class
    gimli.ts           # Gimli Implementation
    keystream.ts       # Keystream Base Class
  /core/               # Core libraries
    kdf.ts             # KDF Implementation
    mac.ts             # MAC Implementation
    passphrase.ts      # Passphrase Implementation
    types.ts           # Core Types
    utils.ts           # Core Utils
    wasm_loader.ts     # Web Assembly Modules Loader
  /hash/               # Hash implementation folder
    sha.ts             # SHA Implementation
    shake.ts           # SHAKE and Keccac Implementation
  /session/            # Sessions implementation folder
    baselwe.ts         # Basic LWE Implementation
    ntt_protection.ts  # NTT Protection Implementation
    rekey.ts           # Key Rotation Implementation
    ringlwe.ts         # Ring-LWE
    rringlwe.ts        # Radical Ring LWE
  /transport/          # Transport Libraries
    grpc.ts            # gRPC Wrapper
    http.ts            # HTTP Wrapper
    index.ts           # Transport Exports
    websocket.ts       # WebSocket Wrapper
  crypto.ts            # General QuarkDash Classes
  index.ts             # Library entry module
/dist/                 # Builded library
/test/                 # General tests (can be launched with jest)
/wams/                 # WASM Modules folder
```

---

## Basic example
```typescript
/* Import modules */
import { CipherType, QuarkDash, QuarkDashUtils } from "../src";

/* Alice - client, bob - server, for example for key-exchange */
const alice = new QuarkDash({ cipher: CipherType.Gimli });
const bob = new QuarkDash({ cipher: CipherType.Gimli });

/* Generate key pair */
const alicePub = await alice.generateKeyPair();
const bobPub = await bob.generateKeyPair();

/* Initialize session at bob and jpin alice public key */
const ciphertext = (await alice.initializeSession(bobPub, true)) as Uint8Array;
await bob.initializeSession(alicePub, false);
await bob.finalizeSession(ciphertext);

/* Encrypt by alice and decrypt by bob */
const plain = QuarkDashUtils.textToBytes("Hello QuarkDash 🔒!");
const enc = await alice.encrypt(plain);
const dec = await bob.decrypt(enc);
console.log("Decrypted:", QuarkDashUtils.bytesToText(dec));
```

---

### NPM Commands

| Command             | Usage                 |
| ------------------- | --------------------- |
| npm run clean       | Clean build           |
| npm run build       | Main build exec       |
| npm run build:esm   | Build esm module      |
| npm run build:cjs   | Build commonjs module |
| npm run build:types | Build types only      |
| npm run test        | Run basic tests       |
| npm run bench       | Run basic benchmark   |

> Need more examples? [Visit an examples page](https://github.com/DevsDaddy/quarkdash/wiki/Encryption-examples)