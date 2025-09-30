The In-Memory Event Dispatcher is a lightweight, decoupled messaging system designed for in-process communication. It’s built on top of Node.js’s native `EventEmitter`, enabling structured messaging patterns within a single application instance.
This system promotes a modular, maintainable architecture where producers and consumers interact without direct dependencies — making it easier to evolve features independently and improve testability.

## 🧭 Event-Driven Architecture
Event-Driven Architecture (EDA) is a design paradigm where components communicate by emitting and responding to events. Instead of invoking methods directly, producers emit events and consumers react to them asynchronously.
Benefits include:
* 🔄 Loose coupling between components
* 🚀 Improved scalability and responsiveness
* 🧪 Easier testing and mocking
* 🔧 Natural fit for workflows, pipelines, and reactive systems
The In-Memory Event Dispatcher brings these benefits to a single-node environment — ideal for microservices, workers, and modular monoliths.

## 🧱 Module-to-Module Communication

This dispatcher is especially useful when you want to communicate between modules without direct function calls — enabling decoupled interaction in a clean, maintainable way.
If you're working within a modular monolithic architecture, this is perfectly suited — since all modules run within the same API process. You can use this dispatcher to trigger workflows, emit events, or respond to internal signals without tight coupling.

However, if you're planning to scale into a microservice architecture, we recommend using proper message queue platforms like BullMQ, RabbitMQ, or Kafka for cross-service communication.

## 🔁 Supported Messaging Patterns

###  📣 Sender and Receiver (Pub/Sub)
Implements one-way, fire-and-forget messaging.
* **_Producer_**: Sends messages to a topic using `SendReceiverProducerEventDispatcher`
* _**Consumer**_: Subscribes to topics using `SendReceiverConsumerEventDispatcher`

Use cases:
* Logging
* Notifications
* Telemetry
* Event-driven workflows

### 🔄 Request and Reply
implements two-way, command-style communication.
* _**Producer**_: Sends requests and awaits replies via `RequestReplyProducerEventDispatcher`
* _**Consumer**_: Listens for requests, processes them, and replies using `RequestReplyConsumerEventDispatcher`
Each request is tagged with a `correlationId` to match responses. Producers can configure timeouts to avoid indefinite waits.

Use cases:
* Querying state
* Triggering actions
* Requesting data transformations

## 🧩 Roles in the System
### 🟦 Producer
Initiates communication by sending messages or requests.
`SendReceiverProducerEventDispatcher` — for one-way messages
`RequestReplyProducerEventDispatcher` — for request-response interactions

### 🟩 Consumer
Listens for and processes incoming messages or requests.
`SendReceiverConsumerEventDispatcher` — for fire-and-forget subscriptions
`RequestReplyConsumerEventDispatcher` — for handling requests and sending replies

Use `EventDispatcherRunner` to orchestrate multiple consumers — ensuring all listeners are active and responsive.

***

## 🧪 Sample Example Context
In this example, we’ll demonstrate how to implement in-process communication between two modules — a Producer and a Consumer — using an event-driven architecture.
We’ll explore two messaging patterns:
* 📣 Sender and Receiver (Pub/Sub) — for fire-and-forget messaging
* 🔄 Request and Reply — for two-way, command-style communication

The key idea is to show how these modules can interact without directly calling each other, using structured events instead. This promotes loose coupling, better maintainability, and aligns with the principles of modular monolithic architecture.

### 🚀 SendReceiver Producer Guide
This guide walks through how to build a Producer module using the Sender and Receiver (Pub/Sub) pattern. The goal is to send structured events from one module without directly invoking another, following event-driven architecture principles.

#### Code Structure
```markdown
 /src/modules/producer
  ├── producer.Module.ts
  ├── apps
  │   └── features
  │       └── v1
  │           └── sendReceiver
  │               ├── contract
  │               │   └── index.ts
  │               ├── endpoint
  │               │   └── index.ts
  │               └── service
  │                   └── index.ts
  └── tests
      └── integrations
          └── features
              └── v1
                  └── sendReceiver
                      └── index.test.ts
```

#### 📦 Contract
##### Location:
```bash
/src/modules/producer/apps/features/v1/sendReceiver/contract/index.ts
```
👉https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/producer/apps/features/v1/sendReceiver/contract/index.ts

##### Purpose:
Purpose:
Defines the shape of the request and response payloads for the event.

##### Code:
```typescript
import { IsSafeString } from '@kishornaik/utils';
import { Type } from 'class-transformer';
import { IsEmail, IsMobilePhone, IsNotEmpty, IsString, Length, Matches } from 'class-validator';

export class SenderReceiverRequestDto {
	@IsString()
	@IsNotEmpty()
	@IsSafeString({ message: 'Name must not contain HTML or JavaScript code' })
	@Length(2, 50, { message: 'First name must be between 2 and 50 characters' })
	@Type(() => String)
	public fullName?: string;

	@IsString()
	@IsNotEmpty()
	@IsEmail({}, { message: 'Email must be a valid email address' })
	@IsSafeString({ message: 'Name must not contain HTML or JavaScript code' })
	@Type(() => String)
	public email?: string;
}

export class SenderReceiverResponseDto {
	public message?: string;
}
```

#### ⚙️ Service
##### Location
```bash
/src/modules/producer/apps/features/v1/sendReceiver/service/index.ts
```
👉https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/producer/apps/features/v1/sendReceiver/service/index.ts

##### Purpose:
Handles business logic and dispatches the event using SendReceiverProducerEventDispatcher.

##### Key Concepts:
* `GuardWrapper` ensures required fields are present.
* `ExceptionsWrapper` wraps logic in a safe try/catch.
* `JsonString` ensures payload is serialized before dispatch.
* `EventDispatcher` sends the event with metadata like traceId, correlationId, and timestamp.
* `ResultFactory` for structured success/error handling.

##### Code:
###### Step 1: imports
```typescript
import { eventDispatcher } from '@/shared/utils/helpers/eventDispatcher';
import {
	ExceptionsWrapper,
	GuardWrapper,
	IServiceHandlerVoidAsync,
	JsonString,
	Result,
	ResultError,
	ResultFactory,
	sealed,
	SendReceiverMessageEventDispatcher,
	SendReceiverProducerEventDispatcher,
	Service,
	VOID_RESULT,
	VoidResult,
} from '@kishornaik/utils';
import { SenderReceiverRequestDto } from '../contract';
```
###### Step 2: Set up Producer Event Dispatcher
```typescript
// #region SetUp Event Dispatcher
const eventName = 'sendReceiver-demo';
const sendReceiverProducerEventDispatcher = new SendReceiverProducerEventDispatcher(
	eventDispatcher
);
// #endregion
```
This snippet initializes the Producer Dispatcher for the `SendReceiver` pattern:
* `eventName`: Defines the _**channel or topic**_ for communication. This name must be **shared between producer and consumer** — both must use `sendReceiver-demo` to ensure the event is routed correctly. Here, you can give any name to the event.
* `SendReceiverProducerEventDispatcher`: Wraps the core `eventDispatcher` (based on Node.js ) and provides a structured way to publish events.
* Once an event is published using this dispatcher, any consumer subscribed to the same event name will automatically receive and process it — without direct function calls or tight coupling.

