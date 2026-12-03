# Full-Stack Developer Portfolio

A full-stack developer portfolio built with **Next.js**, **FastAPI**,
and **PostgreSQL**. It includes a public portfolio website, an admin
dashboard for managing portfolio content, AI-powered chat, and a contact
form.

## Live Demo

-   **Frontend:** https://atlas-portfolio-20ve.onrender.com/
-   **Backend API:** https://portfolio-backend-l4n2.onrender.com/
-   **Database:** Neon PostgreSQL

> The live services are hosted on Render using Docker. The PostgreSQL
> database is hosted separately on Neon.

## Tech Stack

### Frontend

-   Next.js
-   React
-   TypeScript
-   CSS
-   `react-markdown` for rendering AI chat responses

### Backend

-   Python
-   FastAPI
-   SQLAlchemy
-   Alembic
-   PostgreSQL driver: Psycopg 3
-   Pydantic / email validation
-   Argon2 password hashing through `pwdlib`
-   Session-based admin authentication using an HTTP-only cookie
-   SlowAPI rate limiting
-   Resend email service
-   OpenRouter API for AI chat

### Infrastructure and Services

-   PostgreSQL hosted on Neon
-   Docker and Docker Compose
-   Render for frontend and backend hosting
-   GitHub for source control and deployment workflow

## Features

### Public Website

-   Displays portfolio projects and project details.
-   Supports featured projects.
-   Displays technical skills.
-   Provides an AI chat interface that can answer questions using
    portfolio information.
-   Provides a contact form that sends messages through Resend.
-   Loads project images from the FastAPI image endpoint.

### Admin Dashboard

-   Admin sign-in and sign-out.
-   Session-based authentication.
-   Manage portfolio projects.
-   Manage technical skills.
-   Manage project images through image uploads.
-   Manage site settings, including the contact email.
-   Admin-only access for content creation, editing, and deletion.

### Backend and Security

-   Public API access for portfolio content.
-   Admin-protected management endpoints.
-   Password hashing with Argon2.
-   HTTP-only session cookie.
-   Session versioning to invalidate older sessions.
-   CORS configuration for local development and the deployed frontend.
-   Contact endpoint rate limiting and honeypot protection.
-   Image upload validation for JPEG, PNG, and WebP files, with a 5 MB
    upload limit.

## Project Structure

``` text
Nextjs-FastAPI-PostgreSQL-portfolio/
├── frontend/                 # Next.js application
│   ├── src/
│   │   ├── app/              # App Router pages and routes
│   │   └── lib/              # Frontend API utilities
│   ├── Dockerfile
│   └── package.json
├── backend/                  # FastAPI application
│   ├── main.py               # API application and endpoints
│   ├── database.py           # Database configuration
│   ├── models.py             # SQLAlchemy models
│   ├── schemas.py            # Pydantic schemas
│   ├── alembic/              # Database migrations
│   ├── Dockerfile
│   └── requirements.txt
├── compose.yaml              # Local Docker Compose configuration
├── .env.local                # Local environment variables (not committed)
└── README.md
```

> The exact contents of folders may evolve as the project develops.

## Requirements

Install the following tools before running the project locally:

-   Git
-   Node.js and npm
-   Python
-   Docker Desktop (for Docker-based development)
-   A Neon PostgreSQL database
-   API credentials for OpenRouter and Resend if you want to use AI chat
    and email delivery

## Environment Variables

Do not commit secrets or environment files to GitHub. Keep `.env.local`
and other secret-bearing files out of source control.

### Backend

Configure the backend environment with the values required by the
application:

  -----------------------------------------------------------------------
  Variable                            Purpose
  ----------------------------------- -----------------------------------
  `DATABASE_URL`                      Neon PostgreSQL connection string
                                      used by the application

  `DATABASE_URL_UNPOOLED`             Neon unpooled connection string
                                      used by database migration
                                      configuration

  `SESSION_SECRET_KEY`                Secret used to sign admin session
                                      cookies

  `OPENROUTER_API_KEY`                API key for OpenRouter AI chat

  `OPENROUTER_MODEL`                  OpenRouter model identifier

  `RESEND_API_KEY`                    API key for sending contact-form
                                      emails
  -----------------------------------------------------------------------

