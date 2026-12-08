

## TC001 — Successful Customer Login, linked to TS001.

Field           | Details |
----------------|---------|
Test Case ID    | TC001|
Scenario ID	    | TS001 |
Test Case Title	| Verify successful customer login with valid credentials|
Priority        | High|
Preconditions	| Customer is registered and has a valid username and password|
Test Data       | A valid registered username and password |
Test Steps      | 1. Open the ParaBank application. 2. Enter the valid username. 3. Enter the valid password. 4. Click Log In.|
Expected Result | The customer is successfully authenticated and redirected to their account area.|
Actual Result   | After registering a customer, logging out, and attempting to log in again with the registered credentials, the application displays: "An internal error has occurred and has been logged."
Status          | Fail
Evidence        | [View login evidence](../evidence/screenshots/TC001_Login_Internal_Error.png)

## TC002 — Login with Invalid Username, linked to TS002.

Field            |	Details |
-----------------|----------|
Test Case ID	 | TC002 |
Scenario ID	     | TS002 |
Test Case Title  | Verify login with an invalid username |
Priority	     | High |
Preconditions	 | ParaBank login page is accessible |
Test Data	     | Invalid username and a password |
Test Steps	     | 1. Open the ParaBank application. 2. Enter an invalid username. 3. Enter a password. 4. Click Log In. |
Expected Result	 | Login is unsuccessful. The application displays an appropriate error message and does not grant access to an account. |
Actual Result	 | Submitting a non-existent username redirects to an error page displaying: "An internal error has occurred and has been logged."|
Status	         | failed |
Evidence	     | Not captured |

## TC003 — Login with Invalid Password

Field	       | Details|
---------------|--------
Test Case ID   | TC003 |
Scenario ID	   | TS003|
Priority       | High|
Preconditions  | A valid registered username is available |
Test Data	   | Valid username, invalid password |
Test Steps	   | 1. Open ParaBank. 2. Enter a valid username. 3. Enter an incorrect password. 4. Click Log In. |
Expected Result| Login is rejected and an appropriate error message is displayed.|
Actual Result  |Submitting a dummy passwordredirects to an error page displaying: "An internal error has occurred and has been logged." |
Status         | Fail |
Evidence       | Not captured |

##TC004 — Login with Empty Username

Field	       | Details |
---------------|---------|
Test Case ID   | TC004
Scenario ID    | TS004
Priority	   | High
Preconditions  | Login page is accessible
Test Data	   | Empty username, valid password
Test Steps	   | 1. Open ParaBank. 2. Leave username empty. 3. Enter a password. 4. Click Log In.
Expected Result| Login is rejected and access is not granted.
Actual Result  | Submitting the login form with an empty username displays: "An internal error has occurred and has been logged."
Status	       | Fail
Evidence	   |Not captured

##TC005 — Login with Empty Password

Field          |	Details|
---------------|--------|
Test Case ID   | TC005
Scenario ID	   | TS005
Priority	   | High
Preconditions  | Login page is accessible
Test Data	   | Valid username, empty password
Test Steps	   | 1. Open ParaBank. 2. Enter a valid username. 3. Leave password empty. 4. Click Log In.
Expected Result| Login is rejected and access is not granted.
Actual Result  | Submitting the login form with a dummy password displays: "An internal error has occurred and has been logged."
Status	       | fail
Evidence	   | Not captured

##TC006 — Login with Both Fields Empty

Field	       | Details |
---------------|---------|
Test Case ID   | TC006
Scenario ID	   | TS006
Priority	   | High
Preconditionsm | Login page is accessible
Test Data	   | Empty username and password
Test Steps	   | 1. Open ParaBank. 2. Leave both fields empty. 3. Click Log In.
Expected Result| Login is rejected and access is not granted.
Actual Result  | Submitting the login form with an empty username and a dummy password displays: "An internal error has occurred and has been logged."
Status	       | fail
Evidence	   | Not captured

##TC007 — Successful Logout

