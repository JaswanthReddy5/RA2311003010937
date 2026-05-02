# Backend Evaluation Step-by-Step Guide

Source documents:

- Pre-Test Setup: https://docs.google.com/document/d/1GA7godnyXIn5Fl9WJ71eIVSY3Z9f9SPb2F2Ffq58PpU/preview
- Backend Track: https://docs.google.com/document/d/19MKRsJHYYM1pPZHYVlbMasM6f_m3lOjlwRV7DUBURtI/preview

## 1. Repository Setup

Create a public GitHub repository using only your roll number as the repository name.

For the Backend track, the repository should contain:

- `logging_middleware/`
- `vehicle_maintence_scheduler/`
- `notification_system_design.md`
- `notification_app_be/`
- `.gitignore`

The current repository already contains these required items.

Important submission rules:

- Do not include your name in the repository name, README, or commit messages.
- Do not mention Affordmed in the repository name, README, or commit messages.
- Commit and push regularly at logical milestones.
- Include complete code, design explanation, and output screenshots.
- Use production-grade naming, folder structure, and comments.
- Do not use built-in console logging for the assessed code. Use your logging middleware.

## 2. Register With the Test Server

Use the registration API to obtain your `clientID` and `clientSecret`.

Endpoint:

```text
POST http://20.207.122.201/evaluation-service/register
```

Request body format:

```json
{
  "email": "your_college_email",
  "name": "your_name",
  "mobileNo": "your_mobile_number",
  "githubUsername": "your_github_username",
  "rollNo": "your_roll_number",
  "accessCode": "access_code_from_email"
}
```

After registration, save the returned `clientID` and `clientSecret`. They cannot be retrieved again.

## 3. Get the Authorization Token

Use the auth API after registration.

Endpoint:

```text
POST http://20.207.122.201/evaluation-service/auth
```

Request body format:

```json
{
  "email": "your_college_email",
  "name": "your_name",
  "rollNo": "your_roll_number",
  "accessCode": "access_code_from_email",
  "clientID": "your_client_id",
  "clientSecret": "your_client_secret"
}
```

Use the returned token as:

```text
Authorization: Bearer <access_token>
```

## 4. Build the Logging Middleware

Create a reusable logging package inside `logging_middleware/`.

Required function shape:

```text
Log(stack, level, package, message)
```

The function must call:

```text
POST http://20.207.122.201/evaluation-service/logs
```

Request body:

```json
{
  "stack": "backend",
  "level": "error",
  "package": "handler",
  "message": "received string, expected bool"
}
```

Allowed values:

- `stack`: `backend`, `frontend`
- `level`: `debug`, `info`, `warn`, `error`, `fatal`
- Backend packages: `cache`, `controller`, `cron_job`, `db`, `domain`, `handler`, `repository`, `route`, `service`
- Frontend packages: `api`, `component`, `hook`, `page`, `state`, `style`
- Shared packages: `auth`, `config`, `middleware`, `utils`

Use this middleware throughout all backend code. Log important successful operations, warnings, validation failures, API failures, and fatal errors.

## 5. Build the Vehicle Maintenance Scheduler

Work inside `vehicle_maintence_scheduler/`.

Goal:

Given vehicle maintenance tasks with `Duration` and `Impact`, choose the subset of tasks that maximizes total impact without exceeding available mechanic hours.

This is a 0/1 knapsack-style optimization problem:

- Weight = task duration
- Value = task impact
- Capacity = depot mechanic hours

Fetch data from the protected APIs:

```text
GET http://20.207.122.201/evaluation-service/depots
GET http://20.207.122.201/evaluation-service/vehicles
```

Implementation steps:

1. Create a backend service using any backend framework.
2. Add config for the test server base URL and bearer token.
3. Fetch depots from `/depots`.
4. Fetch vehicles from `/vehicles`.
5. For each depot, run a dynamic programming 0/1 knapsack solution.
6. Return selected `TaskID`s, total duration, and total impact.
7. Add logging middleware calls at API fetch, validation, algorithm start, algorithm finish, and error points.
8. Capture Postman or Insomnia screenshots showing request body if any, response, and response time.

