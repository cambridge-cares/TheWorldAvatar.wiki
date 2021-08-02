Each piece of software within TheWorldAvatar project should be assigned a version number and versioned using the following conventions. As we begin to regularly push new versions of libraries to the package repository (for others to download and use), it will become difficult to identify which version of the software should be used, and we run the risk of overwriting existing releases, unless we follow a versioning model.

This versioning system is intended for use on any software that is deployed or uploaded as a package (or acts a library within any deployed/packaged software). Each piece of software matching this description should be versioned as a whole; each constituent script/class does not need to be versioned.

Any developers working with software that uses a versioned piece of software as a dependency (for example, Agents using the JPS Base Library), will need to be aware of which version of that dependency should be used (this can be gleaned from the version number itself, or by reading the notes for each package on GitHub), and the fact that once a new version of the dependency is released, they _may_ be required to re-release their software using this new version (this will of course depend on what's been added to the underlying dependency).

It is also important that, where possible, developers of core libraries (like the JPS Base Library), _try_ not to introduce compatability issues with the code that uses their library. Unfortunately, there are likely to be times when a library has changed significantly enough that calls to it from other services will need to be re-written; we would however like to avoid this via the use of public interfaces wherever possible.

To understand when version numbers should be changed, a solid understanding of our [Git Branching Model](https://github.com/cambridge-cares/TheWorldAvatar/blob/master/GitBranchingModel.pdf) is required. This is something we expect of all developers, so please ensure you understand it fully.

# Version Number Format

The current version number for each software package should be listed in its `version` file; it is important that this number is correct and is updated appropriately upon release (i.e. just before branch merges). If this version is incorrect, existing packages hosted on the GitHub repository could be overridden, compromising any other software that relies on that code.

Versions consist of 3 integers and an optional qualifier (see below).

	X.Y.Z-QUALIFIER
	
* The first integer (X) denotes the _major_ version number, this should be incremented when any number of major features are added (or when this new version breaks compatibility with the previous version). When it is incremented, the Y and Z numbers should be reset to 0.
* The second integer (Y) denotes the _minor_ version number, this should be incremented when any number of minor features are added. When it is incremented, the Z number should be reset to 0.
* The third integer (Z) denotes the _hotfix_ number, when any numbr of fixes are made (without changing any other functionality), this number should be incremented.
* The optional qualifier is a string used to denote special versions of the code. In standard use, only two types of qualifier should be used:
  * The 'SNAPSHOT' qualifier denotes a WIP/Development version. For example, version '1.0.0-SNAPSHOT' denotes the development version of 1.0.0 (i.e. what will eventually be released as 1.0.0). This qualifier should _only_ be used for codes on the **develop** branch.
  * The 'FEATURE' qualifier is a string that takes the name of the feature the developer is working on (i.e. '1.0.0-EmailAgent-SNAPSHOT'), and should _only_ be used on each developer's feature development branch. The 'SNAPSHOT' qualifier should also be added here, as it is a special token that ensures remote repositories do not identify this as a release version.
  * Versions without the qualifier are taken to be the publicly released version of the code (i.e. that taken from the master branch).

This means that, to identify the latest production version of the tool, one only needs to look for the highest non-QUALIFIER version number. To identify the latest, stable in-development version (i.e. the cutting-edge), the highest 'SNAPSHOT' version should be used (which should give the latest version from the develop branch).

After a public release (i.e. a merge to master), it is best practice to immediately change the version number on the develop branch to the next SNAPSHOT version. This ensures that, if the development code is built again straight after the release, it will not override the released package. For example, if version '1.0.0' is released by merging to the master branch, straight afterwards the develop branch version should be updated to '1.1.0-SNAPSHOT'.

For more details on the version number syntax and use, or to ask questions/provide suggestions, please contact the system administrators at CMCL.


# A Working Example

For more clarification, a working example (that should be relevant to all developers), is detailed below.

Let's assume that developer Bob is about to start work on a new minor feature within the JPS Base Library. Here's the steps he should take to ensure he starts from the correct code state, and can merge back without breaking existing functionality.

* Ensure that he has an up-to-date version of the `develop` branch (by pulling).
* Create a feature branch off of the develop branch, named after his feature.
  * For example, `dev-bob-feature`.
* Check the current version number in the JPS Base Library.
 * The version number _should_ have been incremented in anticipation of the next release already (it should have been done right after the last release), but it's always advised to check it.
* Update the version number on his branch (in the `POM.xml` file).
 * **Example:** If the previous release of the library was `1.3.0`, and the new version on the develop branch is `1.4.0-SNAPSHOT` then this means that only minor features have been added since the last release (it does not matter how many). As Bob is working on a minor feature, he does not need to update the version to `1.5.0-BOB-SNAPSHOT`, he should simply add in his feature (i.e. `1.4.0-BOB-SNAPSHOT`). If Bob's feature is changed and now begins to resemble a major feature, he would change the version to `2.0.0-BOB-SNAPSHOT`.
* Complete his minor feature (code complete, documented, and tested).
* Switch back to develop and pull any changes made since he first branched off.
* Return to his feature branch and merge in from develop.
  * This could cause conflicts that will need to be resolved, committed and tested on Bob's feature branch.
* At this point, any automated tests should be run (i.e. just before merging back to develop).
* The last commit on Bob's feature branch should be to update the version number back to the one on develop.
  * If this is not done, then Bob's `1.4.0-BOB-SNAPSHOT` version will be pushed to develop incorrectly.
  * If the version number on develop has changed since Bob branched off (i.e. someone added a major feature, and set the version to `2.0.0-SNAPSHOT`), then Bob should change his version number to reflect this.
* Switch back to develop and merge in from his feature branch.
* Delete the (no longer needed) dev-bob-feature branch.

The question "How does Bob know if his feature is a major one or a minor one?" should be noted here. There's no strict technical definition to answer this, it needs to be discussed on a case-by-case basis. Note however that it's suggested that the difference be based on what an potential user will consider major vs. minor, rather than by some technical merit (like how many lines of code were changed).
