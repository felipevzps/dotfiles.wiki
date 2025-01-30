Welcome to my dotfiles!

### Table of Contents
1. Structure
2. Installation
3. Arch Linux (Hyprland)
4. Cheat Sheet
    * Tmux
    * Neovim

### Structure

Here's a high-level overview of the repository structure:

```bash
dotfiles/
├── arch/               # config for Arch Linux (Hyprland)
├── bash/               # bash config
├── nvim/               # Neovim config
├── obsidian/           # Obsidian config and templates
├── ssh/                # SSH config
├── tmux/               # Tmux config
└── README.md           
```

### Installation

1. Clone the repository

```bash
cd ~/

git clone https://github.com/felipevzps/dotfiles.git
```

2. Download dependencies
```bash
cd ~/

# tpm for tmux
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

# ripgrep for telescope (nvim) - read the docs#
https://github.com/BurntSushi/ripgrep
```

3. Create symbolic links to the configuration files
```bash
cd ~/

# symlink .bashrc
ln -s ~/dotfiles/bash/.bashrc ~/.bashrc

# symlink .tmux.conf
ln -s ~/dotfiles/tmux/.tmux.conf ~/.tmux.conf
# load tmux
tmux source-file ~/.tmux.conf

# symlink .config/nvim
ln -s ~/dotfiles/nvim ~/.config/nvim
# load nvim and install plugins
nvim
:Lazy install

# symlink .ssh/config
ln -s ~/dotfiles/ssh/config ~/.ssh/config
```