Field	       | Details |
---------------|---------|
Test Case ID   | TC007
Scenario ID	   | TS007
Priority	   | High
Preconditions  | Customer is logged in
Test Data	   | Active customer session
Test Steps	   | 1. Click Log Out.
Expected Result| Customer is logged out and returned to the login page.
Actual Result  | Clicking Log Out successfully ended the customer session and returned the user to the login page.
Status	       | Passed
Evidence	   | Not captured

**Registration**
##TC008 — Successful Customer Registration

Field          | Details |
---------------|---------|
Test Case ID   | TC008
Scenario ID	   | TS008
Priority	   | High
Preconditions  | Registration page is accessible; a unique username is available
Test Data	   | Valid customer information and matching passwords
Test Steps	   | 1. Open registration. 2. Complete all required fields. 3. Enter matching passwords. 4. Submit registration.
Expected Result| Customer registration succeeds and the application confirms or provides access to the new account.
Actual Result  | Customer registration completed successfully. ParaBank automatically logged the customer in after registration.
Status	       | Pass
Evidence	   | [TC008_Registration_Success.png](../evidence/screenshots/TC008_Registration_Success.png)

##TC009 — Registration with Missing Required Fields

Field          |	Details |
---------------|---------|
Test Case ID   | TC009
Scenario ID	   | TS009
Priority	   | High
Preconditions  | Registration page is accessible
Test Data	   | Registration form with one or more required fields empty
Test Steps	   | 1. Open registration. 2. Leave a required field empty. 3. Complete the other fields. 4. Submit the form.
Expected Result| Registration is rejected or the missing information is identified.
Actual Result  | Submitting the registration form with the SSN field empty displays the validation message "Social Security Number is required." Registration is not completed.
Status	       | Pass
Evidence	   | [View missing SSN evidence](../evidence/screenshots/TC009_Missing_SSN_Validation.png)

## TC010 — Registration with Mismatched Passwords

Field	       | Details |
---------------|---------|
Test Case ID   | TC010
Scenario ID	   | TS010
Priority	   | High
Preconditions  | Registration page is accessible
Test Data	   | Valid registration information with different password and confirmation values
Test Steps	   | 1. Open registration. 2. Complete the required fields. 3. Enter different values in the password fields. 4. Submit the form.
Expected Result| Registration is rejected and the password mismatch is identified.
Actual Result  | Submitting the registration form with different values in the Password and Confirm fields displays the validation message "Passwords did not match."
Status	       | pass
Evidence	   | [View password mismatch evidence](../evidence/screenshots/TC010_Password_Mismatch_Validation.png)

##TC011 — Registration with Existing Username

Field	       | Details |
---------------|---------|
Test Case ID   | TC011
Scenario ID	   | TS011
Priority	   | Medium
Preconditions  | A registered username already exists
Test Data	   | Existing username and otherwise valid registration information
Test Steps	   | 1. Open registration. 2. Enter the existing username. 3. Complete the remaining required fields. 4. Submit the form.
Expected Result| Duplicate registration is rejected and an appropriate message is displayed.
Actual Result  | Submitting the registration form using an existing username displays an error page stating: "An internal error has occurred and has been logged."
Status	       | Fail
Evidence	   | Not captured

**Account Management**
##TC012 — View Account Overview

Field	       | Details |
---------------|---------|
Test Case ID   | TC012
Scenario ID	   | TS012
Priority	   | High
Preconditions  | Customer is logged in and has an account
Test Data	   | Registered customer account
Test Steps	   | 1. Log in. 2. Open Accounts Overview.
Expected Result| The customer's available accounts and displayed account information are shown.
Actual Result  | The Accounts Overview page loaded successfully after registration and automatic login. The customer's account information and balance were displayed.
Status	       | Pass
Evidence	   | [View account overview evidence](../evidence/screenshots/TC012_Account_Overview_Success.png)

##TC013 — Open a New Account

Field	       | Details |
---------------|---------|
Test Case ID   | TC013
Scenario ID	   | TS013
Priority	   | High
Preconditions  | Customer is logged in and has an existing account
Test Data	   | Valid account type and funding account
Test Steps	   | 1. Log in. 2. Select Open New Account. 3. Complete the required selections. 4. Submit the request.
Expected Result| A new account is created and the application displays its details or confirmation.
Actual Result  | Not executed
Status	       | Not Run
Evidence	   | Not captured

