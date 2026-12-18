# Distributed Job Processing Platform

Distributed job processing system created with **Java 17**, **Spring Boot**, **Redis**, and **PostgreSQL**. Jobs are submitted through REST API, processed with concurrent workers and are retried using exponential backoff until being put into a Dead Letter Queue (DLQ). Monitoring is provided with Prometeus and Grafana.

## Features

- Asynchronous queue using Redis that decouples jobs submission from jobs execution
- Configurable concurrent worker pool
- Distributed locking in order to prevent duplicates
- Job retrying with exponential backoff and Dead Letter Queue (DLQ) with requeue
- Jobs status, number of retries, result and history tracking via PostgreSQL
- Metrics, Grafana dashboards and Spring Boot Actuator health checks
- Unit, integration and load testing with GitHub Actions CI and JaCoCo code coverage

## Job Lifecycle

`PENDING → QUEUED → PROCESSING → COMPLETED`

On failure: `FAILED → RETRYING → PROCESSING`, and after retries are exhausted: `DEAD_LETTER_QUEUE`

## Architecture

![EduPulse Architecture](docs/architecture.png)

## Getting Started

```bash
git clone https://github.com/SrivastavSudiksha/<your-repo-name>.git
cd <your-repo-name>
cp .env.example .env
docker compose up -d
mvn spring-boot:run
```

API runs on `http://localhost:8080`, Prometheus on `:9090`, Grafana on `:3000`.

## API

- `POST /api/v1/jobs` submits a job
- `GET /api/v1/jobs/{jobId}` checks status
- `GET /api/v1/jobs/{jobId}/history` shows job history
- `GET /api/v1/dlq` lists DLQ jobs
- `POST /api/v1/dlq/{jobId}/requeue` requeues a DLQ job

## Testing

```bash
mvn test
mvn jacoco:report
```

## License

MIT
