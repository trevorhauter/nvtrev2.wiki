# Quickstart tutorial for nvtrev2
DISCLAIMER: I haven't ran through this setup from scratch yet. If you do, any feedback is greatly appreciated. If you run into any issues, check out [[Troubleshooting]].

## Prerequisites
#### macOS
- [brew](https://brew.sh/)

# 1. Install NeoVim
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

# 2. Clone the repo
Create a directory for nvtrev2, cd into it, and clone this repo there
```
mkdir ~/.config/nvim # This is where the neovim configuration lives by default
cd ~/.config/nvim
git clone $URL . # This clones our project into the directory without the project folder
```


# 3. [optional] Install NPM (package manager)
#### Linux
```
???
```
- Need to fill this part out.
#### macOS 
```
brew install node
```
- [Read more about node-js with homebrew on mac](https://changelog.com/posts/install-node-js-with-homebrew-on-os-x)


# 4. Install es-lint (requires node)
UPDATE: Yeah we shouldn't be installing eslint here! The linter language server is installed automatically by the config, but you should really install eslint locally for each project that uses it (I think). So this step will probably be removed. There is also handling for prettier, but I am not showing that here as I don't think we should be installing this globally. 
If you want to just install this anyways, it won't cause any harm.
#### Linux or macOS
```
npm install --save-dev eslint eslint-config-airbnb
```
Read more: 
- [Air bnb javascript style guide](https://github.com/airbnb/javascript)
- [Read about eslints integration with neovim](https://medium.com/@jimeno0/eslint-and-prettier-in-vim-neovim-7e45f85cf8f9)


# 5. Install nerd fonts
#### Linux
- https://www.nerdfonts.com/font-downloads
- Linux (Ubuntu specifically)
    - Install nerd font https://www.nerdfonts.com/font-downloads (I used UbuntuMono)
    - Copy the file into your fonts folder
        - `cp ~Downloads/UbuntuMono.zip ~/.local/share/fonts/`
        - If the directory doesn't exist... `mkdir ~/.local/share/fonts`
        - Unzip the file... `unzip ~/.local/share/fonts/UbuntuMono.zip`
    - https://bytexd.com/how-to-install-nerd-fonts-on-linux/
    - Update your terminal to use the new font!
#### macOS
```
brew install --cask font-ubuntu-mono-nerd-font
```
- NOTE: You can use whatever font you want, but I recommend a mono font (especially if you're using iterm2)

You will want to update your terminal to use the newly downloaded font.

# 6. Install ripgrep
#### Linux 
```
sudo apt-get install ripgrep
```
#### macOS
```
brew install ripgrep
```
[Learn more about ripgrep](https://github.com/BurntSushi/ripgrep)
          
# 7. Install gnu-sed
#### Linux
Might not need to do this

#### macOS
```
brew install gnu-sed
```

# 8. [optional] Install black (python autoformatter)
```
pip install black # you will need to install python if it isn't already installed
```
# 9. [optional] Install StyLua
#### macOS
```sh
brew install stylua
```
# 10. [optional] Install clang-format
#### macOS
```sh
brew install clang-format
```