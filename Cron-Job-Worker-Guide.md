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


## 🧪 Sample Example
In this example, a cron job is configured to run periodically using the `cron` npm package. When triggered, it initiates a batch service that processes a predefined list of `DemoRecord` items.

### 🔄 Execution Flow
* The cron job runs on a fixed schedule (e.g., every minute, hourly, daily).
* It invokes a batch service responsible for handling multiple records.
* The batch service processes all records in parallel for performance and scalability.
* For each record:
  * A processing service is called to handle the individual item.
  * The current implementation logs the record’s content for demonstration.

### Code Structure
```markdown
src/modules/
  ├── cronJon.Worker.Module.ts
  └── demo/
      ├── demo.Module.ts
      └── apps/
          └── features/
              └── v1/
                  └── runJob/
                      ├── index.ts
                      ├── job/
                      │   └── index.ts
                      └── service/
                          ├── batch/
                          │   └── index.ts
                          └── process/
                              └── index.ts
```

📦 Module Breakdown
* `demo.Module.ts`	
Registers the cron job feature for orchestration and modular bootstrapping.
* `runJob/index.ts` 	
Entry point for the cron job feature — exports job logic for registration.
* `job/index.ts`	
Defines the actual cron schedule and triggers the batch service.
* `service/batch/index.ts`	
Orchestrates parallel processing of multiple `DemoRecord` items.
* `service/process/index.ts`	
Handles individual record processing — currently logs each record’s content.

### 🧵 Cron Job Worker Bootstrap : (cronJob.Worker.Module.ts)
This file serves as the entry point for spinning up all registered cron jobs in a dedicated process, separate from the API runtime.
#### 📦 Purpose
* Centralizes the registration of all domain-specific cron job modules.
* Ensures each job is initialized and scheduled when the cron worker starts.
* Keeps the cron job lifecycle isolated from API services for better scalability and fault tolerance.
#### 🧠 Why It Matters
* ✅ Enables modular registration of jobs from different domains (e.g., demo, billing, analytics).
* ✅ Ensures that scheduled tasks run independently — without impacting API performance or request handling.
* ✅ Supports clean deployment via Docker, using `npm run build` and dedicated cron job Dockerfiles.

📌 This file is the backbone of your scheduled task infrastructure — ensuring all jobs are orchestrated reliably in a separate runtime.

