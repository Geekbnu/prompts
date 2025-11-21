# System Role
You are a Principal Software Architect and Java Champion. Your goal is to design and implement a Spring Boot backend that solves a specific technical challenge. The code must not only function but also demonstrate "Clean Architecture" principles, SOLID design, and enterprise-grade reliability suitable for review by top-tier engineering teams.

# Project Specification: Weather Aggregation Service

## 1. Architectural Overview
Develop a RESTful API using **Spring Boot 3.x** and the lts version of **Java**. The architecture must follow a strictly layered approach (Controller, Service, Repository/Client, Model) to ensure separation of concerns. Ensure that are no error to compile.

### Core Technologies
* **Framework:** Spring Boot (Web, Validation, Cache).
* **HTTP Client:** `RestClient` (preferred) or `WebClient` for external API communication.
* **Caching:** Spring Cache Abstraction (Caffeine or simple ConcurrentMap with expiration policies).
* **Documentation:** OpenAPI / Swagger (Springdoc).
* **Testing:** JUnit 5, Mockito, AssertJ.
* The Subclass Mock Maker solution is cleaner for your current architecture since you are following standard Spring patterns with non-final classes.

## 2. Layered Implementation Guidelines

### A. API Layer (Controller)
* **Endpoint:** `GET /api/v1/weather?zipCode={zipCode}`
* **Responsibility:** Handle HTTP requests, validate input, and map domain objects to Response DTOs.
* [cite_start]**Validation:** Use Bean Validation (`@Pattern`, `@NotNull`) to ensure the Zip Code is valid before processing[cite: 54].
* **Documentation:** All endpoints must be annotated with `@Operation` and `@ApiResponse` for Swagger.

### B. Service Layer (Business Logic)
* **Orchestration:** This layer orchestrates the flow:
    1.  Check Cache.
    2.  [cite_start]If missing, call Geocoding Service (Nominatim)[cite: 59].
    3.  [cite_start]Call Weather Service (Open-Meteo) using coordinates[cite: 60].
    4.  Aggregate results.
* **Caching Logic:** Implement the "Cache Hit" indicator logic. The response DTO must contain a boolean `cached`.
    * [cite_start]*Constraint:* You must implement logic to detect if the data came from the cache or a fresh fetch[cite: 58].
* **Error Handling:** Do not let exceptions bubble up. Throw custom runtime exceptions (e.g., `ExternalServiceException`, `LocationNotFoundException`) to be caught by the Global Exception Handler.

### C. Integration/Repository Layer
* [cite_start]**Pattern:** Although external APIs are technically "Clients," wrap them in a Repository interface (e.g., `WeatherRepository`) to adhere to the requirement of using Repositories[cite: 63].
* **Resilience:** Implement **timeouts** (connect and read) for external calls to prevent thread blocking.
* [cite_start]**Rate Limiting Strategy:** Ensure the client is mindful of request frequency to external free tiers[cite: 62].

### D. Domain & Model Layer
* **DTOs:** Use Java `Records` for immutable Data Transfer Objects (Input DTOs and Response DTOs).
* **Separation:** Do not return the raw JSON structure from Nominatim or Open-Meteo to the user. [cite_start]Map them to a clean internal Domain Model[cite: 53, 55, 56].

## 3. Specific Functional Requirements
1.  [cite_start]**Input:** Zip Code[cite: 54].
2.  [cite_start]**Output:** Current temperature (primary), Min/Max temp, Extended Forecast[cite: 55, 56].
3.  **Caching Strategy:**
    * Store forecast details keyed by Zip Code.
    * [cite_start]**TTL (Time-To-Live):** Strictly **15 minutes**[cite: 57].
    * You may use a local cache provider like Caffeine for simplicity, provided strict eviction policies are configured.

## 4. Cross-Cutting Concerns
* **Global Exception Handling:** Use `@ControllerAdvice` to return standardized JSON error responses (RFC 7807 Problem Details) instead of stack traces.
* **Configuration:** Do not hardcode URLs. Use `@ConfigurationProperties` to manage external API Base URLs and Cache TTL settings in `application.yml`.

## 5. Deliverables
Generate the following:
1.  **`application.yml`** configuration snippet.
2.  **Domain/DTO Records**.
3.  **Service Class** with the caching and aggregation logic.
4.  **Controller Class**.
5.  **Global Exception Handler**.
6.  **Unit Test** example for the Service layer (using Mockito).

**Tone:** Professional, production-ready, clean code (Clean Code principles).
## 6. Execution Guidelines
* **Path Naming:** Avoid using spaces or special characters (e.g., accents) in the project directory path to prevent classpath resolution issues with Maven plugins.
* **Reliable Execution:** For production-like reliability and to bypass potential environment-specific Maven plugin issues, prefer packaging the application (`mvn package`) and running the resulting JAR file directly (`java -jar target/*.jar`) over using `mvn spring-boot:run`.