<div align="center">

# ParaBank — Web Test Automation

### Functional coverage. Traceable evidence. Honest reporting.

**End-to-end functional and regression test automation for the ParaBank web banking application.**

Built with Python, Selenium WebDriver, custom HTML/CSS reporting, and a declarative Jenkins pipeline.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Automation](https://img.shields.io/badge/Automation-Selenium-43B02A?logo=selenium&logoColor=white)
![Browser](https://img.shields.io/badge/Browser-Chrome-4285F4?logo=googlechrome&logoColor=white)
![CI](https://img.shields.io/badge/CI-Jenkins-D24939?logo=jenkins&logoColor=white)
![Suites](https://img.shields.io/badge/Defined_suites-16-334155)
![Cases](https://img.shields.io/badge/Defined_test_methods-111-334155)
![Repository](https://img.shields.io/badge/Repository-Project_showcase-7C3AED)

[Overview](#overview) · [Coverage](#functional-coverage) · [Evidence](#screenshots-and-evidence) · [Tech stack](#tech-stack) · [Limitations](#known-limitations--planned-refactoring) · [Skills](#engineering-skills)

</div>

---

![ParaBank registration page showing required-field validation messages](assets/required-field-validation.png)

*Archived step evidence: required-field validation on the ParaBank demo application.*

## Overview

This project automates browser-based banking workflows and investigates how the application responds to valid inputs, invalid inputs, boundary values, session changes, and selected unauthorized-access scenarios.

- **Coverage:** 16 functional suites define 111 test methods across registration, login/logout, session and access-control validation, account opening, transfers, transaction search, bill pay, loan requests, profile updates, and supporting pages.
- **Test design:** Positive, negative, boundary-value, and security-oriented input/access scenarios.
- **Reporting and evidence:** Custom Python runners aggregate pass/fail counters; test steps and failure paths capture screenshots; a custom generator creates HTML/CSS summary reports.
- **CI integration:** A declarative Jenkinsfile invokes the reporting entry point and archives reports and screenshot artifacts. Its current seven-suite scope and failure-status limitations are documented below.

This public repository is a **showcase of the automation project**. It includes presentation, coverage information, selected screenshots, and an audit-based improvement plan. The original implementation is maintained separately; application code, test payloads, credentials, and raw archives are not included here.

## Functional coverage

| Area | Suites | Defined test methods |
| :--- | :--- | ---: |
| Identity and sessions | Registration, Login, Forgot Login, Logout | 28 |
| Accounts and statements | Open Account, Accounts Overview, Account Activity, Account Statement | 27 |
| Payments and lending | Transfer Funds, Bill Pay, Find Transactions, Request Loan | 28 |
| Profile and supporting workflows | Update Contact, Navigation, Customer Care, Admin Page | 28 |
| **Total** | **16 suites** | **111** |

The count describes methods defined in the inspected source. It is not a fresh execution total, assertion count, pass rate, or measure of complete requirements coverage.

### Testing approaches represented

- **Positive paths:** Valid registration/login, account workflows, form submissions, and transaction operations.
- **Negative paths:** Empty fields, invalid credentials, mismatched inputs, invalid amounts, and unsupported formats.
- **Boundary analysis:** Zero, negative, decimal, unusually large, and long-input scenarios.
- **Session and access checks:** Logout behavior, protected-page access, direct account URLs, and related authorization observations.
- **Security-oriented inputs:** Injection-oriented and XSS-oriented UI cases. These are limited checks, not a comprehensive penetration test or proof that the application is secure.

## Screenshots and evidence

The original repository contains an archive of **205 PNG screenshots** and a PDF report. Four selected screenshots are presented here unchanged. They show historical demo-site states; their filenames and visible messages do not independently establish that assertions were correct or that the entire suite passed.

<details>
<summary><strong>Authentication and account visibility</strong></summary>

<table>
<tr>
<td width="50%"><img src="assets/login-result.png" alt="ParaBank demo site rejecting an invalid login attempt" width="100%"></td>
<td width="50%"><img src="assets/accounts-overview.png" alt="ParaBank demo accounts overview with test account balances" width="100%"></td>
</tr>
<tr>
<td><strong>Rejected login.</strong> Captures the visible error response to an invalid-credential scenario.</td>
<td><strong>Accounts overview.</strong> Captures the account-list state examined by account workflow tests.</td>
</tr>
</table>

</details>

<details>
<summary><strong>Transaction response capture</strong></summary>

![ParaBank demo transfer completion response](assets/transfer-result.png)

**Transfer response.** A completion message is UI evidence, not sufficient proof of a correct transaction. Stronger assertions should verify the selected source/destination accounts and the resulting balances or transaction record. The captured response shows the same source and destination account, illustrating why the message alone is an insufficient test oracle.

</details>

## Tech stack

| Layer | Technologies and techniques |
| :--- | :--- |
| Language | Python 3 |
| Browser automation | Selenium WebDriver with Google Chrome |
| Locators | XPath, ID, name, class name, and link text |
| Synchronization | WebDriverWait and expected_conditions; fixed sleeps also remain in the source |
| Test orchestration | Custom Python suite classes, runners, pass/fail counters, and result dictionaries |
| Evidence | Automated step/failure screenshots and screenshot archives |
| Reporting | Custom Python-generated HTML and CSS |
| Continuous integration | Jenkins declarative pipeline, Windows batch steps, artifact archiving, HTML Publisher integration |
| Dependency setup | pip; Selenium and webdriver-manager are installed by the Jenkins setup step |

`webdriver-manager` is installed in the pipeline but was not found in the inspected driver setup. Browser construction uses Selenium's Chrome driver interface. Exact library versions are not pinned in a dependency manifest.

The current implementation is **not described as pytest-based or as a Page Object Model framework**. Those are refactoring options rather than completed architecture. The Jenkinsfile defines CI work; no release/deployment automation is claimed.

## Execution and reporting design

```mermaid
flowchart TD
    CI[Jenkins setup] --> ENTRY[Python reporting entry point]
    ENTRY --> SUITES[Configured suite classes]
    SUITES --> DRIVER[Chrome via Selenium WebDriver]
    DRIVER --> APP[ParaBank test application]
    SUITES --> CAPTURE[Step and failure screenshots]
    SUITES --> RESULTS[Pass/fail result dictionaries]
    RESULTS --> HTML[HTML/CSS summary report]
    CAPTURE --> ARCHIVE[Jenkins archived artifacts]
    HTML --> ARCHIVE
    HTML --> PUBLISH[HTML report publishing]
```

There are currently two orchestration paths: the newer full runner lists 16 suites, while `generate_report.py`, which Jenkins invokes, lists seven. Unifying them is a planned change, not an implemented fix in this showcase.

## Known Limitations & Planned Refactoring

The audit identifies concrete improvement opportunities rather than presenting a learning project as flawless.

| Current limitation | Planned refactoring | Acceptance evidence |
| :--- | :--- | :--- |
| Jenkins invokes the legacy seven-suite report generator while the full runner lists sixteen suites. | Use one suite registry and one reporting/CI entry point covering the intended scope. | Report all 16 suite identities; detect omitted or duplicated suites. |
| Counted test failures do not produce a non-zero process exit status from the reporting entry point. | Propagate failures and infrastructure errors to the process exit code. | A deliberately failing assertion makes Jenkins fail; a clean run returns zero. |
| The full runner catches suite exceptions as zero tests and zero failures, which can be displayed as PASS. | Represent suite setup/execution errors explicitly and count them as unsuccessful execution. | An injected suite exception appears as ERROR/FAIL and returns a non-zero exit status. |
| Some checks accept broad page text or loosely defined responses. | Tighten DOM assertions and define precise expected outcomes and state transitions. | Controlled negative cases cannot pass on a generic page or unrelated message. |
| Browser setup, login helpers, and fixed sleeps are repeated across suites. | Introduce shared fixtures/helpers and Page Object Model classes; use condition-based waits. | Shared lifecycle logic, deterministic setup/teardown, and bounded waits without arbitrary sleeps. |
| The repository has duplicate runner filenames and no pinned dependency manifest. | Select a canonical runner, document setup, and pin a reproducible test environment. | A clean environment installs and discovers the intended suite consistently. |
| Shared demo data and state-changing workflows can affect later cases. | Isolate test data and define setup/reset boundaries on a controlled test instance. | Repeatable runs independent of ordering; admin reset cases kept separate from shared workflows. |
| Historical screenshots and reports can be mistaken for current successful execution. | Separate archived evidence from timestamped fresh-run results. | Every execution report records environment, suite scope, errors, and run identity. |

These changes are **planned**. This documentation update does not modify the private test implementation or claim that the identified problems have been fixed.

## Validation status

The documentation audit on **2 December 2026** established:

- **19 Python files** parsed successfully using Python's AST parser.
- **16 suite classes** define **111 test methods**.
- The supplied screenshot archive contains **205 PNG files**.
- The Jenkins/report entry point includes seven suites, while the newer full runner lists sixteen.
- Failure-status propagation and assertion-quality issues were identified through source inspection.

**Browser tests were not executed during this review.** No current pass rate, successful Jenkins build, cross-browser coverage, or production-readiness claim is made. Selenium cases include state-changing operations and admin database actions; any future execution should use a controlled, authorized test instance.

[Audit evidence](EVIDENCE.json) · [Detailed suite coverage](COVERAGE.md)

## Engineering skills

- Functional and regression test automation with Python and Selenium.
- Positive, negative, boundary-value, session, and access-control test design.
- Browser lifecycle management, element location, synchronization, and cleanup.
- Screenshot capture, result aggregation, HTML/CSS reporting, and artifact organization.
- Jenkins pipeline configuration and CI failure-signal design.
- Test-oracle analysis: distinguishing a visible success message from verified business behavior.
- Framework review, technical-debt identification, and risk-based refactoring planning.

## Project ownership and access

Automation project presentation by **Drekbutnumb**. Implementation access can be discussed separately for technical review.

ParaBank is the application under test, supplied by Parasoft. Its branding and application interface are not claimed as original work by the automation project's author.

[Project owner](https://github.com/Drekbutnumb) · [Rights and third-party attribution](RIGHTS.md)
