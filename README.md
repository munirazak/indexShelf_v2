# IndexShelf API

Spring Boot library API for borrower registration, login, and book circulation (search, borrow, return), with JWT-based authentication.

**Borrowers and credentials** live in the sibling service **UserManagement** (`http://localhost:8082`). IndexShelf **registers**, **logs in**, and **lists** borrowers by calling UserManagement over REST (with an internal API key). `GET /api/borrowers` on IndexShelf requires `SUPER_ADMIN`; UserManagement itself is not a public client entry point.

Book **registration / catalog / borrow-return persistence** lives in **BookManagement** (`http://localhost:8081`). IndexShelf calls BookManagement over REST for book data.

**Maven coordinates:** `com.kopibru:indexShelf`  
**Base package:** `com.kopibru.librarysystem`  
**Port:** `8080`

## Prerequisites

- Java 17+
- Maven 3.8+
- Running **UserManagement** (port `8082`) and **BookManagement** (port `8081`) for full flows



## Why PostgreSQL?

Borrower and book data stay consistent in PostgreSQL, owned by UserManagement and BookManagement. IndexShelf is a JWT-aware API gateway over those services.

PostgreSQL was chosen because:

- **Relational domain** — borrowers/credentials in UserManagement; book details and copies in BookManagement
- **Strong consistency** — borrow/return need atomic updates so only one member can hold a given copy at a time
- **Concurrent safety** — row-level locking (`SELECT … FOR UPDATE`) is used when borrowing; PostgreSQL handles this reliably
- **Spring Boot + Docker fit** — well supported by JPA/Hibernate and easy to run via Docker Compose for local and CI/CD demos

MySQL would also work for this scale. The important choice is a relational store with transactions; PostgreSQL is a solid, common default for that in modern Spring Boot projects.

## Assumptions

Assumptions for requirements **not explicitly stated** in the task brief are listed below, grouped by topic.

### Data models


| Topic                             | Assumption                                                                                                                                                    |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Borrower primary key              | Owned by **UserManagement**. Surrogate `id` (`BIGSERIAL`). Business key `libraryId` remains unique and is supplied by the client on registration.             |
| Borrower credentials              | Owned by **UserManagement** (`borrower_credentials`: `username`, BCrypt-hashed `password`), linked to `borrowers.id` with `ON DELETE CASCADE`.                |
| Borrower email                    | Must be present and syntactically valid (`@Email`). Duplicate emails are allowed unless they share the same `libraryId`.                                      |
| Book unique id                    | Interpreting “Book” for borrow/return as a **physical copy**. Unique id is `book_copy.id` (string, client-supplied).                                          |
| ISBN + title + author             | Stored once in `book_detail` (ISBN is the primary key of that table).                                                                                         |
| Multiple copies of same ISBN      | Implemented as multiple `book_copy` rows sharing the same ISBN, each with its own unique `id`.                                                                |
| Same ISBN rule                    | If an ISBN already exists, a new copy is allowed only when title **and** author match the existing `book_detail`; otherwise registration is rejected (`409`). |
| Different ISBN, same title/author | Allowed — treated as different books (separate `book_detail` rows), per the brief.                                                                            |




### Auth (JWT)


| Topic                    | Assumption                                                                                                                                                                                 |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Login                    | IndexShelf `POST /api/auth/login` proxies to UserManagement. JWT subject is `libraryId`; claim `role` carries `SUPER_ADMIN` / `ADMIN` / `LIBRARIAN` / `BORROWER`. Both services share `JWT_SECRET`. |
| Password storage         | UserManagement hashes passwords with BCrypt; never returned in API responses.                                                                                                              |
| Borrow / return identity | Taken from the JWT (`Authorization: Bearer …`), not from the request body — prevents acting as another borrower.                                                                           |
| Public endpoints         | `POST /api/auth/login`, `POST /api/borrowers` are unauthenticated. `GET /api/borrowers`, `GET /api/books`, `POST /api/books`, and `POST /api/books/from-file` require JWT with role `SUPER_ADMIN` (IndexShelf validates, then forwards to UserManagement / BookManagement with internal API keys). Borrow/return require any valid JWT. |
| Multiple tokens          | Stateless JWTs: logging in again issues a new token; existing unexpired tokens remain valid until `app.jwt.expiration-ms`.                                                                 |




### Register borrower / register book


