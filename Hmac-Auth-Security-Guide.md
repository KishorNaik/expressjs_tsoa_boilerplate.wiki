## 🎯 Overview
This guide outlines how to implement secure, tamper-proof request validation using HMAC (Hash-based Message Authentication Code). HMAC ensures that incoming requests are authentic and unaltered by verifying a cryptographic signature generated from the payload and a shared secret key.

## ⚙️ Setup: .env Configuration
```.env
HMAC_SECRET_KEY=SmgauAbdQzTMMLi6hB2657uymydUzrb+OPQcv05npW1YnClCyAOCnfRWV0Md8eynPwBETBAWxGvno6EZEokiPg==
```
* 🔐 This key is used to generate and verify HMAC signatures
* 📦 Acts as a fallback for system-level operations, testing, or legacy support

### ✅ Best Practice: Per-User HMAC Key Strategy
Instead of relying on a single static `HMAC_SECRET_KEY`, implement user-specific HMAC keys to enhance security and scalability.
* 🔑 Strategy
  * Each user is assigned a unique HMAC secret key
  * Keys are stored securely (e.g., encrypted in a database or secrets manager)
  * Requests include a header: `x-hmac-client-id`
  *  Middleware uses this client ID to retrieve the correct HMAC key dynamically
* 🛡️ Benefits
  * 🔐 Data is isolated per user
  * 🧨 Compromise of one key doesn’t affect others
  * 🔁 Keys can be rotated individually without downtime
  * 🧼 Fallback .env key supports system-level flows and legacy clients

📌 This strategy aligns with zero-trust principles and supports multi-tenant architectures.

## 🧪 Generating HMAC Secret Key
#### Location:
```bash
src/zone/tools/hmac/index.ts
```
👉https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_security_hmac/src/zone/tools/hmac/index.ts#L9

#### 🎯 Purpose
This utility generates a secure, base64-encoded HMAC secret key using a cryptographically strong buffer. It’s ideal for provisioning per-user keys or rotating system-level secrets.

#### 🧩 Code
To generate a secure 64-byte HMAC key (Base64 encoded), use the following utility code:
```typescript
import { BufferWrapper } from '@kishornaik/utils';

const secret = BufferWrapper.toString(
  BufferWrapper.generateSecureBuffer(64),
  "base64"
); // 64-byte HMAC key

console.log('🔐 Secret Key:', secret);
```
#### 🧠 Highlights
* 🔐 Uses `BufferWrapper.generateSecureBuffer(64)` to create a 64-byte cryptographic key
* 🔄 Encodes the buffer in `base64` for safe storage and transmission
* 📦 Can be extended to auto-store keys in a database or secrets manager

📌 This utility supports your per-user HMAC strategy by generating isolated, high-entropy keys on demand.


