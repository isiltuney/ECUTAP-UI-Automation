# ECUTAP E-Commerce Test Automation

![Newman API Tests](https://github.com/isiltuney/ECUTAP-UI-Automation/actions/workflows/newman.yml/badge.svg)

![UI Tests](https://github.com/isiltuney/ECUTAP-UI-Automation/actions/workflows/ui-tests.yml/badge.svg)


A BDD-style UI test automation project and a Postman/Newman API test suite for an e-commerce website. Built with Java, Selenium and Cucumber.

**Application under test:** [Sauce Demo (Swag Labs)](https://www.saucedemo.com), a public practice e-commerce site.
Test credentials in `configuration.properties` are the public demo credentials published on the Sauce Demo login page.

## Tech Stack
- **Language:** Java 17
- **UI automation:** Selenium WebDriver 4.25.0
- **BDD:** Cucumber (Java) with JUnit
- **Build tool:** Maven
- **Design patterns:** Page Object Model (POM), Singleton WebDriver
- **Test management:** Jira and Zephyr
- **API testing:** Postman and Newman (htmlextra reporter)

## Sprint 1: UI Test Automation
| ID | Type | Scenario | Cucumber result |
|----|------|----------|-----------------|
| TC-001 | Positive | End-to-end successful purchase flow | 8/8 steps passed |
| TC-002 | Negative | Login with invalid credentials shows the expected error message | 3/3 steps passed |

## Sprint 2: API Test Automation
API tests run against the public [ReqRes](https://reqres.in) API.

| ID | Request | Assertions |
|----|---------|------------|
| TC-API-001 | GET list users | Status code is 200; response time is under 1000 ms; current page is 2 |
| TC-API-002 | POST create user | Status code is 201; created user name matches the name sent in the request |

Total: 5 assertions across 2 requests, all passed.


## Reports
- **Cucumber HTML report:** generated in the `target/` directory after each local test run (not committed to the repository).
- **Zephyr test cycle:** `reports/Sprint1_UI_Regression_Report.pdf` is an export of the Zephyr test cycle `ECUTAP-R1`. It documents TC-001 and TC-002 with their manual execution results, linked to Jira issue `ECUTAP-1`. Automated Cucumber results are not synced to Zephyr.
- **CI:** Newman API tests and Selenium/Cucumber UI tests (headless Chrome) run automatically on every push via GitHub Actions. Test reports are attached to each run as artifacts.
- **Newman HTML report:** a sample run is saved in the `newman/` folder (2 requests, 5 assertions, 0 failures). Download the file and open it in a browser to see the dashboard.

  ![Newman summary](docs/newman-summary.png)


## How to Run

**UI tests** (requires Java 17, Maven and Google Chrome):
```
mvn test
```

**API tests** (requires Node.js and Newman):
```
npm install -g newman newman-reporter-htmlextra
newman run ECUTAP_E-Commerce_API_Testing.postman_collection.json -e QA_Environment.postman_environment.json -r htmlextra
```

## Next Steps
- Replace fixed waits (`Thread.sleep`) with explicit waits to shorten CI run time.
- Add more negative and boundary-value test cases.
- Replace fixed waits (`Thread.sleep`) with explicit waits.
