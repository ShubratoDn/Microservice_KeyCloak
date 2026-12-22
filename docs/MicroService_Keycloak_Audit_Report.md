# MicroService_Keycloak — Complete Project Audit & Implementation Report

**Repository:** `d:\Personal_Folder\Projects\MicroService_Keycloak`  
**Audit Date:** 2026-12-08  

---

## 1. Executive Summary & Architecture

This project is a **Spring Boot microservices platform secured with Keycloak (OAuth 2.0 / OpenID Connect)** with a **React + TypeScript SPA** frontend, a **custom Keycloak login theme**, a **one-step realm export**, a **Postman collection**, and step-by-step documentation.

```mermaid
flowchart LR
    UI["React SPA (:5173)"] -->|"1. OIDC Auth Code + PKCE"| KC["Keycloak (:8180)"]
    UI -->|"2. /api/* + Bearer JWT (Vite proxy)"| GW["API Gateway (:8080)"]
    GW --> C["customer-service (:8081)"]
    GW --> P["product-service (:8082)"]
    GW --> O["order-service (:8083)"]
    GW --> U["user-service (:8084)"]
    O -->|"OpenFeign + JWT Relay"| C
    O -->|"OpenFeign + JWT Relay"| P
    U -->|"Admin REST API (client_credentials)"| KC
    C --> DB1[("PostgreSQL: ms_customer")]
    P --> DB2[("PostgreSQL: ms_product")]
    O --> DB3[("PostgreSQL: ms_order")]
    U --> DB4[("PostgreSQL: ms_user")]
```

### Component Inventory & Exact Versions

| Component | Path | Port | Database | Runtime / Framework Versions |
|---|---|---:|---|---|
| **Config Server** | `java-services/config-server` | `8888` | — | Java `25`, Spring Boot **`4.0.9`**, Spring Cloud `2025.1.4` (`native` profile) |
| **Discovery (Eureka)** | `java-services/discovery` | `8761` | — | Java `25`, Spring Boot `4.1.2`, Spring Cloud `2025.1.4` |
| **API Gateway** | `java-services/api-gateway` | `8080` | — | Java `25`, Spring Boot `4.1.2`, **Gateway Server WebMVC** (Servlet), OAuth2 Resource Server |
| **Customer Service** | `java-services/customer` | `8081` | `ms_customer` | Java `25`, Spring Boot `4.1.2`, JPA/PostgreSQL, Spring Security + JWT |
| **Product Service** | `java-services/product` | `8082` | `ms_product` | Java `25`, Spring Boot `4.1.2`, JPA/PostgreSQL, Spring Security + JWT |
| **Order Service** | `java-services/order` | `8083` | `ms_order` | **Java `17`**, Spring Boot `4.1.2`, JPA/PostgreSQL, OpenFeign + JWT Relay |
| **User Service** | `java-services/user` | `8084` | `ms_user` | Java `25`, Spring Boot `4.1.2`, JPA/PostgreSQL, `RestClient` → Keycloak Admin API |
| **Keycloak Realm** | `keycloak/realm-export.json` | `8180` | — | Keycloak `26.8.2`, realm `Learn_Microservices` |
| **Keycloak Theme** | `keycloak-theme/learn-microservices` | — | — | PatternFly 5 (`keycloak.v2`) custom login theme |
| **React Frontend** | `react-frontend` | `5173` | — | React `19.3.1`, TypeScript `7.0.2`, Vite `8.3.6`, Router `7.18.7`, TanStack Query `5.108.4`, RHF `7.92.0`, `oidc-client-ts` `3.5.0` |

---

## 2. Backend Infrastructure Services