| Topic                     | Assumption                                                                                                                                            |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Duplicate borrower        | Registering an existing `libraryId` or `username` is rejected (`409`) by UserManagement.                                                              |
| Registration payload      | Client sends `libraryId`, `name`, `email`, `username`, and `password` (min 8 chars). Optional `role`: `ADMIN` \| `LIBRARIAN` \| `BORROWER` (default `BORROWER`). `SUPER_ADMIN` is created only by UserManagement one-time bootstrap. IndexShelf and UserManagement both accept `POST /api/borrowers`. |
| List borrowers            | IndexShelf only for clients (`GET /api/borrowers`, `SUPER_ADMIN` JWT). Forwards to UserManagement with internal API key; direct public UserManagement access without the key is rejected (`401`). |
| Duplicate book copy id    | Registering an existing `book_copy.id` is rejected (`409`).                                                                                           |
| Book registration payload | Client sends `id`, `isbn`, `title`, and `author` in one request; the system creates/reuses `book_detail` and creates a new `book_copy`.               |
| Default copy status       | New copies are `AVAILABLE` (created by BookManagement).                                                                                               |
| Book registration         | Public edge on **IndexShelf**: `POST /api/books` and `POST /api/books/from-file` (SUPER_ADMIN JWT). Forwards to BookManagement with internal API key. Direct BookManagement `/api/**` access without the key is rejected (`401`). |




### List books


| Topic                 | Assumption                                                                                                                                |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| “All books”           | Means all **copies** (`book_copy`), joined with title/author/ISBN from `book_detail`.                                                     |
| Status filter         | Optional query `?status=all|available|borrowed` (default `all`). Not required by the brief; added so borrowers can find available copies. |
| Hide borrower on list | `GET /api/books` does **not** return `libraryId`, even for borrowed copies (privacy / list clarity).                                      |




### Borrow / return (authenticated borrower)


| Topic                    | Assumption                                                                                                    |
| ------------------------ | ------------------------------------------------------------------------------------------------------------- |
| Required inputs          | Body requires only `bookId`. Borrower is the authenticated `libraryId` from the JWT.                          |
| Borrower must exist      | Unknown `libraryId` (token subject) → `404`.                                                                  |
| Book copy must exist     | Unknown `bookId` → `404`.                                                                                     |
| Borrow only if available | Borrow is allowed only when status is `AVAILABLE`; otherwise `409`.                                           |
| One borrower per copy    | A copy stores at most one `library_id` while borrowed; status becomes `BORROWED`.                             |
| Concurrent borrows       | Pessimistic DB locking ensures only one successful borrow of the same `bookId` at a time.                     |
| Return ownership         | Return is allowed only if the copy is `BORROWED` **by that same** authenticated `libraryId`; otherwise `409`. |
| After return             | Status set to `AVAILABLE` and `library_id` cleared.                                                           |
| Status naming            | Used `AVAILABLE` / `BORROWED` (not specified in the brief).                                                   |




### API & platform (beyond the brief)


| Topic                    | Assumption                                                                                                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Style                    | RESTful JSON over HTTP; Spring Boot 3 + Spring Security.                                                                                                           |
| Persistence              | IndexShelf has no database. UserManagement and BookManagement use PostgreSQL (`book_catalogue`).                                                                   |
| Validation / errors      | Bean validation on inputs; consistent JSON error body with appropriate HTTP status codes.                                                                          |
| Environments             | `dev` / `prod` Spring profiles; prod DB credentials via environment variables. JWT secret via `JWT_SECRET` / `app.jwt.secret`.                                     |
| Containerization / CI/CD | Docker, Docker Compose, and GitHub Actions are implementation choices to demonstrate declarative containerization and CI/CD — not stated in the library API brief. |




## Run



### Option A — Local (Maven)

```bash
# Dev profile (default) — UserManagement and BookManagement should already be running
mvn spring-boot:run

# Prod profile
mvn spring-boot:run -Dspring-boot.run.profiles=prod
```



### Option B — Docker Compose (app + Postgres)

```bash
docker compose up --build
```

This starts:

- PostgreSQL on host port `5435` (container still uses `5432`)
- Library API on port `8080` (`prod` profile)

Stop with `docker compose down` (add `-v` to also remove the DB volume).

Base URL: `http://localhost:8080`

### Port and profile (local vs GCP)

| Setting | Local default | Production / GCP |
|---------|---------------|------------------|
| Port | `8080` (`PORT` unset) | Set env `PORT` (Cloud Run sets this, often `8080`) |
| Profile | `dev` | Set env `SPRING_PROFILES_ACTIVE=prod` |

`application.properties` uses:

```properties
server.port=${PORT:8080}
spring.profiles.active=${SPRING_PROFILES_ACTIVE:dev}
```

On GCP (Cloud Run), configure env vars such as:

