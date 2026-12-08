# ParaBank Manual Testing — Final Test Report

## 1. Project Overview

**Application:** ParaBank  
**Application URL:** https://parabank.parasoft.com/parabank/index.htm  
**Testing Type:** Manual Functional Testing  
**Testing Approach:** Black-box Testing  
**Primary Test Environment:** Google Chrome on Windows

## 2. Testing Objectives

The objective was to evaluate the main functional areas of the ParaBank demo application, identify unexpected behaviour, document defects, and assess whether the application behaves as expected under different test conditions.

## 3. Scope of Testing

The planned test coverage included:

- Customer registration
- Customer authentication
- Account management
- Fund transfers
- Bill payments
- Navigation
- Loan applications
- Transaction searches
- Opening new accounts

Testing was partially completed. Not all planned scenarios were executed.

## 4. Test Execution Results

The following results were recorded:

| Status | Number of Test Cases |
|---|---:|
| Pass | 4 |
| Fail | 5 |
| Pending Confirmation | 1 |
| Not Run | 30 |
| **Total** | **40** |

### Passed Test Cases
- TC007 — Successful Customer Logout
- TC008 — Successful Customer Registration
- TC009 — Registration with Missing Required Fields
- TC010 — Registration with Mismatched Passwords

### Failed Test Cases
- TC001 — Successful Customer Login
- TC002 — Login with Invalid Username
- TC004 — Login with Empty Username
- TC011 — Registration with Existing Username

### Pending Confirmation
- TC012 — View Account Overview

### Not Executed
The remaining 30 test cases were not executed during this testing exercise.

## 5. Defects Identified

Two defect reports were documented:

| Bug ID | Description | Related Test Cases |
|---|---|---|
| BR001 | Login displays an internal server error | TC001, TC002, TC004 |
| BR002 | Registration with an existing username displays an internal server error | TC011 |

The underlying causes of these errors have not been established.

## 6. Testing Challenges

During testing, the application displayed internal errors during multiple login and registration attempts.

In some cases, the intended application response appeared briefly before an internal error page was displayed.

These observations affected the ability to complete the planned test cases.

## 7. Test Conclusion

The testing exercise provided practical experience in:

- Understanding application functionality
- Creating test scenarios and detailed test cases
- Executing positive and negative test cases
- Recording actual and expected results
- Capturing test evidence
- Identifying unexpected application behaviour
- Documenting defects
- Maintaining test traceability

The testing exercise was partially completed. The observed internal errors require further investigation, and additional testing would be necessary to assess the remaining application functionality.

## 8. Recommendations

- Investigate the internal errors observed during login and registration.
- Verify that duplicate usernames are handled with appropriate validation.
- Repeat affected tests after the application issues have been investigated.
- Execute the remaining planned test cases.
- Perform regression testing after any fixes.

## 9. Final Assessment

This report reflects the test execution performed and evidence collected during the project. It does not represent complete functional validation of the ParaBank application.