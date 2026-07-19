# QA Automation Portfolio

Test automation work from my time as **Tech Lead (Student) Intern at JALA Academy** — five projects consolidated into one portfolio covering UI, API, BDD, and E2E automation in **Java**.

> Supporting evidence for the QA automation experience on my resume. My primary cloud/DevOps projects live in their own repos: [Lambda Benchmark Dashboard](https://github.com/AftabMulani11/lambda-benchmark-dashboard) · [GreenStay](https://github.com/AftabMulani11/greenstay) · [CryptoFolio](https://github.com/AftabMulani11/cryptofolio)

## Projects

| Project | Focus | Stack |
|---|---|---|
| [selenium-web-automation](selenium-web-automation/) | Comprehensive WebDriver scenarios — locators, waits, frames, windows, web tables, broken links (38+ commits of original work, with execution screenshots) | Selenium, TestNG, Maven |
| [selenium-framework](selenium-framework/) | Reusable framework layer — base tests, wrapper methods, page-object-style helpers | Selenium, TestNG, Maven |
| [cucumber-bdd-framework](cucumber-bdd-framework/) | BDD with Gherkin feature files, step definitions, Page Object Model | Cucumber, Selenium, Maven |
| [api-testing-restassured](api-testing-restassured/) | API test framework — token auth, full CRUD coverage, config-driven | REST Assured, TestNG, Maven |
| [e2e-yoga-booking](e2e-yoga-booking/) | End-to-end tests against a live booking web app — login → browse → checkout | Selenium, TestNG, Maven |

## Skills demonstrated

- **UI automation** — locator strategies (XPath/CSS), explicit waits, JavascriptExecutor, multi-window/iframe handling
- **API automation** — REST Assured request specs, bearer-token auth flows, CRUD test design
- **BDD** — Gherkin scenarios mapped to step definitions, Page Object Model separation
- **Test architecture** — base-test inheritance, reusable wrappers, externalized config
- **TestNG** — priorities, assertions, suite XML configuration

## Running any project

Each folder is a standalone Maven project:

```bash
cd selenium-web-automation   # or any other project folder
mvn clean test
```

> All credentials in this repo are placeholders — tests targeting the JALA training environment need your own credentials in the relevant `config.properties`.
