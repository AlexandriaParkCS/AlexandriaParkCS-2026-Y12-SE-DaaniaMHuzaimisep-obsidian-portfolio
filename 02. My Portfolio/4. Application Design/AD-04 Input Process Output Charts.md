**Register/Login**
The Register/Login process is a critical component of GymTracker, enabling secure access and personalised workout data management. This process allows new users to create accounts and existing users to authenticate to access their data.

**Summary of user Registration**
Input
- Username
- Email
- Password
- Confirm Password

Process
1. Check the request method is `POST` and retrieve form fields using `request.form.get()`, stripping whitespace from username and email.
2. Validate manually in `app.py`: check all fields are present, username is at least 3 characters, password is at least 8 characters, and password matches confirm_password.
3. Query the database: check if a `User` record with the same email already exists.
4. If the email exists: reject with flash message "An account with that email already exists."
5. Query the database again: check if a `User` record with the same username already exists.
6. If the username exists: reject with flash message "That username is already taken."
7. If all checks pass: create a new `User` object, call `new_user.set_password(password)`, which runs Werkzeug's `generate_password_hash()` and stores the hash.
8. Commit the new user to the database.
9. Redirect to the login page with a success flash message.

Output
- Success: redirect to `/login` with "Account created! Please log in." message
- Failure: re-render the register form with a specific validation error message

**Summary of user Login**
Input
- Email (plain text)
- Password (plain text)

Process
1. Check the request method is `POST` and retrieve email (stripped, lowercased) and password from the form.
2. Query the database: retrieve the `User` record where `email` matches.
3. If no user is found, or `user.check_password(password)` returns `False`: show the error "Invalid email or password."
4. If the password matches: call `session.clear()`, then set `session['user_id']` and `session['username']`.
5. Redirect to the dashboard with a "Welcome back" flash message.

Output
- Success: redirect to `/dashboard` with session established
- Failure: re-render the login form with "Invalid email or password."

**Summary of Workout Logging**
The Log Workout process handles the creation of a new workout record for the authenticated user.

Input
- Exercise (dropdown, selected from a preset list)
- Sets (whole number)
- Reps (whole number)
- Weight (kg, decimal number)
- Date
- Notes (free text, optional, max 300 characters)

Process
1. Verify the user is authenticated via the `@login_required` decorator.
2. Retrieve and strip all form fields.
3. Validate manually: check all required fields are present; convert sets/reps to `int` and weight to `float`, catching `ValueError` if any aren't valid numbers; check sets and reps are greater than zero; check weight is not negative.
4. If valid: create a new `WorkoutLog` object with `user_id=session['user_id']` and the submitted values.
5. Commit to the database.
6. Redirect to the dashboard.

Output
- Success: redirect to `/dashboard` with a "Workout logged" flash message showing the exercise, sets, reps, and weight
- Failure (invalid form): re-render the log form with a validation error message, keeping today's date and the exercise list
- Failure (unauthenticated): redirect to `/login`