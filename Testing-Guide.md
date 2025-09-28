This boilerplate uses Supertest for REST API integration testing and follows a feature-scoped test layout. Each test is tied to a specific feature and version, making it easy to trace, debug, and evolve.

## 📦 Test Location
Tests are organized by module and feature version:
```bash
src/modules/<module>/tests/integrations/features/v1/<feature>/index.test.ts
```

## 🧰 Tools Used
* `supertest`: for HTTP assertions and simulating REST API calls
* `expect`: for expressive assertions and test expectations
* `NodeJS Native Test`: for test lifecycle management (`describe`,`test`,`it`,`beforeEach`,`afterEach`, etc.)

## 🧪 Sample Test
```typescript
import request from 'supertest';
import expect from 'expect';
import { beforeEach, describe, it } from 'node:test';
import { App } from '@/app';
import { ValidateEnv } from '@kishornaik/utils';
import { CreateUserRequestDto } from '@/modules/users/apps/features/v1/createUser/contract';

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
		requestDto.firstName = 'john';
		requestDto.lastName = 'doe';
		requestDto.email = 'john@example.com';
		requestDto.password = `@PasswordJohn123`;
		requestDto.phoneNumber = '9161234567';

		const response = await request(app)
			.post('/api/v1/users')
			.send(requestDto)
			.set('Accept', 'application/json');
		if (response.status !== 201) {
			console.error('Response:', JSON.stringify(response.body, null, 2));
			setTimeout(() => {
				process.exit(0);
			}, 5000);
			expect(true).toBe(false);
		}

		setTimeout(() => {
			process.exit(0);
		}, 5000);
		expect(response.status).toBe(201);
	});
});

```

## 🧱 How to Run Tests

### ✅ Run All Tests

```bash
npm run build
npm run test
```
This runs all integration tests across all modules and features.

### 🔍 Run a Specific Test Case
Use this command to run a single test by name:
```bash
node --trace-deprecation \
  --test \
  --test-name-pattern='should_return_201_when_user_created' \
  --require ts-node/register \
  -r tsconfig-paths/register \
  ./src/modules/users/tests/integrations/features/v1/createUser/index.test.ts
```
#### 🧩 Template for Individual Test Execution
```bash
node --trace-deprecation \
  --test \
  --test-name-pattern='<test_name>' \
  --require ts-node/register \
  -r tsconfig-paths/register \
  ./src/modules/<module>/tests/integrations/features/<version>/<feature>/index.test.ts
```
Replace:
* `<test_name>` with the name of your test case
* `<module>`,`<version>`,`<feature>` with the appropriate folder names

## 🧼 Best Practices
* Keep each test scoped to its feature and version
* Use descriptive test names like `should_return_201_when_user_created`
* Avoid mixing multiple assertions in one test — keep them focused
* Use `beforeEach()`  for setup logic if needed
* Always run `npm run build` before executing tests

📌 Note: Use `Sinon.js` when you need to mock service behavior, intercept method calls, or verify interactions without relying on actual implementations. This is especially useful for unit testing services and isolating dependencies.