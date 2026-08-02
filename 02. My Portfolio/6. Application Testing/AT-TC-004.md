**Test Case ID:** TC-004

**Test Case Title:** Register a New User with Valid Details

**Description:**  
This test checks that a new user can successfully create an account in the Gym Tracker application using valid and unique registration details. It also verifies that the account is created successfully and that the user is redirected to the login page.

**Preconditions:**
- The username **fituser2026** does not already exist in the database.
- The Register page is available at **`/register`**.
- The Gym Tracker application is running correctly.

**Test Steps:**
1. Open the Gym Tracker application.
2. Navigate to the Register page (`/register`).
3. Enter **fituser2026** into the Username field.
4. Enter **GymPass2026!** into the Password field.
5. Enter **GymPass2026!** into the Confirm Password field.
6. Click the **"Register"** button.
7. Wait for the registration process to complete.


**Test Data:**
- **Username:** fituser2026
- **Password:** GymPass2026!
- **Confirm password:** GymPass2026!


**Expected Result:**
- The new account is created successfully.
- The user is redirected to the **`/login`** page.
- A confirmation message is displayed, informing the user that their account has been created successfully.
- The username **fituser2026** is now stored in the database.
- The password is securely stored as a hashed value rather than as plain text.