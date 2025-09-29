This boilerplate encourages developers to use the `Result` object pattern for error handling instead of throwing exceptions. This approach improves code clarity, makes error handling more explicit, and aligns with functional programming principles.

## 🧠 Why Use Result Objects?
* ✅ Avoids unstructured try/catch blocks
* ✅ Makes success and failure paths predictable
* ✅ Improves testability and flow control
* ✅ Encourages developers to handle errors intentionally
* ✅ Works seamlessly with async/await and service interfaces

## 🧩 What Is `ResultFactory`?
`ResultFactor`y is a utility that helps you create standardized Result objects:
* _**ResultFactory.success(data)**_ — wraps a successful outcome
*_** ResultFactory.error(statusCode, message**_) — wraps an error with metadata
These objects are based on the `@kishornaik/utils` package and integrate with `ResultError` class.

ResultError class Schema:
```typescript
export class ResultError {
	constructor(
		public statusCode: StatusCodes,
		public message: string,
		public stackTrace?: string,
		public fallbackObject?: object
	) {}
}
```

## 🧪 Sample Example
```typescript
import {
	Result,
	ResultError,
	ResultFactory,
	StatusCodes,
} from '@kishornaik/utils';

function divide(a: number, b: number): Result<number, ResultError> {
  if (b === 0) {
    return ResultFactory.error(StatusCodes.BAD_REQUEST, 'Cannot divide by zero.');
  }
  return ResultFactory.success(a / b);
}

const result1 = divide(10, 2);
if (result1.isOk()) {
  console.log('Result:', result1.value); // Output: Result: 5
}

const result2 = divide(10, 0);
if (result2.isErr()) {
  console.error('Error:', result2.error.message); // Output: Error: Cannot divide by zero.
}

```

## 🧼 Best Practices
* Use `Result<T, ResultError>` in all service interfaces
* Avoid throwing exceptions — wrap them in `ResultFactory.error()`
* Use `.isOk()` and `.isErr()` to handle outcomes cleanly
* Combine with `GuardWrapper` and `ExceptionsWrapper` for robust service logic
