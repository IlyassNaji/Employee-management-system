# Employee Management System (Spring Boot + React)

A full-stack CRUD application for managing employees: a Spring Boot 3 REST API backed by MySQL and a React (Vite) single-page frontend.

> **Context:** learning project to practice a layered Spring Boot backend (controller, service, repository, DTO, mapper) consumed by a React client.

## Features

- Create, read, update and delete employees (first name, last name, email).
- List all employees, fetch one by ID.
- DTO + mapper layer so JPA entities are never exposed directly.
- Custom `ResourceNotFound` exception when an employee ID does not exist.
- Database schema created and updated automatically by Hibernate (`ddl-auto=update`).

## API

Base URL: `http://localhost:8081/api/employees`

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/` | Create an employee |
| `GET` | `/` | List employees |
| `GET` | `/{id}` | Get one employee |
| `PUT` | `/{id}` | Update an employee |
| `DELETE` | `/{id}` | Delete an employee |

```bash
curl -X POST http://localhost:8081/api/employees \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Sara","lastName":"Alami","email":"sara@example.com"}'
```

## Architecture

```mermaid
flowchart LR
    FE[React 18 + Vite<br/>axios, React Router, Bootstrap] -- REST/JSON --> C
    subgraph Spring Boot 3.3
        C[employeController] --> S[employeService]
        S --> M[employeMapper<br/>DTO and entity]
        S --> R[JPA repository]
    end
    R --> DB[(MySQL: employees)]
```

## Tech stack

| Layer | Tools |
| --- | --- |
| Backend | Java 21, Spring Boot 3.3 (Web, Data JPA), Hibernate, MySQL Connector/J, Maven wrapper |
| Frontend | React 18, Vite 5, React Router 6, axios, Bootstrap 5, ESLint |

## Run locally

Backend (port 8081), with a MySQL database named `employe`:

```bash
# set spring.datasource.username / password in src/main/resources/application.properties
./mvnw spring-boot:run          # Windows: mvnw.cmd spring-boot:run
```

Frontend:

```bash
cd frontend
npm install
npm run dev
```

> **Note:** the React source folder (`frontend/src`) is not in the repository yet; only the Vite configuration is. Until it is added, use the API directly (curl, Postman).

## Screenshots

| Employee list | Add / edit form |
| --- | --- |
| _screenshot placeholder_ | _screenshot placeholder_ |

## Security notes

- Spring Data JPA uses parameterized queries, so the API is not exposed to SQL injection.
- Not production-ready as is:
  - no authentication (Spring Security);
  - CORS open to all origins (`@CrossOrigin("*")`);
  - no input validation (`@Valid`, `@Email`);
  - database credentials in `application.properties` (use environment variables);
  - SQL debug logging enabled.