Use the actual values from your own accounts. Never put real credentials
in this README.

### Frontend

The frontend uses:

  -----------------------------------------------------------------------
  Variable                            Purpose
  ----------------------------------- -----------------------------------
  `NEXT_PUBLIC_API_URL`               Backend API base URL used by
                                      browser-side requests

  `API_SERVER_URL`                    Backend API base URL used by
                                      server-side frontend requests,
                                      where configured
  -----------------------------------------------------------------------

For local development, the API URL normally points to
`http://localhost:8000`. For production, use the deployed backend URL.

## Local Development

### 1. Clone the repository

``` bash
git clone https://github.com/Atlas1022/Nextjs-FastAPI-PostgreSQL-portfolio.git
cd Nextjs-FastAPI-PostgreSQL-portfolio
```

### 2. Configure environment variables

Create the required local environment configuration. Do not copy secrets
into tracked files.

Make sure the backend has the database connection strings and required
service keys. Configure the frontend API URL to point to the local
FastAPI server.

### 3. Start the backend

Open a terminal:

``` bash
cd backend
python -m venv .venv
```

Activate the virtual environment.

**Windows PowerShell:**

``` powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

``` bash
pip install -r requirements.txt
```

Run database migrations:

``` bash
alembic upgrade head
```

Start FastAPI:

``` bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

The backend API will be available at:

-   http://localhost:8000
-   Interactive API documentation: http://localhost:8000/docs

### 4. Start the frontend

Open another terminal:

``` bash
cd frontend
npm install
npm run dev
```

The frontend will be available at:

-   http://localhost:3000

## Run with Docker Compose

From the repository root, make sure Docker Desktop is running and the
environment configuration required by the Compose file is present.

Build and start the containers:

``` bash
docker compose up --build
```

Stop the containers:

``` bash
docker compose down
```

View running containers:

``` bash
docker compose ps
```

View logs:

``` bash
docker compose logs -f
```

The local services are normally available at:

-   Frontend: http://localhost:3000
-   Backend: http://localhost:8000

Check the current `compose.yaml` before running Docker because the
frontend build arguments and backend URL may be configured for either
local development or a deployed backend.

## API Overview

The API is served by FastAPI. Important endpoint groups include:

  ----------------------------------------------------------------------------
  Endpoint                                 Purpose
  ---------------------------------------- -----------------------------------
  `GET /api/health/db`                     Check database connectivity

  `GET /api/projects`                      Retrieve public portfolio projects

  `GET /api/projects/{project_id}/image`   Retrieve a project's stored image

  `POST /api/admin/login`                  Admin sign-in

  `GET /api/admin/me`                      Verify the current admin session

  `POST /api/admin/logout`                 Admin sign-out

  `POST /api/contact`                      Submit a contact message

  `POST /api/ai/chat`                      Send a message to the portfolio AI
                                           chat
  ----------------------------------------------------------------------------

Additional admin endpoints are used by the dashboard to manage projects,
skills, images, and site settings. See the FastAPI documentation at
`/docs` for the currently registered routes.

## Database and Migrations

The project uses PostgreSQL on Neon and SQLAlchemy for database access.
Alembic manages schema migrations.

Apply existing migrations:

``` bash
cd backend
alembic upgrade head
```

Check the current migration revision:

``` bash
alembic current
```

Create a new migration after changing SQLAlchemy models:

``` bash
alembic revision --autogenerate -m "describe the schema change"
```

Review generated migration files before applying them. Always back up
important production data before applying schema changes.

## Image Handling

Project images are uploaded through the admin dashboard and stored in
PostgreSQL as binary data. The public image endpoint is:

