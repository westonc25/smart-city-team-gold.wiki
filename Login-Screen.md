# Login Screen

**Author(s):** Derrick Stewart

---

## Brief Description  
The Login screen allows you to access your SmartCity account by entering your email and password. You will see this screen when opening the app or after returning from the Create Account page.

---

## Annotated Screenshot  

<img width="1772" height="1481" alt="Screenshot 2026-05-02 150335" src="https://github.com/user-attachments/assets/5d6e8362-4b0d-4643-91df-297afa563500" />

---

## Layout Reference  

1. **Email Field**  
   Enter your email 

2. **Password Field**  
   Enter your password

3. **Login Button**  
   Tap to sign in to your account

4. **Create Account Button**  
   Tap to create a new account if you don’t have one

---

## Control Reference Table  

| Control | Type | Description | Related Task Page |
|--------|------|------------|-------------------|
| Email Input | Text Field | Enter your email to log in | [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication) |
| Password Input | Secure Text Field | Enter your password |[User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication) |
| Login Button | Button | Signs you into your account | [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication) |
| Create Account Button | Button | Takes you to account creation | [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication) |

---

## Navigation In/Out  

**How you get to this screen:**  
- Opening the app  
- Tapping “Back to Login” from the Create Account screen  

**Where you can go from here:**  
- Tap **“Login”** → Signs you into your account and takes you into the app  
- Tap **“Create Account”** → Takes you to the Create Account screen  

---

**Default State:**  
- The screen loads with empty fields ready for input  

**Typing State:**  
- You can enter your email and password  

**Loading State:**  
- After tapping “Login,” the app may take a moment to process your request  

**Error State:**  
- You may see a message if:  
  - Your email or password is incorrect  
  - The account does not exist  
  - There is a connection issue  

**Success State:**  
- You are successfully logged in  
- You are taken into the app  

---

## Related Pages  

This screen is connected to the following pages:

**Other Screens:**  
- [Sign Up Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Sign-Up-Screen) (where users can go to create an account)  
- [Map Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Map-Screen) (app homepage)   

**Processes:**  
- [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication) (steps for registering a new account and logging into one)