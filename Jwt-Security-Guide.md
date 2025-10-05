## 🎯 Overview

This boilerplate uses a modern, token-based security model to ensure that only authenticated and authorized users can access protected resources. The system is built around JSON Web Tokens (JWT), which act as secure, temporary passes for users after they log in.

The authentication flow supports both HS256 (symmetric) and RS256 (asymmetric) strategies, with dynamic JWKS resolution for RS256 providers.

## ⚙️ Setup: .env Configuration
```.env
# JWT TOKEN

# Shared config
JWT_ISSUER=https://your-auth-provider/
JWT_AUDIENCE=your-api-identifier
JWT_ALGORITHM=HS256

# RS256-specific
#JWT_JWKS_URI=https://your-auth-provider/.well-known/jwks.json

# HS256-specific (used only if JWT_ALGORITHM=HS256)
JWT_SECRET_KEY=your-jwt-secret-key
REFRESH_SECRET_KEY=your-refresh-secret-key
```

### 🧠 Highlights
* 🔐 JWT_ISSUER: The trusted identity provider that issues tokens (e.g., Auth0, Firebase, Cognito, or you can create your own issuer url).
* 🎯 JWT_AUDIENCE: The intended recipient of the token — typically your API identifier.
* 🔄 JWT_ALGORITHM: Supports both HS256 (symmetric) and RS256 (asymmetric) strategies.
* 🔑 JWT_SECRET_KEY: Used for verifying tokens when HS256 is selected.
* 🌐 JWT_JWKS_URI: Used for dynamic public key resolution when RS256 is selected.
* 🔁 REFRESH_SECRET_KEY: Optional key for issuing and verifying refresh tokens.

📌 This configuration allows flexible support for both internal and third-party identity providers, with secure key management for token verification.

### 📌 Note
If you're generating your own JWT tokens (e.g., for internal auth flows), you must explicitly set the following values:
```.env
JWT_ISSUER=https://your-auth-provider/
JWT_AUDIENCE=your-api-identifier
JWT_ALGORITHM=HS256
```

If you're integrating with a third-party identity provider that uses RS256 (e.g., Auth0, Firebase, Cognito):
* Switch the algorithm:
```.env
JWT_ALGORITHM=RS256
```
* And comment out the HS256 secret:
```.env
# JWT_SECRET_KEY=your-jwt-secret-key
```

📌 The system will automatically resolve and verify tokens using JWKS when RS256 is selected.

## 🧪 Sample Example
### 🔐 Sign-In Flow with Token Generation (`HS256`)
This example demonstrates how to implement a custom sign-in flow using the `HS256` algorithm. Upon successful authentication, the system generates both:
* Access Token (JWT) — short-lived, used for API access
* Refresh Token — longer-lived, used to renew access tokens
Both tokens are signed using secrets defined in `.env`:
```.env
JWT_ISSUER=https://your-auth-provider/
JWT_AUDIENCE=your-api-identifier
JWT_ALGORITHM=HS256

JWT_SECRET_KEY=your-jwt-secret-key
REFRESH_SECRET_KEY=your-refresh-secret-key
```
#### Code Structure
```markdown
src/modules/auth/
  ├── apps
  │   └── features
  │       └── v1
  │           └── sign-in
  │               ├── contract
  │               │   └── index.ts  // Defines request (DTOs) and response data structures.
  │               └── endpoint
  │                   └── index.ts  // The API endpoint logic for the sign-in feature.
  └── tests
      └── integrations
          └── features
              └── v1
                  └── sign-in
                      └── index.test.ts // Integration tests for the sign-in feature.
```
##### 📦 Module Breakdown
* `/contract`: Defines the shape of the incoming credentials and the token response DTO.
* `/endpoint`: Handles the sign-in logic: validates credentials, generates JWT & refresh token, and returns them securely.
* `/test/integrations/features/v1/sign-in/`: Verifies the full flow — from credential submission to token issuance — using integration tests.

