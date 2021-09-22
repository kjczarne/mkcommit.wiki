# mkcommit

## Installation

If you have Python set up, you're good to go. Run `pip install mkcommit` and you're done.

## Usage

- Run `mkcommit` to generate a Git commit message and commit changes (calls `git commit -m` underneath).
- Run `mkcommit -s` to generate a Git commit message and print it to standard output.
- Run `mkcommit -c` to generate a Git commmit message and copy it to your clipboard.

Check out the [README](https://github.com/kjczarne/mkcommit/blob/master/README.md) for quickstart configuration info.

## ToC

- [Configuration](https://github.com/kjczarne/mkcommit/wiki/Configuration) - describes how to create and manage Python config files.
- [Validators](https://github.com/kjczarne/mkcommit/wiki/Multiple-Selection) - lists all available validators, how to use them and how to create your own.
- [Multiple Selection](https://github.com/kjczarne/mkcommit/wiki/Multiple-Selection) - describes how to handle `Keyword` lists and other arbitrary objects with `CommaSeparatedList`.
- [Suites](https://github.com/kjczarne/mkcommit/wiki/Multiple-Selection) - describes how to prepare your own reusable suites that can be shared between projects. Also describes how to use the built-in `semantic` suite.
- [Using Editors](https://github.com/kjczarne/mkcommit/wiki/Multiple-Selection) - prototypical functionality of triggering editors while editing longer commit messages
