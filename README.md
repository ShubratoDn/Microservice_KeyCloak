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

### 2. Choose two client secrets

The realm file has no secrets in it. It has placeholders, and you choose the values. Use any long random text, and never commit it.

| Variable | Secret of the client | Used by |
|---|---|---|
| `KEYCLOAK_ADMIN_CLIENT_SECRET` | `user-service` | Keycloak (during the import) and the user service |
| `KEYCLOAK_CLIENT_SECRET` | `learn-microservices-client` | Keycloak (during the import), then Postman and curl |

Set both **before the first start of Keycloak**:

```powershell
$env:KEYCLOAK_ADMIN_CLIENT_SECRET = "choose-a-secret"   # Windows PowerShell
$env:KEYCLOAK_CLIENT_SECRET = "choose-another-secret"
```

```bash
export KEYCLOAK_ADMIN_CLIENT_SECRET="choose-a-secret"   # macOS / Linux
export KEYCLOAK_CLIENT_SECRET="choose-another-secret"
```

### 3. Start Keycloak and import the realm

[keycloak/realm-export.json](keycloak/realm-export.json) holds the `Learn_Microservices` realm: roles, clients, demo users and the login theme setting. It was exported from Keycloak 26.8.2.

With a downloaded Keycloak:

1. Copy `keycloak/realm-export.json` into `<keycloak>/data/import/` (create the folder if it is missing).
2. Copy `keycloak-theme/learn-microservices` into `<keycloak>/themes/`.
3. In the terminal from step 2, run this in `<keycloak>/bin`:

```powershell
.\kc.bat start-dev --import-realm --http-port=8180     # Windows
```

```bash
./kc.sh start-dev --import-realm --http-port=8180      # macOS / Linux
```

Or with Docker, from the project folder:

```bash
docker run -p 8180:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin -e KEYCLOAK_ADMIN_CLIENT_SECRET -e KEYCLOAK_CLIENT_SECRET -v "${PWD}/keycloak:/opt/keycloak/data/import" -v "${PWD}/keycloak-theme/learn-microservices:/opt/keycloak/themes/learn-microservices" quay.io/keycloak/keycloak:26.8.2 start-dev --import-realm
```

The import is skipped if the realm already exists, so it never overwrites your setup.

The demo users all have the password `password123`. This is for local development only.

| User | Can do |
|---|---|
| `admin.user` | Everything |
| `order.clerk` | Add, view and edit orders; view customers and products |
| `viewer.user` | View customers, products and orders |

To set up the realm by hand instead, and to learn what each part is for, follow the [OAuth and Keycloak guide](docs/oauth-keycloak-guide.md#part-a-set-up-keycloak), the [frontend README](react-frontend/README.md#step-1-create-the-keycloak-client-once) and [User registration](docs/user-registration.md#set-it-up-once).

### 4. Give the user service its secret

In the terminal where you will start the user service, set `KEYCLOAK_ADMIN_CLIENT_SECRET` to the **same value** as in step 2.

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

To try the API, import [MicroService Keycloak.postman_collection.json](<MicroService Keycloak.postman_collection.json>) into Postman and set the `clientSecret` collection variable to your `KEYCLOAK_CLIENT_SECRET` value.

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
