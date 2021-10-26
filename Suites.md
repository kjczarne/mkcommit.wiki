# Suites

You can define and even propose new suites to be incorporated into `mkcommit`. We provide e.g. the _semantic commits_ suite by default.

## Using Semantic Commits

The most basic example creates a default short commit message which consists of `{keywords}({scope}): {message}`, e.g. `feat: blah blah` or `fix(some scope): blah blah`.

```python
from mkcommit import CommitMessage, to_stdout
from mkcommit.suites import semantic

def commit():
    return CommitMessage(semantic.default_short(), semantic.default_long())

if __name__ == "__main__":
    to_stdout(commit())
```

You can mix and match with the building blocks, for example a message with longer length allowed:

```python
from mkcommit import CommitMessage, to_stdout, CommaSeparatedList, ask
from mkcommit.validators import max_len
from mkcommit.suites import semantic

def commit():
    keywords = CommaSeparatedList(*semantic.ask_keywords())
    short = ask("Short commit message: ", check=max_len(70))

    return CommitMessage(
        f"{keywords}: {short}"
    )

if __name__ == "__main__":
    to_stdout(commit())
```

## Creating and Proposing Suites

When you want to propose a new suite, open a GitHub issue. In general a suite should define two functions:

- `default_short` - to generate a default short message with the guidelines fully compliant with the suite.
- `default_long` - to generage a default long message.

Intermediate functions should follow the pattern of cross-calling `ask` at some point. For example from our own `semantic` module:

```python
ask_keywords = lambda: ask(
    "Select one or more keywords applicable (use TAB): ",
    one_or_more=semantic_commit_keywords
)

ask_scope = lambda: ask(
    "(Optional) provide change scope: "
)

ask_short_commit_msg = lambda: ask(
    "Provide the short commit msg, max 55 characters long: ",
    check=max_len(55)
)
```