📌 This setup enables module-to-module communication in a decoupled, event-driven style — ideal for modular monoliths or single-process worker orchestration.

###### Step 3: Set up Service
```typescript
// #region Service
export interface ISendReceiverEventDispatcherPublishServiceParameters {
	request: SenderReceiverRequestDto;
	traceId: string;
}

export interface ISendReceiverEventDispatcherPublishService
	extends IServiceHandlerVoidAsync<ISendReceiverEventDispatcherPublishServiceParameters> {}

@sealed
@Service()
export class SendReceiverEventDispatcherPublishService
	implements ISendReceiverEventDispatcherPublishService
{
	public async handleAsync(
		params: ISendReceiverEventDispatcherPublishServiceParameters
	): Promise<Result<VoidResult, ResultError>> {
		return await ExceptionsWrapper.tryCatchResultAsync(async () => {
			// Guard
			const guard = new GuardWrapper()
				.check(params, 'params')
				.check(params.request, 'request')
				.check(params.traceId, 'traceId')
				.validate();

			if (guard.isErr())
				return ResultFactory.error(guard.error.statusCode, guard.error.message);

			const { request, traceId } = params;

			const requestJson: JsonString = JSON.stringify(
				request as SenderReceiverRequestDto
			) as JsonString;

			// Prepare Message Payload
			const messageRequest: SendReceiverMessageEventDispatcher<JsonString> = {
				data: requestJson,
				traceId: traceId,
				correlationId: crypto.randomUUID().toString(),
				timestamp: new Date().toISOString(),
			};

			// Send Message
			await sendReceiverProducerEventDispatcher.sendAsync<JsonString>(
				eventName,
				messageRequest
			);

			// Response
			return ResultFactory.success(VOID_RESULT);
		});
	}
}
// #endregion
```
Let's break down the code here;

📦 Payload Preparation
```typescript
const requestJson: JsonString = JSON.stringify(request) as JsonString;

const messageRequest: SendReceiverMessageEventDispatcher<JsonString> = {
  data: requestJson,
  traceId,
  correlationId: crypto.randomUUID().toString(),
  timestamp: new Date().toISOString(),
};
```
* Converts the request DTO into a safe, serializable format using the `JsonString` type.
* This ensures consistency and safety when transmitting data between modules.
* Constructs the message payload with metadata by using `SendReceiverMessageEventDispatcher` type:
  - `data`: The actual request in JSON format
  - `traceId`: For observability
  - `correlationId`: For tracking the message lifecycle
  - `timespamp`: For audit and debugging

📌 This exact structure will be received by the consumer subscribed to the same event name.

📣 Event Dispatch
```typescript
await sendReceiverProducerEventDispatcher.sendAsync<JsonString>(
  eventName,
  messageRequest
);
```
* Publishes the event to the in-memory dispatcher.
* Any consumer listening to `sendReceiver-demo` will receive this message.

#### 🌐 Endpoint 
##### Location
```bash
/src/modules/producer/apps/features/v1/sendReceiver/endpoint/index.ts
```
👉https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/producer/apps/features/v1/sendReceiver/endpoint/index.ts

##### Purpose:
Exposes a REST API endpoint `(POST /api/v1/send-receiver)` that accepts a validated request and triggers the event dispatch.

##### Key Concepts:
* Uses `tsoa` decorators for routing and Swagger integration.
* Applies `ValidationMiddleware` to enforce DTO rules.
* Injects service via `Container.get()` for testability and modularity.

##### Code Summary:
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
} from 'tsoa';
import express from 'express';
import {
	Container,
	DataResponse,
	DataResponseFactory,
	GuardWrapper,
	StatusCodes,
} from '@kishornaik/utils';
import { ValidationMiddleware } from '@/middlewares/security/validations';
import { Endpoint } from '@/shared/utils/helpers/tsoa';
import { SenderReceiverRequestDto, SenderReceiverResponseDto } from '../contract';
import { getTraceId } from '@/shared/utils/helpers/loggers';
import { SendReceiverEventDispatcherPublishService } from '../service';

@Route('api/v1/send-receiver')
@Tags('Demo')
export class ProducerSendReceiverEndpoint extends Endpoint {
	private readonly _sendReceiverEventDispatcherPublishService: SendReceiverEventDispatcherPublishService;

	public constructor() {
		super();
		this._sendReceiverEventDispatcherPublishService = Container.get(
			SendReceiverEventDispatcherPublishService
		);
	}

	@Post()
	@Produces('application/json')
	@SuccessResponse(StatusCodes.OK, 'Ok') // Custom success response
	@Middlewares([
		ValidationMiddleware({
			body: SenderReceiverRequestDto,
		}),
	])
	public async postAsync(
		@Request() req: express.Request,
		@Body() body: SenderReceiverRequestDto
	): Promise<DataResponse<SenderReceiverResponseDto>> {
		// Get traceId
		const traceId = getTraceId();

		// Guard
		const guard = new GuardWrapper().check(body, 'body').check(req, 'request').validate();

		if (guard.isErr()) {
			this.setStatus(guard.error.statusCode);
			return DataResponseFactory.error(
				StatusCodes.BAD_REQUEST,
				guard.error.message,
				undefined,
				traceId,
				undefined
			);
		}

		// Publish Event
		const publishResult = await this._sendReceiverEventDispatcherPublishService.handleAsync({
			request: body,
			traceId: traceId,
		});
		if (publishResult.isErr()) {
			this.setStatus(publishResult.error.statusCode);
			return DataResponseFactory.error(
				publishResult.error.statusCode,
				publishResult.error.message,
				undefined,
				traceId,
				undefined
			);
		}

		// Response
		const response: SenderReceiverResponseDto = new SenderReceiverResponseDto();
		response.message = 'Successfully sent';

		return DataResponseFactory.success(
			StatusCodes.OK,
			response,
			`sent`,
			undefined,
			traceId,
			undefined
		);
	}
}

