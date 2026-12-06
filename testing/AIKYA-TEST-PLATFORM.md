# AIKYA Test Platform

## 1. Purpose

The AIKYA Test Platform is the centralized automated testing project for the AIKYA Commerce microservices ecosystem. It is intended to provide independently executable test suites for each service and coordinated integration suites for cross-service workflows.

This is a development and CI testing tool, not a business microservice and not part of customer-facing production traffic.

## 2. Repository and project details

- GitHub repository: `aikya-commerce/aikya-test-platform`
- Build: Maven
- Language: Java 21
- Spring Boot: 4.2.0
- Spring Cloud release train: 2026.0.0
- Group / package root: `com.aikya` / `com.aikya.testplatform`
- Initial application: `EurekaTestClientApplication`
- Initial application name: `AIKYA-TEST-SERVICE`

The project is being built incrementally. The current Spring Boot application is a test fixture and smoke-test endpoint used to validate the registry and gateway infrastructure. It is not a permanent business service.

## 3. Testing principles

1. Every service must have an independently runnable test suite.
2. A service's isolated tests must not require unrelated AIKYA services to be running.
3. Use mocks or service virtualization for unavailable downstream dependencies in isolated tests.
4. Use dedicated integration suites when validating real service-to-service behavior.
5. Keep test data, environment configuration, and credentials outside source control where appropriate.
6. Produce clear pass/fail/skip results and retain diagnostic output in CI.

## 4. Planned test suites

| Suite | Validation scope |
|---|---|
| Service Registry | Eureka health, client registration, discovery, instance lifecycle |
| API Gateway | Routing, filters, authentication integration, error handling |
| User Service | User APIs, validation, security and authorization |
| Product Service | Catalogue APIs, validation and business rules |
| Cart Service | Cart APIs and product interaction |
| Order Service | Order lifecycle and downstream integration |
| Inventory Service | Stock operations and reservation behavior |
| Payment Service | Payment workflows using safe test doubles; never real charges |
| Notification Service | Message generation and provider integration using test doubles |

## 5. Test layers

- **Unit tests:** test individual classes and business rules without network dependencies.
- **Service/API tests:** test one running service through its public HTTP interface.
- **Component tests:** test a service with controlled dependencies such as WireMock.
- **Contract tests:** verify provider/consumer API expectations.
- **Integration tests:** validate selected interactions between multiple real services.
- **End-to-end tests:** validate complete business journeys when the required environment is available.
- **Performance tests:** run separately with controlled load profiles; do not mix with ordinary unit-test runs.

## 6. Current implementation

### 6.1 Eureka test client

The current application starts as a Eureka client with the service ID `AIKYA-TEST-SERVICE`.

Configuration in `src/main/resources/application.properties`:

```properties
spring.application.name=AIKYA-TEST-SERVICE
server.port=0

eureka.client.service-url.defaultZone=http://localhost:8761/eureka/
eureka.client.register-with-eureka=true
eureka.client.fetch-registry=true

eureka.instance.prefer-ip-address=true
eureka.instance.instance-id=${spring.application.name}:${random.value}
```

The application uses a random local port (`server.port=0`) so it can run without reserving a fixed test port. A unique instance ID is generated for each run.

The `EurekaTestClientApplication` startup runner polls discovery for up to 60 seconds. It reports PASS after it can retrieve its own service instance from Eureka; otherwise, it fails startup with a diagnostic message.

### 6.2 Test HTTP endpoint

The test fixture exposes:

```http
GET /api/test/hello
```

Example response:

```json
{
  "service": "AIKYA-TEST-SERVICE",
  "message": "Hello from the AIKYA test service!",
  "status": "UP"
}
```

This endpoint is intentionally small. It exists to verify HTTP reachability and gateway routing, not to represent a business API.

### 6.3 Dependencies currently used

- Eureka Discovery Client: registers the test fixture and queries service discovery.
- Spring Boot Web: provides the embedded HTTP server and REST endpoint.
- Spring Boot Maven Plugin: runs/packages the application.

The Maven project uses the Spring Cloud BOM to manage Spring Cloud dependency versions.

## 7. Verified infrastructure scenarios

The following local checks were completed on 6 December 2026.

### 7.1 Service Registry

- Started `aikya-service-registry` on port `8761`.
- Confirmed the Eureka dashboard was available at `http://localhost:8761`.
- Confirmed the registry health endpoint returned HTTP 200 with status UP.
- Confirmed the Eureka applications endpoint responded.

### 7.2 Test client registration and discovery

- Started `AIKYA-TEST-SERVICE` from the test-platform project.
- Observed successful registration with Eureka (HTTP 204 in the client logs).
- Observed successful registry fetch/discovery (HTTP 200 in the client logs).
- The test runner reported `PASS: Eureka returned service ID: AIKYA-TEST-SERVICE` and printed the discovered instance metadata.
- The Eureka dashboard showed the test service instance as UP.

### 7.3 Gateway routing through Eureka

The API Gateway was configured with this smoke-test route:

| Setting | Value |
|---|---|
| Route ID | `aikya-test-service` |
| Destination | `lb://AIKYA-TEST-SERVICE` |
| Path predicate | `/api/test/**` |
| Test request | `GET http://localhost:8080/api/test/hello` |

The request returned the test endpoint's JSON response through the gateway. This verified the local request path:

`Client → API Gateway (8080) → Eureka discovery → AIKYA-TEST-SERVICE (random port)`

This is an infrastructure smoke test across the registry, gateway, and test fixture. It is not yet a fully automated integration test executed by a test runner.

## 8. Running the current local scenario

Start the applications in separate terminals, in this order:

1. In `aikya-service-registry`, run `./mvnw spring-boot:run`.
2. In `aikya-test-platform`, run `./mvnw spring-boot:run`.
3. In `aikya-api-gateway`, run `./mvnw spring-boot:run`.

Then call:

```http
GET http://localhost:8080/api/test/hello
```

On Windows PowerShell, use `mvnw.cmd spring-boot:run` instead of the Git Bash wrapper command. Keep all three applications running during the smoke test. Stop each with `Ctrl+C`.

## 9. Suggested technology

Introduce tools incrementally as concrete test cases require them:

- JUnit 5 for test execution
- Spring Boot Test for Spring application tests
- REST Assured for HTTP API assertions
- WireMock for controlled HTTP dependencies
- Testcontainers for disposable infrastructure in integration tests
- Maven Surefire and Failsafe for unit/component and integration test phases

Do not add every dependency up front. The current gateway smoke test was manually invoked and verified; the next step is to turn the checks into repeatable automated tests.

## 10. Next implementation steps

1. Add automated tests for registry health and client registration/discovery.
2. Add automated gateway route tests, including downstream-unavailable behavior.
3. Organize test suites by service while keeping isolated tests independent.
4. Introduce controlled test fixtures and test data conventions.
5. Add CI execution and publish test reports.
6. Add contract and selected multi-service integration tests as business services become available.

## 11. Repository boundary

The test platform owns cross-repository test suites, test fixtures, test data, test configuration templates, and test reports. Production application code remains in its respective service repository. Service-specific unit tests should also remain alongside the service implementation; the platform complements those tests with cross-repository API, component, contract, and integration validation.

## 12. Technology not yet introduced

JUnit/REST Assured-based automated HTTP suites, WireMock, Testcontainers, contract testing, performance testing, and CI workflows are planned but are not yet established as completed capabilities. Do not treat the successful manual smoke test as proof that these automated test layers already exist.
