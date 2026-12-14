# Java Backend Career Restart

An independent Java 21 and Spring Boot backend engineering project built around a financial transaction REST API. It demonstrates relational persistence, caching, asynchronous messaging, consumer idempotency, failure handling and automated testing. The repository also contains Java, DSA and SQL practice exercises.

## Implemented capabilities

| Area | Implementation |
| --- | --- |
| REST API | Transaction creation and retrieval, Bean Validation, structured errors |
| Persistence | Spring Data JPA, MySQL, Flyway, repository abstraction and database uniqueness |
| Security | Stateless HTTP Basic authentication, BCrypt, in-memory demo users |
| Caching | Redis cache-aside reads, JSON serialization, 30-minute TTL and database fallback |
| Messaging | Kafka producer and consumer, transaction ID partition key, persistent event ID deduplication |
| Reliability | Atomic consumer deduplication and audit writes, bounded retries and dead-letter routing |
| Testing | JUnit 5, Mockito, MockMvc, H2, Testcontainers and JaCoCo |

## Architecture

```mermaid
flowchart LR
    C[REST client] --> S[Spring Security]
    S --> A[Transaction controller]
    A --> T[Transaction service]
    T --> R[Repository / JPA adapter]
    R --> DB[(MySQL transactions)]
    T -. Read by ID .-> Cache[(Redis cache)]
    T --> P[Kafka publisher]
    P --> K[transaction-events]
    K --> L[Kafka listener / handler]
    L --> E[Event processing service]
    E --> D[(Processed events + audit)]
    L -. Failure recovery .-> DLT[transaction-events-dlt]
```

This is a single Spring Boot learning application with logical producer and consumer boundaries, not a deployed multi-service system. The transaction database and consumer audit tables are represented separately to illustrate their responsibilities.

### Reliability decisions

- The database unique constraint is the final guard against duplicate transaction IDs. Confirmed duplicate creation returns HTTP 409.
- Kafka uses `transactionId` as the record key for partition-local ordering; `eventId` is the stable consumer deduplication identity.
- `processed_events` and `transaction_event_audit` are written in one local database transaction. Sequential redelivery is suppressed and a failed audit write rolls back the deduplication record.
- Retryable consumer failures use three retries with delays of 1, 2 and 4 seconds. Exhausted failures are routed to `transaction-events-dlt` on the corresponding partition. Invalid Bean Validation events are tested to reach the DLT without business-handler execution.
- Redis is an optimization rather than the source of truth. Cache failures fall back to the database, at the cost of additional latency and database load.

## REST API

| Method | Endpoint | Behavior |
| --- | --- | --- |
| POST | `/transactions` | 201 created, 400 invalid input, 409 duplicate |
| GET | `/transactions/{transactionId}` | 200 found, 400 invalid ID, 404 missing |
| GET | `/transactions/account/{accountId}` | 200 with matching transactions or empty array; no ordering guarantee |

All transaction endpoints require authentication. Example request body for `POST /transactions`:

```json
{
  "id": "TXN-123",
  "accountId": "ACC-1111",
  "amount": 35000.00,
  "type": "CREDIT",
  "description": "Monthly Savings"
}
```

## Technology stack

Java 21 · Spring Boot 3.5 · Spring MVC · Spring Data JPA · Spring Security · Spring Cache · Spring Kafka · MySQL · H2 · Redis · Apache Kafka · Flyway · Maven · Docker / Docker Compose · JUnit 5 · Mockito · MockMvc · Testcontainers · JaCoCo

## Run the tests

Prerequisites: JDK 21, Maven and a running Docker engine for Testcontainers.

```bash
mvn clean test
```

The tests cover API validation and security, persistence, Redis serialization/cache hits and error handling, Kafka publisher-to-consumer flow, duplicate suppression, transactional rollback, retry policy and DLT metadata. The retry policy is tested separately from observable broker integration behavior.

Latest recorded JaCoCo baseline (August 2026 project milestone; not a live CI badge):

| Metric | Coverage |
| --- | ---: |
| Line | 87.4% |
| Branch | 77% |
| Instruction | 82% |

Generate and inspect the report at `target/site/jacoco/index.html` after running tests.

## Local development

Start the infrastructure services from the repository root:

```bash
docker compose up -d mysql redis kafka
```

Run the application on the host with the JPA profile (Bash example):

```bash
export DB_URL=jdbc:mysql://localhost:3306/transaction_db
export DB_USERNAME=app_user
export DB_PASSWORD=app_password
mvn spring-boot:run -Dspring-boot.run.profiles=jpa
```

The application uses port 8080. The bundled database and in-memory user credentials are local demonstration values only; do not expose this setup to the public internet. MySQL must be ready before application startup. Host-side instructions are based on the supplied configuration and have not been rerun for this documentation update. The full containerized application setup needs Kafka networking/readiness verification (see limitations).

## Repository layout

- `src/main/java/com/prateek/learning/transaction/` — REST API, service, persistence and configuration
- `src/main/java/com/prateek/learning/kafka/` — event production, consumption, processing and persistence
- `src/main/java/com/prateek/learning/common/` — shared exception handling
- `src/main/resources/db/migration/` — Flyway migrations
- `src/test/` — unit and integration tests
- `notes/` — learning notes and exercises; Java and DSA exercises also live under the source tree

## Known limitations and next engineering improvements

- The producer publishes after the repository save call, inside the service transaction; the database and Kafka publication are not atomic. Transactional outbox is planned, not implemented.
- Sequential duplicate delivery is suppressed, but graceful handling of the true concurrent deduplication insert race is still pending.
- Malformed JSON/raw-byte DLT serializer recovery is not yet hardened or proven by integration tests.
- Authentication is a local demo; persisted account ownership authorization and JWT are not implemented.
- The bundled Compose app configuration needs Kafka bootstrap address, broker listener and dependency-readiness verification before claiming a working full-stack container deployment.
- No production deployment, production load benchmark or exactly-once delivery guarantee is claimed.

For detailed implementation notes and the earlier project progression, see [technical documentation](docs/technical-notes.md).
