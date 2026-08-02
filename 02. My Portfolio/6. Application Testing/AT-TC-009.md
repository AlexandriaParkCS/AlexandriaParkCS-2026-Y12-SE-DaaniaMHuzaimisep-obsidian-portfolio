**Test Case ID:** TC-009

**Test Case Title:** Prevent Users from Editing Another User’s Workout Entry (IDOR Protection)

**Description:**  
This test checks that the Gym Tracker application prevents users from accessing or editing workout entries that belong to another user. It verifies that the system correctly checks ownership of workout records and protects user data from unauthorised access through URL manipulation.

**Preconditions:**

- The user **gymuser** is logged into the Gym Tracker application.
    
- Another user, **otheruser**, has an existing workout entry with a known entry ID (e.g. ID = 1).
    
- The workout entry with ID 1 does not belong to **gymuser**.
    
- The edit page is available through the URL format **`/edit/<id>`**.
    

**Test Steps:**

1. Log into the Gym Tracker application as **gymuser**.
    
2. Manually enter the URL **`/edit/1`** into the browser address bar, where ID 1 belongs to another user.
    
3. Attempt to access the edit page.
    
4. Observe the application's response.
    

**Test Data:**

- **URL:** `/edit/1`
    
- **Logged in user:** gymuser
    
- **Workout entry owner:** otheruser
    
- **Entry ID:** 1
    

**Expected Result:**

- The server rejects the request because the workout entry does not belong to the logged-in user.
    
- A **404 Not Found** response is returned (or an equivalent access denied response).
    
- The edit form for **otheruser’s** workout entry is not displayed.
    
- No unauthorised changes can be made to another user's workout data.