```

#### ✅ Summary
* This producer module demonstrates how to:
* Define clean DTO contracts
* Validate and guard inputs
* Dispatch events using SendReceiverProducerEventDispatcher
* Expose a REST endpoint with tsoa


### 🚀 SendReceiver Consumer Guide
This guide walks through how to build a Consumer module using the Sender and Receiver (Pub/Sub) pattern. The goal is to receive structured events from a producer module — without any direct function calls — using an event-driven architecture.

#### Code Structure
```markdown
/src/modules/consumers
  ├── consumer.Module.ts
  └── apps
      └── features
          └── v1
              └── sendReceiver
                  ├── contract
                  │   └── index.ts
                  ├── event
                  │   └── index.ts
                  └── index.ts
```

#### 📦 Contract

##### Location:
```bash
/src/modules/consumers/apps/features/v1/sendReceiver/contract/index.ts
```
👉
https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/consumers/apps/features/v1/sendReceiver/contract/index.ts

##### Purpose:
Defines the shape of the incoming message payload. This must match the schema sent by the producer.

##### Code:
```typescript
export class SenderReceiverRequestDto {
  public fullName: string;
  public email: string;
}
```
Mirrors the producer’s DTO for seamless deserialization. 

#### 📡 Event Subscription

##### Location:
```bash
/src/modules/consumers/apps/features/v1/sendReceiver/event/index.ts
```
👉https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/consumers/apps/features/v1/sendReceiver/event/index.ts

##### Code:
```typescript
import { eventDispatcher } from '@/shared/utils/helpers/eventDispatcher';
import {
	JsonString,
	SendReceiverConsumerEventDispatcher,
	WorkerEventDispatcher,
} from '@kishornaik/utils';
import { SenderReceiverRequestDto } from '../contract';
import { logger } from '@/shared/utils/helpers/loggers';

// #region Setup SendReceiver Consumer Event Dispatcher
const eventName = 'sendReceiver-demo';
const sendReceiverConsumerEventDispatcher = new SendReceiverConsumerEventDispatcher(
	eventDispatcher
);
// #endregion

// #region Subscriber Event
export const sendReceiverConsumerEventSubscriberListener: WorkerEventDispatcher = async () => {
	logger.info(`======= ✅ Subscribed to event: ${eventName} =======`);

	// Subscribe
	await sendReceiverConsumerEventDispatcher.subscribe<JsonString>(eventName, async (message) => {
		// Get Payload
		const { correlationId, data, traceId, timestamp } = message;
		logger.info(`======= ✅ Event: ${eventName} =======`);
		logger.info(`======= ✅ CorrelationId: ${correlationId} =======`);
		logger.info(`======= ✅ TraceId: ${traceId} =======`);
		logger.info(`======= ✅ Timestamp: ${timestamp} =======`);

		// Get Data
		const request: SenderReceiverRequestDto = JSON.parse(
			data as JsonString
		) as SenderReceiverRequestDto;

		// Process
		// ...

		// Log Data
		logger.info(`======= ✅ Request: ${JSON.stringify(request)} =======`);
	});
};
// #endregion
```
Let's break down the code.

🛠️ Setup: SendReceiver Consumer Event Dispatcher
```typescript
const eventName = 'sendReceiver-demo';
const sendReceiverConsumerEventDispatcher = new SendReceiverConsumerEventDispatcher(eventDispatcher);
```
This snippet initializes the Consumer Dispatcher for the `SendReceiver` pattern:
* `eventName`: Defines the event channel to listen on. 🔁 This must exactly match the event name used by the producer (`sendReceiver-demo`) — otherwise, the consumer won’t receive the dispatched messages.
* `SendReceiverConsumerEventDispatcher`: Wraps the core `eventDispatcher` (built on Node.js’s ) and provides a structured, type-safe way to subscribe to events.

📌 This setup ensures that your consumer module is ready to listen for incoming messages in a decoupled, event-driven fashion — without any direct dependency on the producer module.

📡 Subscriber Event: sendReceiverConsumerEventSubscriberListener
```typescript
// #region Subscriber Event
export const sendReceiverConsumerEventSubscriberListener: WorkerEventDispatcher = async () => {
	logger.info(`======= ✅ Subscribed to event: ${eventName} =======`);

	// Subscribe
	await sendReceiverConsumerEventDispatcher.subscribe<JsonString>(eventName, async (message) => {
		// Get Payload
		const { correlationId, data, traceId, timestamp } = message;
		logger.info(`======= ✅ Event: ${eventName} =======`);
		logger.info(`======= ✅ CorrelationId: ${correlationId} =======`);
		logger.info(`======= ✅ TraceId: ${traceId} =======`);
		logger.info(`======= ✅ Timestamp: ${timestamp} =======`);

		// Get Data
		const request: SenderReceiverRequestDto = JSON.parse(
			data as JsonString
		) as SenderReceiverRequestDto;

		// Process
		// ...

		// Log Data
		logger.info(`======= ✅ Request: ${JSON.stringify(request)} =======`);
	});
};
```
This function sets up the event listener for the `SendReceiver` pattern:
* `sendReceiverConsumerEventSubscriberListener` is defined using the `WorkerEventDispatcher` function type.
  🔁 This allows it to be registered modularly in `consumer.Module.ts`, so it can be spun up automatically when the API process starts.
* `sendReceiverConsumerEventDispatcher.subscribe` listens for events on the specified eventName.
  📨 When the producer publishes a message to this event, the consumer receives it here.
* The message payload includes:
  * _**correlationId**_: For tracking the message lifecycle
  * _**traceId**_: For observability across systems
  * _**timestamp**_: For audit and debugging
  * _**data**_: The actual request payload in JSON format
* The data is parsed into a `SenderReceiverRequestDto` object, which mirrors the producer’s schema.
✅ Once parsed, you can apply any domain-specific business logic — such as saving to a database, triggering workflows, or logging.

📌 This setup ensures that your consumer module is reactive, decoupled, and ready to process events as they arrive — without any direct dependency on the producer.

#### 🧩 Feature Index Export
##### Location:
```bash
/src/modules/consumers/apps/features/v1/sendReceiver/index.ts
```
👉https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/consumers/apps/features/v1/sendReceiver/index.ts#L1

##### Purpose:
Exports the event subscription logic for module-level registration.
```typescript
export * from './event';
```

#### 🧱 Module Registration

##### Location:
```bash
/src/modules/consumers/consumer.Module.ts
```
👉
https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/consumers/consumer.Module.ts

##### Purpose:
Registers the consumer’s event listener for centralized orchestration.

##### Code:
```typescript
import { WorkerEventDispatcher } from '@kishornaik/utils';
import { sendReceiverConsumerEventSubscriberListener } from './apps/features/v1/sendReceiver';