#### Contract
##### 📁 Location:
```bash
src/modules/auth/apps/features/v1/sign-in/contract/index.ts
```
👉https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_security_jwt/src/modules/auth/apps/features/v1/sign-in/contract/index.ts

##### 🎯 Purpose
This module defines the request and response DTOs for the sign-in feature. It ensures that incoming credentials are validated securely and that the response structure is consistent across environments.

##### 🧩 Code
```typescript
import { IsSafeString } from '@kishornaik/utils';
import { Type } from 'class-transformer';
import { IsEmail, IsNotEmpty, IsString, Length, Matches } from 'class-validator';

// #region Request Dto
export class SignInRequestDto {
	@IsNotEmpty()
	@IsEmail()
	@IsSafeString()
	@Type(() => String)
	public username: string;

	@IsNotEmpty()
	@IsString()
	@IsSafeString()
	@Length(8, 20)
	@Matches(/^(?=.*[A-Za-z])(?=.*\d)[A-Za-z\d@$!%*?&]{8,}$/, {
		message: 'Password must contain at least one letter and one number',
	})
	@Type(() => String)
	public password: string;
}
// #endregion

// #region Response Dto
export class SignInResponseDto {
	userName: string;
	tokens: {
		accessToken: string;
		refreshToken: string;
	};
}
// #endregion

```
🔐 Returns include both `access` and `refresh` tokens for session management

#### 🛠️ Endpoint
##### 📁 Location:
```bash
src/modules/auth/apps/features/v1/sign-in/endpoint/index.ts
```
👉
https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_security_jwt/src/modules/auth/apps/features/v1/sign-in/endpoint/index.ts

##### 🎯 Purpose:
This endpoint handles the sign-in flow for users authenticating via `HS256`. It validates credentials, prepares claims, and generates both access and refresh tokens using the `JwtExtendedService`.

##### 🧩 Code:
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
	Container,
	DataResponse,
	DataResponseFactory,
	RoleEnum,
	StatusCodes,
} from '@kishornaik/utils';
import { ValidationMiddleware } from '@/middlewares/security/validations';
import { Endpoint } from '@/shared/utils/helpers/tsoa';
import { getTraceId, logConstruct, logger } from '@/shared/utils/helpers/loggers';
import { SignInRequestDto, SignInResponseDto } from '../contract';
import { JwtExtendedService } from '@/modules/shared/users/services/jwt';
import { IClaims } from '@/modules/shared/users/types';

// #region Endpoint
@Route('api/v1/auth')
@Tags('auth')
export class SignInEndpoint extends Endpoint {
	private readonly _jwtService: JwtExtendedService;
	public constructor() {
		super();
		this._jwtService = Container.get(JwtExtendedService);
	}

