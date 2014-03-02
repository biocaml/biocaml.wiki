## Release Numbering
Official Biocaml releases follow the scheme

    X.Y.Z

where `X`, `Y`, and `Z` are the major, minor, and build numbers, respectively. There is no guarantee that we will follow the requirements of [Semantic Versioning](http://semver.org/).

Release numbers are also used unofficially, e.g. the name of a git branch or the version assumed in development. In these cases, we often replace `.Z` with `-dev` to indicate that this is the development version of what is eventually to become release `X.Y.0`. If necessary, we may also use `X.Y.Z-dev` to indicate the development of release `X.Y.Z`.

A git tag is assigned to official releases with the syntax `biocaml-X.Y.Z`.

An official tarball is generated for every release. The name of the tarball is `biocaml-X.Y.Z.tar.gz`, and the md5 checksum of this tarball is provided in a corresponding file named `biocaml-X.Y.Z.tar.gz.md5`. Other formats besides `tar.gz` may be provided.

## Release Checklist
Releases are permanent. A release can never be undone once a git tag is pushed and a tarball with its checksum is publicly provided. A new release must be made if even the most minor change is required. Thus, the following steps should be carefully followed when making an official release:

1. Test the code on a variety of platforms to make sure it builds correctly. For example, push to GitHub and make sure the Travis builds all succeed.

1. Update Changes file. Add a section for the release, following the syntax of previous sections. Summarize the main changes in this release since the last one. Commit the changes to this file.

1. Update OMakeroot. Set correct version in the format defined above.

1. Commit the release. Assuming the release being made is `X.Y.Z`, run

        git add OMakeroot Changes
        git commit -m "release version X.Y.Z"

1. Tag the commit

        git tag -a X.Y.Z -m "biocaml X.Y.Z"

1. Run `git push --tags` to push the commits and tag to the main repo. At this point, the release is official and cannot be undone.

1. Update biocaml.org:
    * Transfer the tarball and md5sum file to biocaml.org/downloads/.
    * Run `make doc`. Transfer the generated documentation to biocaml.org/doc/.
    * Update the Downloads and Documentation sections with information on the new release.

1. Create an opam package and push to the main [opam-repository](https://github.com/ocamlpro/opam-repository).

1. Update OMakeroot. Set version to `X.Y-dev`, where `X.Y` represents the next release being targeted. Commit this change with a message like "begin work on vX.Y". Thus, the version number in OMakeroot should be set to an official release `X.Y.Z` in exactly one commit, the one tagged as `X.Y.Z`.
