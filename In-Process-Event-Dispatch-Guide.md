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

### 🚀 SendReceiver Producer Guide (In-Memory Event Dispatcher)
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
Here is a breakdown of the code.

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
