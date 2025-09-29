`ExceptionWrapper` provides a structured way to handle exceptions using the `Result` object pattern. Instead of throwing errors, it wraps outcomes in a predictable `Result<T, ResultError>` format — making your services safer, more testable, and easier to debug.

## 🧠 Why Use ExceptionWrapper?
* ✅ Avoids unstructured try/catch blocks
* ✅ Ensures consistent error formatting across services
* ✅ Supports fallback and cleanup logic
* ✅ Integrates seamlessly with  and 
* ✅ Improves observability with stack traces and traceId support

## 🧩 Core Methods
* _**tryCatchResultAsync()**_: Wraps a single async operation in a safe try/catch block
* _**tryCatchSagaResultAsync()**_: Adds support for fallback and finally logic in more complex flows

## 🧪 Sample Examples

### 🧪 Example 1: Basic Exception Handling
```typescript
import { ExceptionsWrapper } from '@kishornaik/utils';
import { Result, ResultError, ResultFactory } from '@kishornaik/utils';

async function getUserById(userId: string): Promise<Result<string, ResultError>> {
  return await ExceptionsWrapper.tryCatchResultAsync(async () => {
    if (!userId) {
      return ResultFactory.error(400, 'User ID is required');
    }

    // Simulate DB call
    const user = await fakeDbCall(userId);
    return ResultFactory.success(user.name);
  });
}
```
### 🧪 Example 2: Saga with Fallback and Cleanup
```typescript
import { ExceptionsWrapper } from '@kishornaik/utils';

async function processPayment(): Promise<Result<string, ResultError>> {
  return await ExceptionsWrapper.tryCatchSagaResultAsync({
    onTry: async () => {
      // Primary logic
      return await chargeCard();
    },
    onFallback: async (error) => {
      // Fallback logic
      await notifyFailure(error.message);
      return ResultFactory.error(500, 'Payment failed, fallback triggered');
    },
    onFinally: async () => {
      // Cleanup logic
      await releaseResources();
    },
  });
}
```

## 🧼 Best Practices
* Use `tryCatchResultAsync()` for simple service wrappers
* Use `tryCatchSagaResultAsync()` when you need fallback or cleanup logic
* Always return `Result<T,ResultError>` — never throw
* Combine with `GuardWrapper` for input validation
* Use `ResultFactory.error()` and `ResultFactory.success()` to standardize responses