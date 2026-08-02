.***User***

| Attribute     | Data Type | Description                                                                                                                     | Example                                              |
| ------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Username      | String    | A unique identifier chosen by the user at registration, used to identify them within the app (e.g. "Welcome back, {username}"). | john_lifts                                           |
| Email         | String    | A unique email address used to log in. Checked for uniqueness against other accounts during registration.                       | daania@yahoo                                         |
| Password_hash | String    | A hash of the user's password, generated with Werkzeug's `generate_password_hash()`. Never stores the plaintext password.       | $2b$12$1R6AjTNK2E6T1KCZp1.Cx..](scrypt:32768:8:1$... |

**WorkoutLog**

| Attribute     | Data Type | Description                                                                                                        | Exaemple                            |
| ------------- | --------- | ------------------------------------------------------------------------------------------------------------------ | ----------------------------------- |
| Exercise_name | String    | The name of the exercise performed, selected from a fixed list (e.g. Bench Press, Squat, Deadlift).                | Bench Press                         |
| Sets          | Integer   | The number of sets completed for this exercise. Must be greater than zero (validated on input).                    | 3                                   |
| Reps          | Interger  | The number of repetitions completed per set. Must be greater than zero (validated on input).                       | 10                                  |
| Weight_kg     | Float     | The weight lifted, in kilograms. Must not be negative (validated on input); 0 is allowed for bodyweight exercises. | 60.5                                |
| Date          | String    | The date the workout was performed, stored as a string in `YYYY-MM-DD` format rather than a true `DateTime` type.  | 2026-05-19                          |
| Notes         | String    | Optional free-text notes about the workout, up to 300 characters. No HTML-stripping is applied before storage.     | Felt strong today, used wider grip. |

***Calculated/ derived values (not stored)***
The following values are derived at runtime from stored data and are not stored in the database to avoid data redundancy:

| Value                                         | Derived from                                       | Method                                                              |     |     |
| --------------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------- | --- | --- |
| level, title                                  | total number of workouts logged                    | `calculate_level()` in `utils.py`                                   |     |     |
| xp_current, xp_needed, xp_percent, next_title | total number of workouts logged                    | `calculate_level()` in `utils.py`                                   |     |     |
| Personal records (best weight per exercise)   | list of `WorkoutLog` entries                       | `get_personal_records()` in `utils.py`                              |     |     |
| chart_dates, chart_weights                    | list of `WorkoutLog` entries filtered by exercises | `get_chart_data()` in `utils.py`                                    |     |     |
| Total workouts, Total sets, Exercises logged  | `workouts` list on dashboard                       | Jinja filters (`length`, `sum`, `map`/`unique`) in `dashboard.html` |     |     |
