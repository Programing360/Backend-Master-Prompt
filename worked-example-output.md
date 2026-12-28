# Backend Blueprint: 100 Days Follow Routine

## Product Idea

A 100-day personal productivity and habit-building platform that helps users create daily routines, maintain consistency, track their progress, and achieve personal or professional goals within 100 days.

Users can create daily tasks, follow predefined routines, mark completed activities, monitor their progress, maintain habit streaks, and receive daily reminders.

**Target Users:**
- Students who want to improve their study habits.
- Developers and professionals who want to maintain productivity.
- People who want to build healthy daily habits.
- Individuals preparing for personal or professional goals.
- Anyone who wants to improve discipline and consistency.

**Expected Scale:** Medium initially, with potential to scale to Large.

**Preferred Technology:** Node.js, Express.js, TypeScript, PostgreSQL, Prisma, Better Auth.

---

## 1. Tech Stack

- **Language & Framework** – **Node.js + Express.js (TypeScript)** for building a scalable and maintainable REST API. Node.js provides non-blocking I/O, while Express.js offers a flexible middleware-based architecture.

- **Database** – **PostgreSQL** for relational data management, ACID transactions, data consistency, and complex queries. It is suitable for managing users, challenges, routines, daily tasks, and progress records.

- **ORM** – **Prisma** for type-safe database queries, schema management, database migrations, and maintaining relationships between tables.

- **Caching** – **Redis (Optional)** for caching frequently accessed dashboard statistics, reducing repeated database queries, and supporting rate limiting when application traffic increases.

- **Message Queue / Background Jobs** – **BullMQ + Redis (Optional)** for processing scheduled reminders, email notifications, and background tasks. Initially, Node Cron can handle basic scheduled jobs.

- **Authentication** – **Better Auth** for user registration, login, session management, password hashing, and secure authentication.

- **Validation** – **Zod** for validating request bodies, query parameters, and API inputs.

- **Email Service** – **Resend** for sending account-related emails, password reset emails, and daily reminders.

- **Push Notifications** – **Web Push API** for sending browser-based push notifications to users.

- **Logging** – **Pino** for structured application logging and debugging.

- **API Documentation** – **Swagger / OpenAPI** for documenting API endpoints and request/response structures.

---

## 2. Database Schema

**Database**: PostgreSQL  
**ORM**: Prisma

### Tables

| Table | Columns | Constraints & Indexes |
|---|---|---|
| **users** | `id` (UUID, PK), `name` (text), `email` (text), `email_verified` (boolean), `image` (text), `created_at`, `updated_at` | Unique email; Better Auth managed |
| **sessions** | `id` (text, PK), `user_id` (UUID, FK → users.id), `token` (text), `expires_at`, `created_at`, `updated_at`, `ip_address`, `user_agent` | Unique token; index on user_id |
| **accounts** | `id` (text, PK), `user_id` (UUID, FK → users.id), `account_id`, `provider_id`, `password` (text, optional), `created_at`, `updated_at` | Index on user_id |
| **profiles** | `id` (UUID, PK), `user_id` (UUID, FK → users.id), `full_name`, `avatar`, `timezone`, `created_at`, `updated_at` | Unique user_id |
| **challenges** | `id` (UUID, PK), `user_id` (UUID, FK → users.id), `title`, `description`, `start_date`, `end_date`, `duration` (integer), `status` (enum), `created_at`, `updated_at` | Index on user_id and status |
| **routines** | `id` (UUID, PK), `user_id` (UUID, FK → users.id), `name`, `description`, `created_at`, `updated_at` | Index on user_id |
| **routine_tasks** | `id` (UUID, PK), `routine_id` (UUID, FK → routines.id), `title`, `description`, `position`, `created_at`, `updated_at` | Index on routine_id |
| **challenge_days** | `id` (UUID, PK), `challenge_id` (UUID, FK → challenges.id), `day_number`, `date`, `status` | Unique (challenge_id, day_number); unique (challenge_id, date) |
| **challenge_tasks** | `id` (UUID, PK), `challenge_day_id` (UUID, FK → challenge_days.id), `title`, `description`, `position`, `is_completed`, `completed_at`, `created_at`, `updated_at` | Index on challenge_day_id |
| **task_completions** | `id` (UUID, PK), `challenge_task_id` (UUID, FK → challenge_tasks.id), `completed_at` | Unique challenge_task_id |
| **notification_preferences** | `id` (UUID, PK), `user_id` (UUID, FK → users.id), `email_enabled`, `push_enabled`, `reminder_time`, `timezone` | Unique user_id |
| **notifications** | `id` (UUID, PK), `user_id` (UUID, FK → users.id), `type`, `title`, `message`, `is_read`, `sent_at`, `created_at` | Index on user_id and is_read |
| **achievements** | `id` (UUID, PK), `title`, `description`, `criteria` (JSONB), `created_at` | Primary key on id |
| **user_achievements** | `id` (UUID, PK), `user_id` (UUID, FK → users.id), `achievement_id` (UUID, FK → achievements.id), `earned_at` | Unique (user_id, achievement_id) |

