## Goal
The goal of Iteration 3 is to enhance the web application by introducing user authentication and refining the voting process. Additionally, the iteration aims to improve user interface elements, implement visual feedback for voting, and provide clear login/logout options. This iteration will bring the project closer to a deployable state with enhanced functionality.

## Features
1. Visitors must authenticate (login) to submit a vote or change their vote(s).
2. Authenticated users are limited to one vote per poll.
3. Users can change their vote on a poll during the voting period, and the new vote replaces the old one.
4. If a user selects a poll they have already voted on, the list of choices shows which choice they previously selected (e.g., a pre-selected radio button).
5. Upon submitting a vote, provide visual confirmation with a message on the results page, such as "Your vote for [choice] has been saved."
6. Implement user login and logout functionality.
7. Ensure a consistent location for "Login" and "Logout" links on most or all web pages, following good UI design principles.

## Milestone
Completion of Iteration 3, resulting in an improved web application with user authentication and voting features, a user-friendly login/logout system, and optional event logging.

## Acceptance Criteria
All tasks were recorded on the [Project Board for Iteration 4](https://github.com/users/oatwarat/projects/1/views/9).
1. Users must be authenticated (logged in) to submit a vote or change their vote(s).
2. Authenticated users can only cast one vote per poll.
3. Users can change their vote on a poll during the voting period, and the new vote replaces the old one.
4. When a user selects a poll they've already voted on, their previous choice is displayed (e.g., a pre-selected radio button).
5. Upon submitting a vote, users receive visual confirmation with a message on the results page, such as "Your vote for [choice] has been saved."
6. The web application includes a user-friendly login and logout system.
7. "Login" and "Logout" links appear consistently on most or all web pages, following UI design best practices.
8. The application maintains the ability for anyone to view the list of polls and poll results.
9. (Optional) Important events like login, logout, failed login attempts, and vote submissions are logged as specified.