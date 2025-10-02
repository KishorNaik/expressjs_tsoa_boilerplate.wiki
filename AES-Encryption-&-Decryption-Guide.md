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
### ⚙️Service

#### 🔓 Decrypt Request Service:

##### 📁 Location:
```bash
src/modules/users/apps/features/v1/createUser/service/decryptRequest/index.ts
```
👉
https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_aes_encryption/src/modules/users/apps/features/v1/createUser/service/decryptRequest/index.ts

##### 🎯 Purpose:
This service is responsible for decrypting the incoming AES-encrypted request body and transforming it into a raw `CreateUserRequestDto` object. It does not perform validation — that step is handled separately in the validation service.

##### 🧩 Code:
```typescript
import { AesDecryptWrapper, sealed, Service } from '@kishornaik/utils';
import { CreateUserRequestDto } from '../../contract';

// #region Service
@sealed
@Service()
export class CreateUserDecryptRequestService extends AesDecryptWrapper<CreateUserRequestDto> {
	public constructor() {
		super();
	}
}
// #endregion

```
###### 🧠 How It Works
* `AesDecryptWrapper<T>`:
  * A generic base class that accepts a Request DTO type — here, `CreateUserRequestDto`.
  * Decrypts the AES-encrypted string and parses it into the DTO shape.
  * Does not validate the DTO — it simply transforms the encrypted payload into a usable object.
* Inheritance:
  * `CreateUserDecryptRequestService` extends `AesDecryptWrapper<CreateUserRequestDto>`, binding the decryption logic to the specific DTO.
* handleAsync() Method:
  * Signature:
  ```typescript
   handleAsync({ data: string; key: string }): Promise<Result<CreateUserRequestDto, ResultError>>
   ```
    * `data`: AES-encrypted string received in the request body.
    * `key`: AES secret key used for decryption.
    * Returns a parsed (but unvalidated) `CreateUserRequestDto` object wrapped in a `Result`.

📌 This service is the first step in the secure request flow — decrypting the payload before it’s passed to the validation layer.

#### ✅ Validation Service
##### 📁 Location:
```bash
src/modules/users/apps/features/v1/createUser/service/validation/index.ts
```
👉 https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_aes_encryption/src/modules/users/apps/features/v1/createUser/service/validation/index.ts

##### 🎯 Purpose:
This service is responsible for validating the decrypted DTO object against its schema. It ensures that the payload conforms to expected rules before any business logic or encryption is applied.
It extends the reusable `DtoValidation` class from `@kishornaik/utils`, which encapsulates validation logic using `class-validator`.

##### 🧩 Code:
```typescript
import { DtoValidation, sealed, Service } from '@kishornaik/utils';
import { CreateUserRequestDto } from '../../contract';

// #Region Service
@sealed
@Service()
export class CreateUserValidationService extends DtoValidation<CreateUserRequestDto> {
	public constructor() {
		super();
	}
}
//#endregion

```

🧠 How It Works
* `DtoValidation<T>`:
  * A generic base class that accepts a DTO type — here, `CreateUserRequestDto`.
  * Uses `class-validator` decorators to validate the DTO fields.
* handle() Method:
  * Signature:
    ```typescript
     handle({ dto, dtoClass }): Result<CreateUserRequestDto, ResultError>
    ```
    * `dto`: The decrypted object to validate.
    * `dtoClass`: The DTO class used to enforce validation rules.
    * Returns a Result:
      * ✅ If valid, wraps the DTO in a success result.
      * ❌ If invalid, wraps the validation errors in a ResultError.

📌 This service ensures that only clean, validated data proceeds to the next step — protecting downstream logic and maintaining data integrity.

#### 🔐 Encrypt Response Service
##### 📁 Location:
```markdown
src/modules/users/apps/features/v1/createUser/service/encryptResponse/index.ts
```
👉
https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_aes_encryption/src/modules/users/apps/features/v1/createUser/service/encryptResponse/index.ts

##### 🎯 Purpose:
This service is responsible for encrypting the response DTO before sending it back to the client. It ensures that sensitive response data is securely transmitted using AES encryption.
It extends the reusable `AesEncryptWrapper` from `@kishornaik/utils`, which encapsulates encryption logic and response formatting.

##### 🧩 Code:
```typescript
import { AesEncryptWrapper, sealed, Service } from '@kishornaik/utils';
import { CreateUserResponseDto } from '../../contract';

// #region Service
@sealed
@Service()
export class CreateUserEncryptResponseService extends AesEncryptWrapper<CreateUserResponseDto> {
	public constructor() {
		super();
	}
}
// #endRegion

```

##### 🧠 How It Works
* `AesEncryptWrapper<T>`:
  * A generic base class that accepts a DTO type — here, `CreateUserResponseDto`.
  * Handles AES encryption and wraps the result in a structured format.
* `handleAsync()` Method:
  * Signature:
  ```typescript
  handleAsync({ data, key }): Promise<Result<IAesEncryptResult, ResultError>>
  ```
    * `data`: The response DTO object to encrypt.
    * `key`: The AES secret key used for encryption.
    * Returns a Result containing:
      * `encryptedText`: AES-encrypted string
      * `aesResponseDto`: Metadata wrapper (`AesResponseDto`) for structured response

📌 This service is the final step in the secure response flow — ensuring that only encrypted data is returned to the client.



