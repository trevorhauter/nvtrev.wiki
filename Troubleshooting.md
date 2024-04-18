# Known (and solved!) problems
- [nvim-tree icons don't work!](https://github.com/trevorhauter/nvtrev/wiki/Troubleshooting#problem-nvim-tree-icons-dont-work)


***
### Problem: nvim-tree icons don't work
-  Solution:
    - First, nerd font wasn't installed https://www.nerdfonts.com/font-downloads
    - For Ubuntu, the one I used was UbuntuMono
- Links:
    - https://vi.stackexchange.com/questions/40279/icons-are-not-showing-in-nvim-tree
    - https://bytexd.com/how-to-install-nerd-fonts-on-linux/
- Note:
    - I feel like the article did a poor job of explaining what specifically you need to do. What I did was download the ubuntu fonts from https://www.nerdfonts.com/font-downloads, then I chose "UbuntuNerdFontPropo-Regular.ttf" and put it in /usr/share/fonts/, and it worked. I'm on ubuntu if it's not obvious! There were a lot of font options and I just chose regular because I wasn't sure what to use. There is a read me included in the zip file, but it said to pick a file that wasn't present in the zip file. Maybe I'm just dumb. Anyways, hope this helped!


### Problem: Font looks weird on iterm2
- Solution: 
    - You need a font that is mono spaced
- Links:
    - https://www.reddit.com/r/webdev/comments/8darbn/weird_font_rendering_in_iterm2_on_macos/