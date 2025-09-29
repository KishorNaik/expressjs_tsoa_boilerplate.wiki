`GuardWrapper` is a lightweight utility designed to validate that required values are not null or undefined. It helps enforce input integrity before executing business logic, especially in service and endpoint layers.

## 🧠 Why Use GuardWrapper?
* ✅ Prevents null/undefined errors early
* ✅ Improves code readability and flow control
* ✅ Works seamlessly with `ResultFactory` for structured error handling
* ✅ Encourages defensive programming without cluttering logic

## 🧩 Core Methods
* _**.check(value,keyHint)**_: Validates that a required value is not null/undefined
* _**.optional(value,keyHint)**_: Validates that an optional value is either valid or missing
* _**.validate()**_: Returns a `Result<VoidResult,ResultError>` indicating success or failure

## 🧪 Sample Example:
```typescript
import { GuardWrapper } from '@kishornaik/utils';
import { ResultFactory } from '@kishornaik/utils';
import { StatusCodes } from 'http-status-codes';

interface UpdateUserProfileParams {
  userId: string;
  profile?: {
    bio?: string;
    avatarUrl?: string;
  };
}

function updateUserProfile(params: UpdateUserProfileParams) {
  const guardResult = new GuardWrapper()
    .check(params, 'params')
    .check(params.userId, 'userId')
    .optional(params.profile?.bio, 'profile.bio')
    .optional(params.profile?.avatarUrl, 'profile.avatarUrl')
    .validate();

  if (guardResult.isErr()) {
    return ResultFactory.error(StatusCodes.BAD_REQUEST, guardResult.error.message);
  }

  // Proceed with update logic...
  return ResultFactory.success('Profile updated');
}
```

## 🧼 Best Practices
* Use `check()` for all required fields
* Use `optional()` for fields that may be omitted
* Always call `validate()` before proceeding with logic
* Combine with `ResultFactory` to return structured errors