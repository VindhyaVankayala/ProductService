# 🛒 Product Service

A RESTful **Product Catalog microservice** built with **Java 17** and **Spring Boot 3**. It exposes CRUD APIs for products, uses a pluggable service layer so the same endpoints can be backed by an **external API (FakeStore)** or a **MySQL database**, and manages the schema with **Flyway** migrations.

The project also serves as a hands-on deep dive into **Spring Data JPA / Hibernate**: entity relationships, all four JPA inheritance strategies, fetch types, cascade types and derived queries. It is tested with **JUnit 5, Mockito and MockMvc**.

![Java](https://img.shields.io/badge/Java-17-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.1.5-brightgreen?logo=springboot)
![MySQL](https://img.shields.io/badge/MySQL-8-blue?logo=mysql)
![Flyway](https://img.shields.io/badge/Flyway-9.20-red?logo=flyway)
![Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven)
![Tests](https://img.shields.io/badge/Tests-JUnit5%20%7C%20Mockito%20%7C%20MockMvc-25A162)

---

## ✨ Highlights

- **Clean layered architecture**: Controller → Service interface → Repository / third-party client, with DTOs keeping API contracts separate from persistence models.
- **Strategy pattern for data sources**: `ProductService` has two implementations, chosen with Spring's `@Qualifier` / `@Primary`, so the data source can be swapped without touching the controller.
  - `FakeStoreProductService` calls the public [FakeStore API](https://fakestoreapi.com) through `RestTemplate`.
  - `SelfProductServiceImpl` reads from MySQL through Spring Data JPA (in progress).
- **Externalised configuration**: API base URL and paths are injected with `@Value` from `application.properties`.
- **Relational data model with UUID primary keys** (stored as `BINARY(16)`), plus `@OneToOne`, `@ManyToOne`, `@OneToMany` and `@ManyToMany` relationships.
- **Versioned schema migrations** with Flyway (`V1__`, `V2__schemaChanges`).
- **Derived JPA query methods** such as `findAllByPrice_ValueBetween` and `findAllByTitleLike`.
- **Unit and slice tests** with Mockito mocks and `@WebMvcTest` + `MockMvc` for the web layer.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    Client([HTTP Client]) -->|REST / JSON| C[ProductController]
    C --> S{{ProductService<br/>interface}}
    S -->|"@Qualifier(FakeStoreProductService)"| F[FakeStoreProductService]
    S -->|"@Qualifier(SelfProductService)"| J[SelfProductServiceImpl]
    F -->|RestTemplate| API[(FakeStore API)]
    J --> R[Spring Data JPA Repositories]
    R --> DB[(MySQL)]
    FW[Flyway migrations] --> DB
```

---

## 📡 API Endpoints

Base path: `/products`

| Method   | Endpoint          | Description              |
|----------|-------------------|--------------------------|
| `GET`    | `/products`       | Get all products         |
| `GET`    | `/products/{id}`  | Get a product by ID      |
| `POST`   | `/products`       | Create a new product     |
| `PUT`    | `/products/{id}`  | Update a product by ID   |
| `DELETE` | `/products/{id}`  | Delete a product by ID   |

**Sample response: `GET /products/1`**

```json
{
  "id": 1,
  "title": "Fjallraven - Foldsack No. 1 Backpack, Fits 15 Laptops",
  "price": 109.95,
  "category": "men's clothing",
  "description": "Your perfect pack for everyday use and walks in the forest...",
  "image": "https://fakestoreapi.com/img/81fPKd-2AYL._AC_SL1500_.jpg"
}
```

**Sample request: `POST /products`**

```bash
curl -X POST http://localhost:8080/products \
  -H "Content-Type: application/json" \
  -d '{"title":"Wireless Mouse","price":19.99,"category":"electronics","description":"Ergonomic 2.4GHz mouse","image":"https://example.com/mouse.png"}'
```

---

## 🗄️ Data Model

```mermaid
erDiagram
    CATEGORY ||--o{ PRODUCT : contains
    PRODUCT ||--|| PRICE : has
    ORDERS }o--o{ PRODUCT : includes

    CATEGORY {
        binary16 id PK
        string name UK
    }
    PRODUCT {
        binary16 id PK
        string title
        string description
        string image
        binary16 category_id FK
        binary16 price_id FK
    }
    PRICE {
        binary16 id PK
        string currency
        double value
    }
    ORDERS {
        binary16 id PK
        string status
    }
```

- All entities extend a common `BaseModel` (`@MappedSuperclass`) with a UUID ID.
- `Product → Price` uses `CascadeType.PERSIST` and `CascadeType.REMOVE`, so a price is saved and deleted together with its product.
- `Category → Products` is `@OneToMany` and was tested with both **lazy** (`@Transactional`) and **eager** fetching.

---

## 🧬 JPA Inheritance Strategies Explored

The `inheritancerelations` package models a `User → Student / Mentor / TA` hierarchy four ways, to compare the resulting schemas:

| Strategy             | Package               | Resulting tables                                   |
|----------------------|-----------------------|----------------------------------------------------|
| `@MappedSuperclass`  | `mappedsuperclass`    | `ms_student`, `ms_mentor`, `ms_ta` (no parent table) |
| `TABLE_PER_CLASS`    | `tableperclass`       | `tpc_user`, `tpc_student`, `tpc_mentor`, `tpc_ta`  |
| `JOINED`             | `joinedtable`         | `j_user` + child tables joined by `user_id` FK     |
| `SINGLE_TABLE`       | `singletable`         | One `st_user` table with a `user_type` discriminator |

---

## 🧰 Tech Stack

| Layer          | Technology                                   |
|----------------|----------------------------------------------|
| Language       | Java 17                                      |
| Framework      | Spring Boot 3.1.5 (Web, Data JPA, Actuator, DevTools) |
| Persistence    | Hibernate, MySQL, Flyway 9.20                |
| HTTP Client    | Spring `RestTemplate`                        |
| Boilerplate    | Lombok                                       |
| Testing        | JUnit 5, Mockito, Spring `@WebMvcTest`, MockMvc |
| Build          | Maven (wrapper included)                     |

---

## 🚀 Getting Started

### Prerequisites
- JDK 17+
- MySQL 8 running locally
- (Optional) Maven. The bundled `./mvnw` wrapper works without it.

### 1. Clone
```bash
git clone https://github.com/VindhyaVankayala/ProductService.git
cd ProductService
```

### 2. Create the database
```sql
CREATE DATABASE productservice;
CREATE USER 'productservice'@'localhost' IDENTIFIED BY '<your-password>';
GRANT ALL PRIVILEGES ON productservice.* TO 'productservice'@'localhost';
```

### 3. Configure credentials
Keep the password out of source control by passing it as an environment variable:
```bash
export SPRING_DATASOURCE_PASSWORD=<your-password>
```

### 4. Run
```bash
./mvnw spring-boot:run
```
The service starts on **http://localhost:8080**. Flyway applies migrations from `src/main/resources/db/migration` automatically on startup.

Try it:
```bash
curl http://localhost:8080/products/1
```

Health check (Spring Boot Actuator):
```bash
curl http://localhost:8080/actuator/health
```

---

## 🧪 Testing

```bash
./mvnw test
```

| Test class                     | What it covers                                                              |
|--------------------------------|-----------------------------------------------------------------------------|
| `ProductControllerTest`        | Controller unit tests with a **Mockito**-mocked `ProductService`, including negative cases |
| `ProductControllerWebMvcTest`  | Web-layer slice tests with `@WebMvcTest` + **MockMvc**: JSON responses for `GET /products` and `POST /products` |

---

## 📁 Project Structure

```
src/main/java/com/example/productservice
├── controllers/           # REST endpoints
├── services/              # ProductService interface + FakeStore & DB implementations
├── thirdPartyClients/     # FakeStoreClient (config-driven RestTemplate client)
├── repositories/          # Spring Data JPA repositories with derived queries
├── models/                # JPA entities: Product, Category, Price, Order, BaseModel
├── dtos/                  # API & third-party data transfer objects
├── exceptions/            # Custom exceptions (ProductNotFoundException)
└── inheritancerelations/  # 4 JPA inheritance strategies, side by side
src/main/resources
├── application.properties
└── db/migration/          # Flyway versioned SQL scripts
```

---

## 🗺️ Roadmap

- [ ] Finish `SelfProductServiceImpl` so all CRUD operations run against MySQL
- [ ] Global exception handling with `@ControllerAdvice` (e.g. `404` for `ProductNotFoundException`)
- [ ] Request validation with `jakarta.validation`
- [ ] Pagination and filtering on `GET /products`
- [ ] OpenAPI / Swagger UI documentation
- [ ] Dockerfile + `docker-compose` (app + MySQL)
- [ ] Integration tests with Testcontainers
- [ ] CI pipeline with GitHub Actions

---

## 👩‍💻 Author

**Vindhya Vankayala**
[GitHub](https://github.com/VindhyaVankayala) · [LinkedIn](https://www.linkedin.com/in/<your-linkedin-handle>)

