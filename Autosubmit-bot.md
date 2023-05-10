# What is the Autosubmit Bot
The Flutter autosubmit bot is a tool that helps developers submit changes to the Flutter codebase. It automates the process of validating pull requests, test validation, and merging changes. This frees up developers to focus on writing code, and makes it easier to contribute to the Flutter project. 

# The Autosubmit Workflow
## Submitting a Pull Request
When a developer opens a pull request against any of the currently supported repositories the cocoon backend will schedule tests and checks against that pull request. Rather than have the developer wait around to make sure all these tests and validations have completed they can add a label and the Autosubmit bot will then queue that pull request for merge upon successfully passing all checks and validations. It will look something like this:

1. You have a change you would like to contribute to flutter so you open a pull request.
2. Dozens of tests will start in the background against your changes.
3. You can add the 'autosubmit' label to notify the Autosubmit bot that you would like it to merge the pull request upon successful validation.
4. If all validations are successful the Autosubmit bot will merge the pull request.

## What Validations does the Autosubmit Bot Perform
### Code Reviews
The following are the rules for code reviews:
* If the author is a member of the GitHub flutter-hackers org then they will need at least 1 other review from a member of the flutter-hackers org, preferable a code owner from that repository.
* If the author is not a member of the GitHub flutter-hackers org then they will need at least 2 other reviews from members of the flutter-hackers org.
* If any reviewer requests changes then regardless of the number of approvals you have the pull request will not be merged by the Autosubmit bot and the 'autosubmit' label will be removed until the reviewer who requested changes has approved the pull request.
### Check Runs and Statuses


In order for a pull request to be merged into a flutter repository the following must be validated and or successful:
* You must have two reviews from a member of the GitHub flutter-hackers team. If you are yourself a member of the flutter-hackers team you will only need one other review.
* All check runs must successfully complete.
* Your changes must have accompanying tests in order to validate they do not break anything.
* 