	@Post('sign-in')
	@Produces('application/json')
	@SuccessResponse('200', 'Success')
	@Response(StatusCodes.BAD_REQUEST, 'Bad Request')
	@Response(StatusCodes.INTERNAL_SERVER_ERROR, 'Internal Server Error')
	@Middlewares(
		ValidationMiddleware({
			body: SignInRequestDto,
		})
	)
	public async postAsync(
		@Request() req: express.Request,
		@Body() body: SignInRequestDto
	): Promise<DataResponse<SignInResponseDto>> {
		const traceId = getTraceId();

		try {
			const { username, password } = body;
			if (username != `kishor@example.com` || password != `@kishornaik123`) {
				this.setStatus(StatusCodes.UNAUTHORIZED);
				return DataResponseFactory.error(
					StatusCodes.UNAUTHORIZED,
					`Unauthorized`,
					null,
					traceId,
					null
				);
			}

			// Prepare Claims
			const claims: IClaims = {
				id: `4c59331e-a909-41b3-abd2-69bb16a00fe3`,
				email: username,
				firstName: `john`,
				lastName: `doe`,
				role: RoleEnum.USER,
			};

			// Generate Jwt
			const jwtServiceResult = await this._jwtService.handleAsync(claims);
			if (jwtServiceResult.isErr()) {
				this.setStatus(StatusCodes.INTERNAL_SERVER_ERROR);
				return DataResponseFactory.error(
					StatusCodes.INTERNAL_SERVER_ERROR,
					jwtServiceResult.error.message,
					null,
					traceId,
					null
				);
			}

			const [accessToken, refreshToken] = jwtServiceResult.value;

			const response: SignInResponseDto = new SignInResponseDto();
			response.userName = username;
			response.tokens = {
				accessToken: accessToken,
				refreshToken: refreshToken,
			};
			this.setStatus(StatusCodes.OK);
			return DataResponseFactory.success(
				StatusCodes.OK,
				response,
				`Success`,
				null,
				traceId,
				null
			);
		} catch (ex) {
			const error = ex as Error;
			logger.error(
				logConstruct(`SignInEndpoint`, `postAsync`, error.message, traceId, error.stack)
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
// #endregion

```
🧩 Code Breakdown
1️⃣ Dependency Injection
```typescript
private readonly _jwtService: JwtExtendedService;
public constructor() {
  super();
  this._jwtService = Container.get(JwtExtendedService);
}
```
* Uses DI container to resolve JwtExtendedService
* This service handles token generation based on provided claims

2️⃣ Credential Validation
```typescript
if (username != `kishor@example.com` || password != `@kishornaik123`) {
  return DataResponseFactory.error(StatusCodes.UNAUTHORIZED, `Unauthorized`, ...);
}
```
* Hardcoded for demo purposes — replace with DB or provider lookup in production
* Returns 401 Unauthorized if credentials are invalid

3️⃣ Prepare Claims
```typescript
const claims: IClaims = {
  id: `4c59331e-a909-41b3-abd2-69bb16a00fe3`,
  email: username,
  firstName: `john`,
  lastName: `doe`,
  role: RoleEnum.USER,
};
```

* Defines the payload embedded in the JWT
* You can extend this structure by editing:
```bash
src/modules/shared/users/types/index.ts
```
https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_security_jwt/src/modules/shared/users/types/index.ts#L13

4️⃣ Generate Tokens
```typescript
const jwtServiceResult = await this._jwtService.handleAsync(claims);
      if (jwtServiceResult.isErr()) {
        this.setStatus(StatusCodes.INTERNAL_SERVER_ERROR);
	return DataResponseFactory.error(
		StatusCodes.INTERNAL_SERVER_ERROR,
		jwtServiceResult.error.message,
		null,
		traceId,
		null
	);
}
const [accessToken, refreshToken] = jwtServiceResult.value;
```

* Calls `handleAsync()` to generate both tokens
* Returns a tuple: `[accessToken, refreshToken]`

5️⃣ Response Construction
```typescript
const response: SignInResponseDto = new SignInResponseDto();
response.userName = username;
response.tokens = { accessToken, refreshToken };
return DataResponseFactory.success(StatusCodes.OK, response, `Success`, ...);
```

* Wraps the tokens in a structured DTO
* Returns 200 OK with traceable metadata

#### 🧠 Highlights
* 🧼 Validates input using `ValidationMiddleware` and `SignInRequestDto`
* 🔐 Generates secure tokens using `HS256` secrets from` .env`
* 🧾 Uses `DataResponseFactory` for consistent success/error formatting
* 📓 Logs all errors with `traceId` and `logConstruct` for observability

#### 🔐 Authentication & Authorization Middleware
##### 🗂️ Code Structure
```bash
src/modules/users/
├── apps
│   └── features
│       └── v1
│           └── getUserById
│               ├── contract
│               │   └── index.ts         # Defines request and response DTOs
│               └── endpoint
│                   └── index.ts         # API logic for fetching user by ID
└── tests
    └── integrations
        └── features
            └── v1
                └── getUserById
                    └── index.test.ts    # Integration tests for secured access

```

##### 📁 Location:
```bash
src/modules/users/apps/features/v1/getUserById/endpoint/index.ts
```
👉
https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_security_jwt/src/modules/users/apps/features/v1/getUserById/endpoint/index.ts

##### 🎯 Purpose
This section demonstrates how to protect feature modules using the `authenticateJwt` and `authorizeRole` middlewares. These ensure that only authenticated users with appropriate roles can access protected endpoints.

##### 🧩 Middleware Integration
To secure the getUserById endpoint:
```typescript
@Middlewares([
  authenticateJwt,
  authorizeRole([RoleEnum.ADMIN, RoleEnum.USER])
])
```

* 🔐 authenticateJwt: Verifies the JWT and attaches decoded claims to `req.claims` & `req.jwtTokens`
* 🛡️ authorizeRole: Ensures the user has one of the allowed roles

##### 🧩 Code:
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
import { Container, DataResponse, DataResponseFactory, RoleEnum, StatusCodes } from '@kishornaik/utils';
import { ValidationMiddleware } from '@/middlewares/security/validations';
import { Endpoint } from '@/shared/utils/helpers/tsoa';
import { GetUserByIdRequestDto, GetUserByIdResponseDto } from '../contract';
import { getTraceId, logConstruct, logger } from '@/shared/utils/helpers/loggers';
import { authenticateJwt, authorizeRole } from '@/middlewares/security/auth/jwt';
import { UserTokenProviderService } from '@/modules/shared/users/services/jwtTokenProvider';
import { IClaims } from '@/modules/shared/users/types';

// #region Endpoint
@Route('api/v1/users')
@Tags('Users')
export class GetUserByIdEndpoint extends Endpoint {
	private readonly _jwtTokenProviderService: UserTokenProviderService;

	public constructor() {
		super();
		this._jwtTokenProviderService = Container.get(UserTokenProviderService);
	}

	/**
	 * Get User By Id
	 */
	@Get('{id}')
	@Produces('application/json')
	@SuccessResponse(StatusCodes.OK, 'Ok') // Custom success response
	@Response(StatusCodes.BAD_REQUEST, 'Bad Request')
	@Response(StatusCodes.NOT_FOUND, 'Not Found')
	@Response(StatusCodes.INTERNAL_SERVER_ERROR, 'Internal Server Error')
	@Middlewares([
		authenticateJwt,
    authorizeRole([RoleEnum.USER, RoleEnum.ADMIN]),
		ValidationMiddleware({
			params: GetUserByIdRequestDto,
		}),
	])
	public async getAsync(
		@Request() req: express.Request,
		@Path() id: string
	): Promise<DataResponse<GetUserByIdResponseDto>> {
		const traceId = getTraceId();

		try {
			// Create Query
			const request = new GetUserByIdRequestDto();
			request.id = id;

			// Get JWT Token Directly from the Request Object.
			console.log(`JwtToken:${req.jwtTokens}`);

			// Get Claims Directly from the Request Object.
			console.log(`Claims:${JSON.stringify(req.claims)}`);

			// OR Get Claims by passing Request Object to the Token Provider service
			// Check given Query Param id and Jwt claim user id match or not
			const getUserIdByJwtToken: IClaims =
				this._jwtTokenProviderService.getClaimsByRequest(req);
			if (getUserIdByJwtToken.id !== request.id) {
				this.setStatus(StatusCodes.UNAUTHORIZED);
				return DataResponseFactory.error(
					StatusCodes.UNAUTHORIZED,
					'Unauthorized',
					null,
					traceId,
					null
				);
			}

			// response
			const response: GetUserByIdResponseDto = new GetUserByIdResponseDto();
			response.id = id;
			response.userName = 'jhon@example.com';
			response.firstName = 'jhon';
			response.lastName = 'doe';

			this.setStatus(StatusCodes.OK);
			return DataResponseFactory.success(
				StatusCodes.OK,
				response,
				'Success',
				null,
				traceId,
				null
			);
		} catch (ex) {
			const error = ex as Error;
			logger.error(
				logConstruct(`GetUserByIdEndpoint`, `getAsync`, error.message, traceId, error.stack)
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
// #endregion

```

##### 🧩 Code Breakdown

1️⃣ Dependency Injection
```typescript
private readonly _jwtTokenProviderService: UserTokenProviderService;

public constructor() {
  super();
  this._jwtTokenProviderService = Container.get(UserTokenProviderService);
}
```

* Injects `UserTokenProviderService` to extract claims and metadata from the JWT
* Supports both request-based and token-based claim resolution

2️⃣ Middleware Protection
```typescript
@Middlewares([
  authenticateJwt,
  authorizeRole([RoleEnum.USER, RoleEnum.ADMIN]),
  ValidationMiddleware({ params: GetUserByIdRequestDto }),
])
```

* 🔐 `authenticateJwt`: Verifies token and attaches claims to `req`
* 🛡️ `authorizeRole`: Ensures user has `USER` or `ADMIN` role
* ✅ `ValidationMiddleware`: Validates route parameter (id) using DTO

3️⃣ Token & Claims Access
```typescript
console.log(`JwtToken:${req.jwtTokens}`);
console.log(`Claims:${JSON.stringify(req.claims)}`);
```

* Accesses token and claims directly from the request object
* Alternatively, uses `UserTokenProviderService` for structured access

4️⃣ Claims Validation
```typescript
const getUserIdByJwtToken: IClaims = this._jwtTokenProviderService.getClaimsByRequest(req);
if (getUserIdByJwtToken.id !== request.id) {
  return DataResponseFactory.error(StatusCodes.UNAUTHORIZED, 'Unauthorized', ...);
}
```
* Ensures the requested user ID matches the ID in the JWT claims
* Prevents users from accessing other users' data

🧠 Token Provider Capabilities
The UserTokenProviderService exposes flexible methods to extract metadata:
```typescript
getUserId(request: Request): string;
getUserIdByJwtToken(accessOrRefreshToken: string): string;
getUserRole(request: Request): string;
getUserRoleByJwtToken(accessOrRefreshToken: string): string;
getJwtPayloadByRequest(request: Request): JWTPayload;
getJwtPayloadByJwtToken(accessOrRefreshToken: string): JWTPayload;
getClaimsByRequest(request: Request): IClaims;
getClaimsByJwtToken(accessOrRefreshToken: string): IClaims;
getUserEmail(request: Request): string;
getUserEmailByJwtToken(accessOrRefreshToken: string): string;
```
📌 This abstraction allows you to build secure, role-aware endpoints without manually parsing JWTs.


#### 🧠 Highlights
* 🧼 Middleware is applied declaratively via `@Middlewares()` in TSOA for clean, modular protection
* 🔐 Claims and tokens are injected into the Express request object (`req.claim`s, `req.jwtTokens`) for downstream access
* 🧾 Role-based access control ensures fine-grained permission enforcement using `authorizeRole`
* 🧠 `UserTokenProviderService` enables flexible claim extraction via request or raw token
* 🔍 Endpoint validates that the requested user ID matches the authenticated user's claim ID
* 📓 All errors and access violations are logged with `traceId` and structured messages via logConstruct

### 🧪 Testing Guide
This test validates the full authentication and authorization flow for the `GET/api/v1/users/:id` endpoint. It ensures that:
* A valid JWT allows access
* Claims are correctly validated
* The endpoint returns a `200 OK` when the user ID matches the token

#### 📁 Location
```bash
src/modules/users/tests/integrations/features/v1/getUserById/index.test.ts
```
👉
https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_security_jwt/src/modules/users/tests/integrations/features/v1/getUserById/index.test.ts

#### 🧩 Code:
```typescript
import request from 'supertest';
import expect from 'expect';
import { beforeEach, describe, it } from 'node:test';
import { App } from '@/app';
import { Container, RoleEnum, ValidateEnv } from '@kishornaik/utils';
import { GetUserByIdRequestDto } from '@/modules/users/apps/features/v1/getUserById/contract';
import { JwtService } from '@/modules/shared/users/services/jwt';
import { IClaims } from '@/modules/shared/users/types';

process.env.NODE_ENV = 'development';
ValidateEnv();

const appInstance = new App();
appInstance.initializeProcessExceptionHandling();
appInstance.initializeMiddlewares((app) => {});
appInstance.initializeRestApiRoutes();
appInstance.initializeErrorHandling();
const app = appInstance.getServer();

describe(`get_user_by_id_endpoint_integration_test`, () => {
	beforeEach(async () => {});

	/*
  Command:
  npm run build
  node --trace-deprecation --test --test-name-pattern='should_return_200_when_user_found' --require ts-node/register -r tsconfig-paths/register ./src/modules/users/tests/integrations/features/v1/getUserById/index.test.ts
  */
	it(`should_return_200_when_user_found`, async () => {
		// Request Dto
		const requestDto = new GetUserByIdRequestDto();
		requestDto.id = `4c59331e-a909-41b3-abd2-69bb16a00fe3`;

		// Endpoint
		const endpoint = `/api/v1/users/${requestDto.id}`;

		// Generate Jwt Token for Testing
		// Prepare Claims
		const claims: IClaims = {
			id: `4c59331e-a909-41b3-abd2-69bb16a00fe3`,
			email: `jhon@example.com`,
			firstName: `john`,
			lastName: `doe`,
			role: RoleEnum.USER,
		};
		const jwtService = new JwtService();
		const jwtToken = await jwtService.generateTokenAsync(claims);
		//const jwtToken = `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjRjNTkzMzFlLWE5MDktNDFiMy1hYmQyLTY5YmIxNmEwMGZlMyIsImVtYWlsIjoiamhvbkBleGFtcGxlLmNvbSIsImZpcnN0TmFtZSI6ImpvaG4iLCJsYXN0TmFtZSI6ImRvZSIsInJvbGUiOiJ1c2VyIiwiaXNzIjoiaHR0cHM6Ly95b3VyLWF1dGgtcHJvdmlkZXIvIiwiYXVkIjoieW91ci1hcGktaWRlbnRpZmllciIsInN1YiI6IjRjNTkzMzFlLWE5MDktNDFiMy1hYmQyLTY5YmIxNmEwMGZlMyIsImlhdCI6MTc1OTU3MzY4MywiZXhwIjoxNzU5NTc3MjgzLCJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.G-t9XGuNjO_Rcn1w_uOKXdtcxEx6fVuWjVebEjqqH4c`;

		const response = await request(app)
			.get(endpoint)
			.set('Accept', 'application/json')
			.set('authorization', `Bearer ${jwtToken}`);
		if (response.status !== 200) {
			console.error('Response:', JSON.stringify(response.body, null, 2));
			setTimeout(() => {
				process.exit(0);
			}, 5000);
			expect(true).toBe(false);
		}

		setTimeout(() => {
			process.exit(0);
		}, 5000);
		expect(response.status).toBe(200);
	});
});

```

#### Highlights
* 🧪 Validates end-to-end flow: token generation → middleware → endpoint logic
* 🔐 Uses real JWT claims to simulate authenticated access
* 🧼 Ensures only matching user IDs are allowed through
* 📓 Logs and exits gracefully on failure for easier debugging

📌 This test ensures your authentication and authorization layers are working as expected in real-world scenarios.

## 📁 Full Example Reference
To explore the complete working implementation of JWT authentication, authorization, token generation, and secured endpoint testing, refer to the full example repository:
👉 
[Full Example - tsoa_security_jwt](https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/tree/main/tsoa_security_jwt)

This includes:
* ✅ Sign-in flow with access & refresh token generation
* 🔐 Middleware for authentication and role-based authorization
* 🧾 Secure endpoint (getUserById) with claim validation
* 🧪 Integration test using supertest, expect, and node:test
* 🧼 Modular DTOs, service wrappers, and traceable logging

📌 Use this as a blueprint to scaffold secure, scalable authentication flows in your own Express.js + TSOA projects.


