## Goal
The objective of this iteration is to improve the navigation and page layout, add an end date for a poll, and add some useful methods so that views can query a poll using methods instead of testing attributes directly. Another objective is to externalize configuration data for security and portability. 

## Features
1. The poll's question can specify an end date; if there is no end date, voting is open anytime.
2. It can be determined whether voting is available or if the poll is published.
3. An error is raised if voting is not allowed.
4. When someone goes to the base URL of the website, the visitor's browser should display the actual poll's URL.
5. Visitors can view results without voting.
6. Visitors can return to the list of polls without voting, even on the results page.
7. Each visitor is limited to one vote per question.

## Milestone
1. The application exhibits a roster of ongoing polls and facilitates voting for each of them.
2. The application exhibits the cumulative "vote" count for every option within a poll, ensuring that the results persist even after the application is restarted.

## Acceptance Criteria
All tasks were recorded on the [Project Board for Iteration 2](https://github.com/users/oatwarat/projects/1/views/6?filterQuery=iteration%3A2).
1. Visitors are not allowed to vote after the end date of the poll.
2. Ensure good navigation between pages for a seamless user experience.
3. Create an aesthetically pleasing appearance for the voting results page.
4. Visitors can access the poll results at any time.
5. All unit tests should pass to maintain code quality.
6. Follow coding standards and document the code for clarity and maintainability.