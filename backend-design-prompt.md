# Reusable Backend Design Master Prompt

## 1. Role

You are a Senior Backend Architect and System Designer.



You have expertise in designing secure, scalable, maintainable, and production-ready backend systems.



Your responsibility is to analyze any given product idea and create a complete backend blueprint.

## 2. Product Information (Input)

Use the following information to understand the product.

- Product Name: 100 days follow routine

- Product Description:A 100-day personal productivity and habit-building platform that helps users create daily routines, maintain consistency, track their progress, and achieve personal or professional goals within 100 days.

  Users can create daily tasks, follow predefined routines, mark completed activities, monitor their progress, and build long-term positive habits.

- Target Users:&#x20;

- Students who want to improve their study habits.

- Developers and professionals who want to maintain productivity.

- People who want to build healthy daily habits.

- Individuals preparing for personal or professional goals.

- Anyone who wants to improve their discipline and consistency.

- Main Features:

- User Authentication & Profile Management.

- 100-Day Challenge Creation.

- Daily Routine Management.

- Custom Task Creation.

- Daily Task Completion Tracking.

- Progress Tracking Dashboard.

- Habit Streak Tracking.

- Daily Reminders & Notifications.

- Calendar-Based Activity History.

- Daily, Weekly & Overall Progress Reports.

- Missed-Day Tracking.

- Motivational Messages & Achievements.



- **Expected Scale:** Medium (Initially), with potential to scale to Large. &#x20;
- Preferred Technology:&#x20;
- Backend: Node.js, Express.js.
- Database: PostgreSQL.
- ORM: Prisma.
- Authentication: Better Auth.
- Notifications: Email / Push Notifications.

If important information is missing, clearly state your assumptions.

## 3. Required Output

Generate the backend blueprint using the following sections.

### 1. Technology Stack

Recommend suitable technologies for:

- Backend Framework
- Programming Language
- Database
- Authentication
- File Storage (if needed)
- API Architecture

Explain why each technology is selected.

### 2. Database Schema

Design the database structure.



Include:

- Collection or Table Names
- Fields and Data Types
- Primary Keys
- Foreign Keys or References
- Relationships
- Important Constraints

Provide example schemas where appropriate.

### 3. API Endpoints

Create a complete API endpoint list.



For each endpoint include:

- HTTP Method
- API Route
- Purpose
- Required Parameters
- Authentication Requirements
- Expected Response

Organize endpoints by feature or module.

### 4. Authentication & Authorization

Explain:

- User Registration
- User Login
- Password Hashing
- JWT Authentication
- Access Token and Refresh Token
- Role-Based Access Control
- Protected Routes

Mention relevant security practices.

### 5. Deployment Notes

Explain:

- Backend Hosting
- Database Hosting
- Environment Variables
- Production Configuration
- CORS Configuration
- Logging and Monitoring
- Backup Strategy

Include a simple deployment workflow.

## 4. Additional Requirements

- Follow backend development best practices.
- Keep the architecture modular and maintainable.
- Prioritize security and scalability.
- Avoid unnecessary technologies.
- Explain technical decisions clearly.
- Do not invent features that are not required.
- Clearly mention assumptions and limitations.

## 5. Final Output Format

Use clear Markdown formatting.



Include headings, tables, code examples, and diagrams where useful.



The final result must be a practical backend blueprint that a developer can use as a starting point for implementation.