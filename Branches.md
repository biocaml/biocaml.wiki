## Active Branches
The main repository is https://github.com/biocaml/biocaml.git. In this repo, we maintain the following branches:

* master - The production version of the latest development branch, call it v-latest (currently v0.2). The v-latest branch gets merged into master periodically when it is felt that v-latest is reasonably stable. Thus, the master branch is the somewhat stable version of the latest development branch (_completely_ stable versions are represented by a tagged release). In contrast, v-latest may be undergoing arbitrarily complex changes.

* v0.2 - The master branch for version 0.2. Main enhancements over v0.1 are: porting from Batteries to Core, and the Transform module. This is the currently active development branch where virtually all code should be pushed to.

## Sub-Branches
Git doesn't formally have a concept of sub-branches, but we use the term to refer to a branch that is based off of another branch. This arises for various reasons.

Developers may prefer not to push directly to the latest development branch, call it v-latest, especially when making large changes. In this case, we recommend you create a person branch called v-latest-username. (Or alternatively, you can work on your own fork, which is actually the github recommended way. In this case you're still working on the v-latest branch but in a different repo.)

You may also want to create feature specific branches before merging into v-latest. In this case, we recommend creating a branch called v-latest-feature.

In general, we recommend topic specific branches be prefixed with the name of the branch they are meant to track, and that you use the --track option when creating the branch. So the general recommendation for creating branches is:

    git checkout mainbranch
    git branch --track mainbranch-subbranch

This is mainly relevant for long-lived branches that you plan to push to the central repo. You might prefer shorter names for short-lived branches that are only in your working copy.

You can make the --track option the default by adding this to your ~/.gitconfig file:

    [branch]
        autosetupmerge = always


## Inactive branches
The branches below should no longer be touched except for minor feature enhancements or bug fixes. If at all possible, feature enhancements especially should go to an active branch above.

* v0.1 - The master branch for version 0.1.