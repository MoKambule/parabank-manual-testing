# ParaBank Test Scenarios

## Authentication

| ID    | Test Scenario                       | Priority |
| ----- | ----------------------------------- | -------- |
| TS001 | Verify successful customer login with valid credentials   | High     |
| TS002 | 	Verify login with an invalid username| High     |
| TS003 | Verify login with an invalid password | High     |
| TS004 | Verify login with an empty username   | High     |
| TS005 | Verify login with an empty password   | High     |
| TS006 | Verify login with both username and password empty| High     |
| TS007 | Verify that a customer can successfully log out             | High     |

## Registration

| ID    | Test Scenario                                    | Priority |
| ----- | ------------------------------------------------ | -------- |
| TS008 | Verify successful customer registration with valid information         | High     |
| TS009 | 	Verify registration with missing required fields | High     |
| TS010 | Verify registration with mismatched password and confirmation password   | High     |
| TS011 | Verify registration using an existing username  | Medium   |

## Account Management

| ID    | Test Scenario                                  | Priority |
| ----- | ---------------------------------------------- | -------- |
| TS012 | Verify that a customer can view the account overview   | High     |
| TS013 | Verify that a customer can successfully open a new account        | High     |
| TS014 | Verify that a customer can view transaction history for a selected account      | High     |
| TS015 | Verify that a customer can update their contact information | Medium   |

## Transfer Funds 

| ID    | Test Scenario                                            | Priority |
| ----- | -------------------------------------------------------- | -------- |
| TS016 | Verify successful fund transfer between valid accounts                 | Critical |
| TS017 | Verify fund transfer with an invalid amount                     | High     |
| TS018 | Verify fund transfer when the amount exceeds the available balance             | Critical |
| TS019 |	Verify fund transfer with no source account selected                         | High     |
| TS020 | Verify fund transfer with no destination account selected                    | High     |
| TS021 | Verify that a successful fund transfer appears in transaction history | Critical |

## Bill Payment

| ID    | Test Scenario                                | Priority |
| ----- | -------------------------------------------- | -------- |
| TS022 | Verify successful bill payment using valid payment information               | Critical |
| TS023 | Verify bill payment with missing required information | High     |
| TS024 | Verify bill payment with invalid payment information | High     |

## Navigation

| ID    | Test Scenario                | Priority |
| ----- | ---------------------------- | -------- |
| TS025 | Verify navigation to the Home page       | Low      |
| TS026 |Verify navigation to the About Us page   | Low      |
| TS027 | Verify navigation to the Services page   | Low      |
| TS028 | 	Verify navigation to the Products page   | Low      |
| TS029 | Verify navigation to the Locations page  | Low      |
| TS030 | Verify navigation to the Contact Us page | Low      |

## Loans

| ID    | Test Scenario                             | Priority |
| ----- | ----------------------------------------- | -------- |
| TS031 | Verify that a customer can submit a loan request with valid information | High     |
| TS032 | Verify loan request validation when required information is missing or invalid            | High     |

## Find Transactions

| ID | Test Scenario | Priority |
|---|---|---|
| TS033 | Verify that a customer can select an account to search for transactions | High |
| TS034 | Verify that a customer can find a transaction using a valid transaction ID | High |
| TS035 | Verify that a customer can search for transactions using a valid date | Medium |
| TS036 | Verify that a customer can search for transactions within a valid date range | Medium |
| TS037 | Verify that a customer can search for transactions using a valid transaction amount | Medium |
## Open New Account 

| ID    | Test Scenario                                   | Priority |
|------ | ------------------------------------------------| -------- |
| TS038 | Verify that a customer can select an available account type when opening a new account                         | High     |
| TS039 | Verify that a customer can enter a valid initial deposit amount when opening a new account             | High     |
| TS040 | Verify that a customer can select an existing account as the source for the initial deposit             | High     |

