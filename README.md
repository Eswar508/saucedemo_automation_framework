# SauceDemo Automation Framework

### Python | Selenium WebDriver | Pytest | Page Object Model

## Overview

This project is a web UI automation framework developed using Python, Selenium WebDriver, and Pytest to automate the SauceDemo e-commerce application.

The framework follows the Page Object Model (POM) design pattern to separate page interactions from test execution logic, making the automation code more organized, reusable, and maintainable.

The project focuses on automating web application functionalities through browser-based testing.

**Application Under Test:** https://www.saucedemo.com/

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Selenium WebDriver | Browser automation |
| Pytest | Test execution framework |
| Page Object Model | Automation framework design |
| Chrome | Browser for UI testing |

## Key Features

- **Page Object Model (POM):** Separates page elements and interactions from test cases.
- **Pytest Framework:** Uses Pytest for organizing and executing test cases.
- **Reusable Page Components:** Maintains page-related operations separately.
- **Browser Automation:** Automates the SauceDemo application using Selenium WebDriver.
- **Pytest Fixtures:** Manages browser initialization and teardown through `conftest.py`.
- **Modular Architecture:** Separates pages, test cases, and utility functions.

## Project Structure

```text
saucedemo_automation_framework/
│
├── pages/
│
├── tests/
│
├── utils/
│
├── results/
│
├── conftest.py
│
├── requirements.txt
│
└── README.md
```

### Folder Description

| Folder/File | Description |
|---|---|
| `pages/` | Contains page classes and page-related interactions. |
| `tests/` | Contains Pytest test cases. |
| `utils/` | Contains reusable utility functions. |
| `results/` | Used for storing test execution results. |
| `conftest.py` | Contains Pytest fixtures for browser setup and teardown. |
| `requirements.txt` | Dependency management file. |

## Framework Execution Flow

1. Pytest discovers the test cases.
2. The browser fixture from `conftest.py` is invoked.
3. Selenium launches Google Chrome.
4. The browser window is maximized.
5. The application navigates to SauceDemo.
6. Test cases interact with the application using page-related components.
7. Assertions validate the expected application behavior.
8. After test execution, the browser is closed using `driver.quit()`.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Eswar508/saucedemo_automation_framework.git
```

### 2. Navigate to the Project Directory

```bash
cd saucedemo_automation_framework
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install selenium pytest
```

Make sure Google Chrome is installed on your system.

## Running Test Cases

Execute all test cases:

```bash
pytest
```

Run tests with detailed output:

```bash
pytest -v
```

Run tests with console output:

```bash
pytest -v -s
```

Run a specific test file:

```bash
pytest tests/test_filename.py -v
```

Replace `test_filename.py` with the actual test file name.

## Browser Configuration

Browser initialization is managed through the Pytest fixture defined in `conftest.py`.

The fixture performs the following operations:

- Launches Chrome using Selenium WebDriver.
- Maximizes the browser window.
- Navigates to the SauceDemo application.
- Provides the WebDriver instance to test cases.
- Closes the browser after test execution.

## Design Pattern

### Page Object Model (POM)

The framework follows the Page Object Model design pattern.

POM helps separate the responsibilities of:

- **Page Classes:** Handle web elements and browser interactions.
- **Test Classes:** Execute test scenarios and validate expected results.
- **Utility Classes:** Provide reusable supporting functionality.

This approach improves code readability, reusability, and maintainability.

## Future Enhancements

- Implement comprehensive test coverage for login, inventory, cart, and checkout workflows.
- Introduce explicit waits for reliable element interactions.
- Implement automated screenshot capture on test failures.
- Integrate Allure or HTML reporting.
- Add data-driven testing.
- Implement cross-browser testing.
- Integrate CI/CD using GitHub Actions.

## Author

**Eswar**

GitHub: https://github.com/Eswar508

## Acknowledgements

- SauceDemo – Application Under Test.
- Selenium – Browser automation.
- Pytest – Test execution framework.

---

*This project demonstrates the implementation of a Python-based Selenium automation framework using Pytest and the Page Object Model design pattern.*
