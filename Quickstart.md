Wanna get nvTrev up and running on your machine? It's easy! Here's how...

DISCLAIMER: These instructions are specifically what I did on my ubuntu machine. Some variation may apply. I will update this later to make this more resilient 

### Instructions
- Clone this directory into your nvim config location (for me it's ~/.config/nvim)
- Install NeoVim https://github.com/neovim/neovim/blob/master/INSTALL.md#debian
- Install Packer (package manager) https://github.com/wbthomason/packer.nvim?tab=readme-ov-file#quickstart
- Install the packer plugins 
    - Open the packer file in nvim `nvim ~/.config/nvim/lua/trev_is_cool/packer.lua`
    - "Source" the file `:so`
    - Install your packages! `:PackerSync`

### If you are going to program C++
- I had to add `export CPLUS_INCLUDE_PATH=/usr/include/c++/9:/usr/include/x86_64-linux-gnu/c++/9` to my bashrc. You may not need to. Also, make sure you update the # with your C++ version. `g++ --version` (if you're on linux)
- https://github.com/neovim/nvim-lspconfig/issues/1162#issuecomment-1574688719