# ParaBank Manual Testing — Test Execution Summary

## 1. Overview

This document summarises the manual testing performed on the ParaBank demo application.

**Application:** ParaBank  
**Application URL:** https://parabank.parasoft.com/parabank/index.htm  
**Testing Type:** Manual Functional Testing  
**Test Approach:** Black-box testing

## 2. Execution Summary

Testing was partially completed. The application displayed intermittent internal errors during several login and registration attempts, which affected the ability to continue testing all planned scenarios.

## 3. Test Results

| Test Case | Description | Status |
|---|---|---|
| TC001 | Successful Customer Login | Fail |
| TC002 | Login with Invalid Username | Fail |
| TC004 | Login with Empty Username | Fail |
| TC007 | Successful Customer Logout | Pass |
| TC008 | Successful Customer Registration | Pass |
| TC009 | Registration with Missing Required Fields | Pass |
| TC010 | Registration with Mismatched Passwords | Pass |
| TC011 | Registration with Existing Username | Fail |
| TC012 | View Account Overview | Executed — result to be finalised |

Other planned test cases were not executed.

## 4. Defects Identified

| Bug ID | Description | Related Test Case |
|---|---|---|
| BR001 | Login displays an internal server error | TC001, TC002, TC004 |
| BR002 | Registration with existing username displays an internal server error | TC011 |

## 5. Testing Challenges

- Internal server errors appeared during several login attempts.
- The registration flow sometimes displayed its intended response briefly before showing an internal error.
- These behaviours limited further test execution.
- The underlying causes of the errors have not been established.

## 6. Conclusion

The testing exercise provided practical experience in test planning, test case design, manual execution, evidence collection, defect documentation and traceability.

Testing was not completed for all planned scenarios because of application instability. Further execution would be required to establish complete functional coverage.