**Description:**  
This test checks that the Gym Tracker application does not allow a user to log in when an incorrect password is entered. It also verifies that a generic error message is displayed without revealing any account information.

**Preconditions:**

- A user account has already been created.
- The registered email address is **[daania@yahoo.com](mailto:daania@yahoo.com)**.
- The Login page is available and working correctly.

**Test Steps:**
1. Open the Gym Tracker application.
2. Navigate to the Login page (`/login`).
3. Enter **[daania@yahoo.com](mailto:daania@yahoo.com)** into the Email field.
4. Enter **wrongpassword99** into the Password field.
5. Click the **"Sign In"** button.
6. Observe the application's response.


**Test Data:**

- **Email:** [daania@yahoo.com](mailto:daania@yahoo.com)
- **Password:** wrongpassword99


**Expected Result:**

- The user is not logged into the application.
- The user remains on the **`/login`** page.
- A generic error message, such as **"Invalid email or password."**, is displayed.
- No personal account information is shown, helping to protect the user's privacy and security.