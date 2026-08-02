**Test Case ID:** TC-007

**Test Case Title:** Add a Valid Workout Entry

**Description:**  
This test checks that a logged-in user can successfully add a new workout entry to the Gym Tracker application. It verifies that the workout is saved correctly and appears in the workout history.

**Preconditions:**

- The user is logged into the Gym Tracker application.
    
- The **Log Workout** page is available at **`/log`**.
    

**Test Steps:**

1. Open the Gym Tracker application.
2. Navigate to the **Log Workout** page (`/log`).
3. Enter **Chest and Triceps** into the Workout Name field.
4. Select **Strength Training** as the Workout Type.
5. Enter **500** into the Calories Burned field.
6. Add the note **"Completed full workout with good intensity."**
7. Click the **"Save Workout"** button.
8. Observe the application's response.
    

**Test Data:**

- **Workout Name:** Chest and Triceps
- **Workout Type:** Strength Training
- **Calories Burned:** 500
    
- **Notes:** Completed full workout with good intensity.
    

**Expected Result:**
- The workout is saved successfully.
- The user is redirected to the **`/history`** page.
- The new workout entry appears in the workout history with the correct workout name, type, duration, calories burned, and notes.
- No validation or error messages are displayed.