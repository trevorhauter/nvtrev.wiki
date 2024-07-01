#### NOTE: If you are on mac, I strongly recommend you use iterm2 for this config. You can see my use case below
- https://github.com/trevorhauter/macos-config


# Quickstart tutorial for nvtrev


# Install NeoVim
#### Linux
```
sudo apt-get install neovim
```
- Read more: https://github.com/neovim/neovim/blob/master/INSTALL.md#debian
#### MacOS
```
brew install neovim
```
- Read more: https://github.com/neovim/neovim/blob/master/INSTALL.md#homebrew-on-macos-or-linux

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


# Install Packer (package manager)
#### Linux or MacOs 
```
git clone --depth 1 https://github.com/wbthomason/packer.nvim\
 ~/.local/share/nvim/site/pack/packer/start/packer.nvim
```
- Read more: https://github.com/wbthomason/packer.nvim?tab=readme-ov-file#quickstart
#### NOTE: Packer is no longer maintained. An issue has been created to migrate away: https://github.com/trevorhauter/nvtrev/issues/8


# Install the packer plugins 
#### NOTE: This is currently less than ideal and will be fixed. But this works!
- Open the packer file in nvim `nvim ~/.config/nvim/lua/trev_is_cool/packer.lua`
- "Source" the file `:so`
- Install your packages! `:PackerSync`
- If you get an error opening neovim because it's searching packages you can do this...
    - `mv ~/.config/nvim ~/.config/nvim-temp` Rename neovim directory
    - `nvim ~/.config/nvim-temp/lua/trev_is_cool/packer.lua` Open your temp dir
    - Run `:so` to source the file and then `:PackerSync` to install all of the plugins
    - `:qa!` Quit neovim
    - `rm -rf ~/.config/nvim` Remove the old dir
    - `mv ~/.config/nvim-temp ~/.config/nvim` Rename neovim directory to original name
    - Relaunch neovim. You should be good to go. I need to fix the default behavior for this...
          
# Install black (python autoformatter)
```
pip install black # you will need to install python if it isn't already installed
```

### If you are going to program C++
- I had to add `export CPLUS_INCLUDE_PATH=/usr/include/c++/9:/usr/include/x86_64-linux-gnu/c++/9` to my bashrc. You may not need to. Also, make sure you update the # with your C++ version. `g++ --version` (if you're on linux)
- https://github.com/neovim/nvim-lspconfig/issues/1162#issuecomment-1574688719