
## End-to-End Test Case: `Makers Bank User Account`

**Preconditions**
- System has no account for `user@example.com`.
- Lock threshold = **5** consecutive failed logins.
- Deleted is a terminal state.

**Test data**
- Email: `user@example.com`
- Valid password: `Correct#123`
- Wrong password: `Wrong#123`

| # | Starting State | Event | Input | Expected Output / System Message | Expected Next State |
|---|----------------|-------|-------|----------------------------------|---------------------|
| 1 | No account | **Sign up** | email + `Correct#123` | Account created; verification email sent | Registered, unverified |
| 2 | Registered, unverified | **Login (before verify)** | email + `Correct#123` | “Please verify your email” | Registered, unverified |
| 3 | Registered, unverified | **Verify email** | valid token | Account verified | Verified, logged out |
| 4 | Verified, logged out | **Login success** | email + `Correct#123` | Session created | Verified, logged in |
| 5 | Verified, logged in | **Logout** | — | Session ended | Verified, logged out |
| 6 | Verified, logged out | **Login failure (x1)** | email + `Wrong#123` | “Incorrect password” (fail count=1) | Verified, logged out |
| 7 | Verified, logged out | **Login failure (x2)** | email + `Wrong#123` | “Incorrect password” (fail count=2) | Verified, logged out |
| 8 | Verified, logged out | **Login failure (x3)** | email + `Wrong#123` | “Incorrect password” (fail count=3) | Verified, logged out |
| 9 | Verified, logged out | **Login failure (x4)** | email + `Wrong#123` | “Incorrect password” (fail count=4) | Verified, logged out |
| 10 | Verified, logged out | **Login failure (x5 → lock)** | email + `Wrong#123` | “Account locked” | Locked |
| 11 | Locked | **Login attempt (while locked)** | email + `Correct#123` | “Please reset password” (no login) | Locked |
| 12 | Locked | **Complete password reset** | new pwd `Correct#456` (valid token) | Password updated | Verified, logged out |
| 13 | Verified, logged out | **Login success** | email + `Correct#456` | Session created | Verified, logged in |
| 14 | Verified, logged in | **Session timeout** | — | Session expired | Verified, logged out |
| 15 | Verified, logged out | **Login success** | email + `Correct#456` | Session created | Verified, logged in |
| 16 | Verified, logged in | **Delete account** | confirm delete | Account deleted; session ended | Deleted |
| 17 | Deleted | **Login attempt** | email + pwd | Error: “Account deleted" | Deleted |

