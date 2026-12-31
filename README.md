# JobSearch (Auto-ATS)

A full-stack web app that helps you find jobs, check how well your CV matches each one, tailor your CV with AI, and track your applications.

![Java CI with Maven](https://github.com/edenyaak/JobSearch/actions/workflows/maven.yml/badge.svg)

## Features

- **Job search**: collects openings from Remotive, Arbeitnow, company career pages (Greenhouse, Lever, Ashby, Amazon, and pages with `JobPosting` structured data), and optionally LinkedIn, Glassdoor and Indeed through JSearch.
- **Fit rating**: filters openings by title and location, then rates them with AI, falling back to keyword matching when the AI is unavailable.
- **Automatic search**: can run every 3 hours for users who turn it on. It saves jobs but never applies for you.
- **ATS analysis**: scores your CV against a job by skills, keywords, requirements and CV readiness.
- **CV tailoring**: rewrites experience and project bullets for a specific job, checks the rewrites against your original CV, and creates a DOCX file.
- **Application tracking**: statuses are Saved, Applied, Interview, Offer, Rejected and Withdrawn.
- **Profile management**: upload a CV (PDF, DOCX or TXT), import skills from it, and manage skills, courses and companies.

## Tech Stack

| Layer    | Technologies |
|----------|--------------|
| Backend  | Java 21, Spring Boot 4, Spring Data JPA, JWT, Apache PDFBox, Apache POI |
| Frontend | React 18, TypeScript, Vite, React Router |
| Database | H2 (local), PostgreSQL on Supabase (production) |
| AI       | Google Gemini API |
| Testing  | JUnit, Vitest, Testing Library |
| DevOps   | Docker, GitHub Actions, Render |

## Getting Started

### Prerequisites

- Java 21
- Node.js 20 or newer
- A Gemini API key (needed for the AI features)

### 1. Clone the repository

```bash
git clone https://github.com/edenyaak/JobSearch.git
cd JobSearch
```

### 2. Configure the backend

Create a `.env` file in the project root:

```properties
GEMINI_API_KEY=your-gemini-api-key
JWT_SECRET=a-random-string-of-at-least-32-characters
```

### 3. Run the backend

```bash
./mvnw spring-boot:run
```

On Windows use `.\mvnw.cmd spring-boot:run`.

The API runs at `http://localhost:8080`. By default it uses an in-memory H2 database, so data is cleared on every restart.

### 4. Run the frontend

Create `frontend/.env`:

```properties
VITE_API_URL=http://localhost:8080
```

Without this setting the frontend calls the hosted backend instead of your local one.

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `GEMINI_API_KEY` | For AI features | Google Gemini API key |
| `JWT_SECRET` | In production | Token signing key, at least 32 bytes |
| `DB_PASSWORD` | With the `supabase` profile | PostgreSQL password |
| `CORS_ALLOWED_ORIGINS` | In production | Comma-separated list of allowed frontend URLs |
| `JSEARCH_API_KEY` | No | Enables JSearch results |
| `JSEARCH_MAX_QUERIES` | No | JSearch calls per round (default 4) |
| `JSEARCH_MIN_GAP_HOURS` | No | Minimum hours between rounds (default 12) |
| `PORT` | No | Backend port (default 8080) |
| `VITE_API_URL` | No | Backend URL used by the frontend |

## Using PostgreSQL

Set `SPRING_PROFILES_ACTIVE=supabase` and `DB_PASSWORD`. To use your own database, change the URL and username in `src/main/resources/application-supabase.properties`.

## Docker

The image uses the `supabase` profile by default.

```bash
docker build -t jobsearch .
docker run -p 8080:8080 --env-file .env jobsearch
```

To run it with the in-memory database, add `-e SPRING_PROFILES_ACTIVE=default`.

## Running Tests

```bash
# Backend
./mvnw test

# Frontend
cd frontend
npm test
```

Tests that call the real Gemini API run only when `GEMINI_API_KEY` is set as an environment variable.

## API Overview

All routes under `/api/users/{userId}` require the header `Authorization: Bearer <token>`.

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/users` | Register |
| POST | `/api/users/login` | Log in and get a token |
| PUT | `/api/users/{userId}/cv` | Upload your CV |
| GET, POST | `/api/users/{userId}/jobs` | List or add jobs |
| GET | `/api/users/{userId}/jobs/{id}/analysis` | Analyze CV against a job |
| POST | `/api/users/{userId}/jobs/{id}/tailor` | Create a tailored CV |
| POST | `/api/users/{userId}/search/run` | Start a job search |
| GET, POST | `/api/users/{userId}/skills` | Manage skills |
| GET, POST | `/api/users/{userId}/courses` | Manage courses |
| GET, POST | `/api/users/{userId}/companies` | Manage companies |
| GET | `/api/health` | Health check |

## Project Structure

```
├── src/main/java/com/ats
│   ├── controllers/   # REST endpoints
│   ├── service/       # Business logic, job boards, AI client
│   ├── domain/        # Entities, matching and analysis
│   ├── repository/    # Database access
│   ├── dto/           # Request and response objects
│   └── config/        # Authentication and CORS
├── src/test/          # Backend tests
├── frontend/          # React app
└── Dockerfile
```

## Privacy

Before your CV is sent to Gemini, email addresses, links and phone numbers are replaced with placeholders. CV tailoring also hides your account name. Job fit rating does not hide names.
