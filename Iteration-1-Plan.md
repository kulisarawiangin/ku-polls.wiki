# Goal
A working web app that displays poll questions, allows a visitor to select a poll question and choose from a list of responses. Application correctly displays the number of "votes" for each choice in the selected poll question. Results persist across restarts of the application.

# Features
1. Display a page showing a list of current poll and survey questions.
2. Each poll question has starting date and the question is invisible before the starting date.
3. Each poll question has a link to a page displaying the question and a list of choices. User can select choice and press a button to submit a vote, Then their vote will be recorded.
4. After voting, User can see the total votes for each choice on a poll question.
5. Poll questions and choices are saved to a database.
6. Poll questions are created using the admin interface.

# Tasks
All tasks  recorded on [Project Board for Iteration 1](https://github.com/users/kulisarawiangin/projects/2/views/2).
1. Create a Django project.
2. Create a polls application with Question and Choice model classes (Tutorial part 2).
3. Design the UI and navigation.
   * home page (index) displays a list of poll questions with links to each question
   * question detail page displays poll question and list of choices with a way of selecting a choice
   * results page displays vote totals for a particular question, with navigation links
4. Implement the view for home page and start of question detail page (Tutorial part 3)
5. Implement a web form for question detail page, and back-end to handle the form submission and record a vote (Tutorial part 4)
6. Write Unit Tests (Tutorial part 5)
7. Add CSS styling (Tutorial part 6)
8. Add at least 2 interesting questions to the application.
