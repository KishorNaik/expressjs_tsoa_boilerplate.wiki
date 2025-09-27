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

## Services

