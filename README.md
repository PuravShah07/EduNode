# EduNode

> A secure course marketplace platform. Publish courses, protect videos and documents with per-file AES-256-CBC encryption, cache catalog reads with Redis, and verify Razorpay checkouts atomically.

![Architecture Diagram](./architecture.png)

---

## Features

- **JWT authentication & RBAC** with BCrypt password hashing and `@PreAuthorize` rules for `ROLE_LEARNER`, `ROLE_INSTRUCTOR`, and `ROLE_ADMIN`
- **AES-256-CBC content shielding** using a per-file 256-bit key and 16-byte `SecureRandom` IV, keeping encryption keys server-side
- **Upload security pipeline** with per-user rate limiting (`20 req/min`), extension/MIME/magic-byte checks, image EXIF stripping, and optional ClamAV (`zINSTREAM`) scanning
- **Storage quotas** capped at `50 MB` per file and `150 MB` total per course
- **Redis cache-aside catalog** with `10m` list/search TTL, `30m` detail TTL, and automatic cache eviction on course creation
- **Razorpay checkout verification** using server-side HMAC-SHA256 validation and `@Transactional` order, payment, enrollment, and earning writes
- **Learner progress & ratings** supporting direct free-course enrollment, `0–100%` progress tracking, and 1–5 star reviews
- **Instructor & Admin views** providing revenue/completion KPIs and `@EntityGraph` paginated administration
- **Automated backend CI/CD** building Docker images via GitHub Actions and deploying to AWS EC2 with Docker Compose

---

## Roles, Media & Routing

### Platform Roles

| Role | Capabilities | Primary Endpoints |
|------|--------------|-------------------|
| **Learner (`ROLE_LEARNER`)** | Search/sort courses, checkout with Razorpay, enroll in free courses, update progress/ratings, stream materials | `/courses/**`, `/payments/**`, `/enrollments/**` |
| **Instructor (`ROLE_INSTRUCTOR`)** | Create courses, upload/delete materials, view revenue and enrollment stats | `/courses`, `/courses/my-courses`, `/courses/{id}/materials`, `/courses/instructor/dashboard` |
| **Admin (`ROLE_ADMIN`)** | Browse paginated lists of instructors, learners, and enrollments | `/admin/instructors`, `/admin/learners`, `/admin/enrollments` |

### Supported Media & Validation

| Material Type | Extensions | Magic-Byte Check | Upload Protections |
|---------------|------------|------------------|--------------------|
| **Video (`VIDEO`)** | `.mp4` | `ftyp` (`66747970`) | 50 MB/file, 150 MB/course, ClamAV scan, AES-256-CBC |
| **Document (`PDF`)** | `.pdf` | `%PDF` (`25504446`) | Dangerous-extension blocklist, ClamAV scan, AES-256-CBC |
| **Document (`DOC`)** | `.docx` | ZIP (`504B0304`) | Dangerous-extension blocklist, ClamAV scan, AES-256-CBC |
| **Image (`OTHER`)** | `.jpg`, `.jpeg`, `.png` | `FFD8FF` / `89504E47` | Client resize (`1920px` max), server EXIF strip (`ImageIO`), AES-256-CBC |

### Frontend and Backend Routing

The React client defaults to `VITE_API_BASE_URL=/api_proxy`:

```text
Local dev (frontend/vite.config.js):
  /api_proxy/*  ->  http://localhost:8080/*    (strips /api_proxy)

Hosted SPA (frontend/vercel.json):
  /api_proxy/*  ->  <backend-origin>/*
  /auth/*       ->  <backend-origin>/auth/*
  /api/*        ->  <backend-origin>/api/*
  /*            ->  /index.html                (SPA fallback)
```

### Current Scope

- **Startup JWT Key**: `JwtUtil` generates a fresh HS256 key at JVM startup; restarting the backend invalidates active tokens.
- **In-Memory Rate Limiter**: `RateLimiterService` stores token buckets in a local `ConcurrentHashMap` (per backend instance).
- **ClamAV Optional**: `MalwareScanner` skips scanning (`app.security.clamav.enabled=false`) unless a ClamAV daemon is configured on port `3310`.
- **Docker Compose Scope**: `docker-compose.yml` defines `db` (MySQL 8.0) and `backend`; Redis and ClamAV are configured externally.
- **Temp Decryption Files**: Playback decrypts ciphertext into ephemeral `.tmp` files and deletes them when the response `InputStream` closes.
- **Authenticated API**: `SecurityConfig` permits `/auth/**` publicly; all other routes require a valid JWT.

---

## Tech Stack

