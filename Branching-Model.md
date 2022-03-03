# Introduction 

TheWorldAvatar follows a [**GitHub Flow**](https://githubflow.github.io/) branching model . Key features of GitHub Flow are: 
- Anything in the master branch is deployable.
- To work on something new, create a feature branch off of `master`.
- Commit to your feature branch locally and regularly push your work to the remote repository.
- When your feature is ready to release, open a pull request to merge into the `master` branch.
- After the pull request has been reviewed and signed off, the branch can be merged into `master`.
- Once it is merged, you can and should deploy immediately.

# Regular development workflow

<img src="https://github.com/cambridge-cares/TheWorldAvatar/blob/dev-GitHub-flow/GitHubFlowBranchingModel.png" width="350">

1. Before writing any code:
    * <ins>**pull**</ins>.
    * <ins>**create**</ins> a `feature` branch named after the Trello card [(see naming conventions)](#feature-branch-naming). The feature branch is branched off the `master` branch.
2.  Develop the feature:
    * <ins>**commit and push**</ins> all required code into the `feature` branch. 
    * If the feature requires multiple days of coding, commit and push your code on a daily basis in order to avoid loss of work due to unpredictable circumstances (e.g. local computer hardware failures, etc...).
    * It is also good practice to regularly merge from `master` into your `feature` branch to keep your branch up to date.
    * <ins>**test**</ins> your code. When the feature is completed and requires external help with testing, please perform such testing on your feature branch before proceeding any further. There are times, when it is not enough to simply state 'Oh, it's all fine, it works on mine'.
    * Write unit tests for your feature.
3.  When your feature is complete, tested and ready for release:
    * <ins>**merge**</ins> from `master` into the `feature` branch.
    * Verify that **all** unit tests pass.
    * Update version numbers.
    * Open a **pull request** to merge your `feature` branch into `master`.

# Conventions

## Feature branch naming
**A feature branch** is named after the respective **Trello** card, including the issue number, so it is easier to identify which cards in Trello a particular piece of code relates to.

For instance, the branch `_73-dev-implement-input-validation-for-interpolation-agent_' corresponds to the following Trello card:
[https://trello.com/c/QeLoRoEj/73-dev-implement-input-validation-for-interpolation-agent](https://trello.com/c/QeLoRoEj/73-dev-implement-input-validation-for-interpolation-agent).

The current convention for naming Trello cards is: prefix with 'dev-' for issue branches (new feature, bugfix) or 'hotfix-' for the hotfix branches.

## Commit messages
A commit message should begin with the branch name e.g.