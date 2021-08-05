# Install

## Fonts

Nerd fonts are fonts that contain thousands of useful glyphs. Using one will
make everything prettier. I highly recommend using one and this repository
contains configuration that will probably break without a NF.
If you don't know which one to use, FiraCode is a good start.

[Download a Nerd Font](https://www.nerdfonts.com/font-downloads).

## WSL

By default, this configuration should be cloned in `~/.config`. [This can be
changed](#changing-the-repositorys-location).

Run the following commands.

```zsh
sudo apt update
sudo apt upgrade
sudo apt install zsh unzip
  
chsh -s /bin/zsh $user_linux

# Set up your SSH stuff if necessary
# https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh

git clone git@github.com:$github_username/.config --recursive
cd .config

# Zsh only looks for `~/.zshenv`
ln -s $(pwd)/zsh/.zshenv ~/.zshenv

curl -L -o nvim.appimage https://github.com/neovim/neovim/releases/download/v0.5.0/nvim.appimage
chmod u+x nvim.appimage
mkdir -p ~/.local/bin/
mv nvim.appimage ~/.local/bin/nvim

# Clipboard provider for WSL, used by nvim
# https://github.com/neovim/neovim/wiki/FAQ#how-to-use-the-windows-clipboard-from-wsl
curl -sLo/tmp/win32yank.zip https://github.com/equalsraf/win32yank/releases/download/v0.0.4/win32yank-x64.zip
unzip -p /tmp/win32yank.zip win32yank.exe > /tmp/win32yank.exe
chmod +x /tmp/win32yank.exe
mv /tmp/win32yank.exe ~/.local/bin/win32yank.exe
```

### Changing the repository's location

This repository's default folder is `$HOME/.config`. If you want to put it
elsewhere, you must edit `zsh/.zshenv` to point to the correct folder. Change
this line:

```zsh
export XDG_CONFIG_HOME="$HOME/.config"
```

## SSH

To start up the ssh agent with the shell, you can add these two lines to
`zsh/.zshrc`:

```zsh
eval $(ssh-agent -s) > /dev/null
ssh-add ~/.ssh/your_private_key 2> /dev/null
```

## wsl.conf

Optionally, [the Windows %PATH% can be removed from the linux
$PATH](https://stackoverflow.com/a/63195953/12474293). Some programs will slow
down massively when they try to parse the folders in `$PATH`. The downside of
doing this is that Windows programs (such as `explorer.exe`) can't be used
inside WSL. `/etc/wsl.conf` is the file containing the configuration of WSL
itself, this is where this option can be set. This repository contains a file
we can symlink:

```zsh
cd ~/.config
sudo ln -sf $(pwd)/wsl.conf /etc/wsl.conf
```