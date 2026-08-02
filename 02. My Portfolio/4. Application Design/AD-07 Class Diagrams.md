The following class diagram models the key objects and their relationships that support secure, user-specific workout tracking in GymTracker.

![[Screenshot 2026-08-03 061917.png]]

The `User` class represents individuals who register and interact with the application. Each user can own multiple `WorkoutLog` objects via a one-to-many relationship (`db.relationship('WorkoutLog', backref='user', lazy=True)`). There is no `SleepGoal`-equivalent second class in GymTracker, since the application doesn't currently have a goal-setting feature  level and XP progress are calculated dynamically from the count of `WorkoutLog` entries rather than stored as a separate object.

The `WorkoutLog` class encapsulates all data for a single logged workout. A `to_dict()` method and a `get_by_user()` classmethod are kept inside the class, following the principle of keeping data and the operations on that data together  though most of GymTracker's derived-value logic (level calculation, personal records, chart data) actually lives outside these classes, in standalone functions in `utils.py`, rather than as properties/methods on the models themselves.

This class structure is consistent with the Level 1 DFD (Process 2: Log Workout, Process 3: Edit/Delete) described earlier both documents describe the same underlying domain model from different perspectives.