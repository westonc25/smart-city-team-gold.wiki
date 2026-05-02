# Sign Up Screen

**Author(s):** Derrick Stewart

---

## Brief Description  
The Create Account screen allows you to sign up for a SmartCity account so you can start exploring your city and community. You will be taken to this screen when you choose to create a new account from the login page.

---

## Annotated Screenshot  
<img width="863" height="758" alt="Screenshot 2026-05-01 204931" src="https://github.com/user-attachments/assets/a56b275e-4523-4433-b8e7-4de374af4c6d" />

---

## Layout Reference  

1. **First Name Field**

     Enter your first name

2. **Last Name Field**

     Enter your last name

3. **Email Field**

     Enter your email address

4. **Password Field**

     Enter the password you want to use

5. **Create Account Button**

     Press this button to create and register your new account

6. **Back To Login Button**

     Press this button to return to the login screen

---

## Control Reference Table  

| Control | Type | Description | Related Task Page |
|--------|------|------------|-------------------|
| First name input | Text Field | Accepts your first name | [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication) |
| Last name input | Text Field | Accepts your last name | [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication) |
| Email Input | Text Field | Accepts your email for account creation | [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication) |
| Password Input | Secure Text Field | Accepts your password | [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication) |
| Create Account Button | Button | Submits your credentials to create account | [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication) |
| Back to Login Button | Button | Navigates you back to Login screen | [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication)|

---

## Navigation In/Out  

**How you get to this screen:**  
- Tap **“Create Account”** from the Login screen  

**Where you can go from here:**  
- Tap **“Create Account”** → Creates your account and takes you to login  
- Tap **“Back to Login”** → Returns you to the Login screen 

---

## States  

**Default State:**  
- The screen loads with empty fields ready for input  

**Typing State:**  
- You can enter your name, email and password  

**Loading State:**  
- After tapping “Create Account,” the app may take a moment to process your request  

**Error State:**  
- You may see a message if:  
  - Your email is not valid  
  - An account with that email already exists  

**Success State:**  
- Your account is created successfully  
- You are taken to login 
---

## Related Pages  

This screen is connected to the following pages:

**Other Screens:**  
- [Login Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Login-Screen) (where users can return if they already have an account)  

**Processes:**  
- [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication) (steps for registering a new account and logging into one)

