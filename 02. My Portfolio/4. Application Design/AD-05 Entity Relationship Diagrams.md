The application stores its data in a SQLite database (`gymtracker.db`) with the following structure.

![[Screenshot 2026-08-03 061817.png]]

The model enables secure user authentication and individual workout tracking.

The `User` entity represents people who register and use the application. Each user is uniquely identified by both a username and an email address. Passwords are not stored in plain text; instead, a Werkzeug password hash is saved for security. A single user can have multiple `WorkoutLog` entries.

The `WorkoutLog` entity records a single logged workout for a user: the exercise name, sets, reps, weight (kg), date, and optional notes. There is no calculated/derived value stored separately from the raw data unlike SleepTracker's `duration`, GymTracker doesn't currently compute anything at the individual-entry level (level, personal records, and chart data are all calculated from _collections_ of entries, not from a single `WorkoutLog` row).

The foreign key relationship between `User` and `WorkoutLog` links each workout to its owner, but there is currently **no `cascade='all, delete-orphan'`** set on the SQLAlchemy relationship, and no "delete account" route exists in `app.py`. This means GymTracker does not yet support the user's right to erasure the way SleepTracker does  if a user account were deleted directly from the database, their workout entries would be left behind as orphaned records rather than being automatically removed.