# Validators

## Creating your own validators

It is possible to quickly write your own validators. You need to create a function with a signature that matches `mkcommit.model.ValidatorClosure`, so a function that returns another function, where the inner function accepts a string and returns a boolean. Quick example:

```python
from mkcommit.model import Validator
import re


def matches(pattern: str) -> Validator:
    def _v(msg: str) -> bool:
        if re.match(pattern, msg):
            return True
        else:
            return False
    return _v
```

The above is the implementation of the `matches` validator.

You can declare validators directly within your `*.mkcommit.py` file or import them from somewhere else.
