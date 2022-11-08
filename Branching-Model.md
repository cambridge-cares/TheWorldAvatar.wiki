# Introduction 

TheWorldAvatar follows a [**GitHub Flow**](https://githubflow.github.io/) branching model. Key features of GitHub Flow are: 
- Anything in the `main` branch is deployable.
- To work on something new, create a feature branch off of `main`.
- Commit to your feature branch locally and regularly push your work to the remote repository.
- When your feature is ready to release, open a pull request to merge into the `main` branch.
- After the pull request has been reviewed and signed off, the branch can be merged into `main`.
- Once it is merged, you can and should deploy immediately.

# Regular development workflow

<img src="https://github.com/cambridge-cares/TheWorldAvatar/blob/main/GitHubFlowBranchingModel.png" width="350">

1. Before writing any code:
    * <ins>Pull</ins> latest changes on `main`.
    * <ins>Create</ins> a feature branch [(see naming conventions)](#branch-naming). The feature branch is branched off the `main` branch.
2.  Developing the feature:
    * <ins>Commit and push</ins> all required code into the feature branch. 
    * Commit and push your code on a daily basis in order to avoid loss of work due to unpredictable circumstances (e.g. local computer hardware failures, etc.).
    * If the feature requires multiple weeks of development, it is good practice to periodically merge from `main` into your feature branch to keep your branch up to date and avoid having to resolve a large number of merge conflicts later on.
    * <ins>Test</ins> your code and remember to <ins>write unit tests</ins> for your feature.
3.  When your feature is complete, tested and ready for release:
    * <ins>Merge</ins> from `main` into the feature branch.
    * <ins>Verify</ins> that **all** unit tests pass.
    * <ins>Update</ins> [version numbers](https://github.com/cambridge-cares/TheWorldAvatar/wiki/Versioning) of new or modified projects to the next **release version**, removing any "SNAPSHOT" or other qualifiers.
    * <ins>Open a **pull request**</ins> to merge the feature branch into the `main` branch.
    * Once the pull request has been reviewed and approved, the feature branch can then be <ins>merged</ins> into `main`. At this stage it is worth checking that version numbers are correct, in case other feature branches were merged around the same time. 
    * Once merged, the feature branch can be <ins>deleted</ins>.
    * <ins>Deploy</ins> the feature.

# Conventions

## Branch naming

The current convention is to use the prefix 'dev-' for feature branches and the prefix 'hotfix-' for hotfix branches.

### Trello cards (for CARES)

Those using **Trello** should name the feature branch after the respective Trello card, including the issue number, so it is easier to identify which cards in Trello a particular piece of code relates to.

For instance, the branch `_73-dev-implement-input-validation-for-interpolation-agent_' corresponds to the following Trello card:
[https://trello.com/c/QeLoRoEj/73-dev-implement-input-validation-for-interpolation-agent](https://trello.com/c/QeLoRoEj/73-dev-implement-input-validation-for-interpolation-agent).

## Commit messages

A good commit message starts with the name of the branch on which the commit was made, followed by a concise description of the change that was made. For example

<img src="https://github.com/cambridge-cares/TheWorldAvatar/blob/main/ExampleCommitMessage.PNG" width="1000">