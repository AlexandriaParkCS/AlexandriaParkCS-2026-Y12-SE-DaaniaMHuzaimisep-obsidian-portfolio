**Test Case Title:** Login Attempt with a Non-Existent Email Address

**Description:**  
This test checks that the Gym Tracker application does not allow a user to log in using an email address that is not registered. It also verifies that the system displays the same generic error message used for an incorrect password, ensuring that no information about existing accounts is revealed.

**Preconditions:**
- The Gym Tracker application is running correctly.
- The Login page is available at **`/login`**.
- The email address apcs@gmail.com is not registered in the system.
    

**Test Steps:**
1. Open the Gym Tracker application.
2. Navigate to the Login page (`/login`).
3. Enter apcs@gmail.com  into the Email field.
4. Enter **AnyPassword1** into the Password field.
5. Click the **"Sign In"** button.
6. Observe the application's response.
    

**Test Data:**
- **Email:** apcs@gmail.com 
- **Password:** AyPassword1

**Expected Result:**
- The user is not logged into the application.
- The user remains on the **`/login`** page.
- A generic error message, such as **"Invalid email or password."**, is displayed.
- The error message is the same as the one shown when an incorrect password is entered, so it does not reveal whether the email address exists in the system.