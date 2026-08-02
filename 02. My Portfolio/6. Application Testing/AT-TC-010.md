**Test Case Title:** Delete a Workout Entry Owned by the Logged-In User

**Description:**  
This test checks that a logged-in user can successfully delete their own workout entry from the Gym Tracker application. It verifies that the delete function works correctly, requires user confirmation, and removes the selected workout record from the user's history.

**Preconditions:**

- The user is logged into the Gym Tracker application.
    
- The user has at least one workout entry saved in their workout history.
    
- The workout history page is available at **`/history`**.
    

**Test Steps:**

1. Open the Gym Tracker application.
    
2. Navigate to the **Workout History** page (`/history`).
    
3. Record the number of workout entries currently displayed.
    
4. Locate the most recent workout entry.
    
5. Click the **"Delete"** button for that workout entry.
    
6. Confirm the deletion by selecting **"OK"** on the browser confirmation prompt.
    
7. Observe the updated workout history page.
    

**Test Data:**

- **None**
    

**Expected Result:**

- The selected workout entry is successfully deleted.
    
- The deleted workout entry no longer appears on the **`/history`** page.
    
- The total number of workout entries decreases by one.
    
- A success message is displayed to confirm that the workout entry was removed.
    
- Other workout entries belonging to the user remain unchanged.