The `server.ts` file serves as the main entry point for the application. It orchestrates the startup sequence by initializing core services, middleware, routes, and background workers — all through a fluent, modular App class.

## 📦 File Location
https://github.com/KishorNaik/expressjs_tsoa_boilerplate/blob/main/src/server.ts

## 🧩 Purpose
The  function creates a new instance of the  class and sequentially invokes its lifecycle methods to:
* Validate environment variables
* Register middlewares
* Mount REST and tRPC routes
* Start background workers
* Handle graceful shutdown

This design promotes clarity, extensibility, and separation of concerns.

## 🔧 Key Lifecycle Methods
* _**initializeMiddlewares()**_

Allows you to register custom or third-party Express middlewares. You receive the `express.Application` instance as a parameter, enabling direct access to `app.use()`. This method registers all built-in Express middlewares required for the application to function securely and reliably.

📌 Note:
Some base middlewares are already configured inside this function.
If you want to add custom or third-party middlewares, we encourage you to place them inside the following directory:
👉 : https://github.com/KishorNaik/expressjs_tsoa_boilerplate/tree/main/src/middlewares

Then register them inside the `initializeMiddlewares()` callback like so:

Example:
```typescript
.initializeMiddlewares((app) => {
  app.use(customMiddleware());
  app.use(someSecurityMiddleware());
})

```
This keeps your middleware logic modular, discoverable, and easy to maintain.

* _**listen()**_

Executes custom logic after the server starts listening. Ideal for initializing background services, schedulers, or health checks.

```typescript
.listen(async (app) => {
  await someService.initialize();
})
```

* _**gracefulShutdown()**_

Defines cleanup tasks to run after the server shuts down. Useful for releasing resources, stopping workers, or flushing logs.

```typescript
.gracefulShutdown(async () => {
  await someCleanupService.flush();
})
```

📌 Note: If you change the folder structure or entry file, make sure to update `tsoa.json` accordingly to preserve the route and Swagger generation.
