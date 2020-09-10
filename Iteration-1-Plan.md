**Goal:** A functional web application that used to create a poll questions and can summarized the number of votes due to the users response.

## Features
1) In each of the poll, the questions cannot be shown before the starting date.
2) In each of the poll, the questions have a displayed link of the choices.
3) The choices to submit can be selected by the user which their vote will be recorded
4) Both questions and choices in poll must be saved to a database.
5) A page must be displayed including a list of poll questions.

## Tasks
**Task Board: ** [Project Board for Iteration 1](https://github.com/LevNut/ku-polls/projects/2)
1) Create a task board for this iteration and the enter tasks.
2) Create a polls application with **Question** and **Choice** model class.
3) Design the UI and navigation:
   * home page display all of poll questions including links to each other
   * question detail page displays poll question and a list of choices with a different way of selecting a choice
   * result page displays poll a total votes for a particular question including navigation links
4) Implement the view for home page and start of question detail page
5) Implement a web form for question detail page, and back-end to handle the form submission and record a vote
6) Write Unit Tests (Tutorial part 5)
   * test that question is not displayed before starting date (pub_date)
   * test that question is displayed after the pub_date
   * test that index page displays correctly even if no poll questions available
   * test that "votes" are counted correctly - this is not in the tutorial
7) Add CSS styling (Tutorial part 6)
8) Add at least 2 interesting questions to the application.
   * Delete "what's up" question.

## Acceptance Criteria
1) An application must fully functional meaning that the poll question and the total votes are displayable.
2) Application must passes all the unit tests.
3) Navigation links work normally.
4) All of the completed code needed to push to Github on iteration1 **branch** and merged into **master**.

## Retrospective
- to be appended