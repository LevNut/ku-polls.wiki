**Goal:**

Add user authentication and restrict each user to 1 vote per poll. For this iteration user authentication will be done using the boring old username-password backend, which Django calls “ModelBackend”.

## Added Features:

1) List of polls or poll request can be viewed by anyone.
2) Only authentication users are allowed to vote.
3) The users can resubmit their votes during a poll's voting period, and the current submission will be replaced the previous one.
4) If a user selects a poll he already voted for, it’s highly desirable that the list of choices show his previous selection.
5) add logging of the following events:
   * user login or logout. An “info” level log message, including username and IP address.
   * a warning message will be appeared during the unsuccessful login attempt included their username and IP address that has been entered.
   * user submits a vote for a poll. “info” log message including username and poll id voted on.
   * all log messages included the date and time.
   * log to the console
   * use loggers, instead of print statements!

## Requirements

* Task Board for Iteration 3: [Iteration 3 task board](https://github.com/LevNut/ku-polls/projects/4)
* Create a `polls/tests` directory with an `__init__.py` file.
* Classified test file into separated categories.
* Delete the original `tests.py` file