### 2.1 Config Server (`java-services/config-server`, `:8888`)
- Enabled via `@EnableConfigServer` with `spring.profiles.active=native` and `spring.cloud.config.server.native.search-locations=classpath:/configurations`.
- Serves centralized configuration files from `src/main/resources/configurations/`:
  - **`application.properties` (shared):**
    - `eureka.instance.hostname=localhost`
    - `eureka.client.serviceUrl.defaultZone=http://localhost:8761/eureka/`
    - `spring.cloud.config.override-system-properties=false`
    - `spring.security.oauth2.resourceserver.jwt.issuer-uri=${KEYCLOAK_ISSUER_URI:http://localhost:8180/realms/Learn_Microservices}`
  - **`discovery-service.properties`:** `eureka.instance.hostname=discovery-service`
  - **`api-gateway.properties`:** Port `8080` + 4 WebMVC load-balanced routes (`lb://customer-service`, `lb://product-service`, `lb://order-service`, `lb://user-service`).
  - **`customer-service.properties` / `product-service.properties` / `order-service.properties` / `user-service.properties`:**
    - Ports `8081`–`8084`, PostgreSQL databases `ms_customer`, `ms_product`, `ms_order`, `ms_user` (default credentials `${DB_USERNAME:postgres}` / `${DB_PASSWORD:root}`), `spring.jpa.hibernate.ddl-auto=update`, SQL logging enabled.
    - `order-service.properties` additionally sets OpenFeign timeouts (`connect-timeout=2000`, `read-timeout=5000`, `logger-level=basic`).
    - `user-service.properties` additionally sets `keycloak.admin.server-url`, `keycloak.admin.realm`, `keycloak.admin.client-id=user-service`, `keycloak.admin.client-secret=${KEYCLOAK_ADMIN_CLIENT_SECRET}` (required, no default).

### 2.2 Discovery Server (`java-services/discovery`, `:8761`)
- Standard `@EnableEurekaServer` with `registerWithEureka=false` and `fetchRegistry=false`.

### 2.3 API Gateway (`java-services/api-gateway`, `:8080`)
- Uses **Spring Cloud Gateway Server WebMVC** (Servlet-based, not WebFlux).
- **Routes:**
  - `/api/v1/customers/**` → `lb://customer-service`
  - `/api/v1/products/**`, `/api/v1/categories/**` → `lb://product-service`
  - `/api/v1/orders/**` → `lb://order-service`
  - `/api/v1/users/**` → `lb://user-service`
