This guide introduces the **Cron Job Worker** — a dedicated process for running scheduled tasks independently of the main API service. It enables time-based automation for workflows, such as notifications, data synchronization, outbox patterns, and more.

* We use the `cron` npm package to define and manage scheduled jobs with flexible time expressions.
* The Cron Job Worker runs as a separate process, completely decoupled from the API lifecycle. This ensures that background tasks do not interfere with request/response performance.
* To run locally, use the following script:
```bash
npm run dev:cron
```
* For deployment, we maintain dedicated Dockerfiles:
  * `Dockerfile.cronJob.dev`  — for local development
  * `Dockerfile.cronJob.prod` — for production environments

## 📝 Production Note
* For production builds, we use the same build script for both the API and Cron Job Workers:
* In the Cron Job Dockerfile, this build script is invoked via `npm run build` to prepare the worker for deployment.
* ✅ You can run cron jobs alongside your API process if the tasks are tightly coupled to API operations — such as:
  * Outbox pattern
  * Scheduled cleanup or sync tasks tied to API data
* ⚠️ If your cron jobs are independent of the API, we recommend creating a dedicated cron job project for better isolation, scalability, and deployment flexibility.
* While cron jobs can operate alongside the API in the same codebase, they do not share runtime or memory with the API service. That means:
  * ❌ You cannot directly trigger cron jobs from API events — they run in a separate process.
  * ✅ Instead, cron jobs should operate on shared infrastructure (e.g., database tables, message queues, outbox patterns) that the API writes to and the worker reads from.
* 🔄 Recommended Use Case
  * Use cron jobs for background tasks that are indirectly triggered by API operations — such as:
  * Polling an outbox table for new events
  * Scheduled cleanup of stale data
  * Periodic sync with external services


