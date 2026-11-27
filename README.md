# GoQueue

GoQueue is a distributed background job queue written in Go. It exposes a REST API for submitting and inspecting jobs, while separate worker processes claim and execute jobs stored in PostgreSQL.

This project demonstrates a layered Go service, concurrent workers, PostgreSQL job claiming with `FOR UPDATE SKIP LOCKED`, retry handling with exponential backoff and jitter, and recovery of jobs left running after a worker stops. Email and payment handlers are simulations; webhook delivery is simulated as well, so this is a portfolio and learning project rather than a production payment or notification service.

## Features

- Separate API and worker services, with a configurable worker pool (`MAX_WORKERS`).
- PostgreSQL persistence and atomic job claiming to coordinate concurrent workers.
- Four queues: `default`, `email`, `payment`, and `webhook`, with queue-specific payload validation.
- Failed-job retries with exponential backoff and jitter, plus a janitor that requeues jobs with expired locks.
- Goose-managed database migrations and unit and PostgreSQL integration tests.
- Health endpoints for the API (`/health`) and worker (`:8081/health`).

## Quick start

### Requirements

- Go 1.25+
- Docker with Docker Compose
- Make

### Run the services

```bash
git clone https://github.com/joshua-sajeev/goqueue.git
cd goqueue
cp deployments/.env.example deployments/.env
# Edit deployments/.env if needed, then start PostgreSQL, the API, and a worker.
make up
```

The API listens on `http://localhost:8080`. The development Compose setup runs database migrations when the API starts. Check readiness with:

```bash
curl http://localhost:8080/health
```

### Submit and inspect a job

The example uses the `email` queue. Its handler simulates sending and returns a result; it does not send a real email.

```bash
curl -X POST http://localhost:8080/jobs/create \
  -H 'Content-Type: application/json' \
  -d '{
    "queue": "email",
    "payload": {
      "to": "user@example.com",
      "subject": "Hello",
      "body": "Welcome!"
    }
  }'

# Use the job ID returned by the create request.
curl http://localhost:8080/jobs/1
curl 'http://localhost:8080/jobs?queue=email'
```

The create endpoint returns the submitted job data; use the listed or retrieved job to see its persisted status and result.

## Project structure

```text
cmd/                 API and worker entry points
internal/app/        Service wiring and lifecycle
internal/job/        Job API, service, and validation
internal/worker/     Worker loop and queue handlers
internal/pool/       Worker pool and stuck-job janitor
internal/storage/    PostgreSQL repository
migrations/          Goose SQL migrations
test/integration/    PostgreSQL integration tests and benchmarks
```

## Common commands

```bash
make up              # Start API, worker, and PostgreSQL
make down            # Stop services
make logs            # Tail all service logs
make migrate-status  # Show migration status
make test            # Run Go tests
make bench           # Run Go benchmarks
make help            # Show all Make targets
```

## Testing

```bash
go test ./...                             # Unit and package tests
go test -coverprofile=coverage.out ./...  # Collect coverage
go test ./test/integration/... -v         # PostgreSQL integration tests (Docker required)
go test -run=NONE -bench=. -benchmem ./test/integration  # Integration benchmarks
```

## Configuration and security

PostgreSQL connection settings are required in `deployments/.env`; see [`deployments/.env.example`](./deployments/.env.example). `MAX_WORKERS` defaults to 10. The API currently has no authentication, so run it only in a trusted local or development environment.

## Documentation

- [API reference](./docs/API.md)
- [Architecture](./docs/ARCHITECTURE.md)
- [Development guide](./docs/DEVELOPMENT.md)
- [Troubleshooting](./docs/ERRORS.md)
- [Benchmarks](./docs/BENCHMARKS.md)

## License

MIT; see [LICENCE](./LICENCE).
