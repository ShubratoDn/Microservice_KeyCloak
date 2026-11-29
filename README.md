# Microservices with Keycloak

A learning project: Spring Boot microservices secured with **Keycloak** (OAuth 2.0 / OpenID Connect), with a React web app on top.

You log in on Keycloak, get a token (JWT), and send it with every request. The API Gateway checks that the token is valid. Each service checks it again and also checks the user's role.

## Architecture

```mermaid
flowchart LR
    UI[React app :5173] -->|1. log in| KC[Keycloak :8180]
    UI -->|2. request + token| GW[API Gateway :8080]
    GW --> C[customer-service :8081]
    GW --> P[product-service :8082]
    GW --> O[order-service :8083]
    GW --> U[user-service :8084]
    O -->|Feign, same token| C
    O -->|Feign, same token| P
    U -->|Admin API| KC
    C --> DB[(PostgreSQL :5432)]
    P --> DB
    O --> DB
    U --> DB
```

All services get their settings from the **Config Server** and find each other through **Eureka**.

| Part | Folder | Port | Database | What it does |
|---|---|---|---|---|
| Config Server | `java-services/config-server` | 8888 | | Holds the settings of all services |
| Discovery (Eureka) | `java-services/discovery` | 8761 | | Phonebook of services |
| API Gateway | `java-services/api-gateway` | 8080 | | The one front door |
| Customer service | `java-services/customer` | 8081 | `ms_customer` | Customers and addresses |
| Product service | `java-services/product` | 8082 | `ms_product` | Products and categories |
| Order service | `java-services/order` | 8083 | `ms_order` | Orders |
| User service | `java-services/user` | 8084 | `ms_user` | Registers admins, managers and staff |
| Web app | `react-frontend` | 5173 | | The user interface |
| Login theme | `keycloak-theme` | | | Custom look for the Keycloak login pages |

## Tech stack

- **Backend:** Java 25, Spring Boot 4, Spring Cloud (Config, Eureka, Gateway, OpenFeign), Spring Security, Spring Data JPA
- **Database:** PostgreSQL
- **Login:** Keycloak
- **Frontend:** React 19, TypeScript, Vite, TanStack Query, react-hook-form

## What you need

- JDK 25 (Maven is not needed, each service has the Maven wrapper)
- PostgreSQL on port 5432
- Keycloak on port 8180
- Node.js 22.22.2+ or 24.15+, with npm

## Getting started

### 1. Create the databases

```sql
CREATE DATABASE ms_customer;
CREATE DATABASE ms_product;
CREATE DATABASE ms_order;
CREATE DATABASE ms_user;
```

The tables are created automatically when the services start.

The default database login is `postgres` / `root`. If yours is different, set `DB_USERNAME` and `DB_PASSWORD`.

### 2. Start Keycloak

One way is Docker:

```bash
docker run -p 8180:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:latest start-dev
```

The `admin` / `admin` login is for local development only.

### 3. Set up the realm (once)

Do these in order:

1. **Realm, roles, API client and test users:** follow Part A of the [OAuth and Keycloak guide](docs/oauth-keycloak-guide.md#part-a-set-up-keycloak). The realm is `Learn_Microservices`.
2. **Web app client:** create the public client `learn-microservices-web`, as shown in the [frontend README](react-frontend/README.md#step-1-create-the-keycloak-client-once).
3. **User service:** create the `USER_*` and user type roles and the `user-service` client, as shown in [User registration](docs/user-registration.md#set-it-up-once).
4. **Login theme (optional):** see the [theme README](keycloak-theme/README.md).

### 4. Set the user service secret

The user service needs the secret of its Keycloak client (**Clients > user-service > Credentials**). Set it in the terminal where you will start that service. Never commit it.

```powershell
$env:KEYCLOAK_ADMIN_CLIENT_SECRET = "the-secret-from-keycloak"
```

### 5. Start the backend

Open one terminal per service and start them **in this order**. Wait for each of the first two to finish starting before you go on.

| Order | Folder |
|---|---|
| 1 | `java-services/config-server` |
| 2 | `java-services/discovery` |
| 3 | `java-services/customer`, `product`, `order`, `user` |
| 4 | `java-services/api-gateway` |

In each folder, run:

```powershell
.\mvnw.cmd spring-boot:run     # Windows
```

```bash
./mvnw spring-boot:run         # macOS / Linux
```

The Eureka dashboard at <http://localhost:8761> shows which services are up.

### 6. Start the web app

```bash
cd react-frontend
npm install
npm run dev
```

Open <http://localhost:5173> and click **Log in**.

## API

Everything goes through the gateway at `http://localhost:8080`, with the header `Authorization: Bearer <token>`.

| Path | Service |
|---|---|
| `/api/v1/customers` | customer-service |
| `/api/v1/products` | product-service |
| `/api/v1/categories` | product-service |
| `/api/v1/orders` | order-service |
| `/api/v1/users` | user-service |

To try the API, import [MicroService Keycloak.postman_collection.json](<MicroService Keycloak.postman_collection.json>) into Postman and set the `clientSecret` collection variable to the secret of `learn-microservices-client`.

## Roles

Each endpoint needs one role. The name is the area plus the action, for example `ORDER_VIEW`.

- **Areas:** `CUSTOMER`, `PRODUCT` (also covers categories), `ORDER`, `USER`
- **Actions:** `ADD` (create), `VIEW` (read), `EDIT` (change), `DELETE` (remove)

Creating an order also needs `CUSTOMER_VIEW` and `PRODUCT_VIEW`, because the order service reads the customer and the product with your token.

Users registered through the user service get their roles from their type (`ADMIN`, `MANAGER` or `STAFF`). See [the table of what each type can do](docs/user-registration.md#what-each-user-type-can-do).

A **401** answer means the token is missing or not valid. A **403** answer means you are logged in but do not have the role.

## Tests

Backend, inside a service folder:

```bash
./mvnw test
```

Frontend, inside `react-frontend`:

```bash
npm test
npm run typecheck
npm run lint
```

## Documentation

| Document | What is inside |
|---|---|
| [OAuth 2.0 with Keycloak](docs/oauth-keycloak-guide.md) | Step-by-step guide to the security setup, with troubleshooting |
| [User registration](docs/user-registration.md) | User types, permissions and the user service setup |
| [Keycloak login theme](docs/keycloak-login-theme.md) | How to build a custom login theme |
| [Frontend README](react-frontend/README.md) | How the web app logs in and how its code is organised |
| [Theme README](keycloak-theme/README.md) | How to install and change the login theme |

## Note

This setup is for learning and local development. Before using it for real, read [What to improve next](docs/oauth-keycloak-guide.md#what-to-improve-next).
