# First Java CRUD – REST API Extension

**Student ID:** `72997` | **Partner ID:** `73959` | **Stack:** Java 21, Spring Boot 3, Maven

## Description
Spring Boot REST API for managing customers (in-memory storage) with CRUD operations, name filtering, HTTP status codes (`200`, `201`, `204`, `400`, `404`), and a statistics endpoint added via cross-repository Pull Request.

## How to Run
    git clone https://github.com/vistula-72997/First-Java-CRUD-REST.git
    cd First-Java-CRUD-REST
    ./mvnw spring-boot:run

Server runs at `http://localhost:8080`.

## Endpoints
* `GET /api/customers` — get all customers (`?name=John` for filtering)
* `GET /api/customers/{id}` — get customer by ID
* `POST /api/customers` — create customer (`{"firstName":"Alex","lastName":"Brown","email":"alex@example.com"}`)
* `PUT /api/customers/{id}` — update customer
* `DELETE /api/customers/{id}` — delete customer
* `GET /api/customers/statistics` — get total customer count and contributor ID

## Screenshots (`doc/`)
* **DELETE (`204`) & Errors (`404` / `400`):** ![DELETE and Errors](doc/01-delete-errors.png)
* **Error Handling (`404` / `400`):** ![Errors](doc/02-errors.png)
* **Statistics Endpoint (`200 OK`):** ![Statistics](doc/03-statistics.png)

## Pull Requests
* **Incoming PR (from `73959`):** https://github.com/vistula-72997/First-Java-CRUD-REST/pull/1
* **Outgoing PR (to `73959`):** https://github.com/vistula-team-project-73959/Java-Crud-Rest/pull/1