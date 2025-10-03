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

## ⚙️ Setup: `.env` Configuration
```.env
# AES (Default Fallback Key)
ENCRYPTION_KEY=YOUR_32_BYTE_ENCRYPTION_SECRET_KEY
```
### 🔐 Best Practise(Per-User AES Key Strategy)
Instead of relying on a single static `ENCRYPTION_KEY`, you should implement user-specific AES keys to enhance security and support multi-tenant encryption. Here's how:
* 🔑 Each user should have their own AES secret key, stored securely (e.g., in a database or secrets manager).
* 🧠 During request decryption and response encryption:
  * Retrieve the user's AES key based on their identifier or token.
  * Pass that key into the `handleAsync({ data, key })` method of your AES wrappers.
* 🛡️ This ensures that:
  * Data is isolated per user
  * Compromise of one key doesn’t affect others
  * You can rotate keys individually without downtime

📌 The .env fallback key can still be used for system-level operations, testing, or legacy support — but production flows should resolve keys dynamically per user.

## 🧪 Generating AES Encryption Secret Key
To generate a secure 32-byte AES encryption key (Base64 encoded), use the following utility code:
```typescript
import { BufferWrapper} from '@kishornaik/utils';

const encryptionKey = BufferWrapper.toString(
  BufferWrapper.generateSecureBuffer(32),
  'base64'
); // 32 Byte AES Key

console.log(`encryptionKey: ${encryptionKey}`);
```

### 📁 Location:
👉
https://github.com/KishorNaik/expressjs_tsoa_boilerplate/blob/main/src/zone/tools/aes/index.ts#L16

📌 This method ensures cryptographically secure key generation using Node.js buffers. You can use this key per user for isolated encryption, or rotate keys periodically for enhanced security.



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

### 🛠️ Endpoint

#### 📁 Location:
```bash
src/modules/users/apps/features/v1/createUser/endpoint/index.ts
```
👉https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_aes_encryption/src/modules/users/apps/features/v1/createUser/endpoint/index.ts

#### 🎯 Purpose:
This TSOA Endpoint handles the full lifecycle of a secure request:
* 🔓 Decrypts the AES-encrypted request body
* ✅ Validates the decrypted payload
* 🧠 Processes the request
* 🔐 Encrypts the response before returning

