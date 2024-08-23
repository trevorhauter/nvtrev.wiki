## What to expect
NOTE: This is still a work in progress!


Here you can see the custom re-mappings that we have done for this config, as well as some default keybindings that I find helpful to have written down. I have not changed many (if any) default vim bindings. Custom bindings refers to bindings set by plugins, or remaps I have made for those specific plugins.

For a quick, and probably better overview of vims default bindings, check out this resource: https://vimsheet.com

## Lua keybinding legend
- `<leader>` = space bar

## Custom key bindings for nvTrev :)
- **Fugitive**
    - `<leader>gs` Opens git using fugitive

- **Gitgutter**
    - `]c` Jump to next hunk
    - `[c` Jump to previous hunk

- **Harpoon**
    - `<leader>a` "Adds" a file to harpoon (Used for quickly switching between files)
    - `shift+e` Pulls up the harpoon menu, allowing you to select the file you just added (or others that were added)
    - `ctrl+h>` Clears the harpoon list

- **lsp-zero**
    - https://lsp-zero.netlify.app/v4.x/autocomplete.html

- **nerdcommenter**
    - `<leader>ci` Comments/uncomments the highlighted/current line in vim

- **NvimTree**
    - `ctrl+n` - Toggles nvim tree
    - `<leader>n` Opens the nvim tree if it's closed and finds the file you are in
    - `ctrl+t` collapses the nvim tree recursively. 
    - `ctrl+a` toggles auto-width on nvim-tree
    - `shift+i` Show ignored files
    - `m` Mark a file (for an action to be performed on)
    - `bmv` Move marked files!
    - `g?` - When nvim tree is focused, open a legend of all keybindings for nvim tree!

- **SymbolsOutline**
    - `ctrl+s` Open symbols outline on right pane

- **Telescope**
    - `<leader>pf` - telescopes fuzzy file finder. Find any file in your project!
    - `ctrl+p` - telescopes git fuzzy file finder. Find any file in your project that is in git! (Only works in projects w git obv)
    - `<leader>ps` - Grep search your project, (like ctrl + shift + f in vscode or pycharm or somethin')

- **Undotree**
    - `<leader>u` Brings up "undotree" (I'm going to be honest I've never used this)

- **vim-matchup**
    - `g%` Switch between the corresponding tag/elements

- **vim-surround**
    - Honestly you're best off looking at this https://github.com/tpope/vim-surround

- **vim-wiki**
    - `<leader>ww` - Open vim-wiki!
    - `ctrl+<leader>` - Check a checkbox in vim-wiki
    - `tab` - Go to next wiki link
    - `shift+tab` - Go to previous wiki link
    - `gll` - Increase the indentation of a list item
    - `glh` - Decrease the indentation of a list item
    - `<leader>wr` - Rename current wiki file

- **Unbound** (I keep this here so I can have some easy keys that I know are available)
    - `<leader>pv` - UNBOUND

## Helpful key bindings and things to remember
- I'll fill this out later for now just look at https://vimsheet.com
- `ctrl+v` - Opens up the file you have selected in nvim tree in a vertical split (this creates a new window)
- `ctrl+t` - Opens the file you have selected in nvim tree in a new tab
- `ctrl+w+w` switches to the next vim window open if you have multiple open
- `"_d` - deletes text without yanking (copying) the highlighted text
- `ctrl+w h` Move to the window on the left
- `ctrl+w l`   " Move to the split on the right
- `gt` Switch to next tab
- `gT` Switch to previous tab
- `2gt` Switch to the 2nd tab (replace the # with what you want)