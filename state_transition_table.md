
# State Transition Table: `Makers Bank User Account`

## Objective

To model the behaviour of a **user account** at Makers Bank, focusing on the system’s knowledge of the account rather than the overall user interface.  
To define states, events, and transitions to represent how an account moves through its lifecycle from creation to deletion, depending on the data already stored in the system database for that account.

*For my example, the account is a new one, and the process starts from scratch*

- `Login` is email + password
- Email verification is required to activate an account.
- 5 consecutive failed logins = account locked until password reset.
- Logged in state (Session) times out after inactivity.
- `Deleted` is a terminal state and can only be actioned from logged in state.


## **STATES**

1. **No account (unknown email)**
2. **Registered, unverified**
3. **Verified, logged out**
4. **Verified, logged in**
5. **Locked**
6. **Deleted**


## **EVENTS**

- **Sign up** (email + password)
- **Verify email**
- **Login success / Login failure**
- **Logout**
- **Delete account**
- **Session timeout**


## **STATE TRANSITION TABLE**

| Initial State | Event | Next State |
|----------------|--------|-------------|
| No account (unknown email) | Sign up (email + password) | Registered, unverified |
| Registered, unverified | Verify email | Verified, logged out |
| Registered, unverified | Login (before verify) | Registered, unverified |
| Verified, logged out | Login success | Verified, logged in |
| Verified, logged out | Login failure #<5 | Verified, logged out |
| Verified, logged out | Login failure #5 | Locked |
| Verified, logged in | Logout | Verified, logged out |
| Verified, logged in | Session timeout | Verified, logged out |
| Verified, logged in | Delete account | Deleted |
| Locked | Password reset | Verified, logged out |
| Locked | Login attempt | Locked |
| Deleted | Login attempt | Deleted |