- `SPRING_PROFILES_ACTIVE=prod`
- `PORT` — leave to Google, or set explicitly
- `JWT_SECRET` — same value as UserManagement
- `BOOKMANAGEMENT_BASE_URL` — Cloud Run URL of BookManagement (e.g. `https://book-management-....run.app`)
- `INTERNAL_API_KEY` — shared secret with BookManagement (`X-Internal-Api-Key`); required for IndexShelf → BookManagement calls
- `USERMANAGEMENT_INTERNAL_API_KEY` — shared secret with UserManagement (`X-Internal-Api-Key`); required for IndexShelf → UserManagement calls (falls back to `INTERNAL_API_KEY` if unset)
- `USERMANAGEMENT_BASE_URL` — Cloud Run URL of UserManagement (e.g. `https://user-management-....run.app`)

IndexShelf has **no database** / Cloud SQL. Do **not** bake `prod` into the JAR; override with env vars at deploy time.

### Tests and coverage

```bash
# Run unit tests and generate JaCoCo coverage report
mvn test

# Enforce minimum line coverage (80% of measured classes)
mvn verify
```

Coverage report: `target/site/jacoco/index.html`

### CI/CD (GitHub Actions)

Declarative pipeline in `.github/workflows/ci.yml`:

1. On push/PR to `main`: run `mvn verify` (tests + coverage gate)
2. On push to `main`: build and publish the Docker image to GitHub Container Registry (`ghcr.io`)

Pull the published image (after a successful push to `main`):

```bash
docker pull ghcr.io/<your-github-username>/indexshelf:latest
```



### Profiles


| Profile         | Config                                                                                      |
| --------------- | ------------------------------------------------------------------------------------------- |
| `dev` (default) | Calls `http://localhost:8081` (BookManagement) and `http://localhost:8082` (UserManagement) |
| `prod`          | Override with `BOOKMANAGEMENT_BASE_URL`, `USERMANAGEMENT_BASE_URL`, `JWT_SECRET`            |



| JWT setting                                   | Config                          |
| --------------------------------------------- | ------------------------------- |
| `app.jwt.secret` / `JWT_SECRET`               | Signing key (min 32 characters) |
| `app.jwt.expiration-ms` / `JWT_EXPIRATION_MS` | Token lifetime (default 1 hour) |


IndexShelf does not own a database. Start UserManagement and BookManagement first so borrower and book APIs are available.

---



## Auth



### Login

`POST /api/auth/login` (public)

```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "alice",
    "password": "password123"
  }'
```

**Response:** `200 OK`

```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "libraryId": "LIB-001",
  "username": "alice"
}
```

Use the token on protected endpoints:

```bash
-H "Authorization: Bearer <token>"
```

Invalid credentials → `401 Unauthorized`.

---



## Borrowers



### Register borrower

`POST /api/borrowers` (public)

Proxies registration to UserManagement, which creates the borrower and hashed credentials in one transaction. UserManagement `/api/**` requires the internal API key; prefer this IndexShelf endpoint for clients.

```bash
curl -X POST http://localhost:8080/api/borrowers \
  -H "Content-Type: application/json" \
  -d '{
    "libraryId": "LIB-001",
    "name": "Alice Tan",
    "email": "alice@example.com",
    "username": "alice",
    "password": "password123",
    "role": "BORROWER"
  }'
```

`role` is optional (`ADMIN` \| `LIBRARIAN` \| `BORROWER`; default `BORROWER`). `SUPER_ADMIN` is bootstrap-only in UserManagement.

**Response:** `201 Created` (password is never returned)

```json
{
  "id": 1,
  "libraryId": "LIB-001",
  "name": "Alice Tan",
  "email": "alice@example.com",
  "role": "BORROWER"
}
```



### List borrowers

`GET /api/borrowers` (**SUPER_ADMIN JWT required**)

IndexShelf validates `SUPER_ADMIN`, then forwards to UserManagement with the internal API key.

```bash
curl http://localhost:8080/api/borrowers \
  -H "Authorization: Bearer <super-admin-token>"
```

---



## Books

Book **catalog ownership** is in **BookManagement** (`http://localhost:8081`), but those APIs are **internal only**.
Callers must send header `X-Internal-Api-Key` (env `INTERNAL_API_KEY`, shared with IndexShelf). IndexShelf adds this header automatically.

Public/borrower-facing book APIs are on **IndexShelf** (`http://localhost:8080`):

- `GET|POST http://localhost:8080/api/books` — list/register (SUPER_ADMIN JWT)
- `POST http://localhost:8080/api/books/from-file` — import from `.txt`/`.dat` (SUPER_ADMIN JWT)
- `POST http://localhost:8080/api/books/borrow|return` — borrow/return (any JWT)

Do not call BookManagement `/api/**` from clients without the internal key (including `/from-file`).

### Search / list books

`GET /api/books?status={all|available|borrowed}` (**SUPER_ADMIN JWT required**)

IndexShelf validates `SUPER_ADMIN`, then forwards to BookManagement. `libraryId` is not returned on this endpoint.