const consumerEventDispatcherModules: WorkerEventDispatcher[] = [
	sendReceiverConsumerEventSubscriberListener,
];
export { consumerEventDispatcherModules };
```
Allows multiple consumer features to be registered independently.

#### 🧵 Worker Bootstrap

##### Location
```bash
/src/modules/eventDispatcher.Worker.Module.ts
```
👉https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/eventDispatcher.Worker.Module.ts

##### Purpose:
Bootstraps all registered consumer modules when the API process starts.

##### Code:
```typescript
import { WorkerEventDispatcher } from '@kishornaik/utils';
import { consumerEventDispatcherModules } from './consumers/consumer.Module';

// Workers
const eventDispatcherWorkerModules: WorkerEventDispatcher[] = [...consumerEventDispatcherModules];

export { eventDispatcherWorkerModules };

```
Ensures all consumer listeners are active and ready to receive messages.


#### ✅ Summary
* This consumer module demonstrates how to:
* Define matching DTOs for incoming events
* Subscribe to events using SendReceiverConsumerEventDispatcher
* Parse and process messages with full metadata
* Register listeners modularly for scalable orchestration
* Bootstrap all consumers at API startup

📌 This completes the full SendReceiver flow from producer to consumer — enabling decoupled, event-driven communication within a single API process.

### 🧪 SendReceiver Testing Guide
This guide demonstrates how to test the SendReceiver event flow — from publishing an event via the producer API to receiving and processing it in the consumer module.

#### 🧬 Test Setup

##### Location:
```bash
/src/modules/producer/tests/integrations/features/v1/sendReceiver/index.test.ts
```
👉
https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/producer/tests/integrations/features/v1/sendReceiver/index.test.ts

##### Purpose:
Verifies that the producer endpoint correctly dispatches an event and that the consumer subscriber is active and ready to process it.

##### Code:
```typescript
import request from 'supertest';
import expect from 'expect';
import { beforeEach, describe, it } from 'node:test';
import { App } from '@/app';
import { ValidateEnv } from '@kishornaik/utils';
import { SenderReceiverRequestDto } from '@/modules/producer/apps/features/v1/sendReceiver/contract';
import { runEventDispatcherWorker } from '@/workers/eventDispatcher';

process.env.NODE_ENV = 'development';
ValidateEnv();

const appInstance = new App();
appInstance.initializeProcessExceptionHandling();
appInstance.initializeMiddlewares((app) => {});
appInstance.initializeRestApiRoutes();
appInstance.initializeErrorHandling();
const app = appInstance.getServer();

