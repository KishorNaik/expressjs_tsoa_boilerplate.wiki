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
### Location:
```bash
src/zone/tools/hmac/index.ts
```
👉https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_security_hmac/src/zone/tools/hmac/index.ts#L9

### 🎯 Purpose
This utility generates a secure, base64-encoded HMAC secret key using a cryptographically strong buffer. It’s ideal for provisioning per-user keys or rotating system-level secrets.

### 🧩 Code
To generate a secure 64-byte HMAC key (Base64 encoded), use the following utility code:
```typescript
import { BufferWrapper } from '@kishornaik/utils';

const secret = BufferWrapper.toString(
  BufferWrapper.generateSecureBuffer(64),
  "base64"
); // 64-byte HMAC key

console.log('🔐 Secret Key:', secret);
```
### 🧠 Highlights
* 🔐 Uses `BufferWrapper.generateSecureBuffer(64)` to create a 64-byte cryptographic key
* 🔄 Encodes the buffer in `base64` for safe storage and transmission
* 📦 Can be extended to auto-store keys in a database or secrets manager

📌 This utility supports your per-user HMAC strategy by generating isolated, high-entropy keys on demand.

## 🔐 Authenticated HMAC Middleware
### 🧩 Middleware Integration
To secure any endpoint using HMAC verification, simply apply the middleware declaratively via TSOA:
```typescript
@Middlewares([
  authenticateHmac
])
```
* 🔐 authenticateHmac validates the request signature using the HMAC key
* 🧼 Ensures payload integrity and client authenticity before executing endpoint logic

## 🔑 Per-User HMAC Key Strategy
Before authenticating protected API endpoints, you must first share the HMAC secret key with the client during a successful sign-in flow. This enables per-user request signing and isolates security boundaries.
* 🔐 Each client receives a unique HMAC key after sign-in
* 📦 The client uses this key to generate request signatures
* 🧾 Requests must include:
  * x-hmac-signature
  * x-hmac-client-id
  * x-hmac-timestamp

### 🧠 Dynamic Key Resolution
The authenticateHmac middleware receives the x-hmac-client-id header and uses it to retrieve the correct HMAC key for verification.
#### 📁 Location
```bash
src/middlewares/security/auth/hmac/index.ts
```
👉 https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_security_hmac/src/middlewares/security/auth/hmac/index.ts#L108

#### 🔧 Function to Implement
```typescript
const getSecretKeyFromDatabaseAsync = async (
	clientId: string
): Promise<Result<string, ResultError>> => {
  // TODO: Fetch the HMAC key from your database or secrets manager
  // Example: SELECT hmac_key FROM clients WHERE client_id = $1

  // NOTE: DO NOT USE IN THE PRODUCTION
return ResultFactory.success(HMAC_SECRET_KEY);
}
```
📌 This function is the critical hook for resolving per-user keys dynamically. You can integrate it with any persistence layer — SQL, NoSQL, Redis, Vault, etc.

### 🧠 Highlights
* 🧾 Middleware reads `x-hmac-client-id`, `x-hmac-signature` and `x-hmac-timestamp` headers
* 🔍 Retrieves the correct HMAC key based on client ID (e.g., from DB or secrets manager)
* 🔐 Verifies payload integrity using HMAC SHA-256
* 🧠 Resolves keys dynamically based on x-hmac-client-id
* ⏱️ Enforces 15-minute expiry window using x-hmac-timestamp
* 🛡️ Rejects tampered or unauthenticated requests with `401 Unauthorized`
* 📓 Logs all verification failures with `traceId` for observability

📌 This pattern ensures that only trusted clients with valid HMAC signatures can access protected resources.

## 🔐 Generating HMAC Signature (Client-Side)
### 🎯 Overview
After a successful sign-in, the server shares a unique HMAC secret key with the client. This key is used to generate a signature for each protected request, ensuring payload integrity and client authenticity.

### 🧪 Signature Generation Flow
```typescript
// Prepare DTO
const requestDto = new UpdateUserRequestDto();
requestDto.firstName = 'john';
requestDto.lastName = 'doe';
requestDto.email = 'john@example.com';
requestDto.phoneNumber = '9161234567';

const id = crypto.randomUUID().toString();
const endpoint = `/api/v1/users/${id}`;
const timestamp = Date.now().toString();
const clientId = crypto.randomUUID().toString(); // User Unique Id

// Canonical Payload Format
const canonicalPayload = `${timestamp}:${endpoint}:${JSON.stringify(requestDto)}`;

// Generate Signature
const signatureResult = HmacWrapper.generate(canonicalPayload, HMAC_SECRET_KEY);
if (signatureResult.isErr()) {
  throw new Error(signatureResult.error.message);
}
const signature = signatureResult.value;
```

### 📦 Required Headers
To authenticate the request, send the following headers:
```bash
x-hmac-signature: <signature>
x-hmac-client-id: <clientId>
x-hmac-timestamp: <timestamp>
```


### 📌 Method-Specific Payload Format
* For POST, PUT, PATCH:
```typescript
const canonicalPayload = `${timestamp}:${endpoint}:${JSON.stringify(body)}`;
```
* For GET, DELETE:
```typescript
const canonicalPayload = `${timestamp}:${endpoint}`;
```


### ⏱️ Expiry Strategy
* HMAC signatures expire after 15 minutes from the timestamp
* Server validates timestamp freshness to prevent replay attacks

### 🧠 Highlights
* 🔐 Signature is generated using HmacWrapper.generate(payload, secretKey)
* 🧾 Canonical payload ensures consistent hashing across clients
* 🛡️ Timestamp-based expiry adds temporal protection
* 🔄 Client ID enables per-user key resolution on the server
* 📦 Headers are minimal, secure, and easy to implement across platforms

## 📁 Full Example Reference
To explore the complete working implementation of HMAC-based authentication, dynamic key resolution, and secure request validation, refer to the full example repository:
👉
https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/tree/main/tsoa_security_hmac
This includes:
* 🔐 Per-user HMAC key strategy with secure provisioning
* 🧪 Signature generation and canonical payload formatting
* 🛡️ Middleware for request verification and timestamp-based expiry
* 🧾 Integration-ready headers: `x-hmac-signature`, `x-hmac-client-id`, `x-hmac-timestamp`
- 📓 Hook for dynamic key resolution via `getSecretKeyFromDatabaseAsync`

📌 Use this as a blueprint to implement tamper-proof, multi-tenant HMAC security in your Express.js + TSOA projects.


