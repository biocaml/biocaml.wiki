## Commit Messages
Commit messages should follow the [github recommendation](https://gist.github.com/539516). They should consist of one line that is less than or equal to 50 characters. If further explanation is needed, add a blank line followed by additional text wrapped at 72 characters.

The initial line should be written in the imperative present tense as described [here](https://gist.github.com/539516). Additionally, if the change regards (or largely regards) a single file, module, function, topic, etc., we recommend formatting the first line as in these examples:

    _oasis: add flag to optionally install docs
    Foo: define new function f
    Foo.f: change return type, no longer raises exn
    fasta-transform: add transform support to Fasta

That is, write the name of the file, module, etc., followed by a colon, then followed by the description. This keeps messages slightly shorter than for example "add flag to optionally install docs in _oasis". It also allows quickly seeing what the change primarily regards. The total line length must still be less than or equal to 50 characters. Proper sentences are not required. The first word is not capitalized and there is no closing period. However, the extended description, if any, should use complete sentences in paragraph form.


## Branches
### Active Branches
The main repository is https://github.com/biocaml/biocaml.git. In this repo, we maintain the following branches:

* master - The production version of the latest development branch, call it v-latest (currently v0.2). The v-latest branch gets merged into master periodically when it is felt that v-latest is reasonably stable. Thus, the master branch is the somewhat stable version of the latest development branch (_completely_ stable versions are represented by a tagged release). In contrast, v-latest may be undergoing arbitrarily complex changes.

* v0.2 - The master branch for version 0.2. Main enhancements over v0.1 are: porting from Batteries to Core, and the Transform module. This is the currently active development branch where virtually all code should be pushed to.

### Sub-Branches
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


### Inactive branches
The branches below should no longer be touched except for minor feature enhancements or bug fixes. If at all possible, feature enhancements especially should go to an active branch above.

* v0.1 - The master branch for version 0.1.