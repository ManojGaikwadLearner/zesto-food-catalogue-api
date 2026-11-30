# Zesto — Food Catalogue API

Spring Boot microservice that owns food-item data for **Zesto**, a food-delivery application built
as a hands-on microservices exercise. It is also the system's composition point: the food catalogue
page combines this service's own data with restaurant details fetched from a sibling service over
HTTP.

Part of a system:
[restaurant-listing](https://github.com/ManojGaikwadLearner/zesto-restaurant-listing-api) ·
[food-catalogue](https://github.com/ManojGaikwadLearner/zesto-food-catalogue-api) ·
[user](https://github.com/ManojGaikwadLearner/zesto-user-api) ·
[order](https://github.com/ManojGaikwadLearner/zesto-order-api)

> Learning project, not production code. Design decisions and known gaps are described at the bottom.

## Stack

| Layer | Choice |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 4.1.2 |
| Persistence | Spring Data JPA, Hibernate, MySQL 8 |
| Service discovery | Spring Cloud 2025.1.4, Netflix Eureka client |
| Inter-service calls | `@LoadBalanced RestTemplate`, resolved through Eureka |
| Mapping | MapStruct 1.6.3 |
| Boilerplate | Lombok |
| Build | Maven (wrapper pinned to 3.10.0) |
| Container | Dockerfile for deployment to Kubernetes |

## Responsibility

This service owns the `food_item` table in its own database, `zesto_food_catalogue`, separate from
the schema the restaurant service uses.

It builds the screen a user sees after picking a restaurant, and that screen needs two things this
system deliberately keeps apart: the food items, owned here, and the restaurant's name and address,
owned by restaurant-listing. So this service fans out and merges:

```
GET /foodCatalogue/fetchRestaurantAndFoodItemsById/1
         │
         ├── foodItemRepo.findByRestaurantId(1)                    ← local MySQL
         │
         └── GET http://restaurant-listing/restaurant/fetchRestaurantById/1
                      │                   └── a Eureka service id, not a hostname
                      └── restaurant-listing service
         │
         └──> FoodCataloguePage { foodItemsList, restaurant }
```

## API

Base path `/foodCatalogue`, port `9092`. CORS is open to `http://localhost:4200` for the Angular client.

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/foodCatalogue/addFoodItem` | Add a food item against a restaurant id; returns the saved record and `201` |
| `GET` | `/foodCatalogue/fetchRestaurantAndFoodItemsById/{restaurantId}` | Food items plus that restaurant's details, as one response |

```bash
curl -X POST http://localhost:9092/foodCatalogue/addFoodItem \
  -H 'Content-Type: application/json' \
  -d '{
        "itemName": "Whopper",
        "itemDescription": "Flame-grilled beef burger",
        "isVeg": false,
        "price": 249.0,
        "restaurantId": 1,
        "quantity": 0
      }'

curl http://localhost:9092/foodCatalogue/fetchRestaurantAndFoodItemsById/1
```

## Configuration profiles

`application.properties` holds what is true everywhere — application name, port, JPA settings — and
each profile overlays its own environment:

| Profile | Purpose | Eureka target |
|---|---|---|
| `local` | Laptop development | `http://localhost:8761/eureka/` |
| `dev` | In-cluster deployment | `http://eureka-0.eureka.default.svc.cluster.local:8761/eureka` |

The `dev` zone is a Kubernetes StatefulSet DNS name, so the same jar finds the registry inside the
cluster without a code change. The `local` profile also shortens the Eureka lease intervals, so a
service stopped on a laptop leaves the registry in seconds instead of lingering as a stale instance
that calls would hang against.

Database credentials are read from the environment; nothing sensitive is committed:

| Property | Env var |
|---|---|
| `spring.datasource.url` | `DB_URL` |
| `spring.datasource.username` | `DB_USER` |
| `spring.datasource.password` | `DB_PASSWORD` |

## Running locally

### Prerequisites

- JDK 17
- MySQL 8
- The Eureka server running on `http://localhost:8761`
- **restaurant-listing running and registered** — the aggregate endpoint depends on it

### Database

```sql
CREATE DATABASE zesto_food_catalogue;
CREATE USER 'zestouser'@'localhost' IDENTIFIED BY 'choose-a-password';
GRANT ALL PRIVILEGES ON zesto_food_catalogue.* TO 'zestouser'@'localhost';
FLUSH PRIVILEGES;
```

Hibernate creates the `food_item` table on first run (`ddl-auto=update`).

### Start

```bash
export DB_URL='jdbc:mysql://localhost:3306/zesto_food_catalogue'
export DB_USER='zestouser'
export DB_PASSWORD='choose-a-password'

./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

Start order matters: Eureka, then restaurant-listing, then this service. A client that starts before
the registry is up has to wait out a registry fetch before it can resolve anything by name.

### Container

```bash
./mvnw clean package
docker build -t zesto/food-catalogue .
docker run -p 9092:9092 \
  -e SPRING_PROFILES_ACTIVE=dev \
  -e DB_URL='jdbc:mysql://host:3306/zesto_food_catalogue' \
  -e DB_USER='zestouser' \
  -e DB_PASSWORD='...' \
  zesto/food-catalogue
```

## Design notes

Decisions worth explaining, since this project exists to be understood rather than just to run.

**The outbound URL uses a service id, not a host and port.** The call targets
`http://restaurant-listing/restaurant/fetchRestaurantById/{id}`, where `restaurant-listing` is a
Eureka registration. The `@LoadBalanced` annotation on the `RestTemplate` bean is what makes Spring
Cloud intercept the request and substitute a live instance address.

That annotation is load-bearing in a way that fails confusingly when it is missing: without it,
Spring hands the service id to DNS, and on a network where unknown hostnames resolve to a
parking-page address, the result is a **connection timeout** rather than a clear
`UnknownHostException`.

**Why a registry at all, when the port is known.** Hard-coding `http://localhost:9091` works until
there are two instances, or the instance moves, or it runs in a pod with a different address. A
registry turns "which address" into a lookup, which is also what makes horizontal scaling possible
with no configuration change — the same jar, started twice, is two resolvable instances.

**Its own database.** `zesto_food_catalogue` is separate from the restaurant service's schema. Two
services sharing one schema can no longer be deployed or changed independently, because one team's
column rename breaks the other's queries. At that point you have a distributed monolith: the
operational cost of microservices without the autonomy that pays for it.

**Composition happens server-side, not in the browser.** The Angular client could call both services
and merge the results itself. Doing it here means one round trip from the browser and one place
where the page's shape is defined — the server-side-composition half of the
backend-for-frontend idea.

**`Restaurant` here is a local DTO, not a shared library.** This service defines its own copy of the
restaurant shape with only the fields it actually reads. A shared `common-dto` jar would couple every
service to one release cycle and reintroduce exactly the build-time coupling that separate services
are meant to remove. The cost is duplication, which is usually the cheaper trade.

**`open-in-view` is disabled**, so a lazy association never loads silently during JSON serialization;
and Hikari's `initialization-fail-timeout=1` makes the app refuse to start when the database is
unreachable, rather than registering with Eureka as `UP` while unable to serve a request.

## Known limitations

Honest gaps rather than oversights. The first is the one worth discussing.

- **No circuit breaker on the outbound call.** If restaurant-listing is down or slow, this endpoint
  fails: one service's outage becomes two, and in a deeper call chain that propagates. This is
  cascading failure, and the fix is a Resilience4j `@CircuitBreaker` with a fallback that degrades to
  "restaurant details unavailable" while still returning the food items the user asked for. A page
  missing one panel beats a 500. Highest-value change left in this repo.
- **No timeouts on the `RestTemplate`.** The bean is a plain `new RestTemplate()`, so the default is
  to wait a long time on a connect or read. A slow downstream service ties up request threads here,
  which is how a partial outage becomes a total one. `RestTemplateBuilder` with a connect and read
  timeout is a three-line fix.
- **A missing restaurant yields `200` with a null `restaurant` field.** `getForObject` returns null
  when the upstream has nothing to give, and nothing checks for it, so the response is a
  half-populated page rather than a `404`.
- **`FoodCataloguePage` exposes the `FoodItem` entity, not `FoodItemDTO`.** The DTO exists and is
  used by the add endpoint, so the aggregate response is inconsistent with it — and it puts the
  persistence class directly in the API contract, which is the coupling the DTO layer exists to
  prevent.
- **No request validation.** `POST /addFoodItem` accepts a blank name, a null price, or a
  `restaurantId` that does not exist. Bean Validation on the DTO plus `@Valid` would reject the first
  two with a `400`; the third needs a lookup against restaurant-listing.
- **`quantity` lives on the catalogue entity.** It reads as cart state stored against a menu item,
  which is per-user data on a shared record. Quantity belongs on an order line.
- **The Dockerfile's base image is JDK 11** while the project targets Java 17, so a container built
  from it fails with `UnsupportedClassVersionError`. It also uses the deprecated `adoptopenjdk`
  image, now `eclipse-temurin`.
- **`GenerationType.AUTO` rather than `IDENTITY`.** On MySQL with Hibernate 6+, `AUTO` allocates ids
  from a separate sequence table instead of using the column's native `AUTO_INCREMENT`.
- **`ddl-auto=update`** generates the schema. Production would use `validate` plus Flyway or
  Liquibase migrations, so schema changes are reviewable and reversible.
- **CORS is configured per controller.** In the target architecture this belongs once at the API
  gateway rather than being repeated in every service with the origin hardcoded.
- **Tests cover context startup only.** The aggregate endpoint is the obvious candidate: WireMock for
  the restaurant call, Testcontainers for MySQL, and a test that asserts the page still returns food
  items when the upstream is down.
