# ☁️ Cloud Security Posture Manager

Hey there! 👋 This is a backend service I built to manage **cloud security findings** — things like open S3 buckets, misconfigured firewalls, or exposed credentials. It's a Spring Boot 3 app with JWT auth, PostgreSQL, Redis caching, and even hooks into a Python AI service to help describe findings automatically.

It's production-ready but still simple enough to spin up on your laptop in a few minutes.

---

## 🤔 What does it actually do?

At its core, this app lets you:

- **Track security issues** found in your cloud environment (create, view, update, delete them)
- **Log in securely** with a JWT token so only authorized users can touch the data
- **Cache results in Redis** so repeated reads are lightning fast
- **Ask an AI** to describe a security record in plain English (with graceful fallback if the AI service is down)

Simple concept, solid implementation. Let's get it running.

---

## 🛠 What's under the hood

I kept the stack practical and modern:

- **Java 17** — because Java 8 is ancient history
- **Spring Boot 3.2.5** — the latest stable, with all the good stuff
- **Spring Security + JWT** — stateless auth, no sessions
- **PostgreSQL** — stores all security records
- **Redis** — caches the record list so we don't hammer the DB
- **Lombok** — no more boilerplate getters/setters/constructors
- **Maven** — straightforward dependency management

---

## 📁 How the code is organized

```
src/main/java/com/internship/tool/
│
├── CloudSecurityPostureManagerApplication.java   ← Start here
│
├── controller/       ← HTTP endpoints (what the outside world sees)
│   ├── SecurityRecordController.java
│   └── AuthController.java
│
├── service/          ← Business logic lives here
│   ├── SecurityService.java
│   └── AiServiceClient.java
│
├── repository/       ← Talks to the database
│   └── SecurityRecordRepository.java
│
├── entity/           ← Maps to the DB table
│   └── SecurityRecord.java
│
├── config/           ← Security, JWT, Redis setup
│   ├── SecurityConfig.java
│   ├── JwtUtil.java
│   ├── JwtAuthFilter.java
│   ├── RedisConfig.java
│   ├── AuthRequest.java
│   └── AuthResponse.java
│
└── exception/        ← Handles errors gracefully
    ├── GlobalExceptionHandler.java
    ├── ErrorResponse.java
    ├── ResourceNotFoundException.java
    └── BadRequestException.java
```

---

## 🚦 Before you start

Make sure you have these installed:

