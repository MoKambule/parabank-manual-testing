# ParaBank manual Testing - Test Plan

##1. Introduction 

This document descibes the methods and procedure of the testing process. it defines the testing approach, scope and objectives for the manual testing of the ParaBank demo banking application. 

The purpose of this test plan is to establish a 
structured approach to evaluating the application's functionality, identifying potential defects and documenting testing results.

## 2. Test Objectives

The objectives of this testing project are to:

- Verify that the application's core banking 
  functionalities behave as expected.
- Validate customer authentication and registration.
- Verify account management and financial transactions.
- Identify functional defects and unexpected behaviour.
- Evaluate input validation and error handling.
- Document test execution results and supporting evidence.
- Assess the application's quality based on testing outcomes.

## 3. Application Under Test

| Detail               | Description         |
|----------------------|---------------------|
| Application Name     | ParaBank  |
| Application Type     | Web-based Banking Application |
| Application URL      | https://parabank.parasoft.com/parabank/index.htm |
| Application Provider | Parasoft |
| Testing Type         | Manual Software Testing |
| Testing Environment  | Demo / Public Test Environment |
| Primary Browser      | Google Chrome |
| Operating System     | Windows |
| Testing Approach     | Black-box Testing |

## 4. Scope of project

### 4.1 In Scope

The following application functionalities are included
in this manual testing project:

1. **User Registration**
   - New customer registration.
   - Required field validation.
   - Duplicate username validation.
   - Invalid input handling.

2. **User Authentication**
   - Valid and invalid login credentials.
   - Login form validation.
   - Logout functionality.

3. **Account Overview**
   - Viewing customer accounts.
   - Account details and balances.
   - Account navigation.

4. **Account Services**
   - Opening new accounts.
   - Account type selection.
   - Account creation confirmation.

5. **Fund Transfers**
   - Transfers between customer accounts.
   - Amount validation.
   - Insufficient funds handling.
   - Transfer confirmation.

6. **Bill Payment**
   - Payee information validation.
   - Payment submission.
   - Payment confirmation.
   - Invalid payment information.

7. **Find Transactions**
   - Transaction searches.
   - Search by transaction ID.
   - Search by date and amount.
   - Transaction result validation.

8. **Loan Applications**
   - Loan application submission.
   - Required field validation.
   - Loan eligibility and response handling.

9. **Navigation and User Interface**
   - Navigation links.
   - Page loading and redirects.
   - Form usability and error messages.

### 4.2 Out of Scope

The following activities are excluded from this project:

- Testing real banking transactions.
- Testing real payment gateway integrations.
- Testing actual financial institution integrations.
- Database-level testing.
- Source code testing.
- Full-scale penetration testing.
- Production infrastructure and server testing.
- Automated performance and load testing.

## 5. Test Approach

Testing will be performed manually using a black-box
testing approach. The application will be evaluated
through its user interface without accessing or
modifying its internal source code.

The following testing approaches and techniques will
be applied:

### 5.1 Functional Testing

Verify that application features behave according
to their expected functionality.

Areas include:
- User registration and authentication.
- Account management.
- Fund transfers.
- Bill payments.
- Transaction searches.
- Loan applications.

### 5.2 Positive Testing

Verify that the application accepts valid inputs
and processes legitimate user actions successfully.

Examples:
- Registering with valid customer information.
- Logging in with valid credentials.
- Transferring a valid amount between accounts.

### 5.3 Negative Testing

Verify that the application handles invalid inputs
and unexpected user actions appropriately.

Examples:
- Submitting forms with missing required fields.
- Entering invalid login credentials.
- Attempting transfers with insufficient funds.
- Providing invalid payment information.

### 5.4 Boundary Value Analysis

Test values at and around input boundaries to identify
validation issues.

Examples:
- Zero transfer amount.
- Negative transfer amount.
- Minimum and maximum accepted values.
- Amounts exceeding available account balances.

### 5.5 Equivalence Partitioning

Divide input data into groups expected to produce
similar application behaviour.

Examples:
- Valid and invalid login credentials.
- Valid and invalid transfer amounts.
- Valid and invalid customer information.

### 5.6 Exploratory Testing

Perform unscripted testing to investigate application
behaviour, discover unexpected issues and identify
scenarios not covered by predefined test cases.

