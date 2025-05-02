## MAPPINGS CUSTOMIZATION

Mappings can be customized by `mappings` key in the plugin options

```lua
  {
    mappings = {
      dialog = { ... },
      panel = { ... },
      patcher = { ... },
      picker = { ... },
      previewer = { ... },
    }
  }
```

every UI component can have mappings for `normal`, `insert` and `visual` mode, Below is an example of setting up new mapping in `normal` mode for picker component

```lua
  {
    mappings = {
      picker = {
        n = {
          ["<C-y>"] = require("assistant.actions").close_current
        }
      },
    }
  }
```

For left hand side of the mapping you can either pass an `action` or a `function` which will get invoke on key press. You can also explore builtin actions [here](https://github.com/A7Lavinraj/assistant.nvim/blob/main/lua/assistant/actions.lua)

## COMMANDS CUSTOMIZATION

By default assistant comes with general commands for `cpp` and `python` files. Below are the snippets for `cpp` and `python` command:

```lua
-- interpreted languages do not compile
-- shell command to run python code: python3 code.py

  {
    python = {
        extension = 'py',
        template = nil,
        compile = nil,
        execute = {
            main = 'python3',
            args = { '$FILENAME_WITH_EXTENSION' },
        },
    },

-- shell command to compile c++ code: g++ code.cpp -o code
-- shell command to execute c++ code: ./code

    cpp = {
        extension = 'cpp',
        template = nil,
        compile = {
            main = 'g++',
            args = { '$FILENAME_WITH_EXTENSION', '-o', '$FILENAME_WITHOUT_EXTENSION' },
        },
        execute = {
            main = './$FILENAME_WITHOUT_EXTENSION',
            args = nil,
        },
    },
  }
```

If we compare the shell commands written in comments and lua snippet, we can easily write another command for rust files as follows:

```lua
-- shell command to compile rust code: rustc code.rs
-- shell command to execute rust code: ./code

  {
    rust = {
        extension = 'rs',
        template = nil,
        compile = {
            main = 'rustc',
            args = { '$FILENAME_WITH_EXTENSION' },
        },
        execute = {
            main = './$FILENAME_WITHOUT_EXTENSION',
            args = nil,
        },
    },
  }
```