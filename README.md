# 🛒 E-junkie E-Commerce BDD Automation Project

![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=java)
![Selenium](https://img.shields.io/badge/Selenium-4.36.0-green?style=for-the-badge&logo=selenium)
![Cucumber](https://img.shields.io/badge/Cucumber-BDD-brightgreen?style=for-the-badge&logo=cucumber)
![Maven](https://img.shields.io/badge/Maven-3.2.5+-blue?style=for-the-badge&logo=apache-maven)

**Behavior-Driven Development (BDD) Testing Framework for E-junkie E-Commerce Platform**

[Demo Site](https://shopdemo.e-junkie.com/)

## 📋 About The Project

This project delivers an advanced Behavior-Driven Development (BDD) automation framework developed for the [E-junkie](https://shopdemo.e-junkie.com/) demo platform. Utilizing **Cucumber**, **Selenium WebDriver**, and **Java**, the framework translates business specifications into human-readable Gherkin syntax (`Given-When-Then`), implementing robust validation rules for both positive and negative user flows.

### ✨ Key Features

- ✅ **User-Story Driven BDD:** Clear test scenarios directly mapped from official Product Owner requirements.
- ✅ **Page Object Model (POM):** Scalable design separating Gherkin step definitions from UI element locators.
- ✅ **Negative Scenario Testing:** Detailed verification of cross-checked validation errors and tooltips.
- ✅ **Advanced UI Actions:** Handling complex interactions including automated timing (YouTube iframe manipulation) and multi-window focus.
- ✅ **Configurable Environment:** Ready to switch between primary environment and hot-fix environments.

## 🛠️ Tech Stack

| Technology | Version | Purpose |
|:-----------|:--------|:--------|
| **Java** | 21 | Programming Language |
| **Selenium WebDriver** | 4.36.0 | Browser Automation |
| **Cucumber Java / JUnit** | 7.x | BDD Framework & Test Lifecycle Management |
| **Maven** | 3.2.5+ | Dependency & Build Pipeline Management |
| **Log4j / Allure** | Integration | Structural Logging & Interactive Execution Reports |

## 📝 Test Scenarios (User Stories)

The project covers 8 comprehensive user stories derived directly from the functional specification requirements:

| ID | User Story / Feature | Description |
|:---|:-----------|:------------|
| 🎟️ **US_301** | Invalid Promo Code | Validating that entering an invalid promo code in the cart triggers the 'Invalid promo code' warning. |
| ❌ **US_302** | Empty Checkout Validation | Verifying that attempting payment with empty mandatory fields simultaneously displays 'Invalid Email' and 'Invalid Billing Name' errors. |
| 💳 **US_303** | Invalid Card Control | Cross-checking that filling mandatory fields but using an invalid card number ("1111 1111 1111 1111") triggers the appropriate invalid card message. |
| 🎉 **US_304** | Successful Checkout | E2E validation of a successful payment process using a valid test card, ensuring the customer's name and confirmation message appear. |
| 📥 **US_305** | Product Download | Verifying that after successful checkout, the total asset value matches ($0.50 USD) and the product download button functions properly. |
| 🤖 **US_306** | Contact Form Recaptcha | Testing the 'Contact Us' form submission and validating that the 'Recaptcha Mismatch' warning is correctly triggered. |
| 🧭 **US_307** | Company Homepage Link | Navigating from the shop demo to the main company homepage and verifying the absolute URL integrity. |
| 🎥 **US_308** | Dynamic Video Control | Accessing the 'How it works' section, interacting with the embedded YouTube player, playing the video for exactly 10 seconds, and safely closing it. |

## 📁 Project Structure
## 📁 Project Structure

```text
E-junkie-Project_CUCUMBER2/
│
├── 📄 pom.xml                          # Maven configuration
├── 📄 README.md                        # Project documentation
├── 📄 Jenkinsfile                      # CI/CD Pipeline configuration
├── 📄 .gitignore                       # Git ignore rules
│
└── src/
    ├── main/
    │   └── java/
    │       ├── Pages/                  # Page Object Model (UI Element Mappings)
    │       │   ├── AccessVideoPage.java
    │       │   ├── BasePage.java
    │       │   ├── BillingPage.java
    │       │   ├── CartPage.java
    │       │   ├── ContactUsPage.java
    │       │   ├── EbookPage.java
    │       │   ├── HomePage.java
    │       │   └── SuccessfullOrderPage.java
    │       │
    │       ├── pojo/                   # Plain Old Java Objects (Data Models)
    │       │   └── User.java
    │       │
    │       └── utility/                # Core Framework & Driver Utilities
    │           ├── BaseDriver.java
    │           └── ConfigReader.java
    │
    └── test/                           # BDD Test Suites (Features & Steps)

## ⚙️ BDD Configuration

Execution flows are controlled using `@CucumberOptions` within `TestRunner.java`. Scenarios are tagged cleanly (e.g., `@Smoke`, `@Regression`), enabling continuous deployment and selective test suite scheduling.

## 🏗️ Design Pattern & Architecture

- 🎯 **Strict BDD Abstraction:** Business criteria are separated cleanly into human-readable steps, preventing code leakage into features.
- 🔄 **Reusability:** Step definitions are written dynamically to support data parameters directly from the feature files.
- 🛡️ **Assertion Stability:** Leverages synchronized wait blocks to check dynamic iframe components and temporary billing messages without triggering flaky test errors.
