# longhand-keymaps

Keymap schemes for [Longhand](https://github.com/smartcub/longhand): each file
here changes many of Longhand's keys at once.

| Scheme | Use it with |
|:--|:--|
| [`vscode.json`](vscode.json): VS Code's keys, where a terminal can carry them | `:Longhand keymap smartcub/longhand-keymaps/vscode` |
| [`longhand.json`](longhand.json): Longhand's own keys, every action | a starting point for a scheme of your own |

`:Longhand keymap default` goes back to Longhand's own keys. A scheme takes
effect when Neovim starts again, and your own keys (`keys` in `SETTINGS`) stay
above it. See [Keymap schemes](https://github.com/smartcub/longhand/blob/main/docs/reference.md#keymap-schemes)
in Longhand's manual.

## A scheme of your own

Copy `longhand.json`, keep the lines you change, delete the rest, and give it
a `name`. Then `:Longhand keymap ~/my-keys.json`, or put it in a repository of
your own and use `:Longhand keymap owner/repo/name`.

```jsonc
{
  "format": 1,
  "name": "Mine",
  "keys": {
    "search.grep": "<leader>rg",               // another key
    "code.format": ["<leader>cf", "<M-F>"],    // two keys
    "edit.undo_tree": false                    // no key
  }
}
```

A scheme is JSON, with `//` and `/* */` comments allowed: data only, so
nothing in it can run. JSON allows no comma after the last entry. An action
Longhand does not have, or a value that is not a key, is named and left out.

This repository holds scheme files only. It is not a Neovim plugin: do not
install it with a plugin manager.

## License

MIT
