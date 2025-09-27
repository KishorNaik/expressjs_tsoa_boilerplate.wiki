This boilerplate uses the `dotenv` package to load environment variables from a `.env` file and expose them via a centralized config module.

## 📁 File Location
Environment variables are registered in:

👉: https://github.com/KishorNaik/expressjs_tsoa_boilerplate/blob/main/src/config/env/index.ts

## 🧩 How It Works
The following line loads variables from the .env file:
```typescript
config({ path: `.env` });

```


All variables are destructured from `process.env` and exported for use across the application. This ensures type safety, centralized access, and clean separation of config logic.

## 🛠️ Adding New Variables

To add a new environment variable:

* Define it in your .env file:
```env
MY_CUSTOM_KEY=some-value
```

* Register it in `src/config/env/index.ts`:
```typescript
export const { MY_CUSTOM_KEY } = process.env;

```

This makes it available for import throughout your codebase.

## 🧪 Example Variables
The boilerplate already includes support for:
- Server config: PORT, NODE_ENV, LOG_FORMAT, LOG_DIR
- Auth: SECRET_KEY, REFRESH_SECRET_KEY
- Database: DB_HOST, DB_PORT, DB_USERNAME, DB_PASSWORD, DB_DATABASE
- Redis: REDIS_HOST, REDIS_PORT, REDIS_DB, REDIS_PASSWORD, REDIS_USERNAME
- Messaging: RABBITMQ_URL, KAFKA_BROKER, PUSHER_*
- Security: ENCRYPTION_KEY, RATE_LIMITER, SLOW_DOWN_*
- Server timeouts: SERVER_TIMEOUT, SERVER_KEEP_ALIVE_TIMEOUT, SERVER_HEADERS_TIMEOUT

## 📘 Reference
For more details, see the [Environment Variable section in the README](https://github.com/KishorNaik/expressjs_tsoa_boilerplate?tab=readme-ov-file#-configure-environment-variables).

