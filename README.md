# Task Management API

![Conceptual task API flow](docs/cover.png)

A Spring Boot learning project that exposes a small REST API to manage to-do tasks with descriptions and completion status, backed by MySQL.

## Features and API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/tasks` | List tasks |
| POST | `/api/tasks` | Create a task |
| PUT | `/api/tasks/{id}` | Update a task |
| DELETE | `/api/tasks/{id}` | Delete a task |
| GET | `/hello` | Basic application response |

A task includes an auto-generated ID, a description, and a boolean completion flag. The API uses Spring Web, Spring Data JPA and a task repository.

## Quick start

Requirements: Java 17, Maven or the Maven wrapper, and MySQL.

```bash
git clone https://github.com/MUHAMMEDJINANC/todo.git
cd todo/todo/todo
mvn spring-boot:run
```

Before running, create a local MySQL database named `todo` and supply your local database credentials via environment variables or an ignored local configuration. The application uses the Spring Boot default port unless locally overridden.

Example request:

```bash
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"description":"Review REST API design","completed":false}'
```

## Technology

Java 17 · Spring Boot 3.4 · REST API · Spring Data JPA · MySQL · Maven

This is a learning/demo repository, not a production service. The existing source uses the `com.akshayacodes.todo` namespace, which is preserved. The API is documented from the checked-in controller; it was not executed during this documentation update.
