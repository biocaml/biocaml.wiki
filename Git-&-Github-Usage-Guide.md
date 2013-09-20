## Commit Messages
Commit messages should follow the [github recommendation](https://gist.github.com/539516). They should consist of one line that is less than or equal to 50 characters. If further explanation is needed, add a blank line followed by additional text wrapped at 72 characters.

The initial line should be written in the imperative present tense as described [here](https://gist.github.com/539516). Additionally, if the change regards (or largely regards) a single file, module, function, topic, etc., we recommend formatting the first line as in these examples:

`_oasis: add flag to optionally install docs`  
`Foo: define new function f`  
`Foo.f: change return type, no longer raises exn`  
`fasta-transform: add transform support to Fasta`

That is, write the name of the file, module, etc., followed by a colon, then followed by the description. This keeps messages slightly shorter than for example "add flag to optionally install docs in _oasis". It also allows quickly seeing what the change primarily regards. The total line length must still be less than or equal to 50 characters. Proper sentences are not required. The first word is not capitalized and there is no closing period. However, the extended description, if any, should use complete sentences in paragraph form.


## Branches
The main repository is https://github.com/biocaml/biocaml.git and development is done on the `master` branch.

## Identity
Please be sure you have `git` configured to identify you correctly. Your name should be set to your real name and a valid permanent email address should be set. Run `git config -l` to see your settings.
