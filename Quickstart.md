# Quickstart tutorial for nvtrev2
DISCLAIMER: I haven't ran through this setup from scratch yet. If you do, any feedback is greatly appreciated. 

## Prerequisites
#### macOS
- [brew docs](https://brew.sh/)


## 1. Install NeoVim
#### Linux
```
sudo apt-get install neovim
```
- [Neovim docs [Debian]](https://github.com/neovim/neovim/blob/master/INSTALL.md#debian)
#### macOS
```
brew install neovim
```
- [Neovim docs [macOS]](https://github.com/neovim/neovim/blob/master/INSTALL.md#homebrew-on-macos-or-linux)

If you don't have brew
- Install it: https://brew.sh/
- Or check out my config with more information https://github.com/trevorhauter/macos-config/blob/main/README.md


# Clone the repo
Create a directory for our neovim config, cd into it, and clone this repo there
```
mkdir ~/.config/nvim # This is where the neovim configuration lives by default
cd ~/.config/nvim
git clone $URL . # This clones our project into the directory without the project folder
```


# Install NPM (package manager)
#### MacOS 
```
brew install node
```
Read more: https://changelog.com/posts/install-node-js-with-homebrew-on-os-x


# Install es-lint
#### Linux or MacOS
```
npm install --save-dev eslint eslint-config-airbnb
```
Read more: 
- Air bnbs eslint: https://github.com/airbnb/javascript
- Information on eslints integration with neovim: https://medium.com/@jimeno0/eslint-and-prettier-in-vim-neovim-7e45f85cf8f9


# Install nerd fonts
#### Linux
- https://www.nerdfonts.com/font-downloads
- Linux (Ubuntu specifically)
    - Install nerd font https://www.nerdfonts.com/font-downloads (I used UbuntuMono)
    - https://bytexd.com/how-to-install-nerd-fonts-on-linux/
    - Update your terminal to use the new font!
#### MacOS
```
brew install --cask font-ubuntu-mono-nerd-font
```
- NOTE: You can use whatever font you want, but I recommend a mono font (especially if you're using iterm2)
- Update the font in iterm2 to the newly downloaded font!


# Install ripgrep
#### MacOs
```
brew install ripgrep
```
#### Linux 
```
sudo apt-get install ripgrep
```
Read more: https://github.com/BurntSushi/ripgrep

# Install Packer (package manager)
#### Linux or MacOs 
```
git clone --depth 1 https://github.com/wbthomason/packer.nvim\
 ~/.local/share/nvim/site/pack/packer/start/packer.nvim
```
- Read more: https://github.com/wbthomason/packer.nvim?tab=readme-ov-file#quickstart
#### NOTE: Packer is no longer maintained. 
- An issue has been created to migrate away: https://github.com/trevorhauter/nvtrev/issues/8
- It still works great in the meantime so don't worry!



# Install the packer plugins 
```
# If this command doesn't work as expected, remove `> /dev/null 2&1` to view the full output
nvim --headless -c 'autocmd User PackerComplete quitall' -c 'PackerSync' > /dev/null 2>&1
```
          
# Install black (python autoformatter)
```
pip install black # you will need to install python if it isn't already installed
```