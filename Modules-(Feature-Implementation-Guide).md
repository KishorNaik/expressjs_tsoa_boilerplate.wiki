🧩 Feature Implementation Guide (Vertical Slice Architecture)

This boilerplate follows a vertical slice architecture, where each feature is self-contained and versioned. It promotes modularity, clarity, and ease of onboarding — especially for fast-moving teams.

## 📘 Reference
For more details, see the [Domain-module-code-structure in the README](https://github.com/[KishorNaik/expressjs_tsoa_boilerplate](https://github.com/KishorNaik/expressjs_tsoa_boilerplate?tab=readme-ov-file#-domain-module-code-structure)?tab=readme-ov-file#-domain-module-code-structure).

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