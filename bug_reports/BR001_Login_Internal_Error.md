# BR001 — Login Displays Internal Server Error

| Field | Details |
|---|---|
| Bug ID | BR001 |
| Title | Login displays an internal server error |
| Related Test Cases | TC001, TC002, TC004 |
| Module | Customer Login |
| Severity | High |
| Priority | High |
| Status | New |

## Description
The login functionality displays an internal error page when submitting login forms with valid or invalid input combinations.

## Preconditions
- ParaBank demo application is accessible.
- User is on the Customer Login page.

## Steps to Reproduce
1. Open the ParaBank login page.
2. Enter a non-existent username and a dummy password.
3. Click Log In.
4. Observe the response.
5. Repeat with an empty username and a dummy password.

## Expected Result
The application should handle the submitted credentials appropriately, displaying a suitable validation message or authentication response without an internal server error.

## Actual Result
The application displays an error page containing the message:

"An internal error has occurred and has been logged."

## Evidence
- TC001: `TC001_Login_Internal_Error.png`
- TC002: `TC002_Invalid_Username_Internal_Error.png`
- TC004: `TC004_Empty_Username_Internal_Error.png`

## Notes
The same error was observed across multiple login attempts. The underlying cause has not been determined. Further investigation is required to establish whether the issue is intermittent or consistently reproducible.