##TC014 — View Account Transaction History

Field	       | Details |
---------------|---------|
Test Case ID   | TC014
Scenario ID	   | TS014
Priority	   | High
Preconditions  | Customer is logged in and has an account with transaction history
Test Data	   | Existing account
Test Steps	   | 1. Log in. 2. Open Accounts Overview. 3. Select an account. 4. View its transaction history.
Expected Result| The selected account's transaction history is displayed.
Actual Result  | Not executed
Status	       | Not Run
Evidence	   | Not captured

##TC015 — Update Contact Information

Field	       | Details |
---------------|---------|
Test Case ID   | TC015
Scenario ID	   | TS015
Priority	   | Medium
Preconditions  | Customer is logged in
Test Data	   | Valid updated contact information
Test Steps	   | 1. Open the profile or contact information page. 2. Update the available contact fields. 3. Save the changes.
Expected Result| The application confirms the update and displays the updated information.
Actual Result  | Not executed
Status	       | Not Run
Evidence	   | Not captured

**Transfer Funds**
##TC016 — Successful Fund Transfer

Field	       | Details |
---------------|---------|
Test Case ID   | TC016
Scenario ID	   | TS016
Priority	   | Critical
Preconditions  | Customer is logged in and has two eligible accounts
Test Data	   | Valid source account, destination account, and transfer amount
Test Steps	   | 1. Open Transfer Funds. 2. Select source and destination accounts. 3. Enter a valid amount. 4. Submit the transfer.
Expected Result| Transfer succeeds and a confirmation is displayed.
Actual Result  | Not executed
Status	       | Not Run
Evidence	   | Not captured

##TC017 — Transfer with Invalid Amount

Field	       | Details| 
---------------|--------|
Test Case ID   | TC017
Scenario ID	   | TS017
Priority	   | High
Preconditions  | Customer is logged in and has eligible accounts
Test Data	   | Invalid transfer amount, such as zero or a negative value
Test Steps	   | 1. Open Transfer Funds. 2. Select accounts. 3. Enter an invalid amount. 4. Submit the transfer.
Expected Result| Invalid transfer is rejected and an appropriate validation response is displayed.
Actual Result  | Not executed
Status	       | Not Run
Evidence	   | Not captured

##TC018 — Transfer Exceeding Available Balance

Field	       | Details |
---------------|---------|
Test Case ID   | TC018
Scenario ID	   | TS018
Priority	   | Critical
Preconditions  | Customer is logged in and source account has a known available balance
Test Data	   | Transfer amount greater than available balance
Test Steps	   | 1. Open Transfer Funds. 2. Select source and destination accounts. 3. Enter an amount greater than the source balance. 4. Submit.
Expected Result| Transfer is rejected and no funds are transferred.
Actual Result  | Not executed
Status	       | Not Run
Evidence	   | Not captured

##TC019 — Transfer without Source Account

Field	       | Details |
---------------|---------|
Test Case ID   | TC019
Scenario ID	   | TS019
Priority	   | High
Preconditions  | Customer is logged in and Transfer Funds is accessible
Test Data	   | No source account selected
Test Steps	   | 1. Open Transfer Funds. 2. Leave the source account unselected if the form allows it. 3. Complete other fields. 4. Submit.
Expected Result| Transfer cannot proceed without a valid source account.
Actual Result  | Not executed
Status	       | Not Run
Evidence	   | Not captured

##TC020 — Transfer without Destination Account

Field	       | Details |
---------------|---------|
Test Case ID   | TC020
Scenario ID	   | TS020
Priority	   | High
Preconditions  | Customer is logged in and Transfer Funds is accessible
Test Data	   | No destination account selected
Test Steps	   | 1. Open Transfer Funds. 2. Leave the destination account unselected if possible. 3. Complete other fields. 4. Submit.
Expected Result| Transfer cannot proceed without a valid destination account.
Actual Result  | Not executed
Status	       | Not Run
Evidence	   | Not captured

##TC021 — Verify Transfer in Transaction History

