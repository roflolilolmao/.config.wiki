# Zsh configuration

- Customize the prompt by running `p10k configure`.
- Define aliases in `zsh/aliases.zsh`.

You can do anything you want and there are plugins. Use your favorite search engine or [open an issue](https://github.com/roflolilolmao/.config/issues/new/choose) to ask for help, maybe I can. :-)

## Some awesome tools

- [ripgrep](https://github.com/BurntSushi/ripgrep)
- [fd](https://github.com/sharkdp/fd)
- [bat](https://github.com/sharkdp/bat)
- [lsd](https://github.com/Peltoche/lsd)

These programs replace `grep`, `find`, `ls` and `cat`. They are very awesome and can be installed easily with the [Rust](https://www.rust-lang.org/) toolchain. You can also install them using your package manager but compiling them using `Rust` works every time, everywhere.

Here is how to install `Rust` and the programs:

```zsh
# Use the first option when asked
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

cargo install ripgrep
cargo install fd-find
cargo install lsd
cargo install --locked bat
```