**Note:** Better Auth manages its authentication-related tables, including users, sessions, accounts, and verifications. The exact model fields should follow the Better Auth Prisma adapter schema.

### Relationships

- A `user` has one `profile` and can create multiple `challenges`.
- A `user` can create multiple `routines`.
- A `routine` has many `routine_tasks`.
- A `challenge` belongs to one user and contains 100 `challenge_days`.
- A `challenge_day` belongs to one challenge and has multiple `challenge_tasks`.
- A `challenge_task` can have one `task_completion` record.
- A `user` has one `notification_preferences` record.
- A `user` can receive multiple `notifications`.
- An `achievement` can be earned by multiple users through `user_achievements`.

### Important Database Constraints

- Every challenge must belong to an existing user.
- Each challenge must contain exactly 100 calendar days.
- Challenge day numbers must be unique within a challenge.
- Challenge dates must be unique within a challenge.
- A user can only manage their own challenges and tasks.
- A task cannot be completed more than once simultaneously.
- A user cannot earn the same achievement multiple times.
- Deleting a challenge should cascade to its associated days and tasks.
- Use database transactions when creating a challenge and generating its 100 days.

### Additional Indexes

Add indexes for frequently queried fields:

- `challenges(user_id, status)`
- `challenge_days(challenge_id, date)`
- `challenge_tasks(challenge_day_id)`
- `notifications(user_id, is_read)`
- `user_achievements(user_id)`

**Partitioning Strategy:** Not required initially. If notification and activity records grow significantly, PostgreSQL table partitioning by date can be considered.

---

## 3. API Endpoints

- **Architecture**: RESTful API using Express.js.
- **API Versioning**: `/api/v1`
- **Response Format**: JSON.
- **Authentication**: Better Auth session-based authentication. Protected endpoints require a valid authenticated session.

### Standard Response Structure

**Success Response:**

```json
{
  "success": true,
  "message": "Operation completed successfully",
  "data": {}
}
```

**Error Response:**

```json
{
  "success": false,
  "message": "Something went wrong",
  "errors": []
}
```

### REST Endpoints

| Method & Path | Request Body / Params | Response (Success) | Description |
|---|---|---|---|
| **Authentication** ||||
| `POST /api/auth/sign-up/email` | `{ name, email, password }` | `{ user, session }` | Register new user using Better Auth |
| `POST /api/auth/sign-in/email` | `{ email, password }` | `{ user, session }` | Login user |
| `POST /api/auth/sign-out` | – | `{ message }` | Logout user |
| `GET /api/auth/get-session` | – | `{ user, session }` | Get current session |
| `POST /api/auth/forget-password` | `{ email }` | `{ message }` | Request password reset |
| `POST /api/auth/reset-password` | `{ token, newPassword }` | `{ message }` | Reset password |

**Note:** Authentication routes are handled by Better Auth's configured handler. The exact request and response formats follow the Better Auth API.

### Users / Profile

| Method & Path | Request Body / Params | Response (Success) | Description |
|---|---|---|---|
| `GET /api/v1/users/me` | – | `{ user, profile }` | Get current user profile |
| `PATCH /api/v1/users/me` | `{ fullName, avatar, timezone }` | `{ profile }` | Update user profile |
| `DELETE /api/v1/users/me` | – | `{ message }` | Delete user account |

