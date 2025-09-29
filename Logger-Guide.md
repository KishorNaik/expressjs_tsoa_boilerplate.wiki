This boilerplate includes a flexible and trace-aware logging system designed for clarity, observability, and developer experience. It supports both basic logging and structured logging with contextual metadata.

## 📁 File Location

👉: https://github.com/KishorNaik/expressjs_tsoa_boilerplate/blob/main/src/shared/utils/helpers/loggers/index.ts

## 🧪 Sample Examples
### 🧪 Example 1: Basic Logging
Use `logger` directly for simple, unstructured messages. The `traceId` will be automatically injected if available in the current request context.
```typescript
import { logger } from '@/shared/utils/helpers/loggers';

logger.info('Server has started successfully on port 3000.');
logger.warn('Configuration value for "API_KEY" is not set.');
logger.error('Failed to connect to the database.');
```
✅ Ideal for quick diagnostics, startup logs, or one-off messages.

### 🧪 Example 2: Structured Logging with `logConstruct()`
Use `logConstruct()` to build structured log messages with context. This is useful for tracing method execution, debugging feature flows, or logging payloads.
```typescript
import { logger,logConstruct  } from '@/shared/utils/helpers/loggers';

logger.info(
  logConstruct(
    this.className,
    methodName,
    'Attempting to create a new user.',
    traceId,
    userData
  )
);

```
### Parameters
* _**className**_: Name of the class or module
* _**methodName**_: Name of the method being executed
* _**message**_: Descriptive log message
* _**traceId**_: Unique identifier for the request
* _**payload**_: Optional data object for context

## 🧠 Trace ID Lifecycle
* The `traceId` is automatically injected into the logger during the request–response cycle via middleware.
* You do not need to manually include it in log messages — it’s already embedded.
* For messaging queues (e.g., Kafka, RabbitMQ, BullMQ, and CronJob), the traceId is not preserved automatically. You must explicitly pass it from producer to consumer to maintain log correlation.

📌 This ensures consistent observability across both synchronous and asynchronous flows.


## 🧼 Best Practices
* Use `logger.info()` for general flow tracking
* Use `logger.warn()` for non-critical issues
* Use `logger.error()` for exceptions and failures
* Use `logConstruct()` when you need traceable, structured logs with metadata
* Always include `traceId` in queue-based workflows manually