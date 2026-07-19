# Selenium Test Framework (Java + TestNG)

A lightweight Selenium WebDriver framework in **Java** with a reusable base-test layer and page-object-style helpers.

## Structure

```
src/test/java/Selenium/
├── BaseTest/     # Browser setup, login helpers
├── Framework/    # Reusable wrapper methods (type, click, waits)
└── TestCases/    # Test scenarios
```

## Tech stack

- Java + Selenium WebDriver
- TestNG
- Maven

## Run

```bash
mvn clean test
```
