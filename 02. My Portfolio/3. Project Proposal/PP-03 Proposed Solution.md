GymTrack will be a Python Flask-based Progressive Web Application (PWA) designed to help gym-goers and fitness beginners organise their workouts and monitor their training progress. The application will provide users with a simple platform to record workout information, review previous sessions, and track improvements over time.

**Core Functionality**
GymTrack will allow users to:

- Create an account and securely log in to access their personal workout data.
- Record workouts by entering exercises, sets, repetitions, and weights.
- View previous workout sessions through an organised workout history.
- Monitor progress for individual exercises by comparing previous performance.
- View summaries of recent training activity to help maintain consistency.
- Graph weight improvements 

**Key Features**
The key features planned for GymTrack include:

**Functional Requirements**
- User registration and authentication.
- Workout creation and editing.
- Exercise selection and management.
- Storage and retrieval of workout history.
- Progress tracking for individual exercises.

**Performance Requirements**
- Fast loading times to allow users to quickly access workout information.
- A responsive interface that can be used across different devices.
- Smooth navigation between workout logging and viewing previous sessions.

**Security Requirements**
- Secure password storage using password hashing.
- Input validation to prevent incorrect or harmful data entry.
- Session management to protect user accounts and personal information.
 **Privacy Requirements
- User workout information will be stored securely and only accessible by the individual user.
- The application will consider requirements outlined in the Australian Privacy Act 1988 by protecting personal information and preventing unauthorised access or sharing of user data.

**User Experience**
The interface will be designed to be simple, clear, and easy to navigate for users with different levels of technical experience. Users will be able to quickly record workouts during or after gym sessions without unnecessary steps. Organised workout history and progress information will provide users with visual feedback, allowing them to review improvements and maintain motivation.
**Technologies**
GymTrack will be developed using the following technologies:
- **Backend:** Python with Flask framework.
- **Frontend:** HTML5, CSS3, and JavaScript.
- **Database:** SQLite database for storing user accounts and workout information.
- **Authentication:** Flask-Login for managing user sessions and secure authentication.
- **Deployment:** Progressive Web Application (PWA) technologies, including a service worker to support installation and improved accessibility.