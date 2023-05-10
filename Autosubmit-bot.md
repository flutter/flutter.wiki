# What is the Autosubmit Bot
The Flutter autosubmit bot is a tool that helps developers submit changes to the Flutter codebase. It automates the process of validating pull requests, test validation, and merging changes. This frees up developers to focus on writing code, and makes it easier to contribute to the Flutter project. 

# The Autosubmit Workflow
## Submitting a Pull Request
When a developer opens a pull request against any of the currently supported repositories the cocoon backend will schedule tests and checks against that pull request. Rather than have the developer wait around to make sure all these tests and validations have completed they can add a label and the Autosubmit bot will then queue that pull request for merge upon successfully passing all checks and validations. It will look something like this:

1. You have a change you would like to contribute to flutter so you open a pull request.
2. Dozens of tests will start in the background against your changes.
3. You can add the `autosubmit` label to notify the Autosubmit bot that you would like it to merge the pull request upon successful validation.
4. If all validations are successful the Autosubmit bot will merge the pull request.

## What Validations does the Autosubmit Bot Perform
### Code Reviews
The following are the rules for code reviews:
* If the author is a member of the GitHub `flutter-hackers` org then they will need at **least 1 other review** from a member of the `flutter-hackers` org, preferable a code owner from that repository.
* If the author is not a member of the GitHub `flutter-hackers` org then they will need at **least 2 other reviews** from members of the `flutter-hackers` org.
* If any reviewer requests changes then regardless of the number of approvals you have the pull request will not be merged by the Autosubmit bot and the `autosubmit` label will be removed until the reviewer who requested changes has approved the pull request.

### Check Runs and Statuses
When a pull request is opened the Cocoon backend service will create a number of test runs that will be used to validate the code change that was submitted. Once the `autosubmit` label is added, the Autosubmit bot will check the statuses of those tests and will not merge the pull request until all of them have succeeded. If the any of the tests have failed the `autosubmit` label will be removed and the bot will no longer process that pull request. However the developer can re-trigger the test and add the label again to retry.

### Other Checks
The Autosubmit bot will make several other checks to determine viability of the pull request up until the moment the pull request is queued for merge. They are:
* merge-ability - this is a GitHub status that says the code can be merged into the mainline branch.
* code conflicts - the bot will check for this and notify the author in the event conflicts happen before merging of the pull request.

# How it Works
## Basic Design
The Autosubmit bot is a service hosted within GCP that listens to GitHub's webhook events utilizing PubSub to store the messages it is interested in for further processing. A cron job calls the service every two minutes to look for new events from GitHub to see if any new pull requests need to be processed.

If an event contains a new pull request we look at it for the 'autosubmit' label. If the pull request is valid, i.e. it came from GitHub then we send it in a message to our PubSub topic. 

A cron job will then call the Autosubmit service which will pull messages from the topic for processing and validation. If the pull request has passed the validations outlined above then the it will be merged and the PubSub message acknowledged. Autosubmit will no longer process that pull request. 

## Configuration
The Autosubmit bot gets it configuration from a configuration file in the Orgs `.github` repository, specifically at `.github/autosubmit/autosubmit.yml`. These configurations govern the validations that the Autosubmit will perform and can be updated on the fly. These configs can also be overridden in other repositories so that the configuration can be tuned according to the repositories code owners liking.

### Configuration Values
| Config Name | Optional | Type | Default Value | Explanation |
| --- | --- | --- | --- | --- |
| default_branch | Yes | String | 'main' | the default branch of the repository where pull requests are merged into. This can be provided in the configuration but if it is not, the bot will collect this from a call to the Github API. |
| auto_approval_accounts | Yes | Array of String | [ ] | the accounts that can submit pull requests automatically with automatic review approval. The values here should be reserved for trusted entities such as dependabot or org created accounts. |
| approving_reviews | Yes | integer | 2 | Integer, the number of reviews required before Auto-submit will merge a pull request upon approval. |
| approval_group | No | String | | the group a pull request author must get approval from in order to merge their pull request into the repository. See the rules on Approvals above. |

### Configuration File Examples
Here is an example of a full Autosubmit bot configuration file:
```
allow_config_override: false
issues_repository:
  owner: flutter
  repo: flutter
auto_approval_accounts:
  - skia-flutter-autoroll
  - engine-flutter-autoroll
  - dependabot[bot]
  - dependabot
  - DartDevtoolWorkflowBot
approving_reviews: 2
approval_group: flutter-hackers
run_ci: true
support_no_review_revert: true
required_checkruns_on_revert:
  - "ci.yaml validation"
```

