**Test Date:** August 1 2026

**Results:**

| Test Case     | Description                                                        | Outcome | Notes                                                                                                                                               |
| ------------- | ------------------------------------------------------------------ | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| [[AT-TC-001]] | Valid login redirects user to dashboard                            | Pass    |                                                                                                                                                     |
| [[AT-TC-002]] | Incorrect password displays generic error message                  | Pass    |                                                                                                                                                     |
| [[AT-TC-003]] | Non-existent email displays the same generic error message         | Pass    | Confirmed that the system prevents user enumeration by not revealing whether an account exists.                                                     |
| [[AT-TC-004]] | Register a new user with valid credentials                         | Pass    |                                                                                                                                                     |
| [[AT-TC-005]] | Registration fails when passwords do not match                     | Pass    |                                                                                                                                                     |
| [[AT-TC-006]] | Unauthenticated user accessing `/dashboard` is redirected to login | Pass    | Confirmed that protected pages cannot be accessed without an active session.                                                                        |
| [[AT-TC-007]] | Log a valid workout entry                                          | Pass    | Initially failed. Workout data was not displaying correctly after submission. Updated form handling and database retrieval logic before re-testing. |
| [[AT-TC-008]] | Invalid workout data is rejected by validation                     | Pass    | Confirmed that invalid values such as negative reps cannot be saved.                                                                                |
| [[AT-TC-009]] | IDOR protection prevents editing another user's workout entry      | Pass    | Confirmed that users cannot access or modify workout records that do not belong to them.                                                            |
| [[AT-TC-010]] | User can delete their own workout entry with confirmation          | Pass    | Confirmed that deleted workout entries are removed from history and a success message is displayed.                                                 |



