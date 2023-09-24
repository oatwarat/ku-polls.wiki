## Process

The application will be implemented in 4 iterations. Each iteration has a duration of one week. 

At the start of each iteration, the project pland and project requirements are reviewed and updated as necessary, and an iteration plan is created.  A task board and issues are used to record and track work and defects.

## Timeline

| Iteration | Features |
|:---------:|----------|
|     1     | Show a list of questions for surveys.
|           | Each question leads to a page that shows the question and the options you can pick.|
|           | People can pick a question and say what they think. Their choice gets added to the total count.|
|           | After they vote, they can see how many people picked each option.|
|           | Polls only show up on the website on a specific date, not before.|
|           | All the questions and answers are stored in a computer file.|
|           | People in charge can add new polls or change existing ones through a special computer tool. |
|     2     | Polls have an end date, preventing voting after that date.|
|           | Questions have methods for is_published and can_vote, each with unit tests.|
|           | Navigation allows users to return to the polls list screen from any page and view results without voting.|
|           | Users can directly access the poll results page from the polls index.|
|           | If a user enters the URL of an unpublished poll, they will be redirected to the polls list page.|
|           | Automated running of unit tests is implemented.|
|           | Code coverage is measured to assess the extent of unit test coverage.|
|           | The formatting of poll detail and poll results pages is improved, with content arranged in columns for better layout.|
|     3     | Voting necessitates user authentication (login).|
|           | Unauthenticated individuals are ineligible to vote, with a link to the login page on the poll detail page.|
|           | Each user is restricted to a single vote per poll question.|
|           | Users have the ability to revise their previous vote while a poll is open.|
|           | Instructions for application installation and execution should be supplied.|
|    4      | Displays all published polls, not just newest polls.|
|           | Polls are sorted by date, from newest to oldest.|


### Milestones

| Iteration | Milestone |
|:---------:|-----------|
|     1     | The app shows a list of ongoing surveys, and you can vote on each of them.|
|           | The app tells you how many people voted for each option in a survey, and this information stays even if you close and reopen the app. |
|     2     | Users can effortlessly return to the polls list from any page without relying on the browser's "Back" button.|
|           | The end date of a poll is enforced.|
|           | When a user enters the URL of an unpublished poll, they are automatically redirected to the polls list page. |
|     3     | Users can now login and logout.|
|           | Users cannot vote if they are not logged-in.|
|           | Users can change his or her vote.|
|     4     | Review and revise the poll questions.|
|           | Create a Markdown file Installation.md.|


## Technology and Tools

* Python programming language to implement the application.
* Django web framework.
* Github for source code repository, issue tracking, and automatic testing.
* Github Wiki for project documents.
* Github Project for backlog, task planning, and task boards iteration work management.
* Pycharm for coding.