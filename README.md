# Roadbook API

[![CI](https://github.com/elliaschabloz/roadbook-api/actions/workflows/ci.yml/badge.svg)](https://github.com/elliaschabloz/roadbook-api/actions/workflows/ci.yml)

REST API to plan and track trips. Built as a hands-on project to practice modern Java backend development.

## Tech stack

- Java 21, Spring Boot 4, Maven (wrapper)
- Spring Data JPA, PostgreSQL, Flyway migrations
- Bean Validation, RFC 7807 `ProblemDetail` error responses
- Tests: JUnit 5, Mockito, `@WebMvcTest`, Testcontainers
- OpenAPI / Swagger UI (springdoc)
- Docker (multi-stage build), Docker Compose
- GitHub Actions CI

## Quick start

Requirements: Docker.

```bash
docker compose -f compose.prod.yaml up --build
```

- API: http://localhost:8080/trips
- Swagger UI: http://localhost:8080/swagger-ui.html
- Health: http://localhost:8080/actuator/health

## Development

Requirements: JDK 21, Docker.

```bash
./mvnw spring-boot:run   # starts PostgreSQL via Docker Compose automatically
./mvnw verify            # unit, web and integration tests (Testcontainers)
```

## API

| Method | Path | Description | Success |
|--------|------|-------------|---------|
| POST | `/trips` | Create a trip | 201 + `Location` |
| GET | `/trips` | List trips | 200 |
| GET | `/trips/{id}` | Get a trip | 200 |
| PUT | `/trips/{id}` | Update a trip | 200 |
| DELETE | `/trips/{id}` | Delete a trip | 204 |

Errors follow RFC 7807: `400` with per-field details on validation failure, `404` when a trip does not exist.