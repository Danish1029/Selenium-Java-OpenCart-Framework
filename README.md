<div align="center">

# Selenium Java OpenCart Automation Framework

**Reusable UI test automation for OpenCart, built with Java, Selenium WebDriver and TestNG.**

![Selenium](https://img.shields.io/badge/Selenium-WebDriver-43B02A?style=flat-square&logo=selenium)
![TestNG](https://img.shields.io/badge/TestNG-Test_Runner-FF6C37?style=flat-square)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=flat-square&logo=apachemaven)
![Docker](https://img.shields.io/badge/Docker-Selenium_Grid-2496ED?style=flat-square&logo=docker)

</div>

## Project Overview

This repository contains a Java-based Selenium automation framework for validating key workflows in the OpenCart e-commerce application.

The framework is organized around reusable page objects, shared test setup, configurable browser execution and TestNG-based test management. It demonstrates practical framework engineering concepts such as maintainability, test reusability, parallel execution, data-driven testing and execution diagnostics.

Application under test: [OpenCart Demo](https://tutorialsninja.com/demo/)

## Framework Capabilities

| Category | Capability |
|---|---|
| Framework design | Hybrid automation framework using Page Object Model |
| Page interaction | Page Factory and reusable page/base-page methods |
| Browser management | Centralized driver setup and teardown |
| Thread safety | ThreadLocal-based WebDriver management |
| Browser execution | Local execution; Docker Grid configuration is part of the project setup |
| Browser coverage | Chrome and Firefox; Edge support is described as framework-ready |
| Test organization | TestNG suites, groups, priorities and XML-based execution |
| Synchronization | Explicit waits and reusable wait utilities |
| Test data | Excel-driven data using Apache POI and data providers |
| Failure handling | Retry Analyzer/listener and screenshot utility |
| Reporting | ExtentReports, Allure and TestNG output |
| Logging | Log4j2 console and file logging |
| Build | Maven dependency and test execution management |

## Architecture

```text
                 Maven / TestNG
                       |
                 TestNG XML Suite
                       |
                  Test Classes
                       |
                 Base Test Layer
                       |
                   Page Objects
                (Page Factory / POM)
                       |
               Reusable Utilities
          /          |           \
       Waits      Excel Data   Screenshots
                       |
                 Driver Manager
              ThreadLocal<WebDriver>
                       |
              Browser / Remote Grid
```

### Design approach

- **Page Object Model:** separates locators and page operations from test logic.
- **Base test layer:** centralizes common browser lifecycle and test initialization.
- **ThreadLocal WebDriver:** provides an isolated driver reference per parallel execution thread.
- **TestNG:** organizes tests into suites and groups and supports parameterized execution.
- **Utilities:** centralizes waits, Excel access, screenshots and retry behavior.

## Technology Stack

- Java
- Selenium WebDriver 4
- TestNG
- Maven
- Page Object Model / Page Factory
- Apache POI
- ExtentReports
- Allure Reports
- Log4j2
- Docker Selenium Grid configuration
- Git and GitHub

> The existing README mentions Java 21. Confirm the configured JDK against your local `pom.xml` before changing the Java badge or build requirement, because the repository root POM was not available during this documentation review.

## Project Structure

```text
OpenCartAutomationFramework/
├── src/
│   ├── main/
│   │   ├── pageObjects/
│   │   └── utilities/
│   └── test/
│       ├── testBase/
│       ├── testCases/
│       ├── listeners/
│       ├── utilities/
│       ├── resources/
│       └── testData/
├── docs/
│   ├── FrameworkArchitecture.png
│   ├── ExecutionFlow.png
│   └── DockerSetup.md
├── reports/          # Generated output
├── screenshots/
├── logs/
├── pom.xml
├── testng.xml
└── README.md
```

## Current Automated Scenarios

| Module | Scenario coverage |
|---|---|
| Account | User registration and registration validation |
| Login | Valid login and invalid-login validation |

Additional modules and end-to-end scenarios can be added as the framework evolves.

## Getting Started

### Prerequisites

- JDK compatible with the project configuration
- Apache Maven
- Chrome and/or Firefox
- Docker Desktop for remote Grid execution
- Git

```bash
java -version
mvn -version
git clone https://github.com/Danish1029/Selenium-Java-OpenCart-Framework.git
cd Selenium-Java-OpenCart-Framework
```

### Run the configured suite

```bash
mvn clean test
```

If the suite is selected through a TestNG XML file, use the suite property configured in the current POM:

```bash
mvn clean test -DsuiteXmlFile=testng.xml
```

Confirm the exact property name and suite filename in your local Maven Surefire configuration before using a custom command.

## Reporting and Diagnostics

The framework is configured to integrate with:

- Extent HTML reports
- Allure results/reports
- TestNG execution output
- Log4j2 execution logs
- Failure screenshots

Generated artifacts and their locations depend on the active report/listener configuration.

## Current Status

### Implemented framework areas

- Selenium and TestNG automation foundation
- Page Object Model / Page Factory structure
- Shared base test and utility layers
- ThreadLocal-based browser management
- TestNG suite and group organization
- Explicit wait utilities
- Excel-based data-driven testing
- Retry and screenshot utilities
- ExtentReports, Allure and Log4j2 integration

### Planned or future enhancements

These are roadmap items, not claims of completed implementation:

- Jenkins pipeline and scheduled builds
- GitHub Actions workflow
- Email report distribution
- REST Assured API automation
- Database validation
- BrowserStack and LambdaTest execution
- Appium mobile automation
- AI-assisted test analysis
- JMeter performance testing

## Author

**Danish Akhtar Ansari** · Automation Test Engineer

[GitHub](https://github.com/Danish1029) · [LinkedIn](https://www.linkedin.com/in/danish-akhtar-ansari-mob917004033922/)
