**Reviewer Name:** Grace Cho-Triganza
**Date:** 2 July 2026
**Module/Feature:** Workout Manager  `log_workout()` function (app.py)  
**Code Summary:**  
This function handles both displaying the "log a workout" form (GET) and validating and saving a new workout entry to the database (POST), including exercise name, sets, reps, weight, date, and notes.

**Strengths:**
- Clear variable naming (`exercise_name`, `sets`, `reps`, `weight_kg`) makes the function easy to follow.
- Thorough server-side validation checks for empty fields, non-numeric input, and invalid values (e.g. zero sets/reps, negative weight) before any data reaches the database.
- Uses SQLAlchemy's ORM (`db.session.add`, `db.session.commit`) rather than raw SQL, which automatically parameterises queries and protects against SQL injection.
- Docstrings clearly explain what each branch of the function does (GET vs POST), improving readability for future maintenance.
- The GET branch correctly re-populates the form with today's date and the exercise list, improving user experience.

**Issues Found:**
- The `SECRET_KEY` is hardcoded with a weak default value (`'gymtracker-123'`) in `app.py`, which is a security risk if the environment variable isn't set during deployment.
- There is no CSRF protection on form submissions (no Flask-WTF or CSRF token), leaving forms potentially vulnerable to cross-site request forgery. 
- `db.session.commit()` is called without a `try/except` block, so if the database write fails, the app will raise an unhandled exception rather than showing the user a friendly error. 
- The validation logic in `log_workout()` is duplicated almost line-for-line in `edit_workout()`. This duplication has already caused a real bug: in `edit_workout()`, if a required field is missing, the error is set but the code never actually reaches the `if error:` check, so the user sees the form silently reload with no explanation. 
- No unit tests are included in the project for `log_workout()` or its validation logic, reducing confidence that edge cases (e.g. very large weight values, non-numeric dates) are handled correctly.

**Recommendations:**
- Move the `SECRET_KEY` to an environment variable only, with no hardcoded fallback, or generate one securely at setup.
- Add CSRF protection using Flask-WTF.
- Wrap `db.session.commit()` in a `try/except` block, with `db.session.rollback()` on failure and a user-facing error message.
- Refactor the shared validation logic in `log_workout()` and `edit_workout()` into a single reusable helper function (e.g. `validate_workout_input()`), which would also fix the bug found in `edit_workout()`.
- Add unit tests covering boundary cases such as zero weight, very large rep counts, and invalid date formats.

**Overall Rating:**  
9/10 solid core logic and sensible use of Flask/SQLAlchemy, but needs refinement around error handling, security configuration, and reducing code duplication.