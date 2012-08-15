The directory structure of the biocaml code repository is described here.

`biocaml` - root directory

* `INSTALL` - installation instructions

* `README.md` - main readme file for end-users. Written in github's flavor of markdown syntax.

* `LICENSE` - never change this

* `Changes` - release notes. Each release should have a new section added here detailing changes since the previous release.

* `src` - all source code goes here

  * `lib` - root of the library API
     * `biocaml_foo.ml[i]` - signature and implementation of module Biocaml_foo
     * `biocaml.ml` - manually packs modules into top-level Biocaml module. Simply renames all modules Biocaml_foo to Foo
     * `biocaml_internal_foo.ml[i]` - signature and implementation of modules intended for internal use only. Clients should not use these, and they are not packed into the Biocaml_internal_pervasives module instead of into Biocaml.
     * `biocaml_internal_pervasives.ml[i]` - standard library to use internally within Biocaml. It opens Core.Std and adds some features we would like to use across our code. All biocaml_foo.ml files should start with `open Biocaml_internal_pervasives`.

  * `app` - command line applications. Each file here corresponds to a compiled command line application.

  * `tests` - unit tests.
     * `test_foo.ml` - each such file contains tests for module `Foo`
     * `main.ml` combines tests for all individual modules into an overall test suite
     * `data` contains test data files needed by above tests

  * `lwt_tests` - tests for the optional lwt-compatible functionality of biocaml

  * `etc` - configuration files. Various files needed by the build system go here. This directory is under `src` because these files are used to generate other files.
