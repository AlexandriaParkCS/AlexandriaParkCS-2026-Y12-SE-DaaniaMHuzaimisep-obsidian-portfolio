The application interacts with a number of external entities (actors) as shown on the following Context Diagram.


![[Screenshot 2026-08-03 070624.png]]
The actors include:
- **User:** The user is the main person interacting with the GymTracker application. They can create an account, log in, log their workouts, edit or delete previous entries, and view their progress through features such as the dashboard, workout history, and personal records.
- **Database:** GymTracker uses a SQLite database called `gymtracker.db` to store important information, including user accounts and workout logs. The application manages all database interactions using SQLAlchemy ORM.

**Level 1 Data flow diagram**


![[Screenshot 2026-08-03 065607.png]]
Users are required to create an account and log in before accessing any workout-tracking features. During registration, users must enter a username, email address, and password. The password is securely hashed using Werkzeug before being stored in the database. When logging in, the entered credentials are checked against the stored hashed password to verify the user's identity.

Once authenticated, users are taken to the Dashboard, where they can view their current level and XP progress, total workouts, last session date, number of unique exercises logged, and their full workout history. Users can log a new workout by selecting an exercise from a preset list and entering sets, reps, weight, date, and optional notes, all of which is validated on the server before being saved.

Users can also manage their existing workout data through the Edit and Delete functions, which check that the workout belongs to the logged-in user before making any changes, to prevent one user from accessing another user's data. The Progress page reads from the workout data to calculate personal records (the user's best weight lifted per exercise) and to power a line chart showing weight lifted over time, which updates dynamically when the user selects a different exercise.