**Test Case ID:** TC-006

**Test Case Title:** Prevent Dashboard Access Without Logging In

**Description:**  
This test checks that the Gym Tracker application prevents users who are not logged in from accessing the dashboard. It verifies that unauthorised users are redirected to the login page instead of being able to view protected content.

**Preconditions:**
- There is no active user session.
- The user is logged out of the Gym Tracker application.
    

**Test Steps:**
1. Open the Gym Tracker application in a new private/incognito browser window, or log out if already signed in.
2. Confirm that no user is currently logged in.
3. Enter **`/dashboard`** directly into the browser's address bar.
4. Press **Enter** to load the page.
5. Observe the application's response.

**Test Data:**
- **None**


**Expected Result:**
- The user is redirected to the **`/login`** page.
- The dashboard is not displayed.
- The user cannot access any protected features of the Gym Tracker application until they have successfully logged in.