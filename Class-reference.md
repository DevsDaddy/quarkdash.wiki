> Here are the main classes provided in the QuarkDash library to help you understand what's going on.

## Class reference

| Class / Type | Stored in | Description |
| -------- | -------- | -------- |
| CipherFactory | cipher.ts | Cipher factory class |
| QuarkDashChaCha | cipher.ts | ChaCha20 implementation for QuarkDash Crypto |
| QuarkDashGimli | cipher.ts | Gimli cipher implementation for QuarkDash Crypto |
| CipherType | cipher.ts | ENUM for cipher type selection in QuarkDash options and CipherFactory |
| QDEncryptedPacket | crypto.ts | Encrypted packet for QuarkDash |
| QuarkDashOptions | crypto.ts | QuarkDash Crypto class options |
| QuarkDash | crypto.ts | General QuarkDash Crypto class |
| QuarkDashKDF | kdf.ts | KDF implemenation using SHAKE256 |
| QuarkDashMAC | mac.ts | MAC implemenataion using SHAKE256 |
| QuarkDashKeyExchange | ringlwe.ts | Key exchange implementation (Ring-LWE) |
| QuarkDashUtils | utils.ts | Util methods for QuarkDash Crypto |
| Shake256 | shake.ts | SHAKE-256 Keccak Implementation for QuarkDash Crypto |
| SHA256 | sha.ts | SHA-256 Implementation for QuarkDash Crypto |
| SHA512 | sha.ts | Implementation for QuarkDash Crypto |
