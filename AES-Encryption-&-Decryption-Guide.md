This guide outlines how to securely decrypt incoming request bodies, validate the payload, and encrypt the response before sending it back — using AES (Advanced Encryption Standard) in a modular Express.js + TSOA setup.

## 🧠 Overview
* The goal is to:
  * 🔓 Decrypt the incoming request body using AES
  * ✅ Validate the decrypted payload using DTO helpers
  * 🔐 Encrypt the response body before returning it to the client
* We use utility wrappers from `@kishornaik/utils` to streamline this workflow:
  * `AesDecryptWrapper` — decrypts AES-encrypted strings into usable JSON
  * `DtoValidation` — validates the decrypted payload against a DTO schema
  * `AesEncryptWrapper` — encrypts the response payload before sending

## ✅ Benefits
* Ensures secure communication between client and server
* Prevents tampering or exposure of sensitive data
* Promotes modular, reusable patterns for encryption workflows
* Reduces boilerplate with expressive wrappers and validation helpers

📌 This pattern is ideal for secure APIs where payloads must be encrypted end-to-end.

***

## 🧪 Sample Example
This example demonstrates how to decrypt an incoming request, validate the payload, and encrypt the response — all within a modular Express.js + TSOA setup.

### 🗂️ Code Structure
```markdown
src/modules/users/
├── apps/
│   └── features/
│       └── v1/
│           └── createUser/
│               ├── contract/
│               │   └── index.ts
│               ├── endpoint/
│               │   └── index.ts
│               └── service/
│                   ├── decryptRequest/
│                   │   └── index.ts
│                   ├── encryptResponse/
│                   │   └── index.ts
│                   └── validation/
│                       └── index.ts
├── tests/
│   └── integrations/
│       └── features/
│           └── v1/
│               └── createUser/
│                   └── index.test.ts
└── users.Module.ts
```

#### 📦 Module Breakdown
* `contract/`: Defines the DTO schema for decrypted payload validation.
* `endpoint/`: TSOA endpoint that receives encrypted input and returns encrypted output.
* `service/decryptRequest/`: Uses `AesDecryptWrapper` to decrypt the incoming request body.
* `service/validation/`: Validates the decrypted payload using `DtoValidation`.
* `service/encryptResponse/`: Uses `AesEncryptWrapper` to encrypt the final response before sending.
* `tests/integrations/`: Contains integration tests to verify the full decrypt → validate → encrypt flow.
* `users.Module.ts`: Currently empty — no workers are registered here yet.

📌 This structure ensures clean separation of concerns, modular encryption logic, and testable flows for secure API operations.

### Contract
#### 📁 Location
```bash
src/modules/users/apps/features/v1/createUser/contract/index.ts
```
👉https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_aes_encryption/src/modules/users/apps/features/v1/createUser/contract/index.ts

#### 🎯 Purpose
This file defines the request and response DTOs used in the encrypted Create User flow. These DTOs are used for:
* ✅ Validating decrypted input payloads before processing
* ✅ Structuring the response payload before encryption
* ✅ Ensuring type safety and schema consistency across the service

#### 🧩 Code
```typescript
import { IsSafeString } from '@kishornaik/utils';
import { Type } from 'class-transformer';
import { IsEmail, IsNotEmpty, IsString, Length } from 'class-validator';

// #region Request Dto
export class CreateUserRequestDto {
	@IsNotEmpty()
	@IsString()
	@IsSafeString()
	@Length(3, 50)
	@Type(() => String)
	public fullName?: string;

	@IsNotEmpty()
	@IsEmail()
	@IsSafeString()
	@Type(() => String)
	public email?: string;
}
// #endregion

// #region Response Dto
export class CreateUserResponseDto {
	public identifier?: string;
}
// #endregion

```