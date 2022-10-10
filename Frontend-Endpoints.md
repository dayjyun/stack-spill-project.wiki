## Home
GET `/` - Home page/All Questions feed. Also landing page if user is not signed in.

## Questions
* GET `/questions/:questionId` - Displays full details of the given question: Full question text, vote count, user whom posted question, post date, answer details for the question, and answer form if the user has yet to submit an answer to the specific question.

## Users
* GET `/users/` - Displays all users in the database
* GET `/users/:userId` - Displays the user's profile along with their submitted questions and questions the user has answered

## 404 Page
* 404 Page if page does not exist