# AIKYA Service Registry

## 1. Purpose

The `aikya-service-registry` application provides service discovery for the AIKYA Commerce microservices architecture. It uses Netflix Eureka Server through Spring Cloud Netflix.

Other AIKYA services will act as Eureka clients and register their service instances with this registry. The API Gateway and other services can use service discovery rather than relying only on hard-coded service locations.

## 2. Repository and application details

| Setting | Value |
|---|---|
| GitHub repository | `aikya-service-registry` |
| Build | Maven |
| Language | Java |
| Java version | 21 |
| Spring Boot version | 4.2.0 |
| Spring Cloud release train | 2026.0.0 |
| Group | `com.aikya` |
| Artifact | `aikya-service-registry` |
| Application name | `aikya-service-registry` |
| Java package | `com.aikya.serviceregistry` |
| Packaging | JAR |
| HTTP port | `8761` |

## 3. Dependencies

The project was generated using Spring Initializr with these dependencies:

| Dependency | Purpose |
|---|---|
| Eureka Server (`spring-cloud-starter-netflix-eureka-server`) | Enables the Eureka discovery server |
| Spring Boot Actuator (`spring-boot-starter-actuator`) | Provides application monitoring endpoints |
| Spring Boot DevTools (`spring-boot-devtools`) | Supports development-time restart |
| Spring Boot Actuator Test (`spring-boot-starter-actuator-test`) | Test-scope support added by Initializr |

Spring Cloud dependency versions are managed through the Spring Cloud BOM in `pom.xml`.

## 4. Application entry point

Source file:

`src/main/java/com/aikya/serviceregistry/AikyaServiceRegistryApplication.java`

The application uses:

- `@SpringBootApplication` to enable Spring Boot component scanning and auto-configuration.
- `@EnableEurekaServer` to enable the Eureka Server.

The main method starts the Spring Boot application using `SpringApplication.run(...)`.

## 5. Configuration

File:

`src/main/resources/application.properties`

Current configuration:

```properties
spring.application.name=aikya-service-registry

server.port=8761

eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
```

Configuration notes:

- `spring.application.name` identifies the application.
- `server.port=8761` exposes the registry on port 8761.
- `eureka.client.register-with-eureka=false` configures the registry not to register itself as a Eureka client.
- `eureka.client.fetch-registry=false` configures it not to fetch the registry as a client.

This is the standalone registry configuration for local development.

## 6. Run locally

Open a terminal in the repository root:

```powershell
.\mvnw.cmd spring-boot:run
```

Keep the process running while using the registry. Stop it with `Ctrl+C`.

## 7. Access the Eureka Dashboard

After the application starts, open:

[http://localhost:8761](http://localhost:8761)

The Eureka dashboard is the browser-based view of the registry. When no other AIKYA services have been started and registered, the registered-instances area may be empty.

The Eureka service endpoint is:

`http://localhost:8761/eureka/`

## 8. Build and test

Run the Maven wrapper from the repository root:

```powershell
.\mvnw.cmd clean test
```

The initial project test completed successfully:

- Tests run: 1
- Failures: 0
- Errors: 0
- Result: `BUILD SUCCESS`

## 9. Successful local startup verification

The local startup was verified on 6 December 2026. The application logs confirmed:

- Eureka Server initialization completed.
- Eureka Server reported `Started Eureka Server`.
- Embedded Tomcat started on HTTP port `8761`.
- Spring Boot reported `Started AikyaServiceRegistryApplication`.

The dashboard was then opened successfully at `http://localhost:8761`.

## 10. Role in the AIKYA architecture

The service registry is shared infrastructure. It is not a business-domain microservice and does not own user, product, cart, order, inventory, payment, or notification data.

Planned consumers include:

- `aikya-api-gateway`
- `aikya-user-service`
- `aikya-product-service`
- `aikya-cart-service`
- `aikya-order-service`
- `aikya-inventory-service`
- `aikya-payment-service`
- `aikya-notification-service`

Each service will be configured as a Eureka client when that service is implemented. Client registration and discovery configuration belongs in the individual service's configuration.

## 11. Current scope and next work

Completed:

- Generated the Spring Boot Maven project.
- Added and enabled Eureka Server.
- Configured the standalone registry on port 8761.
- Ran the Maven test successfully.
- Started the application and verified the dashboard.

Not yet covered by this document:

- Registering the other AIKYA services as Eureka clients.
- High-availability or multi-node Eureka deployment.
- Docker/container deployment.
- Production security, TLS, and deployment configuration.

These topics will be addressed in the relevant implementation phases.