```bash
# All books (default)
curl http://localhost:8080/api/books \
  -H "Authorization: Bearer <super-admin-token>"

# Available only
curl "http://localhost:8080/api/books?status=available" \
  -H "Authorization: Bearer <super-admin-token>"
```

### Register a book

`POST /api/books` (**SUPER_ADMIN JWT required**)

IndexShelf validates `SUPER_ADMIN`, then forwards to BookManagement `POST /api/books`.

```bash
curl -X POST http://localhost:8080/api/books \
  -H "Authorization: Bearer <super-admin-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "BOOK-001",
    "isbn": "978-0134685991",
    "title": "Effective Java",
    "author": "Joshua Bloch"
  }'
```

### Import books from file

`POST /api/books/from-file` (**SUPER_ADMIN JWT required**)

IndexShelf validates `SUPER_ADMIN`, then forwards the multipart file to BookManagement (with `X-Internal-Api-Key`). Direct calls to `http://localhost:8081/api/books/from-file` without that key return `401`.

```bash
curl -X POST http://localhost:8080/api/books/from-file \
  -H "Authorization: Bearer <super-admin-token>" \
  -F "file=@sample-books.txt"
```

### Borrow a book

`POST /api/books/borrow` (requires JWT)

Uses the authenticated borrower’s `libraryId` from the token. Book must be `AVAILABLE`. Uses a DB row lock so only one borrower can take the same book id at a time.

```bash
curl -X POST http://localhost:8080/api/books/borrow \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "bookId": "BOOK-001"
  }'
```

**Response:** `200 OK`

```json
{
  "id": "BOOK-001",
  "isbn": "978-0134685991",
  "title": "Effective Java",
  "author": "Joshua Bloch",
  "status": "BORROWED",
  "libraryId": "LIB-001"
}
```



### Return a book

`POST /api/books/return` (requires JWT)

Book must be borrowed by the authenticated `libraryId`. Sets status to `AVAILABLE` and clears `libraryId`.

```bash
curl -X POST http://localhost:8080/api/books/return \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "bookId": "BOOK-001"
  }'
```

**Response:** `200 OK`

```json
{
  "id": "BOOK-001",
  "isbn": "978-0134685991",
  "title": "Effective Java",
  "author": "Joshua Bloch",
  "status": "AVAILABLE"
}
```

---



## Typical flow

1. Register a borrower → `POST http://localhost:8080/api/borrowers`
2. Login → `POST http://localhost:8080/api/auth/login` (save the `token`; SUPER_ADMIN for admin ops)
3. List borrowers (SUPER_ADMIN) → `GET http://localhost:8080/api/borrowers`
4. List / register books (SUPER_ADMIN) → `GET|POST http://localhost:8080/api/books`
5. List available books → `GET http://localhost:8080/api/books?status=available`
6. Borrow → `POST http://localhost:8080/api/books/borrow` (with Bearer token)
7. Return → `POST http://localhost:8080/api/books/return` (with Bearer token)

---



## Error responses


| HTTP  | When                                                                                           |
| ----- | ---------------------------------------------------------------------------------------------- |
| `400` | Validation failed, invalid status, bad book file                                               |
| `401` | Missing/invalid JWT, or bad login credentials                                                  |
| `404` | Borrower or book copy not found                                                                |
| `409` | Duplicate borrower/username/book, book not available, invalid return, concurrent lock conflict |


Example:

```json
{
  "timestamp": "2026-08-02T10:00:00Z",
  "status": 409,
  "error": "Book copy with id 'BOOK-001' is not available"
}
```

Validation errors also include `fieldErrors`.

---



## Data model (summary)


| Table                  | Owner          | Fields                                                                                                    |
| ---------------------- | -------------- | --------------------------------------------------------------------------------------------------------- |
| `borrowers`            | UserManagement | `id` (PK), `library_id` (unique), `name`, `email`, `role` (`SUPER_ADMIN` via one-time bootstrap only; registration: `ADMIN` \| `LIBRARIAN` \| `BORROWER`, default `BORROWER`) |
| `borrower_credentials` | UserManagement | `id` (PK), `borrower_id` (FK → `borrowers.id`, cascade delete), `username` (unique), `password` (BCrypt hash) |
| `book_detail`          | BookManagement | `isbn`, `title`, `author`                                                                                 |
| `book_copy`            | BookManagement | `id`, `isbn`, `status` (`AVAILABLE` | `BORROWED`), `library_id` (nullable)                                |


---



## Containerization & CI/CD (declarative)


| File                       | Purpose                                                       |
| -------------------------- | ------------------------------------------------------------- |
| `Dockerfile`               | Multi-stage build of the Spring Boot JAR into a runtime image |
| `docker-compose.yml`       | Declares app + Postgres services                              |
| `.github/workflows/ci.yml` | CI (test/coverage) and CD (publish image to GHCR)             |


