  **Goal** for the iteration
   - **Milestone**, a concrete, visible indicator of progress. More than one milestone is fine.
   - **Features** to implement and other **major work** but not detailed tasks (put those on the task board)
   - **Acceptance Criteria** - how to evaluate the result?

# Goal
1. Add new features, such as:
* Closing polls
* View results without voting
* Redirect error pages to index
2. Security
3. Follow flake8 format
# Milestone
* Apply is_published method in Question class.
* Apply can_vote method in Question class.
* Unit test.
* Redirecting page with invalid Question id.

# Features
* Add end_date to Question.
* Update pub_date: Add default value.
* Implement `is_publish` in Question class.
* Implement `can_vote` in Question class.
* Redirecting page with invalid Question id that doesn't exist.

# Acceptance Criteria
* Question class new attributes and methods applicable, with successful migration, and validated by unit tests.
* Correctly redirected after invalid web query, in addition to warning text notifying that the previous page does not exist.
* Navigation between pages improved.
* Configuration data is externalized and will be loaded from .env file.
* all files include docstring comments and and pass flake8 checks, except for ones that will impact the app's performance.