# BR002 — Registration with Existing Username Displays Internal Error

| Field | Details |
|---|---|
| Bug ID | BR002 |
| Title | Registration with an existing username displays an internal server error |
| Related Test Case | TC011 |
| Module | Customer Registration |
| Severity | Medium |
| Priority | High |
| Status | New |

## Description
When attempting to register a customer using an existing username, the application displays an internal server error instead of a clear validation message.

## Preconditions
- ParaBank demo application is accessible.
- A customer account with the chosen username already exists.
- User is on the Customer Registration page.

## Steps to Reproduce
1. Open the ParaBank registration page.
2. Enter the required customer information.
3. Enter a username that is already registered.
4. Complete the remaining required fields.
5. Click Register.
6. Observe the application response.

## Expected Result
The application should prevent registration with an existing username and display a clear message indicating that the username is already taken.

## Actual Result
The application displays an error page containing:

"An internal error has occurred and has been logged."

## Evidence
- `TC011_Existing_Username_Internal_Error.png`

## Notes
The observed behaviour was recorded during manual testing. The underlying cause has not been determined and requires further investigation.
