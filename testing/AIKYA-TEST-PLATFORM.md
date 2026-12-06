# AIKYA Test Platform

## Purpose

The AIKYA Test Platform is the centralized automated testing project for the AIKYA Commerce microservices ecosystem. It provides independently executable test suites for each service and coordinated integration suites for cross-service workflows.

This is a development and CI testing tool, not a business microservice and not part of customer-facing production traffic.

## Repository

- GitHub repository: `aikya-commerce/aikya-test-platform`
- Java package: `com.aikya.testplatform`
- Initial scope: automated tests and test support code
- Test execution: locally and in CI

## Testing principles

1. Every service must have an independently runnable test suite.
2. A service's isolated tests must not require unrelated AIKYA services to be running.
3. Use mocks or service virtualization for unavailable downstream dependencies in isolated tests.
4. Use dedicated integration suites when validating real service-to-service behavior.
5. Keep test data, environment configuration, and credentials outside source control where appropriate.
6. Produce clear pass/fail/skip results and retain diagnostic output in CI.

## Test suites

| Suite | Initial validation scope |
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

## Test layers

- **Unit tests:** test individual classes and business rules without network dependencies.
- **Service/API tests:** test one running service through its public HTTP interface.
- **Component tests:** test a service with controlled dependencies such as WireMock.
- **Contract tests:** verify provider/consumer API expectations.
- **Integration tests:** validate selected interactions between multiple real services.
- **End-to-end tests:** validate complete business journeys when the required environment is available.
- **Performance tests:** run separately with controlled load profiles; do not mix with ordinary unit-test runs.

## Suggested technology

Choose tools incrementally based on each suite's needs:

- JUnit 5 for test execution
- Spring Boot Test for Spring application tests
- REST Assured for HTTP API assertions
- WireMock for controlled HTTP dependencies
- Testcontainers for disposable infrastructure in integration tests
- Maven Surefire and Failsafe for unit/component and integration test phases

Do not add every dependency up front. Introduce each tool when a concrete test requires it.

## Initial milestone: Eureka registration test

The first scenario will validate the existing Service Registry:

1. Start `aikya-service-registry`.
2. Start a test Eureka client with application name `AIKYA-TEST-SERVICE`.
3. Verify that the client appears in Eureka's application registry.
4. Verify the registered instance metadata and status.
5. Stop the test client and observe the expected deregistration/lease-expiration behavior.
6. Keep this scenario repeatable locally and in CI.

The test client should be a fixture/application launched by the test platform, not a permanent business service.

## Repository boundary

The test platform owns test suites, fixtures, test data, test configuration templates, and test reports. Production application code remains in its respective service repository. Service-specific unit tests should also remain alongside the service implementation; the platform complements those tests with cross-repository API, component, contract, and integration validation.