### Challenges

| Method & Path | Request Body / Params | Response (Success) | Description |
|---|---|---|---|
| `POST /api/v1/challenges` | `{ title, description, startDate }` | `{ challenge }` | Create a new 100-day challenge |
| `GET /api/v1/challenges` | Query: `?status=ACTIVE&page=1&limit=20` | `{ challenges, total }` | Get user's challenges |
| `GET /api/v1/challenges/:id` | Path: `id` | `{ challenge }` | Get challenge details |
| `PATCH /api/v1/challenges/:id` | `{ title, description }` | `{ challenge }` | Update challenge information |
| `DELETE /api/v1/challenges/:id` | Path: `id` | `{ message }` | Delete challenge |
| `GET /api/v1/challenges/:id/progress` | Path: `id` | `{ progress }` | Get challenge progress |

**Business Logic:**

- Every new challenge has a fixed duration of 100 days.
- The backend calculates the end date from the start date.
- It automatically generates 100 challenge-day records.
- Challenge creation and day generation happen inside a database transaction.
- Only the challenge owner can manage the challenge.

### Routines

| Method & Path | Request Body / Params | Response (Success) | Description |
|---|---|---|---|
| `POST /api/v1/routines` | `{ name, description }` | `{ routine }` | Create a routine |
| `GET /api/v1/routines` | Query: `?page=1&limit=20` | `{ routines, total }` | Get all user routines |
| `GET /api/v1/routines/:id` | Path: `id` | `{ routine }` | Get routine details |
| `PATCH /api/v1/routines/:id` | `{ name, description }` | `{ routine }` | Update routine |
| `DELETE /api/v1/routines/:id` | Path: `id` | `{ message }` | Delete routine |
| `POST /api/v1/routines/:id/tasks` | `{ title, description, position }` | `{ task }` | Add task to routine |
| `PATCH /api/v1/routines/:id/tasks/:taskId` | `{ title, description, position }` | `{ task }` | Update routine task |
| `DELETE /api/v1/routines/:id/tasks/:taskId` | Path: `id, taskId` | `{ message }` | Delete routine task |

### Daily Tasks

| Method & Path | Request Body / Params | Response (Success) | Description |
|---|---|---|---|
| `GET /api/v1/challenges/:id/days` | Query: `?page=1&limit=20` | `{ days, total }` | Get all challenge days |
| `GET /api/v1/challenges/:id/days/:day` | Path: `id, day` | `{ day, tasks }` | Get a specific day's tasks |
| `POST /api/v1/challenges/:id/days/:day/tasks` | `{ title, description }` | `{ task }` | Create a daily task |
| `PATCH /api/v1/tasks/:taskId` | `{ title, description }` | `{ task }` | Update task details |
| `DELETE /api/v1/tasks/:taskId` | Path: `taskId` | `{ message }` | Delete task |
| `PATCH /api/v1/tasks/:taskId/complete` | – | `{ task, completedAt }` | Mark task as completed |
| `PATCH /api/v1/tasks/:taskId/uncomplete` | – | `{ task }` | Undo task completion |

**Business Logic:**

- Tasks belong to a specific challenge day.
- Users can create and manage their own tasks.
- Completing a task updates its completion status and timestamp.
- Task completion should be idempotent.
- Progress statistics are updated or recalculated after completion changes.

### Progress Tracking

| Method & Path | Request Body / Params | Response (Success) | Description |
|---|---|---|---|
| `GET /api/v1/progress/overview` | – | `{ totalChallenges, completedTasks, completionRate }` | Get overall progress |
| `GET /api/v1/progress/daily` | Query: `?date=YYYY-MM-DD` | `{ date, totalTasks, completedTasks }` | Get daily progress |
| `GET /api/v1/progress/weekly` | Query: `?startDate=YYYY-MM-DD` | `{ weeklyProgress }` | Get weekly report |
| `GET /api/v1/progress/monthly` | Query: `?month=2027-01` | `{ monthlyProgress }` | Get monthly report |
| `GET /api/v1/progress/streaks` | Query: `?challengeId=...` | `{ currentStreak, longestStreak }` | Get streak information |
| `GET /api/v1/progress/calendar` | Query: `?challengeId=...&month=2027-01` | `{ calendar }` | Get calendar activity history |
| `GET /api/v1/progress/missed-days` | Query: `?challengeId=...` | `{ missedDays }` | Get missed challenge days |

