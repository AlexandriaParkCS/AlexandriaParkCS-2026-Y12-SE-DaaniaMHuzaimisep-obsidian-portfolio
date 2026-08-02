**Test Case ID:** TC-005

**Test Case Title:** Registration with Non-Matching Passwords

**Description:**  
This test checks that the Gym Tracker application prevents a user from creating an account when the password and confirm password fields do not match. It also verifies that an appropriate validation message is displayed and that no account is created.

**Preconditions:**
- The Gym Tracker application is running correctly.
- The Register page is available at **`/register`**.

**Test Steps:**
1. Open the Gym Tracker application.
2. Navigate to the Register page (`/register`).
3. Enter **gymmember25** into the Username field.
4. Enter **WorkoutPass25!** into the Password field.
5. Enter **Workout2025!** into the Confirm Password field.
6. Click the **"Register"** button.
7. Observe the application's response.

**Test Data:**
- **Username:** gymmember25
- **Password:** WorkoutPass25!
- **Confirm Password:** Workout2025!

**Expected Result:**
- The registration is unsuccessful.
- The Register page remains open.
- A validation message is displayed, such as **"Passwords must match."**
- The user is prompted to correct the password fields before registering.
- No new account is created in the database.