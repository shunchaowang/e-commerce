# Project: E-commerce

This is a e-commerce inventory management application built with a microservices architecture. The system allows the
business owners to browse products, manage inventory and receive notifications. The whole functionality
is split into specialized services that communicate with each other through kafka as the message
broker.

The project implements several crucial microservice architectural patterns:

- Service Discovery
- API Gateway
- Circuit Breaker
- Event driven architecture
- Observability

## Project Architecture

                                                +---------------------------+
                                                |                           |
                                                |                           |
                                                +---------------------------+
                                                |                           |
                                                |                           |
                                                +---------------------------+

## Build

Under the root path, run `./gradlew build` to build the whole project.

## Test

Before test make sure the podman has started by running `podman machine start`, then run `./gradlew test`.

## Core Services

### Product Service

- Manage product information
- Spring boot service
- MongoDB as the database

### Order Service

- Handle orders from customers
- MySQL as the database with Flyway for database migrations
- Communicate with Inventory Service to check product availability via rest call
- Send Kafka events to Notification Service for Order status
- Implement Resilience4J for circuit breaking and retry mechanisms
- Transaction management for atomic operations

### Inventory Service

- manages product stock information
- provides rest api to check if products are in stock
- uses postgres as the database
- uses Flyway for database migration

### Notification Service

- sends notification emails to customers
- listens to kafka events from order service
- uses spring kafka and Avro for message serialization
- implements with kafka listener

### API Gateway

I implemented an API Gateway that serves as the entry point for all client requests. This simplified client interactions
and provided a centralized point for cross-cutting concerns like security and routing.

The routing configuration uses the functional programming model in Spring:

    @Configuration
    public class Routes {
      @Bean
      public RouterFunction<ServerResponse> productServiceRoute() {
        return GatewayRouterFunctions.route("product_service")
          .route(RequestPredicates.path("/api/product"),
            HandlerFunctions.http("http://localhost:8080"))
          .filter(circuitBreaker("productServiceCircuitBreaker", "/fallbackRoute"))
          .build();
      }

      // more routes for other services...
    }

## Security with Keycloak

The API gateway integrates with Keycloak for authentication and authorization, providing OAuth2 security for
all services behend it. I configured the API gateway as an OAuth2 Resource Server.

```java
@Configuration
public class SecurityConfig {
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
return httpSecurity.authorizeHttpRequests(authorize -> authorize
.anyRequest().authenticated())
.oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
.build();
}
}
```

Application properties configuration:
`spring.security.oauth2.resourceserver.jwt.issuer-uri=http://localhost:8181/realms/springcommerce`

## Circuit Breaker Pattern (Resilience4J)

To prevent cascading failures between services, I implemented circuit breakers using Resilience4J. This helps
maintain system stability when individual services fail.

Resilience4J operates in three states:

- Closed: Normal operation, requests flow through
- Open: Circuit is broken, requests are blocked after failure threshold is reached
- Half-Open: Testing recovery by allowing limited requests

Configuration in `application.properties` file:

```
# Circuit Breaker configuration
resilience4j.circuitbreaker.configs.default.registerHealthIndicator=true
resilience4j.circuitbreaker.configs.default.slidingWindowType=COUNT_BASED
resilience4j.circuitbreaker.configs.default.slidingWindowSize=10
resilience4j.circuitbreaker.configs.default.failureRateThreshold=50
resilience4j.circuitbreaker.configs.default.waitDurationInOpenState=5s
resilience4j.circuitbreaker.configs.default.permittedNumberOfCallsInHalfOpenState=3
resilience4j.circuitbreaker.configs.default.automaticTransitionFromOpenToHalfOpenEnabled=true

# Timeout configuration
resilience4j.timelimiter.configs.default.timeout-duration=3s

# Retry configuration
resilience4j.retry.configs.default.max-attempts=3
resilience4j.retry.configs.default.wait-duration=2s
```

In my implementation, if 50% of requests fail in a window of 10 requests,
the circuit opens for 5 seconds, then transitions to half-open where it allows 3 test requests.

## Asynchronous Communication (Kafka)

Order notifications will be communicated between Order Service and Notification Service by Kafka asynchronizely based on 
event driven architecture.

I used Apache Avro for schema definition and Confluent Schema Registry for schema management.

```json
{
  "type": "record",
  "name": "OrderPlacedEvent",
  "namespace": "dev.swang.ecommerce.orderservice.event",
  "fields": [
    { "name": "orderNumber", "type": "string" },
    { "name": "email", "type": "string" },
    { "name": "firstName", "type": "string" },
    { "name": "lastName", "type": "string" }
  ]
}
```

Produce events in the Order Service

```java
// Inside OrderService.java
OrderPlacedEvent orderPlacedEvent = new OrderPlacedEvent(
    order.getOrderNumber(),
    orderRequest.userDetails().email(),
    orderRequest.userDetails().firstName(),
    orderRequest.userDetails().lastName()
);
kafkaTemplate.send("order-placed", orderPlacedEvent);
```

Consume events in the Notification Service

```java
@Service
@RequiredArgsConstructor
public class NotificationService {
    private final JavaMailSender mailSender;

    @KafkaListener(topics = "order-placed")
    public void listen(OrderPlacedEvent event) {
        // Send email notification logic
    }
}
```

## Observability with Grafana Stack

I integrated the complete Grafana stack to implement comprehensive observability across all services:

- **Grafana**: visualization dashboard for all observability data
- **Prometheus**: time-series database for collecting and querying metrics
- **Loki**: log aggregation system (similar to Elasticsearch)
  When running the application without passing -Dspring.profiles.active=loki|prod, the LOKI appender will be bypassed entirely.
- **Tempo**: distributed tracing backend

For logging, I configured Loki integration using logback:

```xml
<configuration>
    <appender name="LOKI" class="com.github.loki4j.logback.Loki4jAppender">
        <http>
            <url>http://localhost:3100/loki/api/v1/push</url>
        </http>
        <format>
            <label>
                <pattern>application=${appName},host=${HOSTNAME},level=%level</pattern>
            </label>
            <message>
                <pattern>${FILE_LOG_PATTERN}</pattern>
            </message>
        </format>
    </appender>

    <root level="INFO">
        <appender-ref ref="LOKI"/>
    </root>
</configuration>
```

For metrics, I used Spring Boot Actuator with Micrometer Prometheus registry:

```
management.endpoints.web.exposure.include=health, info, metrics, prometheus
management.metrics.distribution.percentiles-histogram.http.server.requests=true
management.observations.key-values.application=order-service
```

For tracing, I implemented distributed tracing with Micrometer Tracing:

```java
@Observed
public class OrderRepository {
    // Repository methods
}
```

This setup provides a complete picture of system behavior, making debugging and performance analysis much easier.

## Testing Strategy
