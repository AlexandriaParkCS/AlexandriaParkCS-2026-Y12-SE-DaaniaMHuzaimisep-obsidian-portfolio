**Test Case ID:** TC-008

**Test Case Title:** Prevent Saving a Workout Entry with Invalid Rep Values

**Description:**  
This test checks that the Gym Tracker application prevents a user from saving a workout entry when invalid exercise data is entered. It verifies that the system validates the input fields and displays an error message instead of saving incorrect information to the database.

**Preconditions:**

- The user is logged into the Gym Tracker application.
    
- The **Log Workout** page is available at **`/log`**.
    

**Test Steps:**

1. Open the Gym Tracker application.
    
2. Navigate to the **Log Workout** page (`/log`).
    
3. Enter **Bench Press** into the Exercise Name field.
    
4. Enter **60** into the Weight field.
    
5. Enter **-5** into the Reps field.
    
6. Click the **"Save Workout"** button.
    
7. Observe the application's response.
    

**Test Data:**

- **Exercise Name:** Bench Press
    
- **Weight:** 60 kg
    
- **Reps:** -5
    

**Expected Result:**

- The workout entry is not saved to the database.
    
- The form is displayed again with a validation error on the Reps field, such as **"Reps must be greater than 0."**
    
- The user is required to enter valid workout information before the entry can be saved.