``` text
GET /api/projects/{project_id}/image
```

Supported upload formats are JPEG, PNG, and WebP. The backend enforces a
maximum upload size of 5 MB.

The image endpoint returns cache headers so browsers can reuse images
instead of downloading them on every visit. Image loading time can still
depend on backend response latency, database access, and whether the
browser already has the image cached.

## Deployment

The current production architecture is:

``` text
Visitor's browser
       |
       v
Render: Next.js frontend
       |
       v
Render: FastAPI backend
       |
       v
Neon: PostgreSQL database
```

Both frontend and backend are deployed as Docker-based Render web
services. The database remains on Neon.

For production deployment:

1.  Push the tested changes to the working Git branch.
2.  Open a pull request from the working branch into `main`.
3.  Merge the pull request after review.
4.  Render deploys the connected `main` branch.
5.  Check the Render deployment events and logs.
6.  Verify the frontend, backend health endpoint, project list, admin
    login, AI chat, and contact form.

### Production URLs

  Service              URL
  -------------------- ---------------------------------------------------
  Portfolio frontend   https://atlas-portfolio-20ve.onrender.com/
  FastAPI backend      https://portfolio-backend-l4n2.onrender.com/
  Database             Neon PostgreSQL (connection details kept private)

## Admin Authentication Notes

Admin authentication uses a signed session cookie with the following
security properties:

-   HTTP-only cookie.
-   Secure cookie in production over HTTPS.
-   `SameSite=None` for the separately hosted frontend and backend.
-   Session expiration configured by the backend.
-   Session versioning supports invalidating older sessions.

The production frontend origin must be included in the backend CORS
allowlist, and credentialed requests must be enabled. Do not expose
session cookies, passwords, signing keys, or API keys in screenshots,
logs, issues, or source control.

## Git Workflow

The project's development workflow uses:

``` text
temporary branch
      |
      v
GitHub pull request
      |
      v
main branch
      |
      v
Render deployment
```

Example commands:

``` bash
git switch temporary
git pull origin temporary
git add .
git commit -m "Describe the change"
git push origin temporary
```

Then create and merge a pull request from `temporary` into `main` on
GitHub.

## Troubleshooting

### Frontend cannot reach the backend

-   Check `NEXT_PUBLIC_API_URL` and `API_SERVER_URL`.
-   Confirm the backend service is live.
-   Check the backend CORS allowlist for the frontend origin.
-   Inspect the browser Network and Console tabs.

### Admin login succeeds but dashboard authentication fails

-   Check the `/api/admin/login` response and its `Set-Cookie` header.
-   Check whether `/api/admin/me` includes the session cookie in its
    request.
-   For the separately hosted production frontend and backend, the
    session cookie must use `SameSite=None; Secure`.
-   Ensure frontend requests use `credentials: "include"` and backend
    CORS allows credentials.

### Images load slowly

-   Inspect image requests in Chrome DevTools → Network.
-   Compare **Waiting for server response (TTFB)** with **Content
    Download** in the Timing tab.
-   Check whether repeat visits show `200 OK (from disk cache)`.
-   Check image dimensions and file sizes before changing the image
    storage implementation.

### Docker cannot connect to the Docker engine

-   Start Docker Desktop.
-   Wait until the Docker engine is running.
-   Retry the Docker Compose command.

### Database connection problems

-   Verify the Neon connection strings in the environment configuration.
-   Check the backend health endpoint:
    `https://portfolio-backend-l4n2.onrender.com/api/health/db`
-   Do not share database connection strings or credentials.

## Security

-   Never commit `.env.local`, API keys, database URLs, session secrets,
    or credentials.
-   Use HTTPS in production.
-   Keep admin routes protected by backend authentication; frontend
    route protection alone is not sufficient.
-   Keep dependencies updated and review security-related changes.
-   Back up production database data before migrations or destructive
    operations.

## License

Add a license before distributing or reusing this project. Until a
license is added, all rights remain with the copyright holder.