describe(`create_user_endpoint_integration_test`, () => {
	beforeEach(async () => {
		// Run Event Dispatcher Worker
		await runEventDispatcherWorker();
	});

	/*
  Command:
  node --trace-deprecation --test --test-name-pattern='should_return_200_when_api_is_called' --require ts-node/register -r tsconfig-paths/register ./src/modules/producer/tests/integrations/features/v1/sendReceiver/index.test.ts
  */
	it(`should_return_200_when_api_is_called`, async () => {
		// Request Dto
		const requestDto = new SenderReceiverRequestDto();
		requestDto.fullName = 'kishor naik';
		requestDto.email = 'kn@example.com';

		const response = await request(app)
			.post('/api/v1/send-receiver')
			.send(requestDto)
			.set('Accept', 'application/json');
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
Let's break down the code here:

🔧 Environment Initialization
```typescript
process.env.NODE_ENV = 'development';
ValidateEnv();
```
* Ensures the test runs in a controlled environment.
* Validates required environment variables before bootstrapping the app.

🚀 App Bootstrapping
```typescript
const appInstance = new App();
appInstance.initializeProcessExceptionHandling();
appInstance.initializeMiddlewares((app) => {});
appInstance.initializeRestApiRoutes();
appInstance.initializeErrorHandling();
const app = appInstance.getServer();
```

* Initializes the full Express app lifecycle.
* Ensures middleware, routes, and error handling are wired up for realistic testing.

🔁 Worker Activation
```typescript
beforeEach(async () => {
  await runEventDispatcherWorker();
});
```

* Runs the `runEventDispatcherWorker()` before each test.
* This spins up all registered consumer event listeners — including `sendReceiverConsumerEventSubscriberListener`.

📌 Without this step, the consumer won’t be listening when the producer dispatches the event.


📤 Producer API Call
```typescript
const requestDto = new SenderReceiverRequestDto();
requestDto.fullName = 'kishor naik';
requestDto.email = 'kn@example.com';

const response = await request(app)
  .post('/api/v1/send-receiver')
  .send(requestDto)
  .set('Accept', 'application/json');
```

* Constructs a valid request DTO matching the producer contract.
* Sends a POST request to /api/v1/send-receiver, which triggers the producer service to dispatch the event.

✅ Assertion and Logging
```typescript
if (response.status !== 200) {
  console.error('Response:', JSON.stringify(response.body, null, 2));
  setTimeout(() => { process.exit(0); }, 5000);
  expect(true).toBe(false);
}

setTimeout(() => { process.exit(0); }, 5000);
expect(response.status).toBe(200);
```

* Asserts that the response status is 200 OK.
* Logs the response if the test fails, and exits after a delay to allow async event processing.

📌 Once the producer publishes the event, the consumer subscriber (already activated by the worker) will automatically receive and process the message.


##### ✅ Summary
This test validates the end-to-end SendReceiver flow:
* Producer publishes an event via REST API
* Consumer receives and processes the event via in-memory dispatcher
* The system behaves as expected in a modular, decoupled architecture

***

### 🚀 RequestReply Producer Guide
This guide walks through how to build a `Producer module` using the `Request and Reply pattern`. The goal is to send a message from one module and receive a structured response — without directly invoking the consumer — using an event-driven architecture.

#### Code Structure
```markdown
  /src/modules/producer
  ├── producer.Module.ts
  ├── apps
  │   └── features
  │       └── v1
  │           ├── requestReply
  │           │   ├── contract
  │           │   │   └── index.ts
  │           │   ├── endpoint
  │           │   │   └── index.ts
  │           │   └── service
  │           │       └── index.ts
  └── tests
      └── integrations
          └── features
              └── v1
                  ├── requestReply
                  │   └── index.test.ts
```

#### 📦 Contract

##### Location:
```bash
Located at:
/src/modules/producer/apps/features/v1/requestReply/contract/index.ts
```
👉
https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/producer/apps/features/v1/requestReply/contract/index.ts

##### Purpose:
Defines the shape of the request and response payloads for the event

##### Code:
```typescript
import { IsSafeString } from '@kishornaik/utils';
import { Type } from 'class-transformer';
import { IsEmail, IsMobilePhone, IsNotEmpty, IsString, Length, Matches } from 'class-validator';
export class RequestReplyRequestDto {
	@IsString()
	@IsNotEmpty()
	@IsSafeString({ message: 'Name must not contain HTML or JavaScript code' })
	@Length(2, 50, { message: 'First name must be between 2 and 50 characters' })
	@Type(() => String)
	public fullName?: string;

	@IsString()
	@IsNotEmpty()
	@IsEmail({}, { message: 'Email must be a valid email address' })
	@IsSafeString({ message: 'Name must not contain HTML or JavaScript code' })
	@Type(() => String)
	public email?: string;
}

export class RequestReplyResponseDto {
	public message?: string;
}

``` 

#### ⚙️ Service Layer

##### Location:
```bash
/src/modules/producer/apps/features/v1/requestReply/service/index.ts
```
👉
https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/producer/apps/features/v1/requestReply/service/index.ts

##### Purpose:
Handles business logic and dispatches the event using RequestReplyProducerEventDispatcher, then waits for a reply.

##### Key Concepts:
* _**GuardWrapper **_ensures required fields are present.
* _**JsonString **_ensures payload is serialized before dispatch.
* _**RequestReplyMessageEventDispatcher **_wraps the request with metadata.
* _**ReplyMessageEventDispatcher **_contains the response from the consumer.

##### Code:
```typescript
import { eventDispatcher } from '@/shared/utils/helpers/eventDispatcher';
import {
	ExceptionsWrapper,
	GuardWrapper,
	IServiceHandlerAsync,
	JsonString,
	ReplyMessageEventDispatcher,
	RequestReplyMessageEventDispatcher,
	RequestReplyProducerEventDispatcher,
	Result,
	ResultError,
	ResultFactory,
	sealed,
	Service,
} from '@kishornaik/utils';
import { RequestReplyRequestDto } from '../contract';

// #region Setup Request Reply Producer Event Dispatcher
const eventName = 'requestReply-demo';
const requestReplyProducerEventDispatcher = new RequestReplyProducerEventDispatcher(
	eventDispatcher
);
// #endregion

// #region service

export interface IRequestReplyEventDispatcherPublishServiceParameters {
	request: RequestReplyRequestDto;
	traceId: string;
}

export interface IRequestReplyEventDispatcherPublishServiceResult {
	message: string;
}

export interface IRequestReplyEventDispatcherPublishService
	extends IServiceHandlerAsync<
		IRequestReplyEventDispatcherPublishServiceParameters,
		IRequestReplyEventDispatcherPublishServiceResult
	> {}

@sealed
@Service()
export class RequestReplyEventDispatcherPublishService
	implements IRequestReplyEventDispatcherPublishService
{
	public async handleAsync(
		params: IRequestReplyEventDispatcherPublishServiceParameters
	): Promise<Result<IRequestReplyEventDispatcherPublishServiceResult, ResultError>> {
		return await ExceptionsWrapper.tryCatchResultAsync(async () => {
			// Guard
			const guard = new GuardWrapper()
				.check(params, 'params')
				.check(params.request, 'request')
				.check(params.traceId, 'traceId')
				.validate();

			if (guard.isErr())
				return ResultFactory.error(guard.error.statusCode, guard.error.message);

			const { request, traceId } = params;

			const requestJson: JsonString = JSON.stringify(
				request as RequestReplyRequestDto
			) as JsonString;

			// Prepare Message Payload
			const messageRequest: RequestReplyMessageEventDispatcher<JsonString> = {
				data: requestJson,
				traceId: traceId,
				correlationId: crypto.randomUUID().toString(),
				timestamp: new Date().toISOString(),
			};

			// send message
			const reply: ReplyMessageEventDispatcher<JsonString> =
				await requestReplyProducerEventDispatcher.sendAsync<JsonString, JsonString>(
					eventName,
					messageRequest
				);
			if (!reply.success) return ResultFactory.error(reply.statusCode, reply.error);

			const response: IRequestReplyEventDispatcherPublishServiceResult = JSON.parse(
				reply.data as JsonString
			) as IRequestReplyEventDispatcherPublishServiceResult;
			return ResultFactory.success(response);
		});
	}
}
// #endregion
```
Let's break the code.

🛠️ Setup: RequestReply Producer Event Dispatcher
```typescript
const eventName = 'requestReply-demo';
const requestReplyProducerEventDispatcher = new RequestReplyProducerEventDispatcher(eventDispatcher);
```
This snippet initializes the Producer Dispatcher for the Request and Reply messaging pattern:
* `eventName`: Defines the event channel used for communication.🔁 Both the producer and consumer must use the same event name (`requestReply-demo`) to ensure the message is routed correctly.🏷️ You can name this channel anything meaningful to your domain — just keep it consistent across modules.
* `RequestReplyProducerEventDispatcher`: Wraps the core eventDispatcher (based on Node.js’s EventEmitter) and provides a structured way to send a message and wait for a reply. It abstracts away the complexity of correlating requests and responses.
* Once the producer publishes an event using this dispatcher:
  * The designated consumer who subscribed to the same event name will receive the message.
  * The consumer will process the request and send a reply back to the producer.
  * All of this happens without direct function calls, enabling loose coupling and modular architecture.

📌 This setup is ideal for scenarios where the producer expects a response from the consumers - such as validation, enrichment, or confirmation — while still maintaining decoupled module boundaries.

📦 Payload Preparation
```typescript
const { request, traceId } = params;

const requestJson: JsonString = JSON.stringify(
				request as RequestReplyRequestDto
			) as JsonString;

// Prepare Message Payload
const messageRequest: RequestReplyMessageEventDispatcher<JsonString> = {
   data: requestJson,
   traceId: traceId,
   correlationId: crypto.randomUUID().toString(),
   timestamp: new Date().toISOString(),
};
``` 
* Converts the request DTO into a safe, serializable format using the `JsonString` type.
* This ensures consistency and safety when transmitting data between modules.
* Constructs the message payload with metadata by using `RequestReplyMessageEventDispatcher` type:
  * data: The actual request in JSON format
  * traceId: For observability
  * correlationId: For tracking the message lifecycle
  * timespamp: For audit and debugging

📌 This exact structure will be received by the consumer subscribed to the same event name.

📤 Event Dispatch & 📥 Reply Handling
```typescript
const reply: ReplyMessageEventDispatcher<JsonString> =
  await requestReplyProducerEventDispatcher.sendAsync<JsonString, JsonString>(
    eventName,
    messageRequest
  );

if (!reply.success) return ResultFactory.error(reply.statusCode, reply.error);

const response: IRequestReplyEventDispatcherPublishServiceResult = JSON.parse(
  reply.data as JsonString
) as IRequestReplyEventDispatcherPublishServiceResult;
```
🔁 What’s Happening Here:
* Send & Await Reply
  * sendAsync<JsonString, JsonString>(eventName, messageRequest):
    * Publishes the event to the in-memory dispatcher.
    * Waits for a reply from the consumer subscribed to the same `eventName`.
    * Returns a `ReplyMessageEventDispatcher<JsonString>` object containing: 
      * success: Whether the reply was received successfully.
      * data: The actual reply payload from the consumer.
      * statusCode and error: In case of failure.
* Error Handling
  * If `reply.success` is false, the service returns a structured error using `ResultFactory.error`.
* Parse Reply
  * The `reply.data` is a JSON string sent by the consumer.
  * It’s parsed into a strongly typed object: `IRequestReplyEventDispatcherPublishServiceResult`.
  * This parsed response can now be used for further business logic or returned to the client.

📌 This pattern enables two-way communication between producer and consumer — without tight coupling. The producer sends a request and waits for a reply. The use of `JsonString` ensures safe serialization and deserialization across module boundaries. This is the heart of the RequestReply pattern — enabling modular, asynchronous, and traceable interactions across your system.

#### 🌐 Endpoint
```
/src/modules/producer/apps/features/v1/requestReply/endpoint/index.ts
```
👉
https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/producer/apps/features/v1/requestReply/endpoint/index.ts

##### Purpose:
Exposes a REST API endpoint (POST /api/v1/request-reply) that accepts a validated request, dispatches the event, and returns the consumer’s reply.

##### Key Concepts:
* Uses `tsoa` decorators for routing and Swagger integration.
* Applies `ValidationMiddleware` to enforce DTO rules.
* Injects service via `Container.get()` for modularity and testability.

##### Code:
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
} from 'tsoa';
import express from 'express';
import {
	Container,
	DataResponse,
	DataResponseFactory,
	GuardWrapper,
	StatusCodes,
} from '@kishornaik/utils';
import { ValidationMiddleware } from '@/middlewares/security/validations';
import { Endpoint } from '@/shared/utils/helpers/tsoa';
import { RequestReplyRequestDto, RequestReplyResponseDto } from '../contract';
import { getTraceId, logger } from '@/shared/utils/helpers/loggers';
import { RequestReplyEventDispatcherPublishService } from '../service';

@Route('api/v1/request-reply')
@Tags('Demo')
export class ProducerRequestReplyEndpoint extends Endpoint {
	private readonly _requestReplyEventDispatcherPublishService: RequestReplyEventDispatcherPublishService;
	public constructor() {
		super();
		this._requestReplyEventDispatcherPublishService = Container.get(
			RequestReplyEventDispatcherPublishService
		);
	}

	@Post()
	@Produces('application/json')
	@SuccessResponse(StatusCodes.OK, 'Ok') // Custom success response
	@Middlewares([
		ValidationMiddleware({
			body: RequestReplyRequestDto,
		}),
	])
	public async postAsync(
		@Request() req: express.Request,
		@Body() body: RequestReplyRequestDto
	): Promise<DataResponse<RequestReplyResponseDto>> {
		// Get TraceId
		const traceId = getTraceId();

		// Guard
		const guard = new GuardWrapper().check(req, 'request').check(body, 'body').validate();

		if (guard.isErr()) {
			this.setStatus(guard.error.statusCode);
			return DataResponseFactory.error(
				StatusCodes.BAD_REQUEST,
				guard.error.message,
				undefined,
				traceId,
				undefined
			);
		}
		// Publish Event
		const publishResult = await this._requestReplyEventDispatcherPublishService.handleAsync({
			request: body,
			traceId: traceId,
		});

		if (publishResult.isErr()) {
			this.setStatus(publishResult.error.statusCode);
			return DataResponseFactory.error(
				publishResult.error.statusCode,
				publishResult.error.message,
				undefined,
				traceId,
				undefined
			);
		}

		// Log Reply Response
		logger.info(`======= ✅ Reply: ${JSON.stringify(publishResult.value)} =======`);

		// Get Data
		const response: RequestReplyResponseDto = new RequestReplyResponseDto();
		response.message = `Message Received Successfully!`;

		return DataResponseFactory.success(
			StatusCodes.OK,
			response,
			`Message Received Successfully!`,
			undefined,
			traceId,
			undefined
		);
	}
}

```

##### ✅ Summary
This producer module demonstrates how to:
* Define clean DTO contracts
* Validate and guard inputs
* Dispatch events using RequestReplyProducerEventDispatcher
* Wait for and parse replies from the consumer
* Expose a REST endpoint with tsoa
* Return structured responses to the client

### 🚀 RequestReply Consumer Guide
This guide walks through how to build a Consumer module using the Request and Reply pattern. The goal is to receive a structured request from a producer, process it, and send back a structured reply — all through an in-memory event dispatcher.

#### Code Structure
```markdown
/src/modules/consumers
  ├── consumer.Module.ts
  └── apps
      └── features
          └── v1
              ├── requestReply
              │   ├── contract
              │   │   └── index.ts
              │   ├── event
              │   │   └── index.ts
              │   └── index.ts
```

#### 📦 Contract

##### Location:
```bash
/src/modules/consumers/apps/features/v1/requestReply/contract/index.ts
```
👉https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/consumers/apps/features/v1/requestReply/contract/index.ts

##### Purpose:
Defines the shape of the incoming request and the outgoing reply payload.


##### Code:
```typescript
export class RequestReplyRequestDto {
	public fullName: string;
	public email: string;
}

export class RequestReplyResponseDto {
	public message: string;
}

```
* Mirrors the producer’s DTO for seamless deserialization.
* The response DTO is used to construct the reply payload.


#### 📡 Event Subscription

##### Location:
```bash
/src/modules/consumers/apps/features/v1/requestReply/event/index.ts
```
👉https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/consumers/apps/features/v1/requestReply/event/index.ts

##### Purpose:
Subscribes to the requestReply-demo event, processes incoming messages, and replies back to the producer.
#####

##### Key Concepts:
* Uses `RequestReplyConsumerEventDispatcher` to listen and respond to events.
* Parses incoming JSON payload into `RequestReplyRequestDto`.
* Constructs a reply using `ReplyMessageEventDispatcher`.

##### Code:
```typescript
import { eventDispatcher } from '@/shared/utils/helpers/eventDispatcher';
import {
	JsonString,
	ReplyMessageEventDispatcher,
	RequestReplyConsumerEventDispatcher,
	StatusCodes,
	WorkerEventDispatcher,
} from '@kishornaik/utils';
import { logger } from '@/shared/utils/helpers/loggers';
import { RequestReplyRequestDto } from '../contract';

// #region Setup Request Reply Consumer Event Dispatcher
const eventName = 'requestReply-demo';
const requestReplyConsumerEventDispatcher = new RequestReplyConsumerEventDispatcher(
	eventDispatcher
);
// #endregion

// #region Subscriber Event
export const requestReplyConsumerEventSubscriberListener: WorkerEventDispatcher = async () => {
	logger.info(`======= ✅ Subscribed to event: ${eventName} =======`);

	// Subscribe
	await requestReplyConsumerEventDispatcher.startConsumingAsync<JsonString, JsonString>(
		eventName,
		async (message) => {
			// Get Payload
			const { correlationId, data, traceId, timestamp } = message;
			logger.info(`======= ✅ Event: ${eventName} =======`);
			logger.info(`======= ✅ CorrelationId: ${correlationId} =======`);
			logger.info(`======= ✅ TraceId: ${traceId} =======`);
			logger.info(`======= ✅ Timestamp: ${timestamp} =======`);

			// Get Data
			const request: RequestReplyRequestDto = JSON.parse(
				data as JsonString
			) as RequestReplyRequestDto;
			// Log Data
			logger.info(`======= ✅ Request: ${JSON.stringify(request)} =======`);

			// Process
			// ...

			// Reply
			const messageReply: ReplyMessageEventDispatcher<JsonString> = {
				data: JSON.stringify({
					message: `Hello World from ${request.fullName}`,
				}) as JsonString,
				traceId: traceId,
				correlationId: correlationId,
				timestamp: new Date().toISOString(),
				success: true,
				message: `Reply from Consumer`,
				statusCode: StatusCodes.OK,
			};

			return messageReply;
		}
	);
};
// #endregion

```
Let's break down the code.
🛠️ Setup: RequestReply Consumer Event Dispatcher
```typescript
const eventName = 'requestReply-demo';
const requestReplyConsumerEventDispatcher = new RequestReplyConsumerEventDispatcher(eventDispatcher);
```
This snippet initializes the Consumer Dispatcher for the RequestReply pattern:
* `eventName`: Defines the event channel the consumer will listen on.🔁 This must exactly match the event name used by the producer ('requestReply-demo'). If the names differ, the consumer won’t receive the dispatched messages.
* `RequestReplyConsumerEventDispatcher`: Wraps the core `eventDispatcher` (based on Node.js’s `EventEmitter`) and provides a structured, type-safe interface to:
  * Subscribe to incoming requests
  * Process the payload
  * Send back a reply to the producer

📌 This setup ensures that your consumer module is:
* Decoupled from the producer
* Reactive to incoming events
* Capable of replying with structured data — without any direct function calls or shared service dependencies

📡 Subscriber Event:
```typescript
export const requestReplyConsumerEventSubscriberListener: WorkerEventDispatcher = async () => {
  logger.info(`======= ✅ Subscribed to event: ${eventName} =======`);

  await requestReplyConsumerEventDispatcher.startConsumingAsync<JsonString, JsonString>(
    eventName,
    async (message) => {
      const { correlationId, data, traceId, timestamp } = message;

      const request: RequestReplyRequestDto = JSON.parse(data as JsonString);

      const messageReply: ReplyMessageEventDispatcher<JsonString> = {
        data: JSON.stringify({ message: `Hello World from ${request.fullName}` }) as JsonString,
        traceId,
        correlationId,
        timestamp: new Date().toISOString(),
        success: true,
        message: `Reply from Consumer`,
        statusCode: StatusCodes.OK,
      };

      return messageReply;
    }
  );
};
```
🔁 What This Function Does
1. Modular Listener Registration
* `requestReplyConsumerEventSubscriberListener` is typed as` WorkerEventDispatcher`.
* This allows it to be registered in `consumer.Module.ts` and automatically spun up when the API starts — no manual wiring needed.

2. Event Subscription
* `startConsumingAsync<JsonString, JsonString>` subscribes to the `requestReply-demo` event.
* When the producer dispatches a message to this event, this function is triggered.

3. Message Payload Breakdown
* `correlationId`: Tracks the lifecycle of the message across modules.
* `traceId`: Enables observability and tracing in logs.
* `timestamp`: Captures when the message was dispatched.
* `data`: Contains the actual request payload in serialized JSON format.

4. Deserialization
* The data is parsed into a `RequestReplyRequestDto`, which mirrors the producer’s schema.
* This ensures type safety and consistency across modules.

5. Business Logic Placeholder
You can insert any domain-specific logic here — such as:
* Validating the request
* Saving to a database
* Triggering downstream workflows

6. Reply Construction
A structured reply is created using ReplyMessageEventDispatcher<JsonString>.
Includes:
* `data`: The reply payload (e.g., greeting message)
* `traceId`, `correlationId`, `timestamp`: For full traceability
* `success`, `message`, `statusCode`: For structured response handling

📌 This function completes the RequestReply loop — enabling the consumer to receive a request, process it, and reply back to the producer in a fully decoupled, event-driven architecture.


#### 🧩 Feature Index Export

##### Location
```bash
/src/modules/consumers/apps/features/v1/requestReply/index.ts
```
👉
https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/consumers/apps/features/v1/requestReply/index.ts#L1

##### Purpose:
Exports the event subscription logic for module-level registration.
```typescript
export * from './event';
```

#### 🧱 Module Registration

##### Location:
```bash
/src/modules/consumers/consumer.Module.ts
```
👉 https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/consumers/consumer.Module.ts

##### Purpose:
Registers the consumer’s event listener for centralized orchestration.

#### Code:
```typescript
import { WorkerEventDispatcher } from '@kishornaik/utils';
import { requestReplyConsumerEventSubscriberListener } from './apps/features/v1/requestReply';

const consumerEventDispatcherModules: WorkerEventDispatcher[] = [
  requestReplyConsumerEventSubscriberListener,
];
export { consumerEventDispatcherModules };
```

Allows multiple consumer features to be registered independently.

#### 🧵 Worker Bootstrap

##### Location
```bash
/src/modules/eventDispatcher.Worker.Module.ts
```
👉https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/eventDispatcher.Worker.Module.ts

##### Purpose:
Bootstraps all registered consumer modules when the API process starts.

##### Code:
```typescript
import { WorkerEventDispatcher } from '@kishornaik/utils';
import { consumerEventDispatcherModules } from './consumers/consumer.Module';

// Workers
const eventDispatcherWorkerModules: WorkerEventDispatcher[] = [...consumerEventDispatcherModules];

export { eventDispatcherWorkerModules };

```
Ensures all consumer listeners are active and ready to receive messages.

#### ✅ Summary
* This consumer module demonstrates how to:
* Define matching DTOs for incoming requests and outgoing replies
* Subscribe to events using RequestReplyConsumerEventDispatcher
* Parse and process messages with full metadata
* Construct and return structured replies to the producer
* Register listeners modularly for scalable orchestration
* Bootstrap all consumers at API startup

📌 This completes the full RequestReply flow — enabling two-way, decoupled communication between producer and consumer modules.

### 🧪 RequestReply Testing Guide
This guide demonstrates how to test the RequestReply event flow — from publishing a request via the producer API to receiving and replying from the consumer module.

#### 🧬 Test Setup

##### Location:
```bash
/src/modules/producer/tests/integrations/features/v1/requestReply/index.test.ts
```
👉
https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/blob/main/tsoa_in_memory_event_dispatcher/src/modules/producer/tests/integrations/features/v1/requestReply/index.test.ts

##### Purpose:
To verify that:
* The producer endpoint correctly dispatches a RequestReply event
* The consumer receives the request, processes it, and replies back
* The full round-trip communication completes successfully with a `200 OK` response

##### Code:
```typescript
import request from 'supertest';
import expect from 'expect';
import { beforeEach, describe, it } from 'node:test';
import { App } from '@/app';
import { ValidateEnv } from '@kishornaik/utils';
import { RequestReplyRequestDto } from '@/modules/producer/apps/features/v1/requestReply/contract';
import { runEventDispatcherWorker } from '@/workers/eventDispatcher';

process.env.NODE_ENV = 'development';
ValidateEnv();

const appInstance = new App();
appInstance.initializeProcessExceptionHandling();
appInstance.initializeMiddlewares((app) => {});
appInstance.initializeRestApiRoutes();
appInstance.initializeErrorHandling();
const app = appInstance.getServer();

describe(`create_user_endpoint_integration_test`, () => {
	beforeEach(async () => {
		// Run Event Dispatcher Worker
		await runEventDispatcherWorker();
	});

	/*
  Command:
  node --trace-deprecation --test --test-name-pattern='should_return_200_when_api_is_called' --require ts-node/register -r tsconfig-paths/register ./src/modules/producer/tests/integrations/features/v1/requestReply/index.test.ts
  */
	it(`should_return_200_when_api_is_called`, async () => {
		// Request Dto
		const requestDto = new RequestReplyRequestDto();
		requestDto.fullName = 'kishor naik';
		requestDto.email = 'kn@example.com';

		const response = await request(app)
			.post('/api/v1/request-reply')
			.send(requestDto)
			.set('Accept', 'application/json');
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

Let's break down the code here:

🔧 Environment Initialization
```typescript
process.env.NODE_ENV = 'development';
ValidateEnv();
```
* Ensures the test runs in a controlled environment.
* Validates required environment variables before bootstrapping the app.

🚀 App Bootstrapping
```typescript
const appInstance = new App();
appInstance.initializeProcessExceptionHandling();
appInstance.initializeMiddlewares((app) => {});
appInstance.initializeRestApiRoutes();
appInstance.initializeErrorHandling();
const app = appInstance.getServer();
```

* Initializes the full Express app lifecycle.
* Ensures middleware, routes, and error handling are wired up for realistic testing.

🔁 Worker Activation
```typescript
beforeEach(async () => {
  await runEventDispatcherWorker();
});
```

* Runs the `runEventDispatcherWorker()` before each test.
* This spins up all registered consumer event listeners — including `sendReceiverConsumerEventSubscriberListener`.

📌 Without this step, the consumer won’t be listening when the producer dispatches the event.

📤 Producer API Call
```typescript
const requestDto = new RequestReplyRequestDto();
requestDto.fullName = 'kishor naik';
requestDto.email = 'kn@example.com';

const response = await request(app)
  .post('/api/v1/request-reply')
  .send(requestDto)
  .set('Accept', 'application/json');
```

* Constructs a valid request DTO matching the producer contract.
* Sends a POST request to /api/v1/request-reply, which triggers the producer service to dispatch the event.

✅ Assertion and Logging
```typescript
if (response.status !== 200) {
  console.error('Response:', JSON.stringify(response.body, null, 2));
  setTimeout(() => { process.exit(0); }, 5000);
  expect(true).toBe(false);
}

setTimeout(() => { process.exit(0); }, 5000);
expect(response.status).toBe(200);
```

* Asserts that the response status is 200 OK.
* Logs the response if the test fails, and exits after a delay to allow async event processing.

📌 📌 Once the producer publishes the event, the consumer subscriber (already activated by the worker) will automatically receive the message, process it, and reply — completing the full RequestReply cycle.

##### ✅ Summary
This test validates the end-to-end RequestReply flow:
* Producer sends a request via REST API
* Consumer receives and replies via in-memory dispatcher
* The system behaves as expected in a modular, decoupled architecture

***
### 🚀 Bootstrapping Event Dispatcher in `server.ts`
```typescript
.listen(async (app) => {
  // Custom listener tasks can be executed here
  // eg: someService.initialize();
  await runEventDispatcherWorker();
})
```
This snippet ensures that your event-driven modules are activated when the server starts.

#### 🔁 Why It’s Critical
* `runEventDispatcherWorker()` is the entry point that spins up all registered consumer event listeners.
* Without this call, your producer can publish events — but no consumer will be listening, meaning:
  * No messages will be processed
  * No replies will be sent
  * No logs will be generated
* This function internally activates all listeners registered via `consumer.Module.ts` and `eventDispatcher.Worker.Module.ts`.

#### 🧠 Best Practice
Place this inside the `.listen()` block of your `server.ts` file to ensure it runs after the app is fully initialized.
This guarantees that your event system is live and ready to handle messages as soon as the API starts.

### 📁 Full Example Reference
Explore the complete working setup here:
👉 [tsoa_in_memory_event_dispatcher](https://github.com/KishorNaik/expressjs_tsoa_boilerplate_examples/tree/main/tsoa_in_memory_event_dispatcher)

📌 With this final step, your event-driven architecture is fully wired — enabling seamless, decoupled communication between producer and consumer modules.
