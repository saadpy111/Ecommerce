# E-Commerce Microservices

A learning and portfolio project that explores an e-commerce backend implemented as multiple **ASP.NET Core 9** services. The repository contains separate Basket, Catalog, Discount, and Order services, with service-specific application and infrastructure projects.

The system demonstrates a mix of synchronous service communication and asynchronous integration messaging, backed by Redis, MongoDB, PostgreSQL, SQL Server, RabbitMQ, and Elasticsearch in the checked-in Docker Compose configuration.

> **Status:** This README documents the code and configuration currently present in the repository. It is not a claim that every container or end-to-end workflow has been validated on a clean machine. Review the configuration and replace development credentials before running the stack.

## Contents

- [Architecture](#architecture)
- [Services](#services)
- [Communication](#communication)
- [Data stores and infrastructure](#data-stores-and-infrastructure)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Run locally](#run-locally)
- [Configuration](#configuration)
- [API exploration](#api-exploration)
- [Testing](#testing)
- [Implemented scope and limitations](#implemented-scope-and-limitations)

## Architecture

The repository separates four business services. Each service has its own API project and supporting Application, Core, and Infrastructure projects. The services are composed for local development through Docker Compose; the repository does not contain a Kubernetes or cloud deployment definition.

```mermaid
flowchart TB
    Client[Client / API consumer]

    subgraph Services[ASP.NET Core services]
      Catalog[Catalog API<br/>Products · Brands · Types]
      Basket[Basket API<br/>Shopping cart · Checkout]
      Discount[Discount API<br/>Coupons · gRPC]
      Order[Order API<br/>Order processing]
    end

    Client --> Catalog
    Client --> Basket
    Client --> Discount
    Client --> Order

    Basket -- gRPC discount lookup --> Discount
    Basket -- BasketCheckoutEvent<br/>RabbitMQ / MassTransit --> Order

    Catalog --> Mongo[(MongoDB)]
    Basket --> Redis[(Redis)]
    Discount --> Postgres[(PostgreSQL)]
    Order --> SQL[(SQL Server)]

    subgraph Platform[Supporting infrastructure in Compose]
      Rabbit[RabbitMQ]
      Elastic[Elasticsearch]
      Kibana[Kibana]
      PgAdmin[pgAdmin]
    end

    Basket -. publishes .-> Rabbit
    Rabbit -. delivers event .-> Order
    Catalog -. configured dependency .-> Elastic
    Basket -. configured dependency .-> Elastic
    Discount -. configured dependency .-> Elastic
    Order -. configured dependency .-> Elastic
    Kibana --> Elastic
    PgAdmin --> Postgres
```

The diagram represents the service registrations and connections visible in the source and Compose files. Elasticsearch is configured as a dependency for several services, but the presence of that configuration alone does not establish that every search workflow is fully implemented.

## Services

| Service | Responsibility visible in the source |
| --- | --- |
| **Catalog** | Exposes product, brand, and type endpoints. Uses MongoDB through a catalog context and seeds brand, type, and product data at startup. |
| **Basket** | Creates, retrieves, updates, and deletes a user's shopping cart using a distributed cache abstraction backed by Redis in Compose. Its checkout endpoint publishes a basket checkout integration event and then removes the basket. |
| **Discount** | Exposes discount operations through a gRPC service. The implementation includes get, create, update, and delete operations backed by the Discount application layer and PostgreSQL configuration. |
| **Order** | Exposes order endpoints and registers a MassTransit RabbitMQ consumer for `BasketCheckoutEvent`. The consumer maps the event to a checkout command and dispatches it through MediatR. The service uses SQL Server configuration. |

Each service is organized into separate projects:

- `*.Api`: ASP.NET Core host, HTTP controllers or gRPC service, and service composition.
- `*.Application`: application use cases and request/response handling.
- `*.Core`: service-level core types and abstractions.
- `*.Infrastructure`: persistence and external infrastructure adapters.

## Communication

Two concrete service-to-service communication paths are present:

1. **Synchronous gRPC — Basket to Discount.** The Basket application contains a `DiscountGrpcService` client wrapper that calls the Discount gRPC service to retrieve coupon information.
2. **Asynchronous event messaging — Basket to Order.** The Basket checkout endpoint publishes `BasketCheckoutEvent` through MassTransit. The Order service registers `BasketOrderingConsumer` on the basket checkout queue and handles the event by sending a checkout command through MediatR.

The shared event contract is defined in `Infrastructure/EventBus.Messages`. RabbitMQ is the broker configured by Docker Compose.

The checked-in code demonstrates these communication paths; it does not by itself establish production-grade delivery guarantees, an outbox, distributed transactions, or idempotent event processing.

## Data stores and infrastructure

| Component | Configured purpose |
| --- | --- |
| **MongoDB 7** | Catalog data. |
| **Redis** | Basket/cart cache. |
| **PostgreSQL 17** | Discount data. |
| **SQL Server 2022** | Order data. |
| **RabbitMQ 3 Management** | Integration-event broker between Basket and Order. |
| **Elasticsearch 8.17** | Search/observability-related dependency configured for the services. |
| **Kibana 8.17** | Elasticsearch UI. |
| **pgAdmin** | PostgreSQL administration UI. |

The root `docker-compose.yml` also declares named volumes for MongoDB, Redis, PostgreSQL, SQL Server, and Elasticsearch data, plus a shared Docker bridge network.

## Technology stack

- **Backend:** C#, .NET 9, ASP.NET Core Web API.
- **Application patterns/libraries:** MediatR, AutoMapper, Entity Framework Core, Serilog.
- **Service communication:** gRPC, MassTransit, RabbitMQ.
- **Data:** MongoDB, Redis, PostgreSQL, SQL Server.
- **Search platform:** Elasticsearch and Kibana.
- **Local orchestration:** Dockerfiles per service and Docker Compose.

## Repository structure

```text
Ecommerce/
├── Services/
│   ├── Basket/
│   │   ├── Basket.Api/
│   │   ├── Basket.Application/
│   │   ├── Basket.Core/
│   │   └── Basket.Infrastructure/
│   ├── Catalog/
│   │   ├── Catalog.Api/
│   │   ├── Catalog.Application/
│   │   ├── Catalog.Core/
│   │   └── Catalog.Infrastructure/
│   ├── Discount/
│   │   ├── Discount.Api/
│   │   ├── Discount.Application/
│   │   ├── Discount.Core/
│   │   └── Discount.Infrastructure/
│   └── Order/
│       ├── Order.Api/
│       ├── Order.Application/
│       ├── Order.Core/
│       └── Order.Infrastructure/
├── Infrastructure/
│   ├── Common.Logging/
│   └── EventBus.Messages/
├── docker-compose.yml
├── docker-compose.override.yml
├── docker-compose.portainer.yml
├── docker-compose.dcproj
├── Ecommerce.sln
└── README.md
```

The service Dockerfiles are located under each service's API project. `docker-compose.yml` defines the main local stack; `docker-compose.override.yml` supplies development-oriented port and certificate/user-secrets mounts. `docker-compose.portainer.yml` defines a separate Portainer service.

## Prerequisites

- .NET 9 SDK for running services directly.
- Docker Engine and Docker Compose v2 for the containerized stack.
- Sufficient memory and disk for the databases, message broker, and Elasticsearch.
- A local development environment in which the configured ports are available.

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/saadpy111/Ecommerce.git
cd Ecommerce
```

### 2. Review configuration before starting

**Do not start the checked-in Compose stack with its current credential values.** The Compose and service settings files contain hard-coded development credentials and connection details. Replace them with local-only values and ensure the service configuration matches the credentials of the containers. Do not commit secrets.

The Compose file also publishes database and administration ports on the host. Keep the stack on a trusted development machine/network.

### 3. Validate the Compose model

After reviewing and correcting the local configuration:

```bash
docker compose config
```

This checks Compose syntax and variable interpolation; it does not prove that all images build, services become healthy, or application workflows work end to end.

### 4. Build and start the stack

```bash
docker compose up --build
```

Run in detached mode:

```bash
docker compose up --build -d
docker compose ps
```

Stop the stack:

```bash
docker compose down
```

Named data volumes are retained by the normal `down` command. Avoid `docker compose down -v` unless you intentionally want to remove persisted development data.

### 5. Run an individual service

Restore and run the service API project you want to work on:

```bash
dotnet restore Ecommerce.sln
dotnet run --project Services/Catalog/Catalog.Api/Catalog.Api.csproj
```

Other API project paths are:

```text
Services/Basket/Basket.Api/Basket.Api.csproj
Services/Discount/Discount.Api/Discount.Api.csproj
Services/Order/Order.Api/Order.Api.csproj
```

When running services outside Docker, configure their connection strings and service URLs for host-accessible endpoints (for example, `localhost` rather than Compose service DNS names).

## Configuration

The repository uses standard ASP.NET Core configuration files and environment variables. The following keys are visible in the checked-in service settings and Compose definitions:

| Service | Configuration keys |
| --- | --- |
| Basket | `CacheSettings:ConnectionString`, `DiscountSettings:DiscountUrl`, `EventBusSettings:HostAddress`, `ElasticConfiguration:Uri` |
| Catalog | `DatabaseSettings:ConnectionString`, `DatabaseSettings:DatabaseName`, `ElasticConfiguration:Uri` |
| Discount | `ConnectionStrings:PostgressConnection`, `ElasticConfiguration:Uri` |
| Order | `ConnectionStrings:OrderingConnectionString`, `EventBusSettings:HostAddress`, `ElasticConfiguration:Uri` |
| All API hosts | `ASPNETCORE_ENVIRONMENT`, `ASPNETCORE_URLS` (and development HTTP/HTTPS port settings in the override file) |

Compose also configures container-specific values for MongoDB, PostgreSQL, SQL Server, RabbitMQ, Elasticsearch, and pgAdmin. The current Compose file uses fixed development values rather than consistently sourcing all credentials from an environment file. Treat these as insecure examples, replace them locally before running, and avoid committing the resulting secrets.

For direct local execution, use .NET User Secrets or environment variables. Nested configuration keys map to environment variables with double underscores, for example:

```bash
CacheSettings__ConnectionString="localhost:6379"
DiscountSettings__DiscountUrl="http://localhost:8002"
EventBusSettings__HostAddress="amqp://guest:guest@localhost:5672"
DatabaseSettings__ConnectionString="mongodb://localhost:27017"
DatabaseSettings__DatabaseName="CatalogDb"
ConnectionStrings__PostgressConnection="Host=localhost;Port=5432;Database=DiscountDb;Username=YOUR_USER;Password=YOUR_PASSWORD"
ConnectionStrings__OrderingConnectionString="Server=localhost;Database=OrderDb;User Id=YOUR_USER;Password=YOUR_PASSWORD;TrustServerCertificate=True"
ElasticConfiguration__Uri="http://localhost:9200"
```

These are key-name examples only. Use credentials and connection strings that match your local services; do not reuse values committed in the repository.

## API exploration

The Basket, Catalog, and Order API startup code configures Swagger in Development. Discount maps the ASP.NET Core OpenAPI endpoint in Development. Start the relevant API and inspect its Swagger/OpenAPI route for that service.

The checked-in launch settings and Compose port mappings provide local port hints, but the final reachable URL can vary depending on whether the service is started directly or through Compose.

## Testing

No dedicated automated test project or test suite was identified in the inspected solution tree. Therefore, this README does not provide `dotnet test` instructions or claim test coverage.

## Implemented scope and limitations

**Implemented in the inspected source:**

- Catalog HTTP endpoints for products, brands, and types, with MongoDB context seeding at startup.
- Basket CRUD operations and a checkout endpoint that publishes a checkout integration event.
- A Discount gRPC service with coupon CRUD operations.
- An Order event consumer that handles basket checkout messages and dispatches an order checkout command.
- Dockerfiles and Compose definitions for the services and supporting infrastructure.

**Not established by the inspected repository:**

- A complete customer-facing storefront or frontend application.
- Payment gateway processing or verified real payment handling.
- Production deployment, Kubernetes orchestration, CI/CD automation, or high availability.
- A verified automated test suite.
- Production-safe secrets management, message outbox/inbox, or distributed transaction handling.

**Configuration risks to address separately from this documentation change:**

- Several checked-in settings and Compose files contain static passwords or credential-like values. Rotate any real credentials that may have been used and move future values to a secure local configuration mechanism.
- The Compose definition should be validated on a clean machine after credentials and service configuration are reconciled. `docker compose config` validates the Compose model only; it is not an end-to-end runtime test.
- Elasticsearch is configured as a dependency, but the README does not claim every service has a completed Elasticsearch indexing/search feature.

---

This README reflects the repository files inspected for this documentation update.