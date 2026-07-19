# BDD Test Framework — Cucumber + Selenium

Behavior-Driven Development (BDD) test framework using **Cucumber**, **Selenium WebDriver**, and the **Page Object Model** design pattern.

## Architecture

```
src/test/
├── java/
│   ├── PageObject/      # Page Object classes (locators + actions)
│   ├── steppackage/     # Cucumber step definitions
│   └── runnerClass/     # TestNG/JUnit runner
└── resources/
    └── Features/        # Gherkin .feature files
```

## Tech stack

- **Cucumber** — Gherkin feature files, step definitions
- **Selenium WebDriver** — browser automation
- **Page Object Model** — maintainable locator/action separation
- **Maven** — dependency & build management

## Run

```bash
mvn clean test
```

## Example feature

Login scenarios are defined in [login.feature](src/test/resources/Features/login.feature) and mapped to step definitions in `steppackage/`.
