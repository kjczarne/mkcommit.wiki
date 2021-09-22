# Configuration

## Configuration files

Configuration files are simple Python scripts that should be named:

- either `*.mkcommit.py`, where `*` is any Python-compliant name
- or `.mkcommit.py` (recommended when you inted to use a single file per repo)

You can place those files:

- either at the root of the repository - all matching files will be globbed and displayed as a selectable list
- or in an `.mkcommit` subfolder - if `.mkcommit` folder exists, it will be the only folder to be searched and all matching files will be displayed in a selectable list.

## Default patterns

A built-in _semantic commit_ suite can be used:

```python
from mkcommit import CommitMessage, to_stdout
from mkcommit.suites import semantic

c = CommitMessage(semantic.default_short())

if __name__ == "__main__":
    to_stdout(c)
```

Put this at the root of your repo or in any of the supported locations.

## Custom configuration

If you need to define your own keywords and commit message template you can use `mkcommit`'s building blocks:

```python
from mkcommit import Keyword, CommitMessage, ask, to_stdout

keywords = [
    Keyword(
        "feat",
        "New feature"
    ),
    Keyword(
        "fix",
        "Bugfix"
    ),
]

keyword = ask("Keyword", one_of=keywords)
ticket_number = ask("Ticket number")
first_line = ask("Short commit message")
extended_message = ask("Long commit message")

c = CommitMessage(
    f"[{ticket_number}] {keyword.keyword}: {first_line}",
    extended_message
)

if __name__ == "__main__":
    to_stdout(c)
```

The above example shows a treasure-trove of configuration options:

- `Keyword` - can be used to create selection lists of keywords
- `ask` - the main prompt function using `InquirerPy` at the back-end. It consists of the following modes:
  - Bare - e.g. `ask("blah")` asks for direct textual input.
  - `one_of` - asks the user to select one value from a list.
  - `one_or_more` - asks the user to select at least one value from a list.
  - `yes_no` - asks the user a yes/no question.
- `CommitMessage` - consists of two fields, the first one is the first-line commit message that will appear directly in `git log` and the second field is an extended commit message (usually optional).
- `to_stdout(c)` at the very end specifies the default behavior when the script is ran directly instead of with `mkcommit`. This is optional if you only intend to use the `mkcommit` command and do not wish to ever trigger the script directly.
