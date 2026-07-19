# API Automation Framework — REST Assured

API test automation framework built with **REST Assured**, **TestNG**, and **Maven**, covering full CRUD operations with token-based authentication.

## What's covered

- **Auth token generation** — [generateToken.java](src/test/java/TokenGenerator/generateToken.java) fetches and reuses bearer tokens
- **Create / Search / Update / Delete** user API tests (by ID and by email)
- **Config-driven** — URLs and credentials externalized to a properties file
- **BaseTest** setup for shared request specs

## Structure

```
src/test/java/
├── BaseTest/         # Shared setup
├── TokenGenerator/   # Auth token handling
├── TestCases/        # CRUD API tests
└── resources/        # config.properties (endpoints, credentials)
```

## Tech stack

- **REST Assured** — API testing DSL
- **TestNG** — test orchestration
- **Maven** — build management

## Run

```bash
mvn clean test
```

> Tests target the JALA Academy training API. Update `src/test/java/resources/config.properties` to point at your own environment.