Observations will be documented in exploratory
testing notes.

### 5.7 Risk-Based Testing

Prioritise testing based on the potential impact
and likelihood of application failures.

High-priority areas include:
- Authentication.
- Account balances.
- Fund transfers.
- Bill payments.
- Transaction records.

### 5.8 Regression Testing

Re-test previously tested functionality when
changes or fixes are introduced to determine
whether existing functionality remains unaffected.

### 5.9 Test Execution and Defect Reporting

Test cases will be executed manually against the
ParaBank demo application.

Actual results will be compared against expected
results. Any reproducible unexpected behaviour
will be documented as a defect with reproduction
steps and supporting evidence.

## 6. Test Environment

Testing will be conducted using the following environment:

| Component        | Configuration |
|------------------|---------------|
| Application      | ParaBank Demo |
| Application URL  | https://parabank.parasoft.com/parabank/index.htm |
| Operating System | Windows 25H2 |
| Browser          | Google Chrome |
| Browser Version  | 158.0.8127.107 (Official Build) (64-bit) |
| Device           | Desktop |
| Testing Method   | Manual testing through the web interface |
| Code Editor      | Visual Studio Code |
| Version Control  | Git and GitHub |
| Documentation Format | Markdown |

## 7. Test Data

Test data will be used to verify application behaviour
under valid, invalid and boundary input conditions.

The following categories of test data will be used:

### 7.1 Customer Registration Data
- Valid customer details.
- Missing required fields.
- Invalid field formats.
- Duplicate usernames.

### 7.2 Authentication Data
- Valid login credentials.
- Incorrect usernames.
- Incorrect passwords.
- Empty login fields.

### 7.3 Banking Transaction Data
- Valid transfer amounts.
- Zero and negative amounts.
- Amounts exceeding available balances.
- Valid and invalid bill payment details.

### 7.4 Account and Search Data
- Existing demo account numbers.
- Valid and invalid transaction IDs.
- Valid and invalid search criteria.

### 7.5 Test Data Management

- Only demo or synthetic test data will be used.
- Real personal or banking information will not be used.
- Test data and account details will be documented
  where necessary to support test execution.
- Sensitive credentials will not be published
  in the project repository.


## 8. Entry and Exit Criteria

### 8.1 Entry Criteria

Testing may begin when:

- The ParaBank demo application is accessible.
- The test environment and browser are available.
- Test scenarios and test cases have been documented.
- Required test data is available.
- The test scope and objectives are defined.

### 8.2 Exit Criteria

Testing will be considered complete when:

- All planned test cases have been executed or marked as blocked or not executed.
- Actual results have been documented.
- Failed test cases have been investigated.
- Reproducible defects have been documented with supporting evidence.
- Test execution results have been summarised.
- The traceability matrix has been updated.
- Outstanding issues and testing limitations have been reported.  

## 9. Risks and Mitigation

| Risk | Potential Impact | Mitigation |
|---|---|---|
| Demo application downtime | Testing may be interrupted | Retry testing later and document the interruption |
| Shared demo environment | Test data may be changed by other users | Record test data and verify account details before execution |
| Limited access to application features | Some test cases may not be executable | Document blocked tests and explain the limitations |
| Unstable application behaviour | Test results may be inconsistent | Repeat the test and record the observed behaviour |
| Loss of test evidence | Reduced ability to verify results | Save screenshots and test records in the project repository |
| Incorrect test data | Invalid or unreliable test results | Verify test data before executing test cases |

## 10. Test Deliverables

The following deliverables will be produced during
this testing project:

| Deliverable | Description |
|---|---|
| Test Plan | Defines the testing objectives, scope, approach and activities |
| Test Scenarios | High-level descriptions of functionality to be tested |
| Test Cases | Detailed test steps, test data and expected results |
| Test Execution Results | Records actual outcomes and execution status |
| Defect Reports | Documents reproducible defects and supporting evidence |
| Test Evidence | Screenshots supporting test execution and defect reports |
| Traceability Matrix | Maps requirements and features to test cases |
| Test Summary Report | Summarises test execution, results, defects and limitations |
| Exploratory Testing Notes | Records exploratory activities, observations and findings |