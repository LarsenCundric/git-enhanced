# git-enhanced

> Install all git power tools at once. One package, four superpowers.

`git-enhanced` is a meta-package -- it has no code of its own. It simply installs four standalone git CLI tools as dependencies so you can get them all with a single command.

## Install

```sh
npm install -g git-enhanced
```

This installs all of the following tools as global commands:

## Included tools

| Command | Package | What it does |
|---|---|---|
| `git who` | [git-who-cli](https://npmjs.com/package/git-who-cli) | Find who knows a file or codebase best |
| `git standup` | [git-standup-cli](https://npmjs.com/package/git-standup-cli) | What did I do yesterday? |
| `git nuke` | [git-nuke-cli](https://npmjs.com/package/git-nuke-cli) | Delete a branch everywhere |
| `git undo` | [smart-git-undo](https://npmjs.com/package/smart-git-undo) | Smart undo for any git operation |

## Or install individually

Each tool is its own standalone package. Install only what you need:

```sh
npm install -g git-who-cli
npm install -g git-standup-cli
npm install -g git-nuke-cli
npm install -g smart-git-undo
```

## License

MIT
