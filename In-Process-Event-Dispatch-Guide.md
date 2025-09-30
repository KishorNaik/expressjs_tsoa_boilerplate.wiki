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