- **Security (`SecurityConfig`):** CSRF disabled, stateless sessions, `anyRequest().authenticated()`, standard JWT validation against Keycloak `issuer-uri`. No role checks at gateway (role authorization is enforced by each downstream service). No CORS configuration (dev frontend relies on Vite's `/api` proxy).
- **Error Handling:**
  - `SecurityErrorHandler` writes RFC 7807 `application/problem+json` on `401` (with `WWW-Authenticate` header) and `403`.
  - `GatewayExceptionHandler` catches `HttpServerErrorException` and returns `{timestamp, status, message}`.

---

## 3. Domain Microservices

### Common Cross-Cutting Security & Error Pattern
Every domain service (`customer`, `product`, `order`, `user`) implements:
- `@EnableWebSecurity` + `@EnableMethodSecurity` with stateless JWT resource server (`anyRequest().authenticated()`, CSRF disabled).
- `KeycloakRealmRoleConverter`: extracts `realm_access.roles` from JWT into `SimpleGrantedAuthority` **without** a `ROLE_` prefix.
- Method-level `@PreAuthorize("hasAuthority('<AREA>_<ACTION>')")` via a `Permissions` constants class.
- `SecurityErrorHandler` + `GlobalExceptionHandler` (`extends ResponseEntityExceptionHandler`) returning RFC 7807 `ProblemDetail` (`application/problem+json`), including a field-level `errors` map on `400` validation failures.

---

### 3.1 Customer Service (`java-services/customer`, `:8081`, DB: `ms_customer`)

**Entities & Enums:**
- `Customer` (`customers`): `id`, `firstName` (100), `lastName` (100), `email` (unique, 255), `phoneNumber` (20, nullable), `status` (`ACTIVE`, `INACTIVE`, `BLOCKED`; default `ACTIVE`), `addresses` (`@OneToMany(mappedBy="customer", cascade=ALL, orphanRemoval=true)`), `createdAt`, `updatedAt`.
- `Address` (`addresses`): `id`, `type` (`HOME`, `WORK`, `BILLING`, `SHIPPING`), `street` (255), `city` (100), `state` (100, nullable), `postalCode` (20), `country` (100), `customer` (`@ManyToOne(LAZY)`).

**Endpoints (`/api/v1/customers`):**

| Method | Path | Role Required | Response | Notes |
|---|---|---|---|---|
| `POST` | `/api/v1/customers` | `CUSTOMER_ADD` | `201 Created` + `Location` (`CustomerResponse`) | Normalizes email; checks uniqueness (409) |
| `GET` | `/api/v1/customers/{id}` | `CUSTOMER_VIEW` | `200 OK` (`CustomerResponse`) | Includes full addresses list |
| `GET` | `/api/v1/customers` | `CUSTOMER_VIEW` | `200 OK` (`PagedResponse<CustomerSummaryResponse>`) | Default `size=20, sort=id` |
| `PUT` | `/api/v1/customers/{id}` | `CUSTOMER_EDIT` | `200 OK` (`CustomerResponse`) | Replaces entire `addresses` collection; preserves `status` |
| `PATCH` | `/api/v1/customers/{id}/status` | `CUSTOMER_EDIT` | `200 OK` (`CustomerResponse`) | Free status update (no transition rules) |
| `DELETE` | `/api/v1/customers/{id}` | `CUSTOMER_DELETE` | `204 No Content` | Hard delete; cascades to addresses |

**Tests:** `CustomerApplicationTests` (contextLoads), `KeycloakRealmRoleConverterTest` (3 tests), `CustomerControllerSecurityTest` (`@WebMvcTest`, 4 tests).

---

### 3.2 Product Service (`java-services/product`, `:8082`, DB: `ms_product`)

**Entities & Enums:**
- `Category` (`categories`): `id`, `name` (unique, 100), `description` (500, nullable), `createdAt`, `updatedAt`.
- `Product` (`products`): `id`, `name` (200), `description` (2000, nullable), `sku` (unique, 50, normalized uppercase), `price` (`BigDecimal(12,2)`), `stockQuantity` (default `0`), `status` (`DRAFT`, `ACTIVE`, `OUT_OF_STOCK`, `DISCONTINUED`; default `DRAFT`), `category` (`@ManyToOne(LAZY)`), `createdAt`, `updatedAt`.

**Repositories & Search:**
- `ProductRepository` overrides `findById` and `findAll(Specification, Pageable)` with `@EntityGraph(attributePaths = "category")` to prevent N+1 queries.
- `ProductSpecifications` supports dynamic filtering by `categoryId`, `status`, and properly escaped case-insensitive `LIKE` matching on `name` or `sku`.

**Endpoints (both controllers use `PRODUCT_*` roles):**

| Method | Path | Role Required | Response | Notes |
|---|---|---|---|---|
| `POST` | `/api/v1/categories` | `PRODUCT_ADD` | `201 Created` (`CategoryResponse`) | Case-insensitive duplicate name check (409) |
| `GET` | `/api/v1/categories/{id}` | `PRODUCT_VIEW` | `200 OK` (`CategoryResponse`) | |
| `GET` | `/api/v1/categories` | `PRODUCT_VIEW` | `200 OK` (`List<CategoryResponse>`) | Unpaginated, sorted by `name` |
| `PUT` | `/api/v1/categories/{id}` | `PRODUCT_EDIT` | `200 OK` (`CategoryResponse`) | |
| `DELETE` | `/api/v1/categories/{id}` | `PRODUCT_DELETE` | `204 No Content` | Blocked with `409 ResourceInUseException` if products reference it |
| `POST` | `/api/v1/products` | `PRODUCT_ADD` | `201 Created` (`ProductResponse`) | Uppercases SKU; checks uniqueness (409) & category existence (404) |
| `GET` | `/api/v1/products/{id}` | `PRODUCT_VIEW` | `200 OK` (`ProductResponse`) | |
| `GET` | `/api/v1/products` | `PRODUCT_VIEW` | `200 OK` (`PagedResponse<ProductResponse>`) | Filters: `categoryId`, `status`, `q`; default `size=20, sort=id` |
| `PUT` | `/api/v1/products/{id}` | `PRODUCT_EDIT` | `200 OK` (`ProductResponse`) | Preserves `stockQuantity`/`status` if omitted |
| `PATCH` | `/api/v1/products/{id}/status` | `PRODUCT_EDIT` | `200 OK` (`ProductResponse`) | |
| `PATCH` | `/api/v1/products/{id}/stock` | `PRODUCT_EDIT` | `200 OK` (`ProductResponse`) | Sets absolute `stockQuantity` (≥ 0) |
| `DELETE` | `/api/v1/products/{id}` | `PRODUCT_DELETE` | `204 No Content` | Hard delete |

**Tests:** `ProductApplicationTests`, `KeycloakRealmRoleConverterTest` (3 tests), `ProductControllerSecurityTest` (`@WebMvcTest`, 4 tests). (`CategoryController` has no tests.)

---

### 3.3 Order Service (`java-services/order`, `:8083`, DB: `ms_order`)

**Entities & Enums:**
- `Order` (`orders`, indexed on `customer_id`): `id`, `orderNumber` (unique, 30, format `ORD-yyyyMMdd-XXXXXXXX`), `customerId`, `status` (`PENDING`, `CONFIRMED`, `PAID`, `SHIPPED`, `DELIVERED`, `CANCELLED`; default `PENDING`), `totalAmount` (`BigDecimal(12,2)`), `shippingAddress` (500), `notes` (1000, nullable), `items` (`@OneToMany(cascade=ALL, orphanRemoval=true)`), `createdAt`, `updatedAt`.
- `OrderItem` (`order_items`): `id`, `order` (`@ManyToOne(LAZY)`), `productId`, point-in-time snapshots (`productName`, `sku`, `unitPrice`), `quantity`. `lineTotal` is computed (`unitPrice * quantity`).

**Inter-Service Calls & Token Relay:**
- `CustomerClient` (`@FeignClient("customer-service")`): `GET /api/v1/customers/{id}`
- `ProductClient` (`@FeignClient("product-service")`): `GET /api/v1/products/{id}` (read-only)
- `BearerTokenRelayInterceptor` (`feign.RequestInterceptor`): extracts the caller's Bearer JWT from `SecurityContextHolder` (`AbstractOAuth2TokenAuthenticationToken`) and attaches `Authorization: Bearer <token>` to outgoing Feign calls. Therefore `POST /api/v1/orders` requires the caller to hold `ORDER_ADD`, `CUSTOMER_VIEW`, and `PRODUCT_VIEW`.

**Business Rules (`OrderServiceImpl`):**
- `create()` is deliberately non-transactional across remote calls: verifies customer exists & is `ACTIVE`, merges duplicate `productId` quantities, verifies each product exists, is `ACTIVE`, and has `stockQuantity >= quantity`, snapshots pricing, computes `totalAmount`, and persists.
- **State Machine (`OrderStatus.canTransitionTo`):**
  - `PENDING` → `CONFIRMED` | `CANCELLED`
  - `CONFIRMED` → `PAID` | `CANCELLED`
  - `PAID` → `SHIPPED` | `CANCELLED`
  - `SHIPPED` → `DELIVERED`
  - `DELIVERED` / `CANCELLED` → terminal (no transitions)

**Endpoints (`/api/v1/orders`):**

| Method | Path | Role Required | Response | Notes |
|---|---|---|---|---|
| `POST` | `/api/v1/orders` | `ORDER_ADD` (+ `CUSTOMER_VIEW`, `PRODUCT_VIEW`) | `201 Created` (`OrderResponse`) | Checks customer & product status/stock; no stock deduction |
| `GET` | `/api/v1/orders/{id}` | `ORDER_VIEW` | `200 OK` (`OrderResponse`) | Loads items via `@EntityGraph` |
| `GET` | `/api/v1/orders` | `ORDER_VIEW` | `200 OK` (`PagedResponse<OrderSummaryResponse>`) | Filters: `customerId`, `status`; default `size=20, sort=createdAt DESC` |
| `PATCH` | `/api/v1/orders/{id}/status` | `ORDER_EDIT` | `200 OK` (`OrderResponse`) | Enforces `OrderStatus.canTransitionTo` (409 if invalid) |

*(No `PUT` or `DELETE` endpoints; `Permissions.ORDER_DELETE` is declared but unused.)*

**Tests:** `OrderApplicationTests`, `KeycloakRealmRoleConverterTest` (3 tests), `OrderControllerSecurityTest` (4 tests), `OrderServiceImplTest` (11 Mockito unit tests).

---

### 3.4 User Service (`java-services/user`, `:8084`, DB: `ms_user`)

**Entities & Enums:**
- `UserProfile` (`user_profiles`): `id`, `keycloakId` (unique, 36), `firstName` (100), `lastName` (100, nullable), `email` (unique, 255, lowercase), `username` (unique, 100, lowercase; defaults to `email` if omitted), `phoneNumber` (20), `presentAddress` (500), `permanentAddress` (500, nullable), `gender` (`MALE`, `FEMALE`, `OTHER`), `religion` (`ISLAM`, `HINDUISM`, `BUDDHISM`, `CHRISTIANITY`, `JUDAISM`, `SIKHISM`, `OTHER`, `PREFER_NOT_TO_SAY`; nullable), `userType` (`ADMIN`, `MANAGER`, `STAFF`), `enabled` (boolean, default `true`), `createdBy` (from JWT `preferred_username`), `createdAt`, `updatedAt`.

**Keycloak Admin Integration (`KeycloakAdminClient`, `UserTypeRoles`):**
- Uses Spring `RestClient` with `client_credentials` grant (`user-service` service account) and synchronized in-memory token caching (10-second pre-expiry buffer).
- Calls Keycloak Admin REST APIs to create users (`temporary: true` password, `emailVerified: true`), fetch/assign/remove realm roles, update names, toggle `enabled`, and idempotently delete users (ignoring 404).
- **Role Matrix (`UserTypeRoles`):**
  - `ADMIN` (17 roles): `ADMIN` + all 16 CRUD roles (`CUSTOMER_*`, `PRODUCT_*`, `ORDER_*`, `USER_*`).
  - `MANAGER` (11 roles): `MANAGER` + `ADD`/`VIEW`/`EDIT` on `CUSTOMER`/`PRODUCT`/`ORDER` + `USER_VIEW`.
  - `STAFF` (6 roles): `STAFF` + `CUSTOMER_ADD`, `CUSTOMER_VIEW`, `PRODUCT_VIEW`, `ORDER_ADD`, `ORDER_VIEW`.
- **Safety & Rollback Rules:**
  - Non-transactional `create`: if role assignment or DB save throws, deletes the newly created Keycloak user.
  - Self-protection: blocks changing own `userType`, disabling own account, or deleting own account (`BusinessRuleException` → 409).
  - Role diff sync on `update`: computes removed/added roles and updates Keycloak accordingly.

**Endpoints (`/api/v1/users`):**

| Method | Path | Role Required | Response | Notes |
|---|---|---|---|---|
| `POST` | `/api/v1/users` | `USER_ADD` | `201 Created` (`UserResponse`) | Creates in Keycloak + assigns roles + saves profile |
| `GET` | `/api/v1/users/{id}` | `USER_VIEW` | `200 OK` (`UserResponse`) | |
| `GET` | `/api/v1/users` | `USER_VIEW` | `200 OK` (`PagedResponse<UserSummaryResponse>`) | Filters: `userType`, `q` (firstName/lastName/email/username); default `createdAt DESC` |
| `PUT` | `/api/v1/users/{id}` | `USER_EDIT` | `200 OK` (`UserResponse`) | Updates names/roles in Keycloak + profile in DB |
| `PATCH` | `/api/v1/users/{id}/status` | `USER_EDIT` | `200 OK` (`UserResponse`) | Enables/disables in Keycloak + DB |
| `DELETE` | `/api/v1/users/{id}` | `USER_DELETE` | `204 No Content` | Hard deletes in Keycloak + DB |

**Tests:** `UserTypeRolesTest` (4 tests), `KeycloakRealmRoleConverterTest` (3 tests), `UserControllerSecurityTest` (4 tests), `UserServiceImplTest` (10 Mockito tests).

---

## 4. Keycloak Realm Export & Custom Login Theme

### 4.1 Realm Export (`keycloak/realm-export.json`)
- **Realm:** `Learn_Microservices` (Keycloak `26.8.2`, `loginTheme: "learn-microservices"`, RS256, 5m access token, 30m SSO idle, `loginWithEmailAllowed: true`, `lastName` optional in declarative user profile).
- **3 Custom Clients:**
  1. `learn-microservices-client` (confidential, `${KEYCLOAK_CLIENT_SECRET}`): Standard + Direct Access Grants + Service Accounts (used by Postman/curl).
  2. `learn-microservices-web` (public, PKCE `S256` required): Standard flow for React app (`http://localhost:5173/*`). Also exported standalone at `react-frontend/keycloak/learn-microservices-web.json`.
  3. `user-service` (confidential, `${KEYCLOAK_ADMIN_CLIENT_SECRET}`): Service account only, includes Keycloak 26.8+ default scope `kc-admin-api` and `realm-management` client roles (`view-realm`, `query-users`, `manage-users`, `view-users`).
- **19 Custom Realm Roles:** 16 `<AREA>_<ACTION>` permissions + 3 marker roles (`ADMIN`, `MANAGER`, `STAFF`).
- **3 Demo Users** (all password `password123`, `temporary: false`):
  - `admin.user`: `ADMIN` + all 16 CRUD roles
  - `order.clerk`: `ORDER_ADD`, `ORDER_VIEW`, `ORDER_EDIT`, `CUSTOMER_VIEW`, `PRODUCT_VIEW`
  - `viewer.user`: `CUSTOMER_VIEW`, `PRODUCT_VIEW`, `ORDER_VIEW`

### 4.2 Custom Login Theme (`keycloak-theme/learn-microservices/`)
- Inherits from `keycloak.v2` (PatternFly 5).
- Split 2-column layout (`.lm-shell`) in `template.ftl`: left dark brand column with inline SVG microservices architecture diagram and feature bullets (collapses below `960px`); right unwrapped flat login card.
- Custom light/dark CSS tokens in `resources/css/learn.css` aligned with `react-frontend`, custom `messages_en.properties`, and custom SVG favicon.

---

## 5. React Frontend (`react-frontend/`)

- **Auth & RBAC (`src/auth/`):**
  - `oidc-client-ts` + `react-oidc-context` using Authorization Code + PKCE (`S256`), `sessionStorage` token store, `automaticSilentRenew: true`, callback at `/auth/callback` restoring `returnTo` URL+query.
  - Decodes `access_token` via `jwt-decode` to extract `realm_access.roles` (`src/auth/roles.ts`).
  - Route guards (`RequireAuth`, `RequirePermission`), permission-filtered navigation (`AppLayout`), and action-level visibility checks (`useCurrentUser().can(...)`).
- **API & State (`src/api/`):**
  - `httpClient.ts` attaches `Authorization: Bearer <token>`, converts RFC 7807 `ProblemDetail` to `ApiError` (with `fieldErrors`), and Vite proxies `/api` → `http://localhost:8080` in dev.
  - `queryClient.ts` globally redirects to login on `401`, disables retries on `400/401/403/404/409`, and uses `staleTime: 30_000`.
  - `forms.ts` converts Java bracket field error paths (`addresses[0].street`) to `react-hook-form` dot paths (`addresses.0.street`).
- **Feature Modules (`src/features/` — all lazy-loaded in `src/app/router.tsx`):**
  - **Dashboard (`/`)**: Greeting, filtered permission chips, and permitted module cards.
  - **Customers (`/customers`, `/new`, `/:id/edit`)**: Paginated list with inline status `<select>`, dynamic `useFieldArray` addresses form, delete confirmation.
  - **Categories (`/categories`)**: Single-page inline create/edit form + table + delete confirmation.
  - **Products (`/products`, `/new`, `/:id/edit`)**: Paginated list with search/status/category filters, create/edit form, delete confirmation. *(Does not expose standalone `PATCH /status` or `PATCH /stock` UI.)*
  - **Orders (`/orders`, `/new`, `/:id`)**: Paginated list filtered by status/customerId; create page with customer & active-product pickers, multi-row line items + live estimated total; detail page with state-machine action buttons + confirmation dialogs.
  - **Users (`/users`, `/new`, `/:id/edit`)**: Paginated list filtered by search/userType; registration & edit form (optional username, temporary password on create, "Same as present address" helper), Enable/Disable toggle, delete confirmation.
- **Shared Components (`src/components/`):** Native `<dialog>` `ConfirmDialog`, `ToastProvider` (4.5s auto-dismiss), `StatusBadge`, `Pagination`, `FormField`, `Button`, `Spinner`, `EmptyState`, `ErrorState`, `Can`.
- **Tests:** 5 Vitest files (16 tests total) covering `httpClient`, `RequireAuth`, `roles`, `Can`, and `orderStatus`.

---

## 6. Documentation & Postman Collection

- **Docs:** `README.md`, `docs/oauth-keycloak-guide.md`, `docs/user-registration.md`, `docs/keycloak-login-theme.md`, `react-frontend/README.md`, `keycloak-theme/README.md`.
- **Postman (`MicroService Keycloak.postman_collection.json`):** 6 folders, 51 requests total (3 Keycloak ROPC login requests that save `{{accessToken}}`, 7 `customer-service`, 18 `product-service`, 9 `order-service`, 8 `user-service`, and 6 `api-gateway` including 401/403 verification).

---

## 7. Notable Bugs, Gaps & Inconsistencies Found

### High-Impact Functional & Distributed Consistency Issues
1. **No inventory deduction or restoration in `order-service`:** `OrderServiceImpl.create()` only *checks* `product.stockQuantity() < quantity` via `GET`. Stock is never decremented on order creation nor restored on cancellation, allowing unlimited overselling.
2. **Downstream `401`/`403` masked as `503 Service Unavailable` in `order-service`:** When a caller has `ORDER_ADD` without `CUSTOMER_VIEW` or `PRODUCT_VIEW`, the relayed Feign call fails with `403`, which `order`'s `GlobalExceptionHandler` catches under generic `FeignException` and turns into `503`.
3. **Stale `updatedAt` & `id: null` addresses on updates:**
   - `CustomerServiceImpl.update()` clears/re-adds addresses and maps the response before JPA flush — returning `id: null` for every address and stale `updatedAt`.
   - `product-service` (`PUT`, `PATCH /status`, `PATCH /stock`) and `order-service` (`PATCH /status`) similarly return stale `updatedAt`.
4. **No rollback on `user-service` update/status/delete + `KeycloakAdminClient` resilience gaps:**
   - Unlike `create`, partial failures during `update`, `updateStatus`, or `delete` leave Keycloak and PostgreSQL out of sync.
   - `KeycloakAdminClient` does not invalidate its cached token on an early `401`, and performs N+1 sequential `GET /roles/{name}` calls (17 HTTP calls per `ADMIN` created).
5. **Frontend blocks editing users whose email contains `+`:** `UserFormPage.tsx` uses `readOnly` (not `disabled`) for `username` on edit and falls back to `email`. RHF still validates `readOnly` fields against `/^[A-Za-z0-9._@-]{3,100}$/`, causing validation failure on an uneditable field.

### Validation, API & Frontend Edge Cases
6. **Customer invalid `?sort=` returns `500`:** `customer`'s `GlobalExceptionHandler` does not handle `PropertyReferenceException` (unlike `product`, `order`, and `user`).
7. **Validation vs DB / business rule mismatches:**
   - `CustomerRequest.phoneNumber` regex allows 21 chars (`+` + 20) while DB `phone_number` is `length = 20` (and accepts 7–20 spaces).
   - `CreateUserRequest.email` allows 255 chars, but falls back into `user_profiles.username` (`length = 100`).
   - `OrderRequest` `@Max(1000)` is validated *before* duplicate `productId` lines are summed, allowing >1000 units per product.
   - `KeycloakAdminClient` maps any Keycloak `409` to `"email already exists"` even on duplicate `username`.
8. **Frontend quirks:**
   - `OrderCreatePage.tsx` reads `errors.items?.root?.message` while `applyServerErrors` sets `errors.items.message`; also loads inactive/blocked customers into the dropdown (hardcoded `size: 200`).
   - `queryClient.ts` `401` handler omits `returnTo` and has no guard against concurrent 401 redirects.
   - `useSaveCategory` calls `queryClient.invalidateQueries()` with no key filter (invalidates entire app cache).
   - `api-gateway` has no CORS configuration (works in dev only via Vite proxy).

### Configuration, Versioning & Documentation Drift
9. **Version mismatches:** `java-services/order/pom.xml` sets `java.version = 17` (all other services use `25`); `java-services/config-server/pom.xml` uses Spring Boot `4.0.9` (all others use `4.1.2`).
10. **Documentation drift:** `docs/oauth-keycloak-guide.md`, `react-frontend/README.md`, `LandingPage.tsx`, and Postman `admin.user` descriptions still reference the pre-`user-service` state (3 services / 12 roles / port `3000`) in several places.
11. **Local-dev security omissions:** Config Server (`:8888`) and Eureka (`:8761`) have no authentication; no JWT `aud` verification; `fullScopeAllowed: true`; `bruteForceProtected: false`; no password policy; plaintext `password123` demo users; `${KEYCLOAK_...}` placeholders in `realm-export.json` require substitution/env expansion at import time.
