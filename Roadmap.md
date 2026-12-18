# Spring Boot Learning Path

```text
Spring Boot
├── 1. Spring Core & Boot Foundations
│   ├── Inversion of Control (IoC) & Dependency Injection (DI)
│   │   ├── Constructor injection (preferred) vs. setter & field injection
│   │   ├── ApplicationContext & BeanFactory
│   │   ├── Bean scopes (singleton, prototype, request, session)
│   │   └── Bean lifecycle (@PostConstruct, @PreDestroy)
│   ├── Configuration & Auto-Configuration
│   │   ├── @SpringBootApplication & component scanning
│   │   ├── @Configuration & @Bean for third-party objects
│   │   ├── Conditional annotations (@ConditionalOnProperty, @ConditionalOnClass)
│   │   └── Inspecting auto-configuration with --debug
│   ├── Project Setup & Build Tooling
│   │   ├── Starter dependencies (spring-boot-starter-web, data-jpa, test)
│   │   ├── Maven (pom.xml) or Gradle parent & dependency management
│   │   └── Embedded servlet container (Tomcat)
│   └── Externalized Configuration
│       ├── application.yml / application.properties
│       ├── Spring Profiles (dev, test, prod)
│       ├── Type-safe binding with @ConfigurationProperties
│       └── Environment variables & secrets injection
│
├── 2. Web Layer & REST APIs (Spring MVC)
│   ├── Routing & HTTP Handling
│   │   ├── @RestController & @RequestMapping
│   │   ├── @GetMapping, @PostMapping, @PutMapping, @PatchMapping, @DeleteMapping
│   │   ├── @PathVariable, @RequestParam, @RequestHeader, @RequestBody
│   │   └── ResponseEntity & explicit HTTP status codes
│   ├── Request & Response Design
│   │   ├── Java records as DTOs (decoupled from entities)
│   │   ├── Mapping (manual mappers or MapStruct)
│   │   └── Pagination & sorting (Pageable, Page<T>, Slice<T>)
│   ├── Validation & Error Handling
│   │   ├── Jakarta Bean Validation (@Valid, @NotBlank, @Email, @Size)
│   │   ├── Custom constraint validators
│   │   └── @RestControllerAdvice, @ExceptionHandler & ProblemDetail (RFC 7807)
│   └── API Documentation
│       └── OpenAPI 3 / Swagger UI (springdoc-openapi)
│
├── 3. Data Persistence & Caching
│   ├── Spring Data JPA & Hibernate
│   │   ├── @Entity, @Id, @GeneratedValue & column constraints
│   │   ├── Relationships (@OneToOne, @OneToMany, @ManyToOne, @ManyToMany)
│   │   ├── FetchType.LAZY vs. EAGER & cascade rules
│   │   ├── JpaRepository derived queries, @Query (JPQL & native SQL)
│   │   ├── Solving N+1 queries (JOIN FETCH, @EntityGraph, projections)
│   │   └── Auditing (@CreatedDate, @LastModifiedDate)
│   ├── Transactions & Schema Migrations
│   │   ├── @Transactional (propagation, isolation, readOnly = true)
│   │   └── Versioned SQL migrations (Flyway or Liquibase; ddl-auto=validate)
│   └── Caching
│       ├── Spring Cache abstraction (@EnableCaching, @Cacheable, @CacheEvict)
│       └── Redis integration & TTL policies
│
├── 4. Security (Spring Security)
│   ├── Core Architecture
│   │   ├── SecurityFilterChain bean configuration
│   │   ├── Password hashing (BCryptPasswordEncoder)
│   │   ├── Stateless session policy, CORS & CSRF configuration
│   │   └── UserDetailsService & AuthenticationManager
│   ├── Authentication Flows
│   │   ├── JWT access & refresh tokens + custom OncePerRequestFilter
│   │   └── OAuth2 / OpenID Connect login & resource server
│   └── Authorization
│       ├── Route-level rules (requestMatchers)
│       └── Method-level rules (@EnableMethodSecurity, @PreAuthorize)
│
├── 5. Automated Testing
│   ├── Unit Testing
│   │   └── JUnit 5 + Mockito (service & mapper logic)
│   ├── Slice Testing
│   │   ├── @WebMvcTest + MockMvc (controllers, validation, security)
│   │   └── @DataJpaTest (repositories & custom queries)
│   └── Integration Testing
│       └── @SpringBootTest + Testcontainers (real PostgreSQL & Redis)
│
├── 6. Production Readiness & Deployment
│   ├── Observability
│   │   ├── Spring Boot Actuator (health, liveness, readiness probes)
│   │   ├── Micrometer metrics -> Prometheus & Grafana
│   │   └── Structured logging (SLF4J/Logback) + MDC trace IDs
│   ├── Packaging & Containers
│   │   ├── Multi-stage Dockerfile & layered JARs
│   │   └── Local stack orchestration with docker-compose.yml
│   └── CI/CD
│       └── Automated build, test & image push (GitHub Actions)
│
└── 7. Distributed Systems & Microservices (Optional Next Stage)
    ├── Synchronous Communication
    │   ├── RestClient / declarative HTTP interfaces
    │   └── Resilience4j (timeouts, retries, circuit breakers, rate limiters)
    ├── Asynchronous Messaging
    │   ├── Apache Kafka or RabbitMQ producers & consumers
    │   └── Idempotent consumers, retries & dead-letter queues
    └── Edge & Platform
        ├── API Gateway (Spring Cloud Gateway)
        └── Distributed tracing (Micrometer Tracing + OpenTelemetry)
```

