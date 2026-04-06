# SeoulIT MSA

This repository is a Gradle multi-module microservices sample aligned to the
`kr.co.seoulit.msa` package namespace.

## Current baseline

- Root package: `kr.co.seoulit.msa`
- Gradle Wrapper: `8.10.2`
- Spring Boot: `2.7.18`
- Spring Cloud: `2021.0.9`
- Java toolchain: `21`

## Modules

```text
msa
+-- api
+-- util
+-- microservices
|   +-- product-service
|   +-- recommendation-service
|   +-- review-service
|   \\-- product-composite-service
+-- gradle
+-- gradlew
\\-- settings.gradle
```

## Module roles

- `api`
  - Shared API contracts and DTOs
- `util`
  - Shared utility classes and exception handling
- `microservices/product-service`
  - Product service
- `microservices/recommendation-service`
  - Recommendation service
- `microservices/review-service`
  - Review service
- `microservices/product-composite-service`
  - Composite orchestration service

## Runtime ports

- `product-composite-service`: `7000`
- `product-service`: `7001`
- `recommendation-service`: `7002`
- `review-service`: `7003`

## Prerequisites

Local execution expects these external systems:

- Kafka on port `9092`
- MongoDB
  - `product-db`
  - `recommendation-db`
- MySQL
  - `review-db`

See each service's `src/main/resources/application.yml` for concrete runtime
settings.

## Verified commands

Run from the repository root:

```bat
gradlew.bat clean compileJava compileTestJava
gradlew.bat bootJar
```

Both commands were verified on JDK 21.

## Run individual services

```bat
gradlew.bat :microservices:product-service:bootRun
gradlew.bat :microservices:recommendation-service:bootRun
gradlew.bat :microservices:review-service:bootRun
gradlew.bat :microservices:product-composite-service:bootRun
```

## Package rename

The original `co.fastcampus` package structure was renamed to
`kr.co.seoulit.msa`.

Examples:

- `kr.co.seoulit.msa.api`
- `kr.co.seoulit.msa.util`
- `kr.co.seoulit.msa.microservices.core.product`
- `kr.co.seoulit.msa.microservices.core.recommendation`
- `kr.co.seoulit.msa.microservices.core.review`
- `kr.co.seoulit.msa.microservices.composite.product`

## Notes

- Swagger/Springfox dependencies were removed during the Java 21 update.
- Existing tests are still written in JUnit 4 style.
- `gradlew.bat test` still needs extra cleanup in this local environment.
