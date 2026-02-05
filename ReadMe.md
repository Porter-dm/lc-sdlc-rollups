# lc-sdlc-rollups

This repository acts a manifest resource for the component versions that constitute the Luma Lab Connect application / platform.

It will be maintained automatically via automation.

## Main branch

The main branch root mainifest.json will be continually updated as commits are made to the various component repository ```main``` branches, therefore representing the very latest version of everything (this does not mean release-able!).

### feature folder
The feature folder of the ```main ``` branch will track commits made to component repository feature branches (those of the pattern ```feature/XYZ```).  This manifest will only contain the changed component versions.

This will allow us to automatically create and deploy feature release by combining this partial manifest with the root mainifest.json.  

This capability will drive any initiative for PR testing / validation.


## Release branches
This repository will also contain branches for releases.

Once enabled, commits into corresponding ```release/XYZ``` branches will be automatically integrated here.

This capability will streamline the release process, allowing the release branch to be tagged and trigger automatic release creation.