Suggested endpoint for your app:

```text
GET /vehicle-maintenance/schedule
```

Suggested response:

```json
{
  "schedules": [
    {
      "depotID": 1,
      "mechanicHours": 60,
      "totalDuration": 58,
      "totalImpact": 97,
      "selectedTasks": ["task-id-1", "task-id-2"]
    }
  ]
}
```

## 6. Complete `notification_system_design.md`

The Backend track requires six stages in `notification_system_design.md`.

### Stage 1

Design REST APIs for a campus notification platform.

Include:

- Core actions for notifications.
- Endpoint names.
- HTTP methods.
- Headers.
- JSON request bodies.
- JSON responses.
- Real-time notification mechanism.

Recommended real-time mechanism:

- WebSocket for logged-in app sessions.
- Server-Sent Events if one-way updates are enough.
- Push notifications only if mobile/browser push is required.

### Stage 2

Choose persistent storage and justify it.

Recommended choice:

- PostgreSQL, because the data is structured and needs reliable querying by student, read status, notification type, and time.

Include:

- Tables.
- Columns.
- Primary keys.
- Foreign keys.
- Indexes.
- SQL queries for the Stage 1 APIs.
- Scaling issues and solutions.

### Stage 3

Analyze this slow query:

```sql
SELECT * FROM notifications
WHERE studentID = 1042 AND isRead = false
ORDER BY createdAt DESC;
```

Explain:

- The query is logically accurate if unread notifications are stored per student in the same table.
- It is slow because the database may scan many rows and sort them.
- Use a composite index such as `(studentID, isRead, createdAt DESC)`.
- Do not index every column because indexes increase write cost, storage usage, and maintenance overhead.

Also include a query for students who received a placement notification in the last 7 days.

### Stage 4

Solve the problem of fetching notifications on every page load.

Recommended strategies:

- Cache recent unread notifications.
- Use pagination or cursor-based fetching.
- Use WebSocket/SSE for new notifications.
- Use read replicas for heavy read traffic.
- Avoid fetching everything on each page load.

Explain tradeoffs for each strategy.

### Stage 5

Analyze the `notify_all` pseudocode.

Problems:

- It processes 50,000 students sequentially.
- One failed email can interrupt or complicate the whole process.
- Email, database write, and push delivery are tightly coupled.
- There is no retry, idempotency, batching, or failure tracking.

Recommended redesign:

- Create a notification campaign.
- Bulk insert in-app notifications.
- Publish email jobs to a queue.
- Publish push jobs to a queue.
- Retry failed jobs with backoff.
- Track delivery status per student and channel.

### Stage 6

Implement a functioning code file that finds the top 10 priority notifications.

Fetch notifications from:

```text
GET http://20.207.122.201/evaluation-service/notifications
```

Priority should combine:

- Type weight: `Placement > Result > Event`
- Recency: newer notifications rank higher

Suggested approach:

1. Assign weights, for example: `Placement = 3`, `Result = 2`, `Event = 1`.
2. Parse timestamps.
3. Compute a score from type weight and recency.
4. Sort notifications by score descending.
5. Return the top 10.
6. Capture output screenshot.

For efficient updates when new notifications keep arriving:

- Maintain a min-heap of size 10.
- Insert each new notification with its computed priority score.
- If heap size exceeds 10, remove the lowest-priority item.

## 7. Final Submission Checklist

- Repository name is your roll number only.
- Required folders and files exist.
- `.gitignore` includes `node_modules/`.
- Registration and auth credentials are saved privately.
- Logging middleware works and calls the test server.
- Backend code uses only the logging middleware for logs.
- Vehicle scheduler fetches data from APIs and solves the optimization problem.
- `notification_system_design.md` contains Stage 1 through Stage 6.
- Stage 6 includes an actual code file.
- Screenshots are included for API outputs and Stage 6 output.
- Code is committed and pushed in multiple logical commits.

