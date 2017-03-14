## Release Numbering
Official Biocaml releases follow the version naming scheme

    X.Y.Z

where `X`, `Y`, and `Z` are the major, minor, and build numbers, respectively. There is no guarantee that we will follow the requirements of [Semantic Versioning](http://semver.org/).

Release numbers are also used unofficially, e.g. the name of a git branch or the version assumed in development. In these cases, we often set `.Z` to `-dev` to indicate that this is the development version of what is eventually to become release `X.Y.0`. If necessary, we may also use `X.Y.Z-dev` to indicate the development of release `X.Y.Z`.

A git tag is assigned to official releases with the syntax `X.Y.Z`.

GitHub automatically provides a `.tar.gz` file for each git tag, and we use this as the official tarball for the corresponding release. The name of the tarball is `X.Y.Z.tar.gz` and the extracted directory will be `biocaml-X.Y.Z.tar.gz`. (A tarball name of `biocaml-X.Y.Z.tar.gz` seems more sensible, but we can't change this.)

## Release Checklist
Releases are permanent. A release cannot be undone once it is pushed to opam. A new release must be made if even a minor change is required. Thus, the following steps should be carefully followed when making an official release:

1. Test the code on a variety of platforms to make sure it builds correctly. For example, push to GitHub and make sure the Travis builds all succeed.

1. Update Changes file. Add a section for the release, following the syntax of previous sections. Summarize the main changes in this release since the last one. Commit in `master`.

1. Create a branch named `vX.Y.Z`. Update version in `myocamlbuild.ml` and commit to this branch with message "biocaml X.Y.Z". This branch should be kept forever and never merged to master. (Note a branch name of `X.Y.Z` is technically feasible but some git commands then get more confusing because of confusion between the branch and tag of the same name.)

1. Tag the commit

        git tag -a X.Y.Z -m "biocaml X.Y.Z"

1. Run `git push origin vX.Y.Z` and `git push origin X.Y.Z` to push the branch and tag.

1. Go to GitHub's release page for this repo and create a new release named "biocaml X.Y.Z".

1. Publish in opam:
    
        opam-publish prepare biocaml.X.Y.Z https://github.com/biocaml/biocaml/archive/X.Y.Z.tar.gz
        opam-publish submit biocaml.X.Y.Z

  If opam's tests pass and the pull request is merged, the release is official and cannot be undone.

1. Update biocaml.org:
    * Transfer the tarball and md5sum file to biocaml.org/downloads/.
    * Run `make doc`. Transfer the generated documentation to biocaml.org/doc/.
    * Update the Downloads and Documentation sections with information on the new release.