This boilerplate uses a centralized `ValidationMiddleware` to enforce DTO-based validation for incoming requests. It leverages `class-validator` and `class-transformer` under the hood to ensure that request data is well-formed, type-safe, and secure.

## 🧠 Why Use Centralized Validation?
* ✅ Keeps endpoint logic clean and focused
* ✅ Prevents malformed or unsafe data from reaching your services
* ✅ Automatically integrates with Swagger via TSOA
* ✅ Supports validation across multiple request sources (body, params, query, headers)

## 🧩 How to Apply Validation

### Dto
```typescript
import { IsNotEmpty, IsUUID, IsSafeString, IsString, Length, IsEmail, IsMobilePhone } from 'class-validator';
import { Type } from 'class-transformer';

export class UpdateUserQueryParamsDto {
  @IsNotEmpty()
  @IsUUID()
  @IsSafeString()
  public id?: string;
}

export class UpdateUserRequestDto {
  @IsNotEmpty()
  @IsString()
  @IsSafeString()
  @Length(2, 50)
  @Type(() => String)
  public firstName?: string;

  @IsNotEmpty()
  @IsString()
  @IsSafeString()
  @Length(2, 50)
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
  @IsMobilePhone('en-IN', {}, { message: 'Mobile number must be a valid Indian mobile number' })
  @Type(() => String)
  public phoneNumber?: string;
}
```

### Use the `@Middlewares()` decorator in your endpoint to apply validation:
```typescript
@Route('api/v1/users')
@Tags('Users')
export class UpdateUserEndpoint extends Endpoint {
  @Put('{id}')
  @Produces('application/json')
  @SuccessResponse(StatusCodes.CREATED, 'Ok')
  @Response(StatusCodes.BAD_REQUEST, 'Bad Request')
  @Middlewares([
    ValidationMiddleware({
      body: UpdateUserRequestDto,
      params: UpdateUserQueryParamsDto,
    }),
  ])
  public async putAsync(
    @Request() req: express.Request,
    @Path() id: string,
    @Body() body: UpdateUserRequestDto
  ): Promise<DataResponse<UpdateUserResponseDto>> {
    //.............................
    //.............................
  }
}
```
This ensures that both the request body and path parameters are validated before your endpoint logic runs.

📌 Note:
Always create separate DTOs for each request source:
* `Body` for payload data `@Body()`
* `QueryParam` for path parameters `@Path()`
* `QueryString` for query parameters `@Queries()`
* `Headers` for custom headers (`@Header()` or `req.headers`)

This keeps validation modular, improves readability, and ensures each DTO has a clear, single responsibility. It also makes Swagger documentation more accurate and onboarding easier for new developers.

### 🔍 ValidationMiddleware Parameters
#### `ValidationSources`
This defines which parts of the request should be validated. You can specify one or more of the following:
```typescript
type ValidationSources = {
  body?: new () => any;     // Validates req.body
  params?: new () => any;   // Validates req.params
  query?: new () => any;    // Validates req.query
  headers?: new () => any;  // Validates req.headers
};
```
Each value should be a DTO class decorated with class-validator decorators.

#### `ValidationOptions`
Optional configuration to fine-tune validation behavior
```typescript
interface ValidationOptions {
  skipMissingProperties?: boolean;     // If true, missing fields won't trigger errors
  whitelist?: boolean;                 // If true, removes unexpected properties
  forbidNonWhitelisted?: boolean;      // If true, throws error on unexpected properties
}
```
📌 Default behavior:
```typescript
{
  skipMissingProperties: false,
  whitelist: true,
  forbidNonWhitelisted: true
}
```
This ensures strict validation by default — only expected fields are allowed, and all required fields must be present.

## 🧼 Best Practices
* Always validate `body`,`params`,`query` & `headers` for mutation endpoints (POST, PUT, PATCH, DELETE, GET)
* Use DTOs with `class-validator` decorators to define rules
* Keep validation logic out of your endpoint methods — let middleware handle it
* Customize `ValidationOptions` only when needed (e.g., for partial updates)


