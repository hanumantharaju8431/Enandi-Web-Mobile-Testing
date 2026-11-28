# Enandi Web & Mobile Application Testing

## Project overview
Portfolio QA project demonstrating manual web/mobile test design and a Selenium Java automation framework. The target application is intentionally configurable; no real product access or execution is claimed.

## Scope
- Web functional test scenarios
- Responsive/mobile-browser test checklist
- Selenium 4 + Java + TestNG + Maven
- Page Object Model
- Configurable base URL
- CSV test cases and sample defect reports
- Postman API collection template

## Technology stack
- Java 17
- Selenium 4
- TestNG
- Maven
- WebDriverManager
- Postman collection (template)
- CSV / JSON test data

## Quick start
1. Install JDK 17 and Maven.
2. Set the target URL using `-DbaseUrl=https://your-authorized-test-environment`.
3. Run `mvn clean test`.
4. Review `target/surefire-reports/` for TestNG results.

Example:
```bash
mvn clean test -DbaseUrl=https://example.test
```

The starter tests use stable example locators (`data-testid`) and are intended to be adapted to the authorized target application's DOM. Tests will fail until valid target pages and locators are configured.

## Repository contents
- `src/main/java`: driver setup, page objects and utilities
- `src/test/java`: TestNG tests
- `src/test/resources`: configuration and sample data
- `test-cases`: manual test cases
- `test-data`: sample-only data
- `bug-reports`: sample defect-report templates
- `docs`: test plan, execution template and mobile checklist
- `postman`: API collection template
- `sql`: database examples (where applicable)

## Test evidence and honesty
All test cases and defects in this repository are designed portfolio examples. No production system was accessed. Do not present sample defects as confirmed defects or sample execution status as actual test execution. Replace placeholders with observations from your own authorized test run.

## Author
QA Portfolio Project – Java, Selenium, TestNG, Manual Testing and API Testing.