Field	| Details |
--------|---------|
Test Case ID	TC021
Scenario ID	TS021
Priority	Critical
Preconditions	Customer has completed a successful transfer
Test Data	Source account, destination account, and completed transfer
Test Steps	1. Open the relevant account transaction history. 2. Locate the completed transfer.
Expected Result	The completed transfer is recorded in the relevant transaction history with accurate details.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

**Bill Payment**
##TC022 — Successful Bill Payment

Field	| Details |
--------|---------|
Test Case ID	TC022
Scenario ID	TS022
Priority	Critical
Preconditions	Customer is logged in and has an eligible account
Test Data	Valid payee and required payment information
Test Steps	1. Open Bill Pay. 2. Enter the required payee information. 3. Select the source account if required. 4. Enter a valid amount. 5. Submit payment.
Expected Result	Payment is processed and a confirmation is displayed.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

##TC023 — Bill Payment with Missing Information

Field	| Details |
--------|---------|
Test Case ID	TC023
Scenario ID	TS023
Priority	High
Preconditions	Customer is logged in and Bill Pay is accessible
Test Data	Bill payment form with one or more required fields empty
Test Steps	1. Open Bill Pay. 2. Leave a required field empty. 3. Complete the other fields. 4. Submit the payment.
Expected Result	Payment is rejected or the missing information is identified.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

##TC024 — Bill Payment with Invalid Information

Field	| Details |
--------|---------|
Test Case ID	TC024
Scenario ID	TS024
Priority	High
Preconditions	Customer is logged in and Bill Pay is accessible
Test Data	Invalid payee or payment information
Test Steps	1. Open Bill Pay. 2. Enter invalid payment information. 3. Complete the remaining required fields. 4. Submit.
Expected Result	Invalid payment information is rejected and no unintended payment is processed.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

**Navigation**
##TC025 — Navigate to Home

Field	| Details| 
--------|--------|
Test Case ID	TC025
Scenario ID	TS025
Priority	Low
Preconditions	ParaBank is accessible
Test Data	Home navigation link
Test Steps	1. Open ParaBank. 2. Click Home.
Expected Result	Home page is displayed successfully.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

##TC026 — Navigate to About Us

Field	| Details |
--------|---------|
Test Case ID	TC026
Scenario ID	TS026
Priority	Low
Preconditions	ParaBank is accessible
Test Data	About Us navigation link
Test Steps	1. Open ParaBank. 2. Click About Us.
Expected Result	About Us page is displayed successfully.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

##TC027 — Navigate to Services

Field	| Details |
--------|---------|
Test Case ID	TC027
Scenario ID	TS027
Priority	Low
Preconditions	ParaBank is accessible
Test Data	Services navigation link
Test Steps	1. Open ParaBank. 2. Click Services.
Expected Result	Services page is displayed successfully.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

##TC028 — Navigate to Products

Field	| Details |
--------|---------|
Test Case ID	TC028
Scenario ID	TS028
Priority	Low
Preconditions	ParaBank is accessible
Test Data	Products navigation link
Test Steps	1. Open ParaBank. 2. Click Products.
Expected Result	Products page is displayed successfully.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

##TC029 — Navigate to Locations

Field	| Details |
--------|---------|
Test Case ID	TC029
Scenario ID	TS029
Priority	Low
Preconditions	ParaBank is accessible
Test Data	Locations navigation link
Test Steps	1. Open ParaBank. 2. Click Locations.
Expected Result	Locations page is displayed successfully.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

##TC030 — Navigate to Contact Us

Field	| Details |
--------|---------|
Test Case ID	TC030
Scenario ID	TS030
Priority	Low
Preconditions	ParaBank is accessible
Test Data	Contact Us navigation link
Test Steps	1. Open ParaBank. 2. Click Contact Us.
Expected Result	Contact Us page is displayed successfully.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

**Loans**
##TC031 — Submit Loan Request

Field	| Details |
--------|---------|
Test Case ID	TC031
Scenario ID	TS031
Priority	High
Preconditions	Customer is logged in and loan application page is accessible
Test Data	Valid loan amount, down payment, and source account
Test Steps	1. Open Request Loan. 2. Enter the requested loan information. 3. Select the source account. 4. Submit the request.
Expected Result	Loan request is submitted and the application displays the outcome or confirmation. Approval is not assumed.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

