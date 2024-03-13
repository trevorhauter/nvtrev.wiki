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
- You need to tell clangd where your C++ libraries are!
- I'm on linux and g++ is my compiler so I'm using that
- To find out where your libraries are... I ran this `gcc -xc++ -E -v -` And it told me where my libraries were! (near the end of the output)
- Go into your lsp.lua file and update the list of "includepath" for clangd with your files and then you can code c++. You're welcome!
You're all set! You can now use nvTrev!