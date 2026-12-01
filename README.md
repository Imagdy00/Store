# Store API

Layered ASP.NET Core 8 Web API for an online store: a product catalog with brands and types, a Redis-backed basket, orders with delivery methods, and JWT authentication on top of ASP.NET Core Identity.

## Features

- Product catalog with brands and types, with filtering, sorting and paging built on the specification pattern
- Redis response caching on the product list endpoint
- Basket stored in Redis
- Register and login with ASP.NET Core Identity and JWT
- Orders with delivery methods, and order history per user
- Global exception middleware that turns domain exceptions into one consistent error response
- AutoMapper profiles for products, baskets and orders
- Generic repository and Unit of Work
- Database seeding from JSON files (types, brands, products) on startup
- Swagger UI

## Tech stack

| Layer | Tools |
|---|---|
| API | .NET 8, ASP.NET Core Web API, Swagger (Swashbuckle) |
| Data | EF Core 8, SQL Server, migrations, JSON seeding |
| Cache | Redis (StackExchange.Redis) |
| Security | ASP.NET Core Identity, JWT bearer |
| Mapping | AutoMapper |

## Project structure

```
Core/Domain                 entities, repository and specification contracts, domain exceptions
Core/Services               auth, product, basket and order services, specifications, mapping profiles
Core/Services.Abstractions  service interfaces
Infrastructure/Persistence  EF Core contexts, configurations, migrations, seeding, repositories, Redis
Infrastructure/Presentation controllers
Shared                      DTOs, pagination, error models
Store.Api                   Program.cs, service registration, middlewares
```

## API

| Area | Endpoints | Access |
|---|---|---|
| Auth | `POST /api/auth/register`, `POST /api/auth/login` | public |
| Products | `GET /api/products` (paging, filter, sort), `GET /api/products/{id}`, `GET /api/products/brands`, `GET /api/products/types` | the list endpoint requires a bearer token, the others are public |
| Basket | `GET /api/basket?id=`, `POST /api/basket`, `DELETE /api/basket?id=` | public |
| Orders | `POST /api/orders`, `GET /api/orders`, `GET /api/orders/{id}`, `GET /api/orders/DeliveryMethods` | bearer token |

Swagger UI is available in Development at `/swagger`.

## Run it locally

Requirements: .NET 8 SDK, SQL Server, Redis.

1. `Store.Api/appsettings.json` holds the settings to check:
   - `ConnectionStrings:DefaultConnection` and `ConnectionStrings:IdentityConnection` (SQL Server)
   - `ConnectionStrings:Redis` (for example `localhost`)
   - `BaseUrl` (the API's public URL, used for image links)
   - `JwtOptions:Issuer`, `Audience`, `DurationsInDays`, `SecretKey`. The `SecretKey` committed here is a local development value; replace it with your own through user-secrets or environment variables before deploying.
2. Create the databases and apply the migrations: `dotnet ef database update` (the contexts are `StoreDbContext` and the identity context).
3. Start Redis.
4. `dotnet run --project Store.Api`, then open `https://localhost:7217`. On startup `DbInitializer` seeds types, brands and products from the JSON files.
5. Register with `POST /api/auth/register`, log in, then send `Authorization: Bearer <token>`.

This repo contains the API only; there is no client app here.

## Author

Mohamed Magdy, .NET full-stack developer. github.com/Imagdy00
