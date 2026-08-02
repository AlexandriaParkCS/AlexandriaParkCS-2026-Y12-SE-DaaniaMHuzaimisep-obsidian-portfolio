**Dashboard generation**

At the top of the hierarchy is the Generate Dashboard module, which coordinates its submodules to retrieve, process, and present the user's workout data. It delegates to two key retrieval modules: Get User Data (retrieves the current user from the database using `session['user_id']`) and Get Workout Data (retrieves the user's full workout history via `WorkoutLog.get_by_user()`). The workout count is then passed to Calculate Level, which works out the user's current level, title, and XP progress. Once data is retrieved and processed, the results are passed to the Jinja2 template renderer to produce the final dashboard HTML response.

**Algorithm***
BEGIN GenerateDashboard
    user = GetUserData(session['user_id'])
    workouts = GetWorkoutData(user.id)
    level_info = CalculateLevel(LENGTH(workouts))

    IF workouts is empty
        DISPLAY "No workouts logged yet. Log your first one!"
    ELSE
        DISPLAY workouts (workout history table)
        DISPLAY total_workouts = LENGTH(workouts)
        DISPLAY last_session = workouts[0].date
        DISPLAY exercises_logged = COUNT_UNIQUE(workouts.exercise_name)
        DISPLAY total_sets = SUM(workouts.sets)
    ENDIF

    DISPLAY level_info.level, level_info.title, level_info.xp_percent
END


BEGIN GetWorkoutData(user_id)
    query = SELECT WorkoutLog WHERE user_id = user_id ORDER BY date DESC
    workouts = ExecuteQuery(query)
    RETURN workouts
END


BEGIN CalculateLevel(total_workouts)
    LEVELS = [(0,1,"Rookie"), (5,2,"Beginner"), (15,3,"Motivated"), ... (260,10,"Legend")]

    FOR each (threshold, level, title) IN LEVELS
        IF total_workouts >= threshold
            current_level = level, title
        ENDIF
    ENDFOR

    xp_current = total_workouts - current_level_threshold
    xp_needed = next_level_threshold - current_level_threshold
    xp_percent = ROUND((xp_current / xp_needed) * 100)

    RETURN level, title, xp_current, xp_needed, xp_percent, next_title
END


**Log Workout flowchart**

![[Screenshot 2026-08-03 064100.png]]
The Log Workout flowchart shows the process executed when a user submits the `/log` form. All fields are retrieved and stripped of whitespace. Manual validation first checks that every required field (exercise, sets, reps, weight, date) is present; if not, the form is re-rendered with an error message. Sets, reps, and weight are then converted to `int`/`float`, catching a `ValueError` if any aren't valid numbers. If the conversion succeeds, a final check confirms sets and reps are greater than zero and weight isn't negative. If all checks pass, a new `WorkoutLog` is created, committed to the database, and the user is redirected to the dashboard with a success flash message showing the exercise, sets, reps, and weight logged.