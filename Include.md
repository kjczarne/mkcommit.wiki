# Include

Suites provide great opportunity to share configuration however they are meant to be general enough so that a particular pattern can be used in different projects/teams/companies. What if you want to reuse the **exact same** configuration for multiple repositories you're managing?

Well, in such case you can use the `include` function:

```python
from mkcommit import to_stdout, include

commit, on_commit = include("https://raw.githubusercontent.com/kjczarne/mkcommit/master/test/res/example.semantic.mkcommit.py")

if __name__ == "__main__":
    to_stdout(commit())
```

This way in each repository you own you can use the exact same implementation of `commit` and `on_commit` functions just by referencing an existing config hosted somewhere online.

## How it works

The implementation of this is pretty simple:

1. First `mkcommit` will look for a local cache of config files that have already been downloaded before in `.mkcommit-cache` at the root of your repo.
2. If `.mkcommit-cache` folder doesn't exist it will be created.
3. Then, `mkcommit` will download the file referenced with the URL used as the argument to the `include` function.
4. The downloaded file will be saved in `.mkcommit-cache` named with a hash digest and a map will be created (`configs.yaml`) that will point all future calls to `include` to the appropriate local copy of the file. **This way the file will be downloaded only once and cached locally until you delete the `.mkcommit-cache` folder**.
5. `include` after downloading the `*.mkcommit.py` file will load it as a Python module and look up the implementations of `commit` and `on_commit` functions. `on_commit` is optional, since not everyone uses hooks.
6. The loaded functions will behave just like original implementations they come from.

## Custom CA Certificate

Many companies and individuals use custom Central Authority certificate to sign their TLS certificates for Git servers. If this is the case for you, you can feed the path to the CA certificate chain to be used into a `cert` keyword argument in a call to `include` function:

```python
commit, on_commit = include("https://example.com/mkcommit.py", cert="/path/to/cacert.pem")
```
