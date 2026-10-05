
<details><summary>Extend the existing documentation architecture **using the same structure and conventions as the previous documentation commit**.</summary>

Extend the existing documentation architecture **using the same structure and conventions as the previous documentation commit**.

Add the required documentation paths, navigation metadata, and **sample `.md` files** covering the major concepts of:

* Java
* Spring
* Spring Boot
* Microservices
* Rate Limiting
* Service Discovery
* Idempotency

The documentation must be logically categorized and placed under the **best-fitting existing sections**, rather than creating unnecessary top-level categories.

### Content Organization

Use the existing metadata-driven topic/subtopic/page architecture.

Prefer a structure similar to:

```text
Languages/
  Java/
    Core Java
    OOP
    Collections
    Exception Handling
    Multithreading
    JVM
    Generics
    Streams
    Functional Programming
    ...
    
Frameworks/
  Spring/
    Core
    IoC / DI
    AOP
    Transactions
    Security
    ...
    
Frameworks/
  Spring Boot/
    Auto Configuration
    Starters
    Actuator
    Configuration
    Profiles
    Exception Handling
    ...
    
Architecture/
  Microservices/
    API Gateway
    Load Balancer
    Service Discovery
    Eureka
    Inter-Service Communication
    Resilience
    Rate Limiting
    Idempotency
    Circuit Breaker
    Distributed Transactions
    Observability
    ...
```

**Do not blindly follow the above names.** Inspect the existing CodeTrove structure and place each concept where it best fits the current architecture.

### Requirements

1. **Follow the previous commit's structure**

   * Reuse the existing topic/subtopic metadata pattern.
   * Reuse existing navigation conventions.
   * Reuse existing naming, slug, path, and content conventions.
   * Do not introduce a parallel documentation architecture.

2. **Create sample Markdown pages**

   * Every newly added topic/subtopic should have an appropriate `content.md` where required by the existing architecture.
   * Content can initially be concise but must be meaningful and technically accurate.
   * Each page should clearly explain the concept and link/reference related concepts where appropriate.

3. **Navigation**

   * Every new topic/subtopic/page must appear in the appropriate sidebar/navigation.
   * Parent → child relationships must work correctly.
   * Existing navigation must remain unchanged unless required to integrate the new documentation.
   * Ensure routes generated from the new metadata resolve correctly.

4. **Conceptual segregation**
   Group concepts logically rather than putting everything directly under Java.

   For example:

   ```text
   Java
     → Core Java
     → Concurrency
     → Collections
     → JVM

   Spring
     → Core
     → DI / IoC
     → AOP
     → Transactions
     → Security

   Spring Boot
     → Configuration
     → Auto Configuration
     → Actuator
     → Production Features

   Microservices
     → Service Discovery
     → API Gateway
     → Rate Limiting
     → Idempotency
     → Resilience
     → Communication
   ```

5. **Technical depth**
   The initial sample content should be suitable for developers preparing for real-world development and senior-level interviews.

   Where appropriate, include:

   * Definition
   * Why it is required
   * How it works
   * Architecture/flow
   * Common implementation approach
   * Example
   * Advantages/disadvantages
   * Common pitfalls
   * Related concepts
   * Interview considerations

6. **Do not duplicate existing documentation**

   * First inspect the existing repository structure and documentation.
   * Reuse existing pages when a concept already exists.
   * Add only missing paths/content.
   * Do not create duplicate topics with slightly different names.

### Important Constraints

* **Do NOT rewrite or refactor unrelated code.**
* **Do NOT change existing styles, comments, naming conventions, or functionality unless required.**
* **Do NOT remove or reduce existing documentation/data.**
* **Do NOT replace the current architecture with a new one.**
* Keep the changes focused strictly on documentation content, metadata, paths, and required navigation integration.
* Follow the existing project's formatting and naming conventions exactly.
* Keep the Git diff clean and reviewable.

### Expected Result

After the change, CodeTrove should have a scalable documentation hierarchy where Java, Spring, Spring Boot, and Microservices concepts are properly segregated and discoverable through the existing sidebar/navigation.

The structure should also make it easy to add future concepts without modifying the underlying documentation architecture.

Before making changes, inspect the **previous documentation commit and current repository structure**, then implement the new documentation using the same established pattern.

</details>