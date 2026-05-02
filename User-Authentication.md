# User Authentication

**Author(s):** Derrick Stewart, Nick Kooshki, Carlos Moll 

This page walks through the tasks a user performs to authenticate with the Smart City app — signing up for a new account, logging in, and signing out. For the screens referenced in these steps, see the [Login Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Login-Screen) and [Sign Up Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Sign-Up-Screen) interface pages.

---

## Overview

Smart City uses a token-based session model. When a user logs in or creates an account, the backend issues a JSON Web Token (JWT) that the mobile client stores and attaches to every authenticated request. Until a user is authenticated, the Map, Forum, and Profile tabs are gated behind the login flow.

---

## Task 1 — Create a New Account

**Interface:** [Sign Up Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Sign-Up-Screen)

1. Launch the Smart City app. The [Login Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Login-Screen) appears first.
2. Tap **Create account** at the bottom of the login card. The app navigates to the [Sign Up Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Sign-Up-Screen).
3. In the **Email** field, enter a valid email address.
4. In the **Password** field, enter a password that meets the minimum strength requirements.
5. Tap **Create Account**.
    - On success, the backend creates the user record, issues a session token, and the app navigates to the Map tab.
    - On failure (for example, email already in use or network error), an inline error message is shown beneath the form.
6. To return to the login flow without creating an account, tap **Back to Login**.

<img width="409" height="864" alt="2" src="https://github.com/user-attachments/assets/46becb38-c0c9-468e-9673-e4b5977564ff" />
<img width="409" height="864" alt="5" src="https://github.com/user-attachments/assets/0a525e10-c4e5-49b4-ba2b-1d2ea8f3b293" />



---

## Task 2 — Log In to an Existing Account

**Interface:** [Login Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Login-Screen)

1. Launch the Smart City app to reach the [Login Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Login-Screen).
2. Enter your email in the **Email** field.
3. Enter your password in the **Password** field.
4. Tap **Login**.
    - On success, the app stores your session token and navigates to the Map tab.
    - On failure, an inline error message explains the problem (invalid credentials, inactive account, or network error).
5. If you do not have an account yet, tap **Create account** to go to the [Sign Up Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Sign-Up-Screen) instead.

<img width="409" height="864" alt="1" src="https://github.com/user-attachments/assets/a3765aac-622b-4720-bd1a-b87c416d91c1" />

---

## Task 3 — Stay Logged In Across Sessions

Once a user is authenticated, the session token is persisted on the device. When the app is reopened:

1. The app checks for a stored session token on launch.
2. If a valid, unexpired token is found, the user is taken directly to the Map tab without being prompted to log in again.
3. If the token is missing or expired, the user is routed back to the [Login Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Login-Screen).

---

## Task 4 — Log Out

**Interface:** [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page)

1. From any authenticated screen, tap the **Profile** tab in the bottom navigation bar.
2. Scroll to the bottom of the [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page).
3. Tap **Log Out**.
4. The app clears the stored session token and returns to the [Login Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Login-Screen).

<img width="409" height="864" alt="3" src="https://github.com/user-attachments/assets/ab9382f5-e919-4bdb-b4f3-8b1b143e7ea5" />
<img width="409" height="864" alt="4" src="https://github.com/user-attachments/assets/48456fac-dd01-43bb-81d5-dfeed50f5e89" />

---

## Common Errors

| Symptom | Likely Cause | What To Do |
| --- | --- | --- |
| "Invalid credentials" on login | Wrong email or password | Re-enter credentials; use **Create account** if you do not have one |
| "Email already in use" on sign up | An account already exists for that email | Return to the [Login Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Login-Screen) and log in instead |
| App returns to login unexpectedly | Session token expired | Log in again to obtain a fresh token |
| Network error banner | Device is offline or backend unreachable | Check network and retry |

---

## Related Pages

- [Login Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Login-Screen) — interface reference for the login form
- [Sign Up Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Sign-Up-Screen) — interface reference for the registration form
- [Managing Profile](https://github.com/westonc25/smart-city-team-gold/wiki/Managing-Profile) — change your password or update account information after logging in