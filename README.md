# ParaBank Manual QA Testing Project

## Project Overview

This project demonstrates a manual software testing process performed against the [ParaBank Demo Banking Application](https://parabank.parasoft.com/parabank/index.htm).

The project applies software testing principles to banking workflows, including customer authentication, registration, account management, fund transfers, bill payments and transaction history.

The objective is to demonstrate practical skills in test planning, test case design, manual execution, evidence collection, defect reporting and requirements-to-test traceability.

## Objectives

- Identify and document application functionality.
- Design manual test scenarios and detailed test cases.
- Execute positive and negative test cases.
- Identify and document unexpected application behaviour.
- Apply risk-based testing principles.
- Maintain test traceability.
- Capture test execution evidence.
- Produce professional QA documentation.

## Application Under Test

| Detail | Description |
|---|---|
| Application | ParaBank Demo Bank |
| URL | https://parabank.parasoft.com/parabank/index.htm |
| Testing Type | Manual Functional Testing |
| Environment | Public Demo Web Application |
| Primary Browser | Google Chrome |
| Operating System | Windows |

## Testing Scope

The planned testing scope includes:

- Customer registration
- Customer login and logout
- Forgot login information
- Account management and account overview
- Opening new accounts
- Fund transfers
- Bill payments
- Transaction history and searches
- Loan functionality
- Navigation and informational pages

## Project Status

**Partially Completed**

Manual testing was performed on selected scenarios. Execution of the full test suite was not completed because the application displayed unexpected internal errors during several login and registration attempts.

The observed behaviour was documented in defect reports. The underlying causes have not been determined.

## QA Artifacts

The repository contains the following documentation and evidence:

| Artifact | Location |
|---|---|
| Feature Map | [feature_map.md](feature_map.md) |
| Exploratory Testing Notes | [exploratory_testing/exploration_notes.md](exploratory_testing/exploration_notes.md) |
| Test Plan | [test_plan/test_plan.md](test_plan/test_plan.md) |
| Test Scenarios | [test_scenarios/test_scenarios.md](test_scenarios/test_scenarios.md) |
| Detailed Test Cases | [test_cases/test_case.md](test_cases/test_case.md) |
| Test Execution Summary | [test_execution/test_execution_summary.md](test_execution/test_execution_summary.md) |
| Traceability Matrix | [test_execution/traceability_matrix.md](test_execution/traceability_matrix.md) |
| Final Test Report | [test_execution/final_test_report.md](test_execution/final_test_report.md) |
| Login Defect Report | [bug_reports/BR001_Login_Internal_Error.md](bug_reports/BR001_Login_Internal_Error.md) |
| Registration Defect Report | [bug_reports/BR002_Registration_Internal_Error.md](bug_reports/BR002_Registration_Internal_Error.md) |
| Test Evidence | [evidence/screenshots/](evidence/screenshots/) |

## Testing Tools

- Google Chrome
- Visual Studio Code
- Git
- GitHub
- Markdown

## Testing Techniques

- Positive Testing
- Negative Testing
- Boundary Value Analysis
- Equivalence Partitioning
- Exploratory Testing
- Risk-Based Testing

## Test Execution

The project includes 40 designed test cases covering the planned application functionality.

Selected test cases were executed and their actual results documented. Screenshots were captured as supporting evidence where available.

The execution summary and traceability matrix provide further details on passed, failed, pending and unexecuted test cases.

## Key Findings

During testing, unexpected internal errors were observed during multiple login attempts and registration using an existing username.

These observations were documented in two defect reports:

- **BR001:** Login displays an internal server error.
- **BR002:** Registration with an existing username displays an internal server error.

Further investigation and additional execution are required to establish the underlying causes and validate the remaining functionality.

## Conclusion

This project demonstrates the practical application of manual QA testing activities, from test planning and scenario design to test execution, defect reporting and final documentation.

Although the full test suite was not executed, the project provides documented evidence of the testing process, observed application behaviour and identified issues.