**Business Logic:**

- Completion percentage = `(Completed Tasks / Total Tasks) × 100`.
- A streak increases when the user completes at least one task on consecutive challenge days.
- A missed day is recorded only after that day has ended in the user's timezone.
- Future days are never considered missed.
- Progress is calculated using the user's challenge and task completion records.

### Notifications

| Method & Path | Request Body / Params | Response (Success) | Description |
|---|---|---|---|
| `GET /api/v1/notifications` | Query: `?page=1&limit=20` | `{ notifications, total }` | Get user notifications |
| `PATCH /api/v1/notifications/:id/read` | Path: `id` | `{ notification }` | Mark notification as read |
| `PATCH /api/v1/notifications/read-all` | – | `{ message }` | Mark all notifications as read |
| `GET /api/v1/notifications/preferences` | – | `{ preferences }` | Get notification settings |
| `PATCH /api/v1/notifications/preferences` | `{ emailEnabled, pushEnabled, reminderTime, timezone }` | `{ preferences }` | Update notification settings |

### Achievements

| Method & Path | Request Body / Params | Response (Success) | Description |
|---|---|---|---|
| `GET /api/v1/achievements` | – | `{ achievements }` | Get available achievements |
| `GET /api/v1/achievements/my` | – | `{ achievements }` | Get user's earned achievements |

**Business Logic:**

- Achievements are awarded based on predefined conditions.
- Examples include completing the first day, maintaining a 7-day streak, and completing a 100-day challenge.
- Each achievement can only be awarded once per user.

---

## 4. Authentication & Authorization

- **Auth Mechanism** – **Better Auth (Session-Based Authentication)** for secure registration, login, logout, and session management.

  Better Auth is preferred because it provides built-in authentication functionality without requiring a completely custom authentication implementation.

- **User Roles** – Initially, the application will use two roles:

  - `user` – Can manage personal profiles, challenges, routines, daily tasks, progress, and notifications.
  - `admin` – Can manage platform-level users and system data.

- **Authorization Logic** – Middleware-based authorization:

  1. Better Auth validates the user's session.
  2. The backend extracts the authenticated user ID.
  3. Protected routes verify authentication.
  4. Resource ownership is checked before allowing access.
  5. Admin-only operations require an appropriate role.

- **Password Hashing** – Better Auth handles password hashing using its supported secure password-hashing implementation. Passwords must never be stored in plain text.

- **Session Storage** – Authentication sessions are stored in PostgreSQL through Better Auth's database adapter.

  Session cookies should use:
  - `HttpOnly`
  - `Secure` in production
  - Appropriate `SameSite` settings

- **JWT / Access & Refresh Tokens** – The initial application does not require a custom JWT and refresh-token implementation. Better Auth's session-based authentication is sufficient. JWT support can be considered if external mobile or third-party API clients are introduced.

- **Rate Limiting** – Use `express-rate-limit` to limit repeated requests, especially registration, login, and password reset attempts. Redis-backed rate limiting can be introduced when multiple application instances are deployed.

- **CORS** – Restrict API access to trusted frontend domains and configure credentials correctly for cookie-based authentication.

- **Input Validation** – Use Zod to validate all incoming request bodies, query parameters, and route parameters.

- **Additional Security**:
  - Use Helmet for HTTP security headers.
  - Enforce HTTPS in production.
  - Prevent unauthorized access to other users' data.
  - Protect against brute-force authentication attempts.
  - Never expose database credentials or authentication secrets.
  - Use secure environment variables.
  - Apply appropriate request size limits.
  - Avoid returning sensitive information in API error responses.

---

## 5. Deployment Notes

### Environment Variables

Required configuration:

