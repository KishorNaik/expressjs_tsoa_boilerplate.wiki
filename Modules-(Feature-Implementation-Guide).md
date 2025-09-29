🧩 Feature Implementation Guide (Vertical Slice Architecture)

This boilerplate follows a vertical slice architecture, where each feature is self-contained and versioned. It promotes modularity, clarity, and ease of onboarding — especially for fast-moving teams.

## 📘 Reference
For more details, see the [Domain-module-code-structure in the README](https://github.com/KishorNaik/expressjs_tsoa_boilerplate/tree/main?tab=readme-ov-file#-domain-module-code-structure).

## 📦 Contract
In this boilerplate, each feature defines its own **contract **— a set of **Data Transfer Objects (DTOs)** that represent the shape of incoming requests and outgoing responses. These contracts live inside the `contract/` folder of the feature and are always defined in a single `index.ts` file.

### 🧠 Why Use Contracts (DTOs)?
DTOs serve as a formal agreement between the client and server. They:
* ✅ Ensure type safety across the API boundary
* ✅ Enable automatic validation using `class-validator` npm package.
* ✅ Power Swagger/OpenAPI documentation via TSOA
* ✅ Improve developer experience with clear request/response models
* ✅ Prevent over-posting and under-posting by explicitly defining allowed fields

### 🧩 Structure
Each feature’s  file contains:
* A Request DTO — defines and validates the shape of incoming data
* A Response DTO — defines the structure of the API response

📌 Note: Both DTOs must be defined in the same `index.ts` file to maintain consistency and discoverability.

### 🧪 Sample: `createUser/contract/index.ts`
👉 https://github.com/KishorNaik/expressjs_tsoa_boilerplate/blob/main/src/modules/users/apps/features/v1/createUser/contract/index.ts
```typescript
import { IsSafeString } from '@kishornaik/utils';
import { Type } from 'class-transformer';
import { IsEmail, IsMobilePhone, IsNotEmpty, IsString, Length, Matches } from 'class-validator';

// #region Request DTO
export class CreateUserRequestDto {
  @IsNotEmpty()
  @IsString()
  @IsSafeString()
  @Length(3, 50)
  @Type(() => String)
  public firstName?: string;

  @IsNotEmpty()
  @IsString()
  @IsSafeString()
  @Length(3, 50)
  @Type(() => String)
  public lastName?: string;

  @IsNotEmpty()
  @IsEmail()
  @IsSafeString()
  @Type(() => String)
  public email?: string;

  @IsNotEmpty()
  @IsString()
  @IsSafeString()
  @Length(8, 20)
  @Matches(/^(?=.*[A-Za-z])(?=.*\d)[A-Za-z\d@$!%*?&]{8,}$/, {
    message: 'Password must contain at least one letter and one number',
  })
  @Type(() => String)
  public password?: string;

  @IsNotEmpty()
  @IsString()
  @IsSafeString()
  @IsMobilePhone('en-IN', {}, { message: 'Mobile number must be a valid Indian mobile number' })
  @Type(() => String)
  public phoneNumber?: string;
}
// #endregion

// #region Response DTO
export class CreateUserResponseDto {
  public identifier?: string;
}
// #endregion
```

## 🧠 Services
Service classes encapsulate business logic in a modular, testable, and reusable way. In this boilerplate, we encourage every service to follow:
* ✅ Single Responsibility Principle — one class, one purpose
* ✅ Interface Segregation Principle — lean, purpose-specific interfaces
* ✅ Exception-safe design — using `nenverthrow`'s `Result` object instead of throwing errors

### 📦 Why Use Services?
Services isolate business logic from controllers and endpoints. This separation:
* ✅ Keeps your codebase clean and maintainable
* ✅ Makes logic reusable across endpoints, workers, and tests
* ✅ Improves testability and mocking
* ✅ Encourages clear contracts and predictable behavior

### 🧩 Structure & Interfaces
To enforce interface segregation, we provide a set of generic service interfaces via the `@kishornaik/utils` package:
```typescript
export interface IServiceHandlerAsync<TParams, TResult> {
	handleAsync(params: TParams): Promise<Result<TResult, ResultError>>;
}

export interface IServiceHandlerNoParamsAsync<TResult> {
	handleAsync(): Promise<Result<TResult, ResultError>>;
}

export interface IServiceHandlerVoidAsync<TParams> {
	handleAsync(params: TParams): Promise<Result<VoidResult, ResultError>>;
}

export interface IServiceHandlerNoParamsVoidAsync {
	handleAsync(): Promise<Result<VoidResult, ResultError>>;
}

export interface IServiceHandler<TParams, TResult> {
	handle(params: TParams): Result<TResult, ResultError>;
}

export interface IServiceHandlerVoid<TParams> {
	handle(params: TParams): Result<VoidResult, ResultError>;
}

export interface IServiceHandlerNoParams<TResult> {
	handle(): Result<TResult, ResultError>;
}

export interface IServiceHandlerNoParamsVoid {
	handle(): Result<VoidResult, ResultError>;
}

```
📌 These interfaces help define clear functional signatures and enforce consistent service patterns.

### 🧪 Sample Service Class
Here’s a sample implementation using `IServiceHandlerAsync`:

👉 https://github.com/KishorNaik/expressjs_tsoa_boilerplate/blob/main/src/modules/users/apps/features/v1/createUser/services/db/index.ts
```typescript
import {
	ExceptionsWrapper,
	GuardWrapper,
	IServiceHandlerAsync,
	Result,
	ResultError,
	ResultFactory,
	sealed,
	Service,
	StatusCodes,
} from '@kishornaik/utils';
import { CreateUserRequestDto, CreateUserResponseDto } from '../../contract';

export interface ICreateUserDbServiceParameters {
	request: CreateUserRequestDto;
	password: {
		hash: string;
		salt: string;
	};
}

export interface ICreateUserDbService
	extends IServiceHandlerAsync<ICreateUserDbServiceParameters, CreateUserResponseDto> {}

@sealed
@Service()
export class CreateUserDbService implements ICreateUserDbService {
	public async handleAsync(
		params: ICreateUserDbServiceParameters
	): Promise<Result<CreateUserResponseDto, ResultError>> {
		return await ExceptionsWrapper.tryCatchResultAsync(async () => {
			// Guard
			const guardResult = new GuardWrapper()
				.check(params, `params`)
				.check(params.request, `request`)
				.check(params.password, `password`)
				.check(params.password.hash, `password.hash`)
				.check(params.password.salt, `password.salt`)
				.validate();
			if (guardResult?.isErr())
				return ResultFactory.error(StatusCodes.BAD_REQUEST, guardResult.error.message);

			// Db Code
			//........

			// Result
			const result: CreateUserResponseDto = new CreateUserResponseDto();
			result.identifier = crypto.randomUUID().toString();

			return ResultFactory.success(result);
		});
	}
}

```
🔍 Key Concepts
* _**@sealed**_: prevents runtime inheritance of the class
* _**@Service()**_: registers the class with `typedi` for dependency injection
* _**GuardWrapper**_: validates input objects to avoid null/undefined errors
* _**ExceptionsWrapper.tryCatchResultAsync()**_: wraps logic in a safe result object
* _**ResultFactory.error() / ResultFactory.success**_: standardizes success and error responses by using the `Result` Object.

## 🚪 Endpoint
Endpoints define the public API surface of each feature. In this boilerplate, every feature is allowed only one endpoint class, adhering strictly to the Single Responsibility Principle.
Each endpoint is implemented using TSOA, which generates type-safe Express routes and Swagger documentation from annotated TypeScript classes.

### 🧩 Structure
Endpoints live inside the `endpoint/`  folder of a feature and are implemented in an `index.ts` file:
apps/features/v1/createUser/endpoint/index.ts

#### Here’s how to build a TSOA-powered endpoint step-by-step:

#### Mark Route and Swagger Tag

Use class-level decorators to define the base path and Swagger grouping and inherit from the `Endpoint` class:

```typescript
@Route('api/v1/users')      // Base path for all methods in this class
@Tags('Users')              // Swagger tag for grouping
export class CreateUserEndpoint extends Endpoint {
  // ...
}
```

#### Define the HTTP Method
Use method-level decorators to define the HTTP verb, response types, and middleware:
```typescript
@Post()
@Produces('application/json')
@SuccessResponse(StatusCodes.CREATED, 'Ok')
@Response(StatusCodes.BAD_REQUEST, 'Bad Request')
@Response(StatusCodes.INTERNAL_SERVER_ERROR, 'Internal Server Error')
@Middlewares([ValidationMiddleware({
 body: CreateUserRequestDto
})])
public async postAsync(
  @Request() req: express.Request,
  @Body() body: CreateUserRequestDto
): Promise<DataResponse<CreateUserResponseDto>> {
  // ...
}
```
📌 Each endpoint method must return a `DataResponse<T>` object to maintain consistency across success and error responses.

#### Dataresponse Schema:
```typescript
import { StatusCodes } from 'http-status-codes';
export declare class PaginationDataResponseModel {
    currentPage?: number;
    totalPages?: number;
    pageSize?: number;
    totalCount?: number;
    hasPrevious?: boolean;
    hasNext?: boolean;
}
export declare class DataResponse<TData> {
    success?: boolean;
    statusCode?: StatusCodes;
    data?: TData;
    message?: string;
    pagination?: PaginationDataResponseModel;
    timestamp?: string;
    traceId?: string;
    metaData?: unknown;
}
```

#### Inject Services Using TypeDI
Services are injected via the `typedi` container in the constructor:
```typescript
private readonly _hashPasswordService: UserHashPasswordService;
private readonly _createUserDbService: CreateUserDbService;

public constructor() {
  super();
  this._hashPasswordService = Container.get(UserHashPasswordService);
  this._createUserDbService = Container.get(CreateUserDbService);
}
```
This enables clean separation of concerns and testability.

#### Add Middleware
Use the `@Middleware` decorator to apply any custom or third-party middleware:
```typescript
@Middlewares([ValidationMiddleware({
 body: CreateUserRequestDto
})])
```
The `ValidationMiddleware()` ensures that incoming requests are validated before reaching your business logic.

#### Use Trace ID for response.
Use  to retrieve a unique identifier for the current request. This trace ID helps correlate logs across services and layers during the request–response lifecycle.
```typescript
const traceId = getTraceId();
```
📌 Note:
The trace ID is automatically injected into the logger, so you do not need to manually include it in log messages. It flows seamlessly across middleware, endpoints, and services during HTTP requests.
However, when working with messaging queues (e.g., Kafka, RabbitMQ, BullMQ), the trace ID is not preserved automatically. You must explicitly pass it from the producer to the consumer to maintain log correlation across asynchronous boundaries.

This ensures consistent observability and debugging across both synchronous and asynchronous flows.

#### Return Standardized Responses
Use `DataResponseFactory` to return structured success or error responses:

✅ Success
```typescript
return DataResponseFactory.success(
  StatusCodes.CREATED,
  response,
  'Success',
  null,
  traceId,
  null
);
```
❌ Error
```typescript
return DataResponseFactory.error(
  result.error.statusCode,
  result.error.message,
  null,
  traceId,
  null
);
```

### 🧪 Sample EndPoint Class

👉 https://github.com/KishorNaik/expressjs_tsoa_boilerplate/blob/main/src/modules/users/apps/features/v1/createUser/endpoint/index.ts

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
import { Container, DataResponse, DataResponseFactory, StatusCodes } from '@kishornaik/utils';
import { ValidationMiddleware } from '@/middlewares/security/validations';
import { Endpoint } from '@/shared/utils/helpers/tsoa';
import { mediator } from '@/shared/utils/helpers/medaitR';
import { CreateUserRequestDto, CreateUserResponseDto } from '../contract';
import { UserHashPasswordService } from '@/modules/users/shared/services/hashPassword';
import { CreateUserDbService } from '../services/db';
import { getTraceId, logConstruct, logger } from '@/shared/utils/helpers/loggers';

@Route('api/v1/users')
@Tags('Users')
export class CreateUserEndpoint extends Endpoint {
	private readonly _hashPasswordService: UserHashPasswordService;
	private readonly _createUserDbService: CreateUserDbService;

	public constructor() {
		super();
		this._hashPasswordService = Container.get(UserHashPasswordService);
		this._createUserDbService = Container.get(CreateUserDbService);
	}

	/**
	 * Create User
	 */
	@Post()
	@Produces('application/json')
	@SuccessResponse(StatusCodes.CREATED, 'Ok') // Custom success response
	@Response(StatusCodes.BAD_REQUEST, 'Bad Request')
	@Response(StatusCodes.INTERNAL_SERVER_ERROR, 'Internal Server Error')
	@Middlewares([ValidationMiddleware({
          body: CreateUserRequestDto
        })])
	public async postAsync(
		@Request() req: express.Request,
		@Body() body: CreateUserRequestDto
	): Promise<DataResponse<CreateUserResponseDto>> {

    // Get Trace Id
		const traceId = getTraceId();

		try {
			// Hash Password Service
			const hashPasswordServiceResult = await this._hashPasswordService.handleAsync({
				password: body.password,
			});
			if (hashPasswordServiceResult.isErr()) {
				this.setStatus(hashPasswordServiceResult.error.statusCode);
				return DataResponseFactory.error(
					hashPasswordServiceResult.error.statusCode,
					hashPasswordServiceResult.error.message,
					null,
					traceId,
					null
				);
			}
			const hashPasswordResult = hashPasswordServiceResult.value;

			// Create User Db Service
			const createUserDbServiceResult = await this._createUserDbService.handleAsync({
				request: body,
				password: {
					hash: hashPasswordResult.hash,
					salt: hashPasswordResult.salt,
				},
			});
			if (createUserDbServiceResult.isErr()) {
				this.setStatus(createUserDbServiceResult.error.statusCode);
				return DataResponseFactory.error(
					createUserDbServiceResult.error.statusCode,
					createUserDbServiceResult.error.message,
					null,
					traceId,
					null
				);
			}
			const response: CreateUserResponseDto = createUserDbServiceResult.value;

			// Set Status Code based on the response
			this.setStatus(StatusCodes.CREATED);

			return DataResponseFactory.success(
				StatusCodes.CREATED,
				response,
				'Success',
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
## Full Examples

👉 https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/tree/main/tsoa_base

## Why This Architecture Matters
This boilerplate isn’t just a collection of tools — it’s a reflection of architectural discipline, developer empathy, and long-term scalability. It’s built on three foundational pillars:

### 🧱 Modular Monolithic Architecture
Modular Monoliths offer the clarity of monoliths with the scalability of microservices — without the operational overhead. Each module is self-contained, versioned, and independently testable.
* Encourages bounded contexts and clear ownership
* Reduces cross-cutting dependencies and entanglement
* Enables independent deployment of workers while keeping the core cohesive
[Read More](https://www.linkedin.com/pulse/understanding-modular-monolithic-architecture-guide-kishor-naik-s67gf/?trackingId=jkBFH0%2BDTtmlh%2F%2FbuDe3HA%3D%3D)


### 🧩 Vertical Slice Architecture
Vertical slices promote feature-first development, where each slice includes its own contracts, endpoints, services, and tests. This leads to:
* Faster onboarding and clearer traceability
* Reduced cognitive load for developers
* Easier versioning and API evolution
* Better alignment with product-driven workflows
[Read More](https://www.linkedin.com/pulse/rise-vertical-slice-architecture-software-development-kishor-naik-kj0rf/?trackingId=jkBFH0%2BDTtmlh%2F%2FbuDe3HA%3D%3D)

### 🧠 SOLID Principles
SOLID isn’t just theory — it’s the backbone of maintainable software. This boilerplate enforces:
* Single Responsibility in services and endpoints
* Interface Segregation via lean handler contracts
* Dependency Injection for testability and decoupling
* Open/Closed Design for extensibility without rewrites
[Read more](https://www.linkedin.com/pulse/importance-solid-principles-software-development-kishor-naik-pwq2f/?trackingId=jkBFH0%2BDTtmlh%2F%2FbuDe3HA%3D%3D)

🧭 This boilerplate is built for teams who care about velocity, safety, and developer experience. It’s not just scalable — it’s teachable, traceable, and built to grow with you.