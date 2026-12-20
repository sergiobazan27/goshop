# Goshop

[![CI](https://github.com/sergiobazan27/goshop/actions/workflows/ci.yml/badge.svg)](https://github.com/sergiobazan27/goshop/actions/workflows/ci.yml)

Multi-tenant platform for restaurants to manage their tables, orders, products and staff. A platform administrator onboards each business and manages its plan and subscription.

> Work in progress. The user interface is in Spanish.

## Features

| Role | What they can do |
|---|---|
| **Admin** | Create businesses, suspend or reactivate them, define plans, and assign, renew or change subscriptions |
| **Owner** | Manage products, tables and team members, and work with orders |
| **Waiter** | Open orders by table, update their items and close them |

## Tech stack

- **Back end:** Java 25, Quarkus 3, Hibernate ORM with Panache, OpenAPI
- **Front end:** Angular 22, TypeScript, Tailwind CSS 4
- **Data and identity:** PostgreSQL 17, Keycloak 26 (OpenID Connect)
- **Testing:** JUnit, Vitest

## Architecture

```mermaid
flowchart LR
  UI[Angular app] -->|REST + access token| API[Quarkus API]
  UI -->|Sign in| KC[Keycloak]
  API -->|Validate tokens, look up users| KC
  API --> DB[(PostgreSQL)]
```

The back end is a single application organized by feature, with each feature split into `api`, `application`, `domain` and `infrastructure` packages as needed:

- `platform`: businesses, memberships, plans and subscriptions
- `restaurant`: catalog, tables, orders and overview
- `identity`: Keycloak integration
- `shared`: error handling, pagination and common types

### Design decisions

- **Tenant resolved on the server.** The current business comes from the signed-in user's membership, not from a value sent by the client.
- **Access depends on business state.** Operations require an active business and a current subscription, in addition to the user's role.
- **Protection against conflicting edits.** Each order has a revision number. Saving changes based on an outdated revision is rejected instead of overwriting someone else's work.
- **Prices kept per order.** An order item stores the product name and price from when it was added, so later catalog changes don't alter it.

## Running locally

Requirements: Java 25, a Node.js version supported by Angular 22, and Docker.

1. Start PostgreSQL and Keycloak:

   ```sh
   docker compose up -d
   ```

2. Configure Keycloak at http://localhost:8180, using the local credentials in `compose.yaml`. The realm is not exported in this repository yet, so create it manually:
   - A realm named `goshop` with the realm roles `admin`, `owner` and `waiter`
   - A public client `goshop-web` that allows `http://localhost:4200` as redirect URI and web origin
   - A confidential client `goshop-backend` with a service account that can read the realm's users and their roles
   - At least one user with the `admin` role

3. Start the API at http://localhost:8080:

   ```sh
   cd backend
   export KEYCLOAK_ADMIN_CLIENT_SECRET=<goshop-backend client secret>
   ./mvnw quarkus:dev
   ```

4. Start the web app at http://localhost:4200:

   ```sh
   cd frontend
   npm ci
   npm start
   ```

With the API running in dev mode, Swagger UI is available at http://localhost:8080/q/swagger-ui.

## Tests

```sh
cd backend && ./mvnw verify
cd frontend && npm test
```

Back-end tests need Docker, because they run against a disposable PostgreSQL container.
