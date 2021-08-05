# Submodules

> Consider using Git submodules as you start to add 3rd party frameworks, scripts, and plugins. Submodules make managing dotfile dependencies so much easier.
> [dotfile.github.io](https://dotfiles.github.io/tips/)

Submodules are a clean and efficient way to manage plugins. They are usable for both nvim and zsh plugins.

[git's documentation](https://git-scm.com/book/en/v2/Git-Tools-Submodules)

# Cheat sheet

Add a plugin for nvim:

```zsh
git submodule add git@github.com:nvim-treesitter/nvim-treesitter.git nvim/pack/plugins/start/nvim-treesitter
```

Add a plugin for zsh:

```zsh
git submodule add git@github.com:Tarrasch/zsh-bd.git zsh/plugins/zsh-bd
```

Update submodules:

```zsh
git submodule update --remote
```