#### 🧩 Code:
```typescript
import {
	Body,
	Get,
	Path,
	Post,
	Produces,
	Query,
	Route,
	SuccessResponse,
	Tags,
	Request,
	Middlewares,
	Response,
} from 'tsoa';
import express from 'express';
import {
	AesRequestDto,
	AesResponseDto,
	Container,
	DataResponse,
	DataResponseFactory,
	StatusCodes,
} from '@kishornaik/utils';
import { ValidationMiddleware } from '@/middlewares/security/validations';
import { Endpoint } from '@/shared/utils/helpers/tsoa';
import { CreateUserRequestDto, CreateUserResponseDto } from '../contract';
import { getTraceId, logConstruct, logger } from '@/shared/utils/helpers/loggers';
import { CreateUserDecryptRequestService } from '../service/decryptRequest';
import { CreateUserValidationService } from '../service/validation';
import { CreateUserEncryptResponseService } from '../service/encryptResponse';
import { ENCRYPTION_KEY } from '@/config/env';

@Route('api/v1/users')
@Tags('Users')
export class CreateUserEndpoint extends Endpoint {
	private readonly _createUserDecryptRequestService: CreateUserDecryptRequestService;
	private readonly _createUserValidationService: CreateUserValidationService;
	private readonly _createUserEncryptRequestService: CreateUserEncryptResponseService;

	public constructor() {
		super();
		this._createUserDecryptRequestService = Container.get(CreateUserDecryptRequestService);
		this._createUserValidationService = Container.get(CreateUserValidationService);
		this._createUserEncryptRequestService = Container.get(CreateUserEncryptResponseService);
	}

	@Post()
	@Produces('application/json')
	@SuccessResponse(StatusCodes.CREATED, 'Success')
	@Response(StatusCodes.BAD_REQUEST, 'Bad Request')
	@Response(StatusCodes.INTERNAL_SERVER_ERROR, 'Internal Server Error')
	@Middlewares(
		ValidationMiddleware({
			body: AesRequestDto,
		})
	)
	public async createUser(
		@Body() body: AesRequestDto,
		@Request() req: express.Request
	): Promise<DataResponse<AesResponseDto>> {
		// Get Trace Id
		const traceId = getTraceId();

		try {
			// Decrypt Request Service
			const decryptRequestServiceResult =
				await this._createUserDecryptRequestService.handleAsync({
					data: body.body,
					key: ENCRYPTION_KEY,
				});
			if (decryptRequestServiceResult.isErr()) {
				this.setStatus(decryptRequestServiceResult.error.statusCode);
				logger.error(
					logConstruct(
						`CreateUserEndpoint`,
						`postAsync`,
						`decrypted request failed`,
						traceId
					)
				);
				return DataResponseFactory.error(
					decryptRequestServiceResult.error.statusCode,
					decryptRequestServiceResult.error.message,
					null,
					traceId,
					null
				);
			}
			const createUserRequestDto: CreateUserRequestDto = decryptRequestServiceResult.value;
			logger.info(
				logConstruct(
					`CreateUserEndpoint`,
					`postAsync`,
					`decrypted request success`,
					traceId
				)
			);

			// Validation Service
			const validationServiceResult = await this._createUserValidationService.handleAsync({
				dto: createUserRequestDto,
				dtoClass: CreateUserRequestDto,
			});
			if (validationServiceResult.isErr()) {
				this.setStatus(validationServiceResult.error.statusCode);
				logger.error(
					logConstruct(
						`CreateUserEndpoint`,
						`postAsync`,
						`validation request failed`,
						traceId
					)
				);
				return DataResponseFactory.error(
					validationServiceResult.error.statusCode,
					validationServiceResult.error.message,
					null,
					traceId,
					null
				);
			}
			logger.info(
				logConstruct(
					`CreateUserEndpoint`,
					`postAsync`,
					`validation request success`,
					traceId
				)
			);

			// Some Process
			// ....
			// ....

			const response: CreateUserResponseDto = new CreateUserResponseDto();
			response.identifier = crypto.randomUUID().toString();

			// Encrypt Response Service
			const encryptResponseServiceResult =
				await this._createUserEncryptRequestService.handleAsync({
					data: response,
					key: ENCRYPTION_KEY,
				});
			if (encryptResponseServiceResult.isErr()) {
				logger.error(
					logConstruct(
						`CreateUserEndpoint`,
						`postAsync`,
						`encrypted response failed`,
						traceId
					)
				);
				this.setStatus(encryptResponseServiceResult.error.statusCode);
				return DataResponseFactory.error(
					encryptResponseServiceResult.error.statusCode,
					encryptResponseServiceResult.error.message,
					null,
					traceId,
					null
				);
			}

			const aesResponseDto: AesResponseDto =
				encryptResponseServiceResult.value.aesResponseDto;
			this.setStatus(StatusCodes.CREATED);

			logger.info(
				logConstruct(
					`CreateUserEndpoint`,
					`postAsync`,
					`encrypted response success`,
					traceId
				)
			);

			return DataResponseFactory.success(
				StatusCodes.CREATED,
				aesResponseDto,
				`Success`,
				null,
				traceId,
				null
			);
		} catch (ex) {
			const error = ex as Error;
			logger.error(
				logConstruct(`CreateUserEndpoint`, `postAsync`, error.message, traceId, error.stack)
			);
			this.setStatus(StatusCodes.INTERNAL_SERVER_ERROR);
			return DataResponseFactory.error(
				StatusCodes.INTERNAL_SERVER_ERROR,
				error.message,
				null,
				traceId,
				null
			);
		}
	}
}

```
Let's break down the code. 

🔧 Service Fields
```typescript
private readonly _createUserDecryptRequestService: CreateUserDecryptRequestService;
private readonly _createUserValidationService: CreateUserValidationService;
private readonly _createUserEncryptRequestService: CreateUserEncryptResponseService;
```

These are private service dependencies injected into the endpoint class. Each one handles a distinct phase of the AES workflow:
* `_createUserDecryptRequestService`: Decrypts the incoming AES-encrypted request body.
* `- _createUserValidationService`: Validates the decrypted payload against the CreateUserRequestDto schema.
* `_createUserEncryptRequestService`: Encrypts the response DTO before returning it to the client.

🏗️ Constructor Logic
```typescript
public constructor() {
  super();
  this._createUserDecryptRequestService = Container.get(CreateUserDecryptRequestService);
  this._createUserValidationService = Container.get(CreateUserValidationService);
  this._createUserEncryptRequestService = Container.get(CreateUserEncryptResponseService);
}
```
* `- super()`: Calls the base Endpoint constructor
* `Container.get(...)`: Resolves each service from the dependency injection container provided by `@kishornaik/utils`.

📌 This constructor sets up the full AES flow — decrypt → validate → encrypt — by wiring in the required services at instantiation.

📥 Request Format
```typescript
export declare class AesRequestDto {
  body?: string; // AES-encrypted string
}
```
The client sends an AES-encrypted payload inside body.

📤 Response Format
```typescript
export declare class AesResponseDto {
  body?: string; // AES-encrypted response string
}
```
The server returns an AES-encrypted response inside body.

🔁 Endpoint Flow Summary
This method orchestrates a secure AES-based request lifecycle by calling three services in sequence:

1️⃣ Decrypt Request
```typescript
await this._createUserDecryptRequestService.handleAsync({ data: body.body, key: ENCRYPTION_KEY });
```
* Decrypts the AES-encrypted request body.
* Parses it into a `CreateUserRequestDto` object.

