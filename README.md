# ShopAPI — E-Commerce Backend

**A REST e-commerce backend in Java and Spring Boot: JWT authentication, role-based access, transactional and idempotent order processing, inventory locking and Stripe payments with verified webhooks.**

[![CI](https://github.com/yasirbilir06/mini-ecommerce/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/yasirbilir06/mini-ecommerce/actions/workflows/ci.yml)
![Java 17](https://img.shields.io/badge/Java-17-orange)
![Spring Boot 4.1](https://img.shields.io/badge/Spring%20Boot-4.1-brightgreen)
![MySQL 8.4](https://img.shields.io/badge/MySQL-8.4-blue)
![Stripe](https://img.shields.io/badge/Stripe-test%20mode-635bff)
![Tests](https://img.shields.io/badge/tests-114-success)

ShopAPI is a portfolio project. It focuses on the parts of an online shop that are easy to get
wrong: stock that is changed only under a database lock, client retries that must not create
duplicate orders, and payments that are confirmed only by a signed message from the payment
provider, never by the client.

> **Test mode only.** The Stripe integration is meant to be run with Stripe **test** keys
> (`sk_test_…`). Do not configure live keys for this project.

---

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Domain flows](#domain-flows)
- [REST API](#rest-api)
- [Getting started](#getting-started)
- [Configuration and profiles](#configuration-and-profiles)
- [Testing](#testing)
- [Security notes](#security-notes)
- [Roadmap](#roadmap)

---

## Features

- **Authentication** — registration and login; stateless JWT (HS256, 1 hour lifetime) sent as a `Bearer` token. Passwords are hashed with BCrypt.
- **Role-based authorization** — `USER` and `ADMIN` roles, enforced by URL rules and `@PreAuthorize` on endpoints.
- **Product catalogue** — public listing with pagination and sorting (whitelisted sort fields, page size capped at 100); admin-only create, update and delete.
- **Orders** — users create, list, view and cancel **their own** orders; admins move orders through a validated status lifecycle.
- **Inventory safety** — product rows are locked (`PESSIMISTIC_WRITE`) in ascending id order while stock is reserved or restored, which prevents overselling and lock-order deadlocks. Products and orders also carry `@Version` for optimistic locking.
- **Idempotent order creation** — a mandatory `Idempotency-Key` header. A retry with the same key and the same items returns the original order; the same key with different items is rejected with `409`.
- **Stripe PaymentIntents** — the amount is recalculated from the stored order lines, never taken from the client. Stripe calls run outside database locks and use a server-generated Stripe idempotency key, so a retried request does not create a second PaymentIntent.
- **Verified, idempotent webhooks** — `payment_intent.succeeded` events are signature-checked, recorded once per Stripe event id and cross-checked against the order (amount, currency, PaymentIntent id) before the order is marked paid.
- **Consistent error responses** — a global exception handler maps domain errors to `400`, `401`, `404`, `409` and `502` with a JSON body.
- **Operations** — readiness health check, OpenAPI / Swagger UI, multi-stage Docker image and a Docker Compose setup with MySQL.
- **Automated tests** — unit, web-layer and integration tests on H2 and on a real MySQL instance in CI.

## Tech stack

| Area | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 4.1.1 (Spring MVC, Spring Data JPA, Bean Validation, Actuator) |
| Security | Spring Security, JJWT 0.13 |
| Database | MySQL 8.4 (runtime), H2 (tests) |
| Payments | stripe-java 34.1 |
| API docs | springdoc-openapi 3.1 (Swagger UI) |
| Build | Maven (wrapper included) |
| Containers | Docker, Docker Compose |
| CI | GitHub Actions |

## Architecture

The application is a classic layered Spring Boot service.

```mermaid
flowchart TD
    Client["Client / Swagger UI"] -->|"HTTP + JWT"| Filter["JwtAuthenticationFilter<br/>+ SecurityFilterChain"]
    Stripe["Stripe"] -->|"signed webhook"| Controllers
    Filter --> Controllers["Controllers<br/>Auth · Product · Order · StripeWebhook · Admin"]
    Controllers --> Services["Services<br/>business rules, transactions"]
    Controllers -. errors .-> Handler["GlobalExceptionHandler"]
    Services --> Repos["Spring Data JPA repositories"]
    Services -->|"PaymentIntent API"| Stripe
    Repos --> DB[("MySQL")]
```

| Package | Responsibility |
|---|---|
| `controller` | REST endpoints, request validation, HTTP status codes |
| `service` | Business logic and transaction boundaries (`*Transaction` classes hold short, separate transactions) |
| `repository` | Spring Data JPA repositories, including locking queries |
| `model` | JPA entities and enums (`Order`, `OrderItem`, `Product`, `User`, `StripeWebhookEvent`, …) |
| `dto` | Request and response objects |
| `mapper` | Entity ↔ DTO conversion |
| `config` | Security, JWT filter, OpenAPI, Stripe client, development admin bootstrap |
| `exception` | Domain exceptions and the global exception handler |

### Project structure

```text
mini-ecommerce/
├── .github/workflows/ci.yml        # build and test on every push and pull request
├── compose.yaml                    # app + MySQL 8.4
├── Dockerfile                      # multi-stage build (Maven → JRE 17)
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/yasir/miniecommerce/
    │   │   ├── config/             # SecurityConfig, StripeConfig, OpenApiConfig, ...
    │   │   │   └── security/       # JwtAuthenticationFilter, JwtAuthenticationEntryPoint
    │   │   ├── controller/
    │   │   ├── dto/
    │   │   ├── exception/
    │   │   ├── mapper/
    │   │   ├── model/
    │   │   ├── repository/
    │   │   └── service/
    │   └── resources/
    │       ├── application-example.properties   # template for application.properties
    │       ├── application-dev.properties
    │       └── application-prod.properties
    └── test/
        ├── java/com/yasir/miniecommerce/        # unit, web and integration tests
        └── resources/
            ├── application-test.properties       # H2
            └── application-mysql-test.properties # real MySQL
```

## Domain flows

### Order creation

Order creation runs in one database transaction. The idempotency key is written first, so
concurrent requests with the same key collide on a unique index before any stock is touched.

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant API as OrderController
    participant S as OrderService
    participant T as OrderCreationTransaction
    participant DB as MySQL

    U->>API: POST /api/orders (Idempotency-Key, items)
    API->>S: createOrder
    S->>DB: find order by (user, key)
    alt key already used
        S-->>U: same items: original order · different items: 409
    else new key
        S->>T: createOrder (new transaction)
        T->>DB: insert order (unique user + key)
        T->>DB: lock products in ascending id order
        T->>DB: check and decrement stock, save items and total
        T-->>U: 201 Created
    end
```

Details:

- Items are fingerprinted (SHA-256 of product ids and quantities) to detect a reused key with a different body.
- The key must be 1–128 visible ASCII characters; it is stored lower-cased and is scoped per user.
- If two requests race on the same key, the loser's transaction rolls back and the committed order is returned instead.
- Insufficient stock rolls back the whole order (`409`), so the same key can be retried later.

### Order status lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING: order created
    PENDING --> CONFIRMED: admin, or verified payment
    PENDING --> CANCELLED: user or admin
    CONFIRMED --> SHIPPED: admin
    CONFIRMED --> CANCELLED: user or admin
    SHIPPED --> DELIVERED: admin
    DELIVERED --> [*]
    CANCELLED --> [*]
```

Cancelling restores the reserved stock. While a payment is in progress (payment status
`PROCESSING`), the order cannot be cancelled (`409`).

### Payment with Stripe

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant API as ShopAPI
    participant DB as MySQL
    participant ST as Stripe

    U->>API: POST /api/orders/{id}/payment-intent
    API->>DB: lock own order, verify total, payment status PROCESSING
    API->>ST: create PaymentIntent (amount in cents, EUR, metadata orderId, idempotency key)
    ST-->>API: PaymentIntent id + client secret
    API->>DB: store PaymentIntent id
    API-->>U: paymentIntentId, clientSecret, amount, currency
    Note over U,ST: The client confirms the payment with Stripe using the client secret
    ST->>API: POST /api/stripe/webhook (payment_intent.succeeded, Stripe-Signature)
    API->>API: verify signature with webhook secret
    API->>DB: record event id once, mark PROCESSING
    API->>DB: lock order, check amount, currency and PaymentIntent id
    API->>DB: payment PAID, order CONFIRMED, event PROCESSED
    API-->>ST: 200 OK
```

- Currency is fixed to `EUR`. The amount is recomputed from the order lines and must convert exactly to cents.
- Calling the endpoint again for the same order reuses the stored PaymentIntent instead of creating a new one.
- If Stripe rejects the request definitively (invalid request, authentication error, missing key), the payment status becomes `FAILED`. Ambiguous failures such as timeouts leave it `PROCESSING`, so a retry reuses the same Stripe idempotency key.

### Webhook event handling

Every verified event is stored in `stripe_webhook_events` with a unique `event_id`:

```mermaid
stateDiagram-v2
    [*] --> RECEIVED
    RECEIVED --> PROCESSING
    PROCESSING --> PROCESSED: order confirmed
    PROCESSING --> REQUIRES_REVIEW: payment conflicts with order
    PROCESSING --> FAILED: other error
    FAILED --> PROCESSING: Stripe retry
    PROCESSING --> PROCESSING: stale for more than 5 min, retry
```

- Duplicate deliveries of a `PROCESSED` or `REQUIRES_REVIEW` event are acknowledged with `200` and not applied again.
- A payment that does not match the order (for example a cancelled order or a different amount) is parked as `REQUIRES_REVIEW` and acknowledged, so Stripe stops retrying and a person can look at it.
- Other errors mark the event `FAILED` and return an error status, so Stripe retries the delivery.
- Each processing attempt holds a random token; only the holder of the current token can complete the event.
- Event types other than `payment_intent.succeeded` are verified and acknowledged without changes.

## REST API

Interactive documentation: **Swagger UI** at
[http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)
(enabled in every profile except `prod`). Use the **Authorize** button with a JWT for protected
endpoints.

| Method | Path | Access | Description | Success |
|---|---|---|---|---|
| `POST` | `/api/auth/register` | public | Register a new user (role `USER`) | `200 OK` |
| `POST` | `/api/auth/login` | public | Log in and receive a JWT | `200 OK` |
| `GET` | `/api/products` | public | List products: `page` (default 0), `size` (default 10, max 100), `sort` (`id`, `name`, `price` or `stock`, optionally `,asc` or `,desc`) | `200 OK` |
| `GET` | `/api/products/{id}` | public | Get one product | `200 OK` |
| `POST` | `/api/products` | `ADMIN` | Create a product | `201 Created` |
| `PUT` | `/api/products/{id}` | `ADMIN` | Update a product | `200 OK` |
| `DELETE` | `/api/products/{id}` | `ADMIN` | Delete a product | `204 No Content` |
| `POST` | `/api/orders` | authenticated | Create an order; `Idempotency-Key` header required | `201 Created` |
| `GET` | `/api/orders` | authenticated | List the caller's own orders | `200 OK` |
| `GET` | `/api/orders/{id}` | owner | Get one of the caller's orders | `200 OK` |
| `PUT` | `/api/orders/{id}/cancel` | owner | Cancel an own `PENDING` or `CONFIRMED` order | `200 OK` |
| `PUT` | `/api/orders/{id}/status` | `ADMIN` | Change the status of any order | `200 OK` |
| `POST` | `/api/orders/{id}/payment-intent` | owner | Create or reuse a Stripe PaymentIntent | `200 OK` |
| `POST` | `/api/stripe/webhook` | Stripe signature | Receive Stripe events | `200 OK` |
| `GET` | `/api/admin/test` | `ADMIN` | Check admin access | `200 OK` |
| `GET` | `/actuator/health/readiness` | public | Readiness probe (see [Configuration](#configuration-and-profiles)) | `200 OK` |

"owner" means any authenticated user, limited to their own orders: another user's order id
returns `404`, not `403`, so the existence of other users' orders is not revealed.

### Example: log in and place an order

The commands below assume the app runs on `localhost:8080`. Admin accounts cannot be created
through the API; for local development, use the [development admin bootstrap](#development-admin).

**1. Register and log in**

```bash
curl -s -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"alice-password"}'
```

```json
{ "id": 2, "email": "alice@example.com", "role": "USER" }
```

```bash
TOKEN=$(curl -s -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"alice-password"}' \
  | sed -E 's/.*"token":"([^"]+)".*/\1/')
```

The login response has the form `{ "token": "<JWT>" }`. Log in the same way as the development
admin and store that token in `ADMIN_TOKEN`.

**2. Create a product** (admin token)

```bash
curl -s -X POST http://localhost:8080/api/products \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Mechanical Keyboard","price":89.90,"stock":25}'
```

**3. Browse products** (no token needed)

```bash
curl -s "http://localhost:8080/api/products?page=0&size=5&sort=price,asc"
```

**4. Place an order**

```bash
curl -s -X POST http://localhost:8080/api/orders \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"items":[{"productId":1,"quantity":2}]}'
```

```json
{
  "id": 1,
  "userEmail": "alice@example.com",
  "totalPrice": 179.80,
  "orderStatus": "PENDING",
  "items": [
    { "id": 1, "productId": 1, "productName": "Mechanical Keyboard", "quantity": 2, "price": 89.90 }
  ]
}
```

Sending the same request again with the **same** `Idempotency-Key` returns this order instead of
creating a second one. (`$(uuidgen)` generates a new key on every call; to try a retry, store
the key in a variable first.)

**5. Start the payment**

```bash
curl -s -X POST http://localhost:8080/api/orders/1/payment-intent \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "paymentIntentId": "pi_…",
  "clientSecret": "pi_…_secret_…",
  "amount": 179.80,
  "currency": "EUR",
  "paymentStatus": "PROCESSING"
}
```

The client secret is used by a Stripe client (for example Stripe.js) to confirm the payment.
The order becomes `CONFIRMED` with payment status `PAID` only after Stripe sends the signed
`payment_intent.succeeded` webhook.

### Errors

Domain errors return a JSON body:

```json
{ "status": 409, "message": "Yeterli stok yok: Mechanical Keyboard", "timestamp": "2026-01-15T10:42:07.123" }
```

Validation errors (`400`) add an `errors` object with one message per invalid field. Error
messages are currently written in Turkish.

| Status | When |
|---|---|
| `400 Bad Request` | invalid request body or parameters, missing or invalid `Idempotency-Key`, invalid webhook signature |
| `401 Unauthorized` | missing, invalid or expired JWT; wrong email or password at login |
| `403 Forbidden` | authenticated, but the role is not allowed (for example a `USER` calling an admin endpoint) |
| `404 Not Found` | product, order or user not found, including another user's order |
| `409 Conflict` | insufficient stock, invalid status transition, duplicate email, `Idempotency-Key` reused with different items, payment state conflict, concurrent update |
| `502 Bad Gateway` | Stripe is unreachable or not configured |

## Getting started

### Prerequisites

- Git
- Docker with Docker Compose (for the container setup and the MySQL tests)
- JDK 17 or newer to build and run outside Docker (CI uses Temurin 17)
- A Stripe account in **test mode**, and optionally the [Stripe CLI](https://docs.stripe.com/stripe-cli) for forwarding webhooks locally

### 1. Clone and create the configuration

```bash
git clone https://github.com/yasirbilir06/mini-ecommerce.git
cd mini-ecommerce
```

`src/main/resources/application.properties` is not committed (it is listed in `.gitignore`).
Create it from the template; the template contains no secrets, only placeholders that read
environment variables:

```bash
cp src/main/resources/application-example.properties src/main/resources/application.properties
```

Do this before building the Docker image as well, because the image is built from `src/`.

### 2. Create a `.env` file

Docker Compose reads `.env` from the project root. The file is ignored by Git; never commit it.

```dotenv
DB_PASSWORD=replace_with_a_strong_database_password
MYSQL_ROOT_PASSWORD=replace_with_a_strong_root_password
JWT_SECRET=replace_with_a_random_secret_of_at_least_32_bytes
STRIPE_SECRET_KEY=sk_test_replace_with_your_stripe_test_key
STRIPE_WEBHOOK_SECRET=whsec_replace_with_your_webhook_signing_secret
```

Replace every value. A random JWT secret can be generated with `openssl rand -base64 48`.
The application refuses to start if `JWT_SECRET` is shorter than 32 bytes or if
`STRIPE_WEBHOOK_SECRET` is empty.

### 3a. Run with Docker Compose

```bash
docker compose up --build
```

| Service | Address |
|---|---|
| API | `http://localhost:8080` |
| Swagger UI | [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html) |
| MySQL | `localhost:3307` (database `shopapi`, user `shopapi`) |

The app container waits for MySQL to be healthy and has its own healthcheck on
`/actuator/health/readiness`. Database data is kept in the `shopapi-mysql-data` volume.

```bash
docker compose down
```

`docker compose down` keeps the volume. `docker compose down -v` **deletes all database data**.

### 3b. Run without the app container

Start only MySQL from Compose (or use any MySQL 8 server you already have):

```bash
docker compose up -d mysql
```

Then run the application with Maven, setting the variables in your shell:

```bash
export DB_URL=jdbc:mysql://localhost:3307/shopapi
export DB_USERNAME=shopapi
export DB_PASSWORD=...            # same value as in .env
export JWT_SECRET=...
export STRIPE_SECRET_KEY=sk_test_...
export STRIPE_WEBHOOK_SECRET=whsec_...
./mvnw spring-boot:run
```

With the default profile, Hibernate creates and updates the schema (`ddl-auto=update`).

### Receiving Stripe webhooks locally

Stripe cannot reach `localhost` directly. With the Stripe CLI logged in to your **test mode**
account:

```bash
stripe listen --forward-to localhost:8080/api/stripe/webhook
```

The CLI prints a `whsec_…` signing secret. Use it as `STRIPE_WEBHOOK_SECRET` and restart the app.

### Development admin

New registrations always get the `USER` role. To get an admin account locally, start the app with
the `dev` profile and the bootstrap variables, for example in `.env`:

```dotenv
SPRING_PROFILES_ACTIVE=dev
BOOTSTRAP_ADMIN_ENABLED=true
BOOTSTRAP_ADMIN_EMAIL=admin@example.com
BOOTSTRAP_ADMIN_PASSWORD=replace_with_at_least_12_characters
```

On startup the admin user is created if it does not exist. The password must be at least 12
characters. If the email already belongs to a non-admin user, startup fails instead of silently
promoting that account.

## Configuration and profiles

| Profile | Activate with | Behaviour |
|---|---|---|
| default | nothing | MySQL via `DB_*`; Hibernate `ddl-auto=update`; Swagger UI enabled |
| `dev` | `SPRING_PROFILES_ACTIVE=dev` | Default behaviour plus the optional admin bootstrap |
| `prod` | `SPRING_PROFILES_ACTIVE=prod` | `ddl-auto=validate` (the schema must already exist), `open-in-view` off, API docs and Swagger UI disabled |
| `test` | tests only | In-memory H2 in MySQL mode, test-only secrets |
| `mysql-test` | tests only | Real MySQL test database, schema dropped and recreated (`create-drop`) |

### Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `DB_URL` | yes | JDBC URL, e.g. `jdbc:mysql://localhost:3307/shopapi`. Set by Compose for the app container. |
| `DB_USERNAME` | yes | Database user. Set to `shopapi` by Compose. |
| `DB_PASSWORD` | yes | Database password. Compose also uses it for the MySQL user. |
| `MYSQL_ROOT_PASSWORD` | Compose only | Root password of the MySQL container |
| `JWT_SECRET` | yes | HS256 signing secret, at least 32 bytes, random and unique |
| `STRIPE_SECRET_KEY` | yes | Stripe **test** secret key (`sk_test_…`). Without a valid key, payment endpoints return `502`. |
| `STRIPE_WEBHOOK_SECRET` | yes | Webhook signing secret (`whsec_…`) from the Stripe dashboard or `stripe listen` |
| `SPRING_PROFILES_ACTIVE` | no | `dev` or `prod` |
| `BOOTSTRAP_ADMIN_ENABLED` | no | `true` to enable the admin bootstrap (only with the `dev` profile) |
| `BOOTSTRAP_ADMIN_EMAIL` | with bootstrap | Email of the development admin |
| `BOOTSTRAP_ADMIN_PASSWORD` | with bootstrap | Password of the development admin, at least 12 characters |
| `MYSQL_TEST_DB_URL` | no | MySQL URL for the `mysql-test` profile; default `jdbc:mysql://localhost:3307/shopapi_test` |
| `MYSQL_TEST_DB_USERNAME` | no | Default `shopapi` |
| `MYSQL_TEST_DB_PASSWORD` | for MySQL tests | Password of the test database user |

The readiness endpoint `/actuator/health/readiness` is enabled in [`compose.yaml`](compose.yaml)
through `MANAGEMENT_*` variables. Outside Compose, set
`MANAGEMENT_ENDPOINT_HEALTH_PROBES_ENABLED=true` to expose it.

## Testing

The suite has **114 tests**:

| Group | Tests | Database |
|---|---|---|
| Unit tests with JUnit and Mockito (services, webhook event state machine, mapper, JWT filter, admin bootstrap, webhook controller) | 66 | none |
| Web slice tests (`@WebMvcTest` for auth and order controllers) | 6 | none |
| Spring Boot integration tests (context, security rules, products, order service) | 14 | H2 |
| MySQL integration tests (order service, webhook event transactions, webhook over HTTP) | 28 | MySQL |

Tests of note:

- `OrderServiceMySqlIntegrationTest` — on a real MySQL database: stock is rolled back when a later item is out of stock, a matching retry replays the order without reducing stock again, a reused key with other items is rejected, keys are scoped per user, and concurrent requests with the same key create only one order.
- `StripeWebhookHttpIntegrationTest` — webhook requests through the full HTTP and security stack: valid and invalid signatures, irrelevant event types, and no JWT required for the webhook.
- `StripeWebhookEventTransactionTest` and `StripeWebhookEventTest` — event registration, processing tokens and status transitions.

**Run the full suite.** The MySQL tests need a reachable test database. One way is a throwaway
container that matches the CI defaults:

```bash
docker run -d --name shopapi-test-mysql -p 3307:3306 \
  -e MYSQL_DATABASE=shopapi_test -e MYSQL_USER=shopapi \
  -e MYSQL_PASSWORD=test_password -e MYSQL_ROOT_PASSWORD=root_password \
  mysql:8.4
```

```bash
MYSQL_TEST_DB_PASSWORD=test_password ./mvnw clean verify
```

Port `3307` is also used by the Compose MySQL service, so stop one before starting the other.

> **Warning:** the `mysql-test` profile uses `ddl-auto=create-drop`. The configured test schema
> is dropped and recreated. Never point `MYSQL_TEST_DB_URL` at a database whose data you need.

**Run only the tests that do not need MySQL** (86 tests):

```bash
./mvnw test -Dtest='!OrderServiceMySqlIntegrationTest*,!StripeWebhookHttpIntegrationTest*,!StripeWebhookEventTransactionTest*' -Dsurefire.failIfNoSpecifiedTests=false
```

**Continuous integration:** [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs
`./mvnw clean verify` on Temurin 17 with a MySQL 8.4 service container for every push and pull
request.

## Security notes

- Never commit `.env`, an `application.properties` containing real values, JWT secrets or Stripe keys.
- Use Stripe **test** keys only. The Stripe secret key never leaves the server; clients only receive the PaymentIntent client secret.
- Payment success is accepted only from webhooks whose `Stripe-Signature` verifies against the signing secret.
- Use a long random `JWT_SECRET`; anyone who knows it can issue valid tokens.
- The development admin bootstrap only runs with the `dev` profile and must not be enabled in deployed environments.
- Deployed environments need HTTPS and proper secret management.

## Roadmap

Possible next steps, based on what the code does not cover yet:

- [ ] Versioned schema migrations (for example Flyway), so the `prod` profile (`ddl-auto=validate`) can create its schema
- [ ] Handle `payment_intent.payment_failed` and `payment_intent.canceled` webhooks (the `CANCELED` payment status is not used yet)
- [ ] Include `paymentStatus` in order responses
- [ ] Admin endpoints for listing all orders and for reviewing `REQUIRES_REVIEW` webhook events
- [ ] Refunds when a paid order is cancelled
- [ ] English error messages, or message keys with localization
