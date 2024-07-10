# Known (and solved!) problems
- [nvim-tree icons don't work!](#problem-nvim-tree-icons-dont-work)
- [font looks strange on iterm2](#problem-font-looks-weird-on-iterm2)
- [Problems with C++ LSP](#problems-with-c-lsp)
- [Problems with Java LSP](#problems-with-java-lsp)


***
### Problem: nvim-tree icons don't work
-  Solution:
    - Linux (Ubuntu specifically)
        - First, nerd font wasn't installed https://www.nerdfonts.com/font-downloads
        - For Ubuntu, the one I used was UbuntuMono
    - MacOS
        - Nerd fonts can be installed with Brew!
        - https://techviewleo.com/install-nerd-fonts-on-linux-macos/
- Links:
    - https://vi.stackexchange.com/questions/40279/icons-are-not-showing-in-nvim-tree
    - https://bytexd.com/how-to-install-nerd-fonts-on-linux/

### Problem: Font looks weird on iterm2
- Solution: 
    - You need a font that is mono spaced
- Links:
    - https://www.reddit.com/r/webdev/comments/8darbn/weird_font_rendering_in_iterm2_on_macos/

### Problems with C++ LSP
- I had to add `export CPLUS_INCLUDE_PATH=/usr/include/c++/9:/usr/include/x86_64-linux-gnu/c++/9` to my bashrc. You may not need to. Also, make sure you update the # with your C++ version. `g++ --version` (if you're on linux)
- https://github.com/neovim/nvim-lspconfig/issues/1162#issuecomment-1574688719

### Problems with Java LSP
- Okay, this is pretty crappy, but basically you need to make sure you link to your language server in `after/plugin/java.lua`. If you don't know where the path is, open a java file, type `:LspInfo`, and copy the path found in there. You're welcome.