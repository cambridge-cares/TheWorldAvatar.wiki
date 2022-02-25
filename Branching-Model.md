# Introduction 

TheWorldAvatar follows a [**GitHub Flow**](https://githubflow.github.io/) branching model . Key features of GitHub Flow are: 
- Anything in the master branch is deployable.
- To work on something new, create a feature branch off of `master`.
- Commit to your feature branch locally and regularly push your work to the remote repository.
- When your feature is ready to release, open a pull request to merge into the `master` branch.
- After the pull request has been reviewed and signed off, the branch can be merged into `master`.
- Once it is merged, you can and should deploy immediately.

# Regular development workflow

If the feature requires multiple days of coding it is good to merge from master regularly, and before opening a pull request. 

Open a pull request when:
- release ready
- unit tests pass 

# Conventions

## Feature branch naming
**A feature branch** is named after the respective **Trello** card, including the issue number, so it is easier to identify which cards in Trello a particular piece of code relates to.

For instance, the branch `_73-dev-implement-input-validation-for-interpolation-agent_' corresponds to the following Trello card:
[https://trello.com/c/QeLoRoEj/73-dev-implement-input-validation-for-interpolation-agent](https://trello.com/c/QeLoRoEj/73-dev-implement-input-validation-for-interpolation-agent).

The current convention for naming Trello cards is: prefix with 'dev-' for issue branches (new feature, bugfix) or 'hotfix-' for the hotfix branches.

## Commit messages
A commit message begins with the branch name