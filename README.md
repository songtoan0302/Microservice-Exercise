# Microservice-Exercise

A multi-module Spring Boot / Spring Cloud exercise: an API gateway, a Eureka service registry, and three domain services (car, order, payment) sharing one MySQL database. The car service is fully implemented; the order and payment services are early scaffolds.

> Status: learning project. This README describes what the code does today, including what is not finished (see [Current state](#current-state-and-known-gaps)).

## Architecture

```mermaid
flowchart LR
    Client([Client]) --> GW["gateway-service :8031<br/>Spring Cloud Gateway"]
    GW -- "/api/v1/car/**" --> CAR["car-service :8032"]
    GW -- "/order/**" --> ORD["order-service :8033"]
    GW -- "/payment/**" --> PAY["payment-service :8034"]

    REG[("service-registry :8030<br/>Eureka Server")]
    GW -. registers .-> REG
    ORD -. registers .-> REG
    PAY -. registers .-> REG
    CAR -. "client disabled (commented out)" .-> REG

    CAR --> DB[("MySQL 'microservice'<br/>localhost:3306")]
    ORD --> DB
    PAY --> DB
```

- Gateway routes are static URLs (`http://localhost:803x/`), not `lb://` lookups through Eureka.
- There are no service-to-service calls (no Feign, RestTemplate, WebClient) and no message broker (no RabbitMQ or Kafka) anywhere in the code.
- All three domain services point at the same MySQL schema.

## Services

| Service | Port | Responsibility | Key dependencies |
|---|---|---|---|
| `service-registry` | 8030 | Eureka server (`@EnableEurekaServer`); does not register with itself | `spring-cloud-starter-netflix-eureka-server` |
| `gateway-service` | 8031 | Path-based routing to the three services; registers with Eureka | `spring-cloud-starter-gateway`, Eureka client |
| `car-service` | 8032 | Car catalog: CRUD, paging, dynamic filter, caching | Spring Data JPA, MySQL, Liquibase, ModelMapper, Spring Cache |
| `order-service` | 8033 | Scaffold: JPA entities (`Car`, `CarOrder`, `ShoppingCart`), exception handlers, no controllers | Spring Data JPA, MySQL, Liquibase, Eureka client |
| `payment-service` | 8034 | Scaffold: exception handlers and a `TypeVoucher` enum, no controllers or entities | Spring Data JPA, MySQL, Eureka client |

## Tech stack

- Java 18 (gateway-service targets Java 1.8)
- Spring Boot 2.7.1 (car, order, payment, service-registry); gateway-service uses the Spring Boot 2.1.7.RELEASE parent with the Spring Cloud Greenwich.SR2 BOM
- Spring Cloud Netflix Eureka (starters pinned at 3.1.3) and Spring Cloud Gateway (car, order and payment declare `spring-cloud-starter-gateway` 3.1.3 as a dependency, but only gateway-service configures routes)
- Spring Data JPA with `JpaSpecificationExecutor`-style dynamic filtering, MySQL (`mysql-connector-java`)
- Liquibase for schema migration (car-service has a real changelog; order-service's is empty)
- ModelMapper, Lombok, commons-lang3, commons-collections4
- Maven (wrapper included in every module); each service is an independent Maven project, there is no parent POM

## Request flow example

There is no order-placement flow yet: order and payment have no controllers or inter-service calls. The flow that is actually implemented end to end is creating and reading a car in car-service.

Create a car, as handled by car-service:

1. `POST /api/v1/cars` hits `CarController.add`, which delegates to `CarService.create`.
2. `CarServiceImpl.create` (`@Transactional`) maps `CarCreate` to the `Car` entity with ModelMapper and saves it via `CarRepository`.
3. `Car` generates a UUID id in a `@PrePersist` hook; the `cars` table is created by Liquibase (`create-car-table.xml`).
4. The entity is mapped back to `CarResponse` and returned.

Read paths:

- `GET /api/v1/cars/{id}` is a `@Cacheable("car")` lookup that throws `NotFoundException` for unknown ids.
- `GET /api/v1/cars?pageNum=&pageSize=&sorts=` returns a `PagingRes` (1-based page numbers converted to Spring's 0-based `Pageable`).
- `POST /api/v1/cars/filter` builds a list of `SearchCriteria` (LIKE on name/brand/color/engineType, equality on price/amount) and turns it into a JPA `Specification` through `BaseCriteria`.

Errors go through a `@RestControllerAdvice` (`BaseExceptionHandler`) that returns a uniform `ExceptionResponse` (error, message, timestamp) and maps validation failures to 400.

Through the gateway: the car route predicate is `/api/v1/car/**`, while the controller is mapped to `/api/v1/cars`. These do not match, so as committed the gateway route does not reach the car controller (see gaps below).

## Getting started

Prerequisites: JDK 18 (gateway-service is configured for Java 1.8), and MySQL on `localhost:3306` with an empty database named `microservice`. Credentials are set in each service's `application.properties`; replace them with your own local values. No broker is needed. Keycloak settings exist in the gateway properties but the Keycloak/security code is commented out, so it is not required.

Suggested startup order (each in its own terminal):

```bash
cd service-registry && ./mvnw spring-boot:run   # 1. Eureka on :8030
cd car-service      && ./mvnw spring-boot:run   # 2. :8032 (needs MySQL)
cd order-service    && ./mvnw spring-boot:run   # 3. :8033 (needs MySQL, Eureka)
cd payment-service  && ./mvnw spring-boot:run   # 4. :8034 (needs MySQL, Eureka)
cd gateway-service  && ./mvnw spring-boot:run   # 5. :8031
```

Then try car-service directly:

```bash
curl -X POST localhost:8032/api/v1/cars -H 'Content-Type: application/json' \
  -d '{"name":"Civic","brand":"Honda","engineType":"petrol","color":"white","price":800000000,"amount":3}'
curl 'localhost:8032/api/v1/cars?pageNum=1&pageSize=10'
```

I have not verified that every module builds and boots as committed. gateway-service in particular mixes a Boot 2.1.7 / Greenwich parent with 2.7-era dependency versions, which is a likely source of trouble.

## What I learned / design decisions

- Layered structure in car-service: controller, service interface plus implementation, repository, DTOs, with `@Transactional` on service methods and `readOnly = true` on reads.
- DTO separation: request DTOs (`CarCreate`, `CarUpdate`, `CarFilterRequest`) are split from the response DTO (`CarResponse`) and mapped with ModelMapper, keeping the entity out of most API shapes.
- Dynamic search without query-method explosion: a generic `BaseCriteria<T>` converts a list of `SearchCriteria` plus an `Operation` enum into a JPA `Specification`.
- Reusable paging: `PagingReq` parses a sort string into a `LinkedHashMap<String, Direction>` and handles the 1-based to 0-based page conversion in one place.
- Schema managed by Liquibase rather than Hibernate auto-DDL in car-service.
- Spring Cache annotations (`@Cacheable`, `@CachePut`, `@CacheEvict`) on the service layer. No cache provider is configured in the POM, so Spring Boot falls back to its in-memory default.
- Centralised exception handling with a small custom exception hierarchy (`BaseException`, `NotFoundException`, `BadRequestException`, `InternalServerException`) and an `ExceptionResponse` payload.
- Service discovery and edge routing with Eureka and Spring Cloud Gateway, configured through properties.

## Current state and known gaps

Things the code shows that a reviewer should know up front:

- Gateway car route (`/api/v1/car/**`) does not match the controller path (`/api/v1/cars`).
- Gateway routes use fixed `http://localhost:...` URIs, so Eureka registration is not actually used for routing; car-service has its Eureka client commented out.
- order-service and payment-service have no endpoints. Order has JPA entities, but `ShoppingCart.carOrder` uses `@OneToMany(mappedBy = "shopping_cart")` on a single-valued field and `CarOrder.car` is a local `Car` entity copy, so the model is unfinished. `spring.jpa.hibernate.ddl-auto=create` in order-service recreates tables on every start.
- Security: Keycloak configuration classes in gateway-service are commented out, though Keycloak properties remain in its `application.properties`.
- Caching: `delete` is annotated `@Cacheable` and `deleteAll` has a bare `@CacheEvict`, which do not do what their names suggest (a delete should be `@CacheEvict(key = "#id")`).
- Tests: each module only has the default Spring Initializr context-load test (the gateway one is commented out). There are no unit or integration tests of the car logic.
- Database credentials and a Keycloak client secret are committed in properties files.

## Possible improvements

- Fix the gateway route, switch to `lb://car-service` style routes, and enable the Eureka client in car-service so discovery is real.
- Implement the order flow: order-service calls car-service for stock and price (OpenFeign with a circuit breaker such as Resilience4j), then payment-service; consider an event-driven step (RabbitMQ or Kafka) for payment confirmation.
- Use a parent POM / BOM to align Boot and Spring Cloud versions across modules; upgrade gateway-service from Boot 2.1.7 and fix its version mismatch.
- Externalise configuration: environment variables or a Spring Cloud Config server instead of committed credentials; one database (or schema) per service rather than a shared one.
- Re-enable and finish Keycloak/OAuth2 resource-server security at the gateway.
- Add tests: service unit tests, repository/filter tests with Testcontainers MySQL, and controller slice tests.
- Add a `docker-compose.yml` (MySQL plus all services) and a CI build, neither of which exists today.
- Observability: Actuator is already on the classpath; add Micrometer tracing and centralised logging.
- Add OpenAPI documentation (springdoc) and fix the cache annotations noted above.
