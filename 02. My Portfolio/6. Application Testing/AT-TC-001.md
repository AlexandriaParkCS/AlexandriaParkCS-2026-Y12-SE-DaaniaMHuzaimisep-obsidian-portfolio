**Description:**  
This test checks that a registered user can successfully log into the Gym Tracker application using the correct email and password. It also verifies that the user is taken to the dashboard after logging in and that the navigation bar updates to show the available features for a logged-in user.

**Preconditions:**

- The user account has already been created.
- The email address is **[daania@yahoo.com](mailto:daania@yahoo.com)**.
- The password is **testtest**.
- The Login page is available at **`/login`**.
- The application is running correctly.

**Test Steps:**
1. Open the Gym Tracker application.
2. Go to the Login page (`/login`).
3. Enter **[daania@yahoo.com](mailto:daania@yahoo.com)** into the Email field.
4. Enter **testtest** into the Password field.
5. Click the **"Sign In"** button.
6. Wait for the login process to finish.

**Test Data:**
- **Email:** [daania@yahoo.com](mailto:daania@yahoo.com)
- **Password:** testtest
    

**Expected Result:**
- The user is successfully logged into the application.
- The system redirects the user to the **`/dashboard`** page.
- The navigation bar displays the logged-in options, including:
    
    - Dashboard
        
    - Log Workout
        
    - Workout History
        
    - Fitness Goals
        
    - Sign Out
        
- No error messages are displayed, and the user can access all features of the Gym Tracker application normally.