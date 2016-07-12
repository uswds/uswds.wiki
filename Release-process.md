This page is to help outline the [release cycle](https://github.com/18F/web-design-standards/releases) for the Draft U.S. Web Design Standards.

## Release numbering
The Draft U.S. Web Design Standards leverages [semantic versioning](http://semver.org/) when assigning our release numbers. Here is an outline of how to determine what types of goals each version is looking to achieve now and in the future.

### Before 1.0
Versions are numbered 0.y.z for initial development.
Anything may change at any time.
The API is considered in alpha at this time.
y is the minor version, and z is the patch version.

### After 1.0
Versions are numbered X.Y.Z
X, Y, and Z are non-negative integers, and MUST NOT contain leading zeroes.
X is the major version, Y is the minor version, and Z is the patch version.
Major versions consist of backwards incompatible changes.
Minor versions consist of backwards compatible changes.
Patch versions consist of backwards compatible bugs and security fixes.

## Release Process

The Staging branch [Default, not stable]
The Release branch [Stable, used for manual acceptance testing and referencing current release]
The Master branch [Stable]

### Alpha phase
The alpha phase will have a deadline based off of the product roadmap or patch releases. At this point, we will cut a new version ( i.e. v0.9.7 ) (or subsequent default release branches) from staging into the release branch.

### Beta phase
Testing and updating any bug fixes that need to be completed prior to the final release. This will be done on the release branch. Bugs in this phase are considered "Release blockers" if it's a regression from a previous version or if it's an important bug in a new feature. The release comes out of beta once these bugs are resolved.  Any version number changes happen on the Release branch to avoid any confusion towards any continuous changes happening on the default branch.

### Final 
The Release branch is merged into the Master branch. The Master branch is then merged into the Staging branch if there are any changes made directly on the Release branch.

🎉 🎉 🎉 
