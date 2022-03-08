# Introduction 

TheWorldAvatar follows a [**GitHub Flow**](https://githubflow.github.io/) branching model. Key features of GitHub Flow are: 
- Anything in the `main` branch is deployable.
- To work on something new, create a feature branch off of `main`.
- Commit to your feature branch locally and regularly push your work to the remote repository.
- When your feature is ready to release, open a pull request to merge into the `main` branch.
- After the pull request has been reviewed and signed off, the branch can be merged into `main`.
- Once it is merged, you can and should deploy immediately.

# Regular development workflow

<img src="https://github.com/cambridge-cares/TheWorldAvatar/blob/dev-GitHub-flow/GitHubFlowBranchingModel.png" width="350">

1. Before writing any code:
    * <ins>Pull</ins> latest changes on `main`.
    * <ins>Create a feature branch</ins> named after the Trello card [(see naming conventions)](#feature-branch-naming). The feature branch is branched off the `main` branch.
2.  Developing the feature:
    * <ins>Commit and push</ins> all required code into the feature branch. 
    * Commit and push your code on a daily basis in order to avoid loss of work due to unpredictable circumstances (e.g. local computer hardware failures, etc.).
    * If the feature requires multiple weeks of development, it is good practice to regularly merge from `main` into your feature branch to incorporate changes and keep your branch up to date.
    * <ins>Test your code.</ins> When the feature is completed and requires external help with testing, please perform such testing on your feature branch before proceeding any further. There are times, when it is not enough to simply state 'Oh, it's all fine, it works on mine'.
    * Make sure to <ins>write unit tests</ins> for your feature.
3.  When your feature is complete, tested and ready for release:
    * <ins>Merge</ins> from `main` into the feature branch.
    * <ins>Verify</ins> that **all** unit tests pass.
    * <ins>Update</ins> [version numbers](https://github.com/cambridge-cares/TheWorldAvatar/wiki/Versioning) of new or modified projects to the next **release version**, removing any "SNAPSHOT" or other qualifiers.
    * <ins>Open a **pull request**</ins> to merge the feature branch into the `main` branch.
    * Once the pull request has been reviewed and approved, the feature branch can then be <ins>merged</ins> into `main` and <ins>deleted</ins>. At this stage it is worth verifying that version numbers are correct in case other feature branches were merged around the same time. 

# Conventions

## Branch naming
A feature branch is named after the respective **Trello** card, including the issue number, so it is easier to identify which cards in Trello a particular piece of code relates to.

For instance, the branch `_73-dev-implement-input-validation-for-interpolation-agent_' corresponds to the following Trello card:
[https://trello.com/c/QeLoRoEj/73-dev-implement-input-validation-for-interpolation-agent](https://trello.com/c/QeLoRoEj/73-dev-implement-input-validation-for-interpolation-agent).

The current convention for naming Trello cards is: prefix with 'dev-' for feature branches or 'hotfix-' for hotfix branches.

## Commit messages
A commit message should begin with the branch name e.g.

<img src="https://github.com/cambridge-cares/TheWorldAvatar/blob/dev-GitHub-flow/ExampleCommitMessage.PNG" align="left" width="1000">