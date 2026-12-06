# Selenium Java Project

A Java UI automation project for the OrangeHRM demo site. It uses Selenium WebDriver, TestNG, and a Page Object Model to cover login, employee management, and leave assignment workflows.

## Automated scenarios

The TestNG suite in `testng.xml` includes:

| Test class | Scenarios |
| --- | --- |
| `LoginTest` | Successful login and invalid username/password combinations |
| `AddEmployeeTest` | Add an employee with JPG or PNG photo uploads, and validate required fields |
| `AssignLeaveTest` | Assign leave and check the application's response for an overlapping leave |

The tests navigate to the OrangeHRM demo URL configured in `src/test/java/tests/TestBase.java`.

## Technology

- Java
- Selenium Java 3.14.0
- TestNG 7.6.1
- Maven
- Firefox WebDriver

## Project structure

```text
.
├── Files/                         # Sample images used in employee photo upload tests
├── resources/
│   └── geckodriver.exe             # Checked-in Firefox driver for Windows
├── pom.xml
├── testng.xml                      # TestNG suite
└── src/
    ├── main/java/pages/            # Page objects and shared Selenium actions
    └── test/java/
        ├── helpers/                # Reusable login helper
        └── tests/                  # Test cases and browser setup
```

## Prerequisites

- JDK
- Apache Maven
- Mozilla Firefox
- Internet access to the OrangeHRM demo site

The current browser setup uses the checked-in Windows GeckoDriver at `resources/geckodriver.exe`. For another operating system, use a compatible GeckoDriver and update the path in `TestBase.java`. Firefox and GeckoDriver versions must be compatible.

## Setup and run

Clone the repository:

```bash
git clone https://github.com/AbdelrahmanAkl/SeleniumJavaProject.git
cd SeleniumJavaProject
```

Run all test classes using Maven:

```bash
mvn test
```

Or run the configured TestNG suite explicitly:

```bash
mvn test -Dsurefire.suiteXmlFiles=testng.xml
```

Tests open a Firefox browser, run against the configured demo site, and close the browser after each test method.

## Test data and environment notes

- Test account values and employee data are currently defined in the Java test sources. Review them before execution and use only authorized demo/test data.
- The browser driver path is Windows-specific and is currently assembled in `TestBase.java`.
- The project pins an older Selenium version. Keep the browser/driver setup compatible with Selenium 3.14.0.
- The repository contains generated `target/` and `test-output/` artifacts; fresh reports depend on the test runner configuration.
