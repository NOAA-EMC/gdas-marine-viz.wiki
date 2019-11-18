As the team and user base grows, the Pull Requests become more complicated and affect the work of more people. As stability is the requirement for the system, follow the checklist for how we handle the PRs as developers and as reviewers. For now, I avoid adding mandatory checklists inside the repo, but everybody should follow the steps below.


| Fundamental Rule |
| --- |
| None of us can be the Developer and the Reviewer at the same PR. |


# PR as developers 
The current section is based on [source](https://devchecklists.com/pull-requests-checklist/), these are good practices that it's good to have in our minds, but all of us should use whatever applies to our repositories. 

## 1. Pull request workflow
* Read thoroughly the feature description, aka the related issue(s), to check if everything is implemented.
* Run the code and use it as the end-user would. Double-check the requested feature’s description.

## 2. Creating the pull request:
* Create Pull Request (but don't assign it yet).
* Fill the PR template as much as possible. The [template](https://github.com/NOAA-EMC/godas/blob/develop/.github/pull_request_template.md) appears automatically when a PR is created
* Describe how to test the PR: URLs, environment variables, and other needs.
* Refer to issue(s) the PR fixes.
* Merge the target branch into the PR branch. Fix any conflicts that might appear.
* Add screenshots of the new behavior, if applicable.
* Add a description including the context and the chosen implementation strategy.
* Explain code lines which the reviewer might not understand correctly:
  Don't do it in the description; do it in the code itself as comments.
  Consider refactoring and changing variable/function/method names to make it more transparent.

## 3. PR Self Review
Look for the following problems:
* Code is not following code style guidelines, e.g., the norm tests or syntax way to different in comparison with the syntax of the existing code.
* Bad naming: make sure you would understand your code if you read it a few months from now. My favorite variable name is _dummy_, don't be like me.
* KISS: Keep it simple, Sweetie (not Stupid!).
* DRY: Don't Repeat Yourself.
* YAGNI: You aren't gonna need it: check that you are not overcomplicating something for the sake of 'making it future- proof.' 
* Architecture errors: could there be a better separation of concerns, or are there any leaky abstractions?
* Code that is not readable: too many nested 'if's are a bad sign.
* Performance issues (if that's a real concern for your application).
* Complicated constructions that need refactoring or comments: code should almost always be self-explanatory.
* Try mapping TODOs in the Issues board.
* Grammar errors, I am guilty, but it's good to invest a few extra minutes to communicate our work correctly. 
* If you consider that regression tests are needed, write them and add them to the pull request.

## 4. Once all problems are addressed, allocate the reviewer.
## 5. Responding to feedback
There is no code without problems if you have identified them, recognize them and create a new Issue (that's your next task).
* Don't take the feedback personally. The review is of the code, not yourself.
* Respond all of the reviewer's comments ASAP.
* Be grateful for the reviewer's time and suggestions and think the effort of somebody to understand your work.
* Try to understand the reviewer's perspective.
* Once you receive feedback and address all issues, and ask for a new review.
* When the PR is approved merge and close the PR/branch. 

# PR as Reviewer
Reviewing is a painful process, and it depends on the personal dedication of the reviewers of how much effort they put. 

The shortlist of how to review the code is the same as the "Self Review" paragraph above.

A relatively long list is the following, [source](https://gist.github.com/kashifrazzaqui/44b868a59e99c2da7b14). Apparently not all of the bullets are applicable at the current stage of GODAS, but their list is a good practice approach.
