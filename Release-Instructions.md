## Release Numbering
Official Biocaml releases follow the scheme

    X.Y.Z

where `X`, `Y`, and `Z` are the major, minor, and build numbers, respectively. There is no guarantee that we will follow the requirements of [Semantic Versioning](http://semver.org/).

Release numbers are also used unofficially, e.g. the name of a git branch or the version assumed in development. In these cases, we often replace `.Z` with `-dev` to indicate that this is the development version of what is eventually to become release `X.Y.0`. If necessary, we may also use `X.Y.Z-dev` to indicate the development of release `X.Y.Z`.

A git tag is assigned to official releases with the syntax `vX.Y.Z`.

An official tarball is generated for every release. The name of the tarball is `biocaml-X.Y.Z.tar.gz`, and the md5 checksum of this tarball is provided in a corresponding file named `biocaml-X.Y.Z.tar.gz.md5`. Other formats besides `tar.gz` may be provided.

## Release Checklist
Releases are permanent. A release can never be undone once a git tag is pushed and a tarball with its checksum is publicly provided. A new release must be made if even the most minor change is required. Thus, the following steps should be carefully followed when making an official release:

1. Test the code on a variety of platforms to make sure it builds correctly. For example, push to GitHub and make sure the Travis builds all succeed.

1. Update Changes file. Add a section for the release, following the syntax of previous sections. Summarize the main changes in this release since the last one. Commit in master

1. Update version in `myocamlbuild.ml` and `opam`. If additional work (and corresponding commits) are needed, create a branch named release-X.Y.Z to follow release-specific commits.

1. Commit the release. Assuming the release being made is `X.Y.Z`, run

        git add myocamlbuild.ml opam
        git commit -m "release version X.Y.Z"

1. Tag the commit

        git tag -a vX.Y.Z -m "biocaml X.Y.Z"

1. Run `git push --tags` to push the commits and tag to the main repo. At this point, the release is official and cannot be undone.

1. Go to github release page and create a new release of name X.Y.Z

1. Publish in opam:
    
        opam-publish prepare biocaml.X.Y.Z https://github.com/biocaml/biocaml/archive/vX.Y.Z.tar.gz
        opam-publish submit biocaml.X.Y.Z

1. Update biocaml.org:
    * Transfer the tarball and md5sum file to biocaml.org/downloads/.
    * Run `make doc`. Transfer the generated documentation to biocaml.org/doc/.
    * Update the Downloads and Documentation sections with information on the new release.