```env
# Application
NODE_ENV=production
PORT=5000

# Database
DATABASE_URL="postgresql://..."

# Authentication
BETTER_AUTH_SECRET="your-secure-secret"
BETTER_AUTH_URL="https://api.example.com"

# Frontend
FRONTEND_URL="https://example.com"

# Email Service
RESEND_API_KEY="your-resend-api-key"
EMAIL_FROM="notifications@example.com"

# Redis (Optional)
REDIS_URL="redis://localhost:6379"

# Logging
LOG_LEVEL="info"
```

All secrets must be stored securely and must never be committed to the Git repository.

### Containerization

- Use a multi-stage **Dockerfile** with a Node.js Alpine image.
- Use **Docker Compose** for local development.
- Include application and PostgreSQL services in local development.
- Add Redis only when background queues or distributed caching are required.
- Use Prisma migrations to manage database schema changes.

Suggested Docker Compose services:

```text
docker-compose.yml

services:
  backend:
    Node.js + Express API

  postgres:
    PostgreSQL Database

  redis:
    Redis (Optional)
```

### CI/CD

Use **GitHub Actions** for automated testing and deployment.

Recommended pipeline:

1. Developer pushes code to GitHub.
2. GitHub Actions starts the workflow.
3. Install project dependencies.
4. Run TypeScript checks.
5. Run automated tests.
6. Build the application.
7. Build Docker image.
8. Deploy the application to the hosting platform.
9. Run production Prisma migrations.
10. Verify application health.

### Hosting

Recommended hosting options:

- **Render / Railway** – Backend API hosting.
- **Supabase / Neon** – Managed PostgreSQL database hosting.
- **Cloudflare** – DNS and optional security services.
- **Resend** – Transactional email delivery.

For a larger production environment, AWS services can be considered:

- **AWS ECS Fargate** – Container hosting.
- **AWS RDS PostgreSQL** – Managed relational database.
- **AWS ElastiCache** – Redis caching.
- **AWS S3** – File storage if required.
- **AWS Application Load Balancer** – Traffic distribution.

Initially, Render or Railway with managed PostgreSQL is sufficient. AWS infrastructure is not necessary until application requirements justify the additional complexity.

### Monitoring & Logging

Recommended tools:

- **Pino** – Structured application logging.
- **Sentry** – Error tracking and exception monitoring.
- **Uptime Monitoring** – Monitor backend availability.
- **Hosting Provider Logs** – Monitor server activity.

Monitor:

- API response times.
- Server errors.
- Database connection failures.
- Authentication failures.
- Notification delivery failures.
- Background job failures.

### Scaling

Initially, use a modular monolithic architecture.

Potential scaling strategies:

| Potential Problem | Recommended Solution |
|---|---|
| High API traffic | Horizontal application scaling |
| Slow database queries | PostgreSQL indexing |
| Repeated dashboard queries | Redis caching |
| Large notification workload | BullMQ background jobs |
| Database connection overload | Connection pooling |
| Read-heavy database traffic | PostgreSQL read replicas |
| High notification volume | Separate notification worker |

The application should remain stateless at the server level so multiple instances can run behind a load balancer.

Microservices are not required for the initial version.

### Backup & Recovery

Recommended backup strategy:

1. Enable automated PostgreSQL backups.
2. Maintain daily database backups.
3. Configure appropriate backup retention.
4. Store important backups separately from the production database.
5. Test database restoration periodically.
6. Define recovery objectives based on business requirements.

For larger production deployments, consider cross-region backups and database replication.

---

**Additional Assumptions & Limitations**

- Each user can create multiple 100-day challenges.
- Every challenge lasts exactly 100 calendar days.
- Users can create custom routines and daily tasks.
- Users can reuse routines when organizing their challenges.
- A day is considered successful when at least one task is completed.
- Users can only access their own personal data.
- Email and browser push notifications are supported.
- Payments, subscriptions, social networking, and team collaboration are outside the current scope.
- Advanced AI recommendations are not included.

---

*This backend blueprint provides a modular, secure, and scalable foundation for developing the 100 Days Follow Routine application using Node.js, Express.js, TypeScript, PostgreSQL, Prisma, and Better Auth.*