## Progress Checklist

### 1. Spring Core & Boot Foundations
- **Inversion of Control (IoC) & Dependency Injection (DI)**
  - [ ] Constructor injection (preferred) vs. setter & field injection
  - [ ] `ApplicationContext` & `BeanFactory`
  - [ ] Bean scopes (`singleton`, `prototype`, `request`, `session`)
  - [ ] Bean lifecycle (`@PostConstruct`, `@PreDestroy`)
- **Configuration & Auto-Configuration**
  - [ ] `@SpringBootApplication` & component scanning
  - [ ] `@Configuration` & `@Bean` for third-party objects
  - [ ] Conditional annotations (`@ConditionalOnProperty`, `@ConditionalOnClass`)
  - [ ] Inspecting auto-configuration with `--debug`
- **Project Setup & Build Tooling**
  - [ ] Starter dependencies (`spring-boot-starter-web`, `data-jpa`, `test`)
  - [ ] Maven (`pom.xml`) or Gradle parent & dependency management
  - [ ] Embedded servlet container (Tomcat)
- **Externalized Configuration**
  - [ ] `application.yml` / `application.properties`
  - [ ] Spring Profiles (`dev`, `test`, `prod`)
  - [ ] Type-safe binding with `@ConfigurationProperties`
  - [ ] Environment variables & secrets injection

### 2. Web Layer & REST APIs (Spring MVC)
- **Routing & HTTP Handling**
  - [ ] `@RestController` & `@RequestMapping`
  - [ ] `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping`
  - [ ] `@PathVariable`, `@RequestParam`, `@RequestHeader`, `@RequestBody`
  - [ ] `ResponseEntity` & explicit HTTP status codes
- **Request & Response Design**
  - [ ] Java records as DTOs (decoupled from entities)
  - [ ] Mapping (manual mappers or MapStruct)
  - [ ] Pagination & sorting (`Pageable`, `Page<T>`, `Slice<T>`)
- **Validation & Error Handling**
  - [ ] Jakarta Bean Validation (`@Valid`, `@NotBlank`, `@Email`, `@Size`)
  - [ ] Custom constraint validators
  - [ ] `@RestControllerAdvice`, `@ExceptionHandler` & `ProblemDetail` (RFC 7807)
- **API Documentation**
  - [ ] OpenAPI 3 / Swagger UI (`springdoc-openapi`)

### 3. Data Persistence & Caching
- **Spring Data JPA & Hibernate**
  - [ ] `@Entity`, `@Id`, `@GeneratedValue` & column constraints
  - [ ] Relationships (`@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany`)
  - [ ] `FetchType.LAZY` vs. `EAGER` & cascade rules
  - [ ] `JpaRepository` derived queries, `@Query` (JPQL & native SQL)
  - [ ] Solving N+1 queries (`JOIN FETCH`, `@EntityGraph`, projections)
  - [ ] Auditing (`@CreatedDate`, `@LastModifiedDate`)
- **Transactions & Schema Migrations**
  - [ ] `@Transactional` (propagation, isolation, `readOnly = true`)
  - [ ] Versioned SQL migrations (Flyway or Liquibase; `ddl-auto=validate`)
- **Caching**
  - [ ] Spring Cache abstraction (`@EnableCaching`, `@Cacheable`, `@CacheEvict`)
  - [ ] Redis integration & TTL policies

### 4. Security (Spring Security)
- **Core Architecture**
  - [ ] `SecurityFilterChain` bean configuration
  - [ ] Password hashing (`BCryptPasswordEncoder`)
  - [ ] Stateless session policy, CORS & CSRF configuration
  - [ ] `UserDetailsService` & `AuthenticationManager`
- **Authentication Flows**
  - [ ] JWT access & refresh tokens + custom `OncePerRequestFilter`
  - [ ] OAuth2 / OpenID Connect login & resource server
- **Authorization**
  - [ ] Route-level rules (`requestMatchers`)
  - [ ] Method-level rules (`@EnableMethodSecurity`, `@PreAuthorize`)

### 5. Automated Testing
- **Unit Testing**
  - [ ] JUnit 5 + Mockito (service & mapper logic)
- **Slice Testing**
  - [ ] `@WebMvcTest` + `MockMvc` (controllers, validation, security)
  - [ ] `@DataJpaTest` (repositories & custom queries)
- **Integration Testing**
  - [ ] `@SpringBootTest` + Testcontainers (real PostgreSQL & Redis)

### 6. Production Readiness & Deployment
- **Observability**
  - [ ] Spring Boot Actuator (health, liveness, readiness probes)
  - [ ] Micrometer metrics -> Prometheus & Grafana
  - [ ] Structured logging (SLF4J/Logback) + MDC trace IDs
- **Packaging & Containers**
  - [ ] Multi-stage `Dockerfile` & layered JARs
  - [ ] Local stack orchestration with `docker-compose.yml`
- **CI/CD**
  - [ ] Automated build, test & image push (GitHub Actions)

### 7. Distributed Systems & Microservices (Optional Next Stage)
- **Synchronous Communication**
  - [ ] `RestClient` / declarative HTTP interfaces
  - [ ] Resilience4j (timeouts, retries, circuit breakers, rate limiters)
- **Asynchronous Messaging**
  - [ ] Apache Kafka or RabbitMQ producers & consumers
  - [ ] Idempotent consumers, retries & dead-letter queues
- **Edge & Platform**
  - [ ] API Gateway (Spring Cloud Gateway)
  - [ ] Distributed tracing (Micrometer Tracing + OpenTelemetry)
