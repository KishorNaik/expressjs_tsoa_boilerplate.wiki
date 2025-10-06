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