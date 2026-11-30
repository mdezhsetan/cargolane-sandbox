# 01 Accounts and sign-in

## Sign in

- **AUTH-001** Users sign in with email and password. The email is not case-sensitive and surrounding spaces are
  ignored.
- **AUTH-002** A wrong password or unknown email shows "Email or password is incorrect" (API: 401
  `INVALID_CREDENTIALS`). The message never reveals whether the email exists.
- **AUTH-003** After **5** consecutive failed attempts the account is locked for **15 minutes** (API: 423
  `ACCOUNT_LOCKED`). The 5th failed attempt already returns 423. While locked, even the correct password is
  rejected with 423 and the message tells the user when they can try again.
- **AUTH-004** When an account gets locked, the user receives the email "Your CargoLane account was locked".
- **AUTH-005** A successful sign-in resets the failed-attempt counter to zero. Failed attempts are only counted
  consecutively.
- **AUTH-006** A deactivated account cannot sign in (API: 403 `ACCOUNT_DEACTIVATED`).
- **AUTH-007** A customer who has not verified their email cannot sign in (API: 403 `EMAIL_NOT_VERIFIED`); the sign-in
  page offers to send a new verification email.
- **AUTH-008** After sign-in, drivers land on "Today's route"; everybody else lands on the home page. When the user
  was sent to the sign-in page from a deep link, they return to that page.
- **AUTH-009** The access token is valid for 15 minutes. The web app refreshes it automatically with the refresh
  token, so users stay signed in for up to 7 days of activity.
- **AUTH-010** Each refresh token can be used once. Using an already-used refresh token again is treated as theft:
  all of that user's sessions are signed out (API: 401 `INVALID_REFRESH_TOKEN`).
- **AUTH-011** "Sign out" ends the session (the refresh token is revoked).
- **AUTH-012** When an administrator deactivates a user, that user's sessions stop working immediately (API: 401
  `ACCOUNT_DEACTIVATED` on the next request).

## Password policy

- **AUTH-020** A password must be 10 to 64 characters long and contain at least one uppercase letter, one lowercase
  letter and one digit.
- **AUTH-021** A password must not contain the part of the user's email before the `@` (when that part has 4 or more
  characters), ignoring case.
- **AUTH-022** All password problems are reported together.

## Open a business account (self-registration)

- **AUTH-030** Anyone can open a business account from the sign-in page. Required: company name (2–120 characters),
  first and last name (max 50 each), work email, password, phone, US billing address (line 1, city, state, ZIP) and
  acceptance of the terms of service. Address line 2 is optional.
- **AUTH-031** The email must not be registered already ("is already registered").
- **AUTH-032** Phone numbers and addresses follow the rules in document 02.
- **AUTH-033** Registration creates a customer account (payment terms "Due on receipt", credit limit USD 1,000) and its
  first customer user, and sends a verification email. The link is valid for **24 hours** and works once.
- **AUTH-034** Requesting a new verification email invalidates earlier links. The request always returns the same
  message, whether or not the account exists.

## Forgot password

- **AUTH-040** "Forgot password?" always shows the same confirmation message, whether or not the email exists
  (API: 202).
- **AUTH-041** For an existing, active account, an email with a reset link is sent. The link is valid for **30
  minutes** and can be used **once**. Requesting a new link invalidates earlier links.
- **AUTH-042** The new password must follow the password policy and must be different from the current password.
- **AUTH-043** A successful reset unlocks the account, marks the email as verified and signs out all existing
  sessions.

## User management (administrators)

- **USR-001** Administrators can search users by name or email and filter by role.
- **USR-002** Administrators invite users with email, first name, last name, optional phone and role. Customer users
  must be linked to a customer account; staff users must not be.
- **USR-003** An invited user receives an email with a "Set my password" link valid for **48 hours**.
- **USR-004** Administrators can change a user's name, phone and role. Administrators cannot change their own role.
- **USR-005** Changing a user's role signs that user out of other devices: they must sign in again to get the new
  role. (Already issued access tokens keep the old role until they expire, at most 15 minutes.)
- **USR-006** Administrators can deactivate and re-activate users. Nobody can deactivate their own account, and the
  last active administrator cannot be deactivated.
- **USR-007** Administrators can unlock a locked account.
- **USR-008** The user list shows each user's status: Active, Locked, Email not verified or Deactivated.

## My profile

- **PRF-001** Every user can change their first name, last name and phone, their unit system (Imperial or Metric) and
  whether they receive emails when their shipments change status.
- **PRF-002** Every user can change their password by entering the current password and a new one that follows the
  password policy and differs from the current one.

## Audit log (administrators)

- **AUD-001** Security and business events are recorded with time, user, action, record and the user's IP address,
  for example `LOGIN`, `LOGIN_FAILED`, `ACCOUNT_LOCKED`, `PASSWORD_RESET_REQUESTED`, `PASSWORD_RESET`,
  `CUSTOMER_REGISTERED`, `USER_CREATED`, `USER_ROLE_CHANGED`, `USER_DEACTIVATED`, `SHIPMENT_BOOKED`,
  `SHIPMENT_CANCELLED`, `SETTING_CHANGED`.
- **AUD-002** The audit log can be filtered by action, user email and date range and is sorted newest first.