2️⃣ Validate DTO
```typescript
await this._createUserValidationService.handleAsync({ dto: createUserRequestDto, dtoClass: CreateUserRequestDto });
```
* Validates the decrypted DTO using `class-validator` rules.
* Ensures fields like `fullName` and `email` are safe and well-formed.

3️⃣ Encrypt Response
```typescript
await this._createUserEncryptRequestService.handleAsync({ data: response, key: ENCRYPTION_KEY });
```
* Encrypts the response DTO (CreateUserResponseDto) before sending.
* Returns an AesResponseDto containing the encrypted string.

### 🧠 Highlights
* 🔐 Secure Payload Handling: Decrypts incoming AES-encrypted data, validates it, and re-encrypts the response — all within a clean, modular flow.
* 🧱 Middleware-Driven Validation: Uses ValidationMiddleware to ensure the encrypted request body conforms to expected structure before decryption.
* 🧾 Traceable Logging: Logs every phase of the request lifecycle using logConstruct and traceId for full observability and debugging.
* 🧼 Graceful Error Handling: Wraps all failures in DataResponseFactory.error() with meaningful status codes and messages.
* 🧩 Modular Service Injection: Decryption, validation, and encryption are handled by dedicated services — making the endpoint highly testable and extensible.

📌 This endpoint is a production-grade example of secure, encrypted API communication — ideal for sensitive operations like user onboarding, token exchange, or financial data handling.

### 🧪 Testing Guide
This integration test verifies the full AES lifecycle:
* 🔐 Encrypt request payload
* 🔓 Decrypt and validate on server
* 🔐 Encrypt response payload
* ✅ Assert success response

#### 📁 Location
```bash
src/modules/users/tests/integrations/features/v1/createUser/index.test.ts
```
👉
https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_aes_encryption/src/modules/users/tests/integrations/features/v1/createUser/index.test.ts

#### 🧩 Code:
```typescript
import request from 'supertest';
import expect from 'expect';
import { beforeEach, describe, it } from 'node:test';
import { App } from '@/app';
import { AES, AesRequestDto, ValidateEnv } from '@kishornaik/utils';
import { CreateUserRequestDto } from '@/modules/users/apps/features/v1/createUser/contract';
import { ENCRYPTION_KEY } from '@/config/env';

process.env.NODE_ENV = 'development';
ValidateEnv();

const appInstance = new App();
appInstance.initializeProcessExceptionHandling();
appInstance.initializeMiddlewares((app) => {});
appInstance.initializeRestApiRoutes();
appInstance.initializeErrorHandling();
const app = appInstance.getServer();

describe(`create_user_endpoint_integration_test`, () => {
	beforeEach(async () => {});

	/*
  Command:
  npm run build
  node --trace-deprecation --test --test-name-pattern='should_return_201_when_user_created' --require ts-node/register -r tsconfig-paths/register ./src/modules/users/tests/integrations/features/v1/createUser/index.test.ts
  */
	it(`should_return_201_when_user_created`, async () => {
		// Request Dto
		const requestDto = new CreateUserRequestDto();
		requestDto.fullName = 'john doe';
    requestDto.email = 'john@example.com';

    // Encrypt
    const aes = new AES(ENCRYPTION_KEY);
    const encryptRequestBody = await aes.encryptAsync(JSON.stringify(requestDto));

    // Aes Request Dto
    const aesRequestDto:AesRequestDto=new AesRequestDto();
    aesRequestDto.body=encryptRequestBody;

		const response = await request(app)
			.post('/api/v1/users')
			.send(aesRequestDto)
			.set('Accept', 'application/json');
		if (response.status !== 201) {
			console.error('Response:', JSON.stringify(response.body, null, 2));
			setTimeout(() => {
				process.exit(0);
			}, 5000);
			expect(true).toBe(false);
		}

    // Response
    console.log('Response:', JSON.stringify(response.body.data, null, 2));

		setTimeout(() => {
			process.exit(0);
		}, 5000);
		expect(response.status).toBe(201);
	});
});

```
* Uses `AES.encryptAsync()` to simulate client-side encryption.
* Sends encrypted payload via `AesRequestDto`.
* Verifies that the server decrypts, validates, processes, and re-encrypts the response.
* Logs the decrypted response body for inspection.
* Uses supertest for HTTP assertions and expect for validation.

📌 This test ensures your AES-secured endpoint behaves correctly end-to-end — from encryption to response delivery.


### 📁 Full Example Reference
For developers looking to explore a complete, production-grade implementation of AES encryption and decryption in an Express.js + TSOA setup, here’s the link:
🔗 [Full Example – tsoa_aes_encryption](https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/tree/main/tsoa_aes_encryption)

#### 📦 What’s Inside
* Modular service architecture for decrypt → validate → encrypt flow
* Utility wrappers from @kishornaik/utils for AES operations and DTO validation
* TSOA-powered endpoint with structured logging and error handling
* Integration test using supertest and AES.encryptAsync() for end-to-end verification

📌 This repo is a clean reference for building secure, encrypted APIs — ideal for sensitive data flows like onboarding, token exchange, or financial operations.