![Tech Stack](https://go-skill-icons.vercel.app/api/icons?i=java,spring,react,vite,tailwind,mysql,redis,docker,githubactions)

| Layer | Technology |
|-------|------------|
| **Frontend** | React 19, Vite 8, React Router 7, Tailwind CSS 3, Framer Motion, Axios, Lucide React |
| **Backend** | Spring Boot 4.0.3, Java 17, Spring Security, Spring Data JPA / Hibernate |
| **Auth** | Stateless HS256 JWT (`jjwt` 0.11.5, 24h TTL), `BCryptPasswordEncoder` |
| **Cache** | Redis (`LettuceConnectionFactory` with SSL, Jackson JSON serialization) |
| **Database** | MySQL 8.0 |
| **Media Storage** | Cloudinary (`cloudinary-http5` 2.4.0, `raw` type) + Local fallback (`uploads/`) |
| **Cryptography** | Java JCE `AES/CBC/PKCS5Padding` (256-bit key + 16-byte IV) |
| **Payments** | Razorpay Java SDK (`razorpay-java`), HMAC-SHA256 signature verification |
| **Load Testing** | k6 |
| **CI/CD & Runtime** | Docker, Docker Compose, GitHub Actions |

---

## Core Services

### Authentication & RBAC

Configured in `SecurityConfig`, `JwtAuthenticationFilter`, `JwtUtil`, and `WebConfig`:

- Stateless session policy (`SessionCreationPolicy.STATELESS`)
- Accepts JWTs via `Authorization: Bearer <token>` header or `token` query parameter
- Method-level RBAC via `@EnableMethodSecurity` and `@PreAuthorize`
- Disables static `/uploads/**` mapping so stored files are only served through authorized endpoints

### Course Catalog & Caching

Handled by `CourseController` and `CourseService`:

- Keyword search across course title and instructor name, with sorting (`price_asc`, `price_desc`, `latest`)
- Caches catalog lists in `courses` (`10m` TTL) and single courses in `course` (`30m` TTL)
- Evicts `courses` (`@CacheEvict(..., allEntries = true)`) when a course is created

### Media Encryption & Storage

Implemented in `CourseMaterialService`, `CryptoUtils`, `RateLimiterService`, `MalwareScanner`, and `FileStorageService`:

- Rate-limits uploads to `20` requests/min/user (refilling `1` token every `3` seconds)
- Rejects dangerous/double extensions (`.exe`, `.php`, `.js`, `.sh`, `.bat`, `.jsp`, `.asp`)
- `@Primary` `CloudinaryFileStorageServiceImpl` encrypts and uploads blobs as `resource_type: "raw"`, or falls back to `uploads/{courseId}/{uuid}.{ext}` when Cloudinary is unconfigured
- Streams decrypted content (`inline` or `?download=true` attachment) only to enrolled learners or the course instructor

### Checkout, Enrollments & Analytics

Managed by `PaymentService`, `RazorpayService`, `EnrollmentService`, `InstructorService`, and `AdminService`:

- Blocks duplicate enrollments/orders and redirects free courses to `POST /enrollments/courses/{courseId}`
- Converts INR prices to paise for Razorpay order creation and verifies signatures inside `@Transactional`
- Records `Payment`, `Enrollment`, and `InstructorEarning` on success, or marks `Order`/`Payment` as `FAILED` on invalid signatures
- Uses `@EntityGraph` on `EnrollmentRepository` to avoid N+1 queries on admin and instructor views

### React Frontend

Built in `frontend/` with role-tailored views:

- **`/`**: Landing page with an interactive cipher demo widget
- **`/courses`, `/courses/:id`**: Debounced (`300ms`) search/sort, inline media viewer, progress/rating controls, and Razorpay modal checkout
- **`/dashboard`**: Role-based workspace for instructor KPIs/course creation or learner enrollments
- **`/admin`**: Paginated tabs for instructors, learners, and enrollments

---

## Request Flow

### Encrypted Upload Flow

```text
Instructor -> POST /courses/{courseId}/materials
  -> Ownership + RateLimiter (20 req/min/user)
  -> Size (<= 50MB) + Extension + MIME & Magic-Byte Check
  -> MalwareScanner (ClamAV :3310 if enabled)
  -> EXIF Strip (Images) + Course Quota (<= 150MB)
  -> CryptoUtils (AES-256-CBC) -> Cloudinary (raw) / Local Disk
  -> Save metadata + key/IV -> MySQL
```

### Playback & Decryption Flow

```text
Learner -> GET /courses/materials/{materialId}/file
  -> JwtAuthenticationFilter + Enrollment Check
  -> Fetch ciphertext (Cloudinary or /uploads/)
  -> CryptoUtils.decryptStream(key, iv) -> Ephemeral .tmp file
  -> HTTP stream response -> Delete .tmp on close()
```

### Razorpay Checkout Flow

```text
Learner -> POST /payments/order/courses/{courseId} -> Razorpay API -> PENDING Order
Learner -> Razorpay Modal -> POST /payments/verify
                               |
                      HMAC-SHA256 Check
                       /              \
                   Valid             Invalid
                     |                  |
        Order=COMPLETED + Payment   Order=FAILED + Payment
        + Enrollment + Earning      + 400 Bad Request
```

---

## Getting Started

### Prerequisites

- **JDK 17+** and Maven (or `./mvnw`)
- **Node.js 18+** and `npm`
- **MySQL 8.0** and **Redis** (SSL-enabled by default)
- **Razorpay** key pair and optional **Cloudinary** credentials
- **Docker** & **Docker Compose v2** (optional)

### Environment Variables

Reference templates: [application.example.properties](./backend/coursemaketplace/src/main/resources/application.example.properties), [docker-compose.example.yml](./docker-compose.example.yml), and [frontend/.env.example](./frontend/.env.example).

| Setting | Purpose |
|---------|---------|
| `PORT` | Backend server port (default `8080`) |
| `CORS_ALLOWED_ORIGINS` | Allowed frontend origins (default `http://localhost:5173`) |
| `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` | MySQL JDBC connection and credentials |
| `spring.data.redis.host`, `port`, `password`, `ssl.enabled` | Redis cache connection (also mapped via `REDIS_*` in Docker Compose example) |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Optional Cloudinary media storage credentials |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | Razorpay order and signature verification keys |
| `app.security.clamav.enabled`, `host`, `port` | Optional ClamAV toggle (`false` by default) and target (`localhost:3310`) |
| `VITE_API_BASE_URL` | Frontend API prefix (default `/api_proxy`) |

### Local Development

1. **Create the MySQL database:**

```sql
CREATE DATABASE course_marketplace;
```

2. **Start the backend:**

Copy `backend/coursemaketplace/src/main/resources/application.example.properties` to `application.properties`, add your MySQL, Redis, Cloudinary, and Razorpay values, and run:

```bash
cd backend/coursemaketplace
./mvnw spring-boot:run
```

3. **Start the frontend:**

```bash
cd frontend
cp .env.example .env
npm ci
npm run dev
```

Open `http://localhost:5173`. Vite forwards `/api_proxy/*` requests to `http://localhost:8080`.

### Docker Compose

Create `docker-compose.yml` from [docker-compose.example.yml](./docker-compose.example.yml) with your credentials, then run:

```bash
docker compose up -d
docker compose ps
```

### CI/CD Pipeline

Pushes to `main` touching `backend/**` trigger [deploy.yml](./.github/workflows/deploy.yml) to build the Docker image, push it to Docker Hub, and update the containers on AWS EC2 via SSH.

---

## Testing

```bash
# Backend context test (requires configured DB and Redis)
cd backend/coursemaketplace
./mvnw test

# Frontend lint and production build
cd frontend
npm run lint
npm run build
```

### Load Benchmark (k6)

[load-test.js](./backend/coursemaketplace/k6/load-test.js) tests `GET /courses` at **100 VUs for 60s** with thresholds `http_req_duration p(95) < 300ms`, `http_req_failed < 1%`, and `courses_duration p(95) < 250ms`:

```bash
k6 run -e BASE_URL=http://localhost:8080 -e TOKEN=<YOUR_JWT> backend/coursemaketplace/k6/load-test.js
```

---

## Project Structure

```text
EduNode/
├── .github/workflows/             # Backend CI/CD (Docker Hub -> AWS EC2)
├── backend/coursemaketplace/      # Spring Boot 4.0.3 API (Java 17)
│   ├── k6/                        # Load test benchmark (load-test.js)
│   ├── src/main/java/com/purav/coursemaketplace/
│   │   ├── config/                # Security, Redis, Cloudinary, Razorpay, Web
│   │   ├── controller/            # REST API controllers
│   │   ├── dto/                   # Request & response models
│   │   ├── entity/                # JPA entities
│   │   ├── exception/             # Global exception handling
│   │   ├── repository/            # Spring Data JPA repositories
│   │   ├── security/              # JWT, rate limiter & ClamAV scanner
│   │   ├── service/               # Business logic & storage providers
│   │   └── util/                  # AES-256-CBC stream cipher (CryptoUtils)
│   ├── src/main/resources/        # Configuration template
│   ├── src/test/java/             # Spring Boot context tests
│   ├── Dockerfile                 # Multi-stage Maven + Temurin 17 JRE image
│   └── pom.xml                    # Maven dependencies
├── frontend/                      # React 19 + Vite 8 SPA
│   ├── src/api/                   # Axios client & API modules
│   ├── src/components/            # Shared UI components
│   ├── src/pages/                 # Route pages & dashboards
│   ├── vercel.json                # Production proxy rewrites & SPA fallback
│   └── vite.config.js             # Local /api_proxy dev proxy
├── architecture.excalidraw        # Editable Excalidraw source
├── architecture.png               # System architecture diagram
├── docker-compose.example.yml     # Container orchestration template
└── README.md
```