- **Java 17+** — [adoptium.net](https://adoptium.net) (OpenJDK works great)
- **Maven 3.8+** — [maven.apache.org](https://maven.apache.org)
- **PostgreSQL 15+** — [postgresql.org](https://www.postgresql.org/download)
- **Redis** — easiest on Windows is Docker (see below)

---

## 🐘 Setting up PostgreSQL

Open pgAdmin or a terminal and run:

```sql
CREATE DATABASE cspm_db;
GRANT ALL PRIVILEGES ON DATABASE cspm_db TO postgres;
```

That's it. The app will automatically create the `security_records` table the first time it starts — no migration scripts needed.

---

## 🟥 Getting Redis running on Windows

The simplest way is Docker:

```bash
docker run -d -p 6379:6379 --name redis redis:7-alpine
```

Then just verify it's alive:

```bash
redis-cli ping
# You should see: PONG
```

If you don't have Docker, Redis also works great on WSL2.

---

## ⚙️ Configuration

Everything lives in `src/main/resources/application.yml`. The defaults work for local development:

```yaml
# Database
DB_USERNAME: postgres
DB_PASSWORD: postgres

# Redis
REDIS_HOST: localhost
REDIS_PORT: 6379

# JWT - the secret is already pre-filled, but change it in production!
JWT_SECRET: 404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970
```

You can also pass these as environment variables instead of editing the file directly — whatever's more comfortable.

> ⚠️ **Remember** — change the JWT secret before deploying anywhere public!

---

## 🚀 Running it locally

```bash
# Step 1: Build the project (skip tests for now)
mvn clean install -DskipTests

# Step 2: Run it!
mvn spring-boot:run
```

If everything is healthy, you'll see:
```
Started CloudSecurityPostureManagerApplication on port 8080
```

Open your browser or Postman and hit **http://localhost:8080** 🎉

---

## 🔐 Logging in

The app ships with two built-in users for testing:

| Username | Password | Role |
|----------|----------|------|
| `admin` | `admin123` | ADMIN |
| `user` | `user123` | USER |

To get a token, just POST to `/auth/login`:

```http
POST http://localhost:8080/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "admin123"
}
```

You'll get back something like:

```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "username": "admin",
  "message": "Login successful"
}
```

Copy that token. You'll need it for every API call below — just stick it in the header:
```
Authorization: Bearer <your-token-here>
```

---

## 📋 API Reference

### 🔓 Auth endpoints (no token needed)

| Method | Path | What it does |
|--------|------|--------------|
| `POST` | `/auth/login` | Get your JWT token |
| `POST` | `/auth/register` | Register a new user *(demo only — resets on restart)* |

---

### 🔒 Security Records (token required)

| Method | Path | What it does | Status |
|--------|------|--------------|--------|
| `GET` | `/api/records` | Fetch all records *(cached in Redis)* | `200 OK` |
| `GET` | `/api/records/{id}` | Fetch one record | `200 OK` or `404` |
| `POST` | `/api/records` | Create a new finding | `201 Created` |
| `PUT` | `/api/records/{id}` | Update an existing record | `200 OK` |
| `DELETE` | `/api/records/{id}` | Remove a record | `204 No Content` |

---

### 📝 What a security record looks like

```json
{
  "name": "Open S3 Bucket",
  "description": "An S3 bucket is publicly accessible without authentication",
  "severity": "CRITICAL",
  "status": "OPEN"
}
```

**Severity options:** `LOW` · `MEDIUM` · `HIGH` · `CRITICAL`

**Status options:** `OPEN` · `IN_PROGRESS` · `RESOLVED` · `FALSE_POSITIVE`

---

## 🤖 The AI bit

There's an `AiServiceClient` that talks to a Python microservice at `http://localhost:5000/describe`. When it works, it generates a plain-English summary of a security finding — handy for reports.

**The important part:** if that Python service is down or unreachable, the app doesn't crash. It just returns a friendly fallback message and carries on. No drama.

---

## ⚡ Caching explained simply

- When you call `GET /api/records`, the result is saved in Redis for **10 minutes**
- The next caller gets the cached response — super fast, no DB hit
- Whenever you create, update, or delete a record, the cache is wiped so fresh data is served next time

---

## 🧪 Running the tests

The tests use an in-memory H2 database and skip Redis entirely — so you don't need PostgreSQL or Redis running to run them:

```bash
mvn test
```

---

## 🔧 Things that might go wrong (and how to fix them)

**`Connection refused` on port 5432**
→ PostgreSQL isn't running. Start the service and try again.

**`Connection refused` on port 6379**
→ Redis isn't running. Run `docker run -d -p 6379:6379 redis` and retry.

**`401 Unauthorized` on the API**
→ Your token expired (they last 24 hours). Just log in again at `/auth/login`.

**`403 Forbidden`**
→ You forgot to add the `Authorization: Bearer <token>` header to your request.

**Build fails with dependency errors**
→ Run `mvn clean install` first, then try again.

---

## 📌 A few notes for production

- Swap the in-memory users in `SecurityConfig` with a real database-backed `UserDetailsService`
- Set a strong, random `JWT_SECRET` — don't use the default one
- Switch `ddl-auto` from `update` to `validate` once your schema is stable
- Add proper rate limiting on the auth endpoints (e.g., with Spring's `HandlerInterceptor`)

---

## 💬 Questions?

Feel free to open an issue or reach out. Happy building! 🚀
