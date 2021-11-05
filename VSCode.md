# Using `mkommit` in Visual Studio Code

[Visual Studio Code](https://code.visualstudio.com/) is a brilliant open-source code editor with a multitude of plugins.

VSCode allows you to configure _tasks_, small reusable commands that can be triggered _by the editor_. This way instead of typing commands every single time, you can simply do `Ctrl+Shift+P -> Run Task -> mkcommit`. On Mac, that would be `Ctrl+Shift+P -> Run Task -> mkcommit`.

You can add `mkcommit` commands as VSCode tasks in your projects. Open your `.vscode/tasks.json` and add the following to the task list:

```json
{
    "label": "mkcommit - generate message and commit",
    "command": "mkcommit",
    "type": "shell",
    "args": [],
    "presentation": {
        "echo": true,
        "reveal": "always",
        "focus": true,
        "panel": "shared",
        "showReuseMessage": true,
        "clear": false
    }
},
{
    "label": "mkcommit - generate message and copy",
    "command": "mkcommit",
    "type": "shell",
    "args": ["-c"],
    "presentation": {
        "echo": true,
        "reveal": "always",
        "focus": true,
        "panel": "shared",
        "showReuseMessage": true,
        "clear": false
    }
}
```

If you're working in workspaces where the Git repo you wish to operate on is in a subfolder, you will need to tell VSCode to change working directory for the task. Imagine the following folder structure:

```plaintext
workspace
|
|-> repo_a
|   |
|   |-> .git
|   |-> .mkcommit.py
|   |-> ...
|
|-> repo_b
    |
    |-> .git
    |-> .mkcommit.py
    |-> ...
```

The recommended way is to either use the `copy` behavior with `-c` and use the Git panel in VSCode or create an explicit task for each repository:

```json
{
    "label": "mkcommit - repo_a",
    "command": "mkcommit",
    "type": "shell",
    "args": [],
    "presentation": {
        "echo": true,
        "reveal": "always",
        "focus": true,
        "panel": "shared",
        "showReuseMessage": true,
        "clear": false
    },
    "options": {
        "cwd": "./repo_a"
    }
},
{
    "label": "mkcommit - repo_b",
    "command": "mkcommit",
    "type": "shell",
    "args": [],
    "presentation": {
        "echo": true,
        "reveal": "always",
        "focus": true,
        "panel": "shared",
        "showReuseMessage": true,
        "clear": false
    },
    "options": {
        "cwd": "./repo_b"
    }
},
```

Note from the author: personally, I mostly use `-c` flag in VSCode and then I `Ctrl+Shift+G G` to the Git Panel and use `Tab` and `Shift + Tab` to walk around. When I'm ready I paste in the message and commit my changes.