##TC032 — Loan Request with Missing or Invalid Information

Field	| Details |
--------|---------|
Test Case ID	TC032
Scenario ID	TS032
Priority	High
Preconditions	Customer is logged in and loan application page is accessible
Test Data	Missing or invalid loan application information
Test Steps	1. Open Request Loan. 2. Leave a required field empty or enter invalid data. 3. Submit the request.
Expected Result	Invalid request is rejected or validation feedback is displayed.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

**Find Transactions**
##TC033 — Select Account for Transaction Search

Field	| Details |
--------|---------|
Test Case ID	TC033
Scenario ID	TS033
Priority	High
Preconditions	Customer is logged in and has at least one account
Test Data	Existing customer account
Test Steps	1. Open Find Transactions. 2. Select an available account.
Expected Result	The selected account is accepted for transaction searching.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

##TC034 — Search by Valid Transaction ID

Field	| Details |
--------|---------|
Test Case ID	TC034
Scenario ID	TS034
Priority	High
Preconditions	Customer is logged in and a valid transaction ID exists for the selected account
Test Data	Existing transaction ID
Test Steps	1. Open Find Transactions. 2. Select the relevant account. 3. Enter a valid transaction ID. 4. Submit the search.
Expected Result	The matching transaction is displayed.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

##TC035 — Search by Valid Date

Field	| Details |
--------|---------|
Test Case ID	TC035
Scenario ID	TS035
Priority	Medium
Preconditions	Customer is logged in and the selected account has a transaction on the chosen date
Test Data	Date associated with an existing transaction
Test Steps	1. Open Find Transactions. 2. Select an account. 3. Enter a valid date. 4. Submit the search.
Expected Result	Transactions matching the selected date are displayed.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

##TC036 — Search by Date Range
 
Field	| Details |
--------|---------|
Test Case ID	TC036
Scenario ID	TS036
Priority	Medium
Preconditions	Customer is logged in and selected account has transactions within the chosen period
Test Data	Valid start and end dates
Test Steps	1. Open Find Transactions. 2. Select an account. 3. Enter a valid date range. 4. Submit the search.
Expected Result	Transactions within the selected date range are displayed.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

##TC037 — Search by Transaction Amount

Field	| Details |
--------|---------|
Test Case ID	TC037
Scenario ID	TS037
Priority	Medium
Preconditions	Customer is logged in and selected account has a transaction with the chosen amount
Test Data	Amount matching an existing transaction
Test Steps	1. Open Find Transactions. 2. Select an account. 3. Enter a transaction amount. 4. Submit the search.
Expected Result	The matching transaction or transactions are displayed.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

**Open New Account**
##TC038 — Select Account Type

Field	| Details |
--------|---------|
Test Case ID	TC038
Scenario ID	TS038
Priority	High
Preconditions	Customer is logged in and Open New Account is accessible
Test Data	An account type offered by the application
Test Steps	1. Open Open New Account. 2. View the available account types. 3. Select an account type.
Expected Result	The selected account type is accepted by the form.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

##TC039 — Enter Initial Deposit Amount

Field	| Details |
--------|---------|
Test Case ID	TC039
Scenario ID	TS039
Priority	High
Preconditions	Customer is logged in and Open New Account is accessible
Test Data	Valid initial deposit amount based on the application's displayed requirements
Test Steps	1. Open Open New Account. 2. Locate the initial deposit amount field or displayed deposit requirement. 3. Enter an amount that meets the displayed requirement.
Expected Result	The valid initial deposit amount is accepted by the form.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured

##TC040 — Select Existing Funding Account

Field	| Details |
--------|---------|
Test Case ID	TC040
Scenario ID	TS040
Priority	High
Preconditions	Customer is logged in and has an existing account
Test Data	Existing account available for initial deposit funding
Test Steps	1. Open Open New Account. 2. View the funding account options. 3. Select an existing account.
Expected Result	The selected existing account is accepted as the source for the initial deposit.
Actual Result	Not executed
Status	Not Run
Evidence	Not captured