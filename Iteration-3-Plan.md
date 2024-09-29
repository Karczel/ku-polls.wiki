# Goal
Create User Authorization and vote limit per account.
A visitor must authenticate to vote and the app remembers every user's previous choice on a poll.

# Milestone
* A visitor can login in and log out.
* A visitor has have 1 vote per poll.
* A visitor can change their vote choice of the same poll.
* A visitor can see what they voted when they visit the same poll.
* A visitor receive a confirmation message after they've submitted a vote.

# Feature
* A visitor must authenticate (login) in order to submit a vote or change his vote(s).
* An authenticated user gets only 1 vote per poll.
* A user can change his vote on a poll during the voting period and his new vote replaces his old vote.
* If a user selects a poll he already voted on, the list of choices shows which choice he/she previously selected. For example, a radio button is selected for his previous choice.
* When a user submits a vote there is visual confirmation of his vote, such as a message on the results page “Your vote for xxxx has been recorded”.
* A visitor can login and logout.
* A link for “Login” or “Logout” is shown on all web pages.
* Anyone can view the list of polls and poll results.
* Log important events: login, logout, failed login, and submitting a vote.

# Acceptance Criteria
* User Authentication
> * A visitor can log in.
> * A visitor can log out.
> * Login and Log out is visible and functional on all pages.
* Voting
> * A visitor can only have 1 vote.
> * A visitor can change their vote.
> * A visitor can see what they voted previously.
> * Confirmation message after a vote was submitted.
> * Non-voters can still see vote results.
* Event Logging
> * Log in.
> * Log out.
> * Failed Log in.
> * Vote submissions.