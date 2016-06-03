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

- `staging` branch [Default, not stable]
- `release` [Not stable]
- `master` branch [Stable]

### Alpha phase
The alpha phase will have a deadline based off of the product roadmap or patch releases. At this point, we will cut v0.9.x (or subsequent default release branches) from the `staging` branch into `release` branch.

### Beta phase
Testing and updating any bug fixes that need to be completed prior to the final release. Bugs in this phase are considered "Release blockers" if it's a regression from a previous version or if it's an important bug in a new feature. The release comes out of beta once these bugs are resolved. Fixes will be merged into default branch and pulled into our release branch. Quality assurance testing is also to completed on our release instance.

### Final 

🎉 🎉 🎉 
