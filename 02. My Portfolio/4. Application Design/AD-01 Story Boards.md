**Sign In/Register Experience**

The Sign-In and Register pages are key entry points for all users of GymTracker. They are designed to be simple, secure, and user-friendly, making it easy for individuals to begin logging and tracking their workouts.

![[Screenshot 2026-08-03 055505.png]]

New users access the Register page from the main Login page via the "Register here" link. Returning users enter their credentials directly on the Login page. Both pages use a responsive single-column Bootstrap card layout, centred on the page, ensuring compatibility across mobile and desktop devices.

The Register page includes a form with fields for username, email address, password, and password confirmation, with label elements, placeholder text (e.g. "e.g. john_lifts"), and helper text (e.g. "At least 3 characters") to guide user input. Client-side constraints (`minlength`, `required`, `type="email"`) provide immediate feedback, while server-side validation on submission handles cases such as "Passwords do not match," "Username must be at least 3 characters," "An account with that email already exists," or "That username is already taken," shown as dismissible flash messages at the top of the page. Security is prioritised by hiding all password field input using `type="password"`. After successfully registering, the user is forwarded to the Login page with a "Account created! Please log in." success message. After successfully logging in, the user is routed to the Dashboard, where they can start logging and reviewing their workout progress.