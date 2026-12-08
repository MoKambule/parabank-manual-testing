# ParaBank Manual Testing — Traceability Matrix

| Scenario ID | Test Case ID | Test Scenario | Execution Status | Related Bug |
|---|---|---|---|---|
| TS001 | TC001 | Successful Customer Login | Fail | BR001 |
| TS002 | TC002 | Login with Invalid Username | Fail | BR001 |
| TS003 | TC003 | Login with Invalid Password | Not Run | — |
| TS004 | TC004 | Login with Empty Username | Fail | BR001 |
| TS005 | TC005 | Login with Empty Password | Not Run | — |
| TS006 | TC006 | Login with Empty Username and Password | Not Run | — |
| TS007 | TC007 | Successful Customer Logout | Pass | — |
| TS008 | TC008 | Successful Customer Registration | Pass | — |
| TS009 | TC009 | Registration with Missing Required Fields | Pass | — |
| TS010 | TC010 | Registration with Mismatched Passwords | Pass | — |
| TS011 | TC011 | Registration with Existing Username | Fail | BR002 |
| TS012 | TC012 | View Account Overview | Pending Confirmation | — |
| TS013 | TC013 | Successfully Open New Account | Not Run | — |
| TS014 | TC014 | View Transaction History | Not Run | — |
| TS015 | TC015 | Update Contact Information | Not Run | — |
| TS016 | TC016 | Successful Funds Transfer | Not Run | — |
| TS017 | TC017 | Transfer with Invalid Amount | Not Run | — |
| TS018 | TC018 | Transfer Amount Exceeds Available Balance | Not Run | — |
| TS019 | TC019 | Transfer Without Source Account | Not Run | — |
| TS020 | TC020 | Transfer Without Destination Account | Not Run | — |
| TS021 | TC021 | Verify Transfer in Transaction History | Not Run | — |
| TS022 | TC022 | Successful Bill Payment | Not Run | — |
| TS023 | TC023 | Bill Payment with Missing Information | Not Run | — |
| TS024 | TC024 | Bill Payment with Invalid Information | Not Run | — |
| TS025 | TC025 | Home Page Navigation | Not Run | — |
| TS026 | TC026 | About Us Page Navigation | Not Run | — |
| TS027 | TC027 | Services Page Navigation | Not Run | — |
| TS028 | TC028 | Products Page Navigation | Not Run | — |
| TS029 | TC029 | Locations Page Navigation | Not Run | — |
| TS030 | TC030 | Contact Us Page Navigation | Not Run | — |
| TS031 | TC031 | Submit Loan Request with Valid Information | Not Run | — |
| TS032 | TC032 | Loan Request Validation | Not Run | — |
| TS033 | TC033 | Select Account for Transaction Search | Not Run | — |
| TS034 | TC034 | Find Transaction by Valid ID | Not Run | — |
| TS035 | TC035 | Search Transactions by Date | Not Run | — |
| TS036 | TC036 | Search Transactions by Date Range | Not Run | — |
| TS037 | TC037 | Search Transactions by Amount | Not Run | — |
| TS038 | TC038 | Select Available Account Type | Not Run | — |
| TS039 | TC039 | Enter Valid Initial Deposit Amount | Not Run | — |
| TS040 | TC040 | Select Existing Account for Initial Deposit | Not Run | — |

## Notes
- Not Run means the test case has not yet been executed.
- Pending Confirmation means execution occurred, but the result has not been finalised.
- Pass and Fail reflect the observed results recorded during this testing exercise.
- BR001 and BR002 link failed test cases to their corresponding defect reports.
- Test execution was partially completed due to unexpected application errors.