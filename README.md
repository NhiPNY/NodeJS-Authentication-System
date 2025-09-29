# 22721791-NodeJS-Authentication-System

## How to Test on Web (localhost:3000)

### 1. Run the Server
- Start the server by running: node app.js
- Ensure MongoDB is running locally (e.g., mongodb://localhost:27017).

### 2. Register
- **Steps:**
  - Open a browser and navigate to `http://localhost:3000/user/signup`.
  - Fill in the form with a new username, email, and password.
  - Complete the reCAPTCHA v3 challenge.
  - Click the "Sign Up" button.
- **Result:** User is redirected to the login page with a success message (e.g., "User registered successfully").
- **Screenshot:** ![Register](public/results/signup_successfully.png)
- **MongoDB Check:** View new user with username "yennhi" in MongoDB Compass (e.g., users collection).
- **Screenshot:** ![Register_MongoDB](public/results/signup_in_db.png)

### 3. Login
- **Steps:**
  - Navigate to `http://localhost:3000/user/signin`.
  - Enter the username and password.
  - Click the "Sign In" button.
- **Screenshot:** ![Login](public/results/login.png)
- **Screenshot:** ![Home](public/results/login_success.png)

### 4. Sign In When Forgot Password
- **Steps:**
  - Navigate to `http://localhost:3000/user/forgot-password`.
  - Enter the registered email 
  - Check the email inbox for a new pass .
  - enter a new password and submit.
  - Sign in with new credentials at `http://localhost:3000/user/signin`.
- **Result:** User logs in successfully with the new password (e.g., "Login successful").
- **Screenshot:** ![Forgot Password](public/results/forget_pass.png)

### 5. Logout
- **Steps:**
  - After signing in, navigate to the profile page at `http://localhost:3000/user/signout`.
  - Click the "Logout" button.
- **Result:** User is redirected to the login page, and the session is cleared (e.g., "Logged out successfully").
- **Screenshot:** ![Logout](public/results/logout.png)
