## What to expect
This entire repo is geared towards beginners (like me). It contains all of the info I wish I had handy when I started. Here you can see the custom re-mappings that we have done for this config, as well as some default keybindings that I find helpful to have written down. This is intended for beginners like me. I'm going to list out exactly what I wish I had on hand!

This may be obvious to some, but it wasn't for me!
You will see key bindings written in a few ways. For the custom key bindings, I'm going to write them the way that we actually write the binding in our lua config. For the generic key bindings, I'm going to write it the same way it would appear on a site like https://vimsheet.com

### Lua keybinding lingo explained
NOTE: Before we get started listing the custom bindings for this config, let's clear up some lingo! When you see a lua key binding with a capital letter, that represents another key, not the actual letter. The letters are all lower case. (For example `<C-p>` = `ctrl + p`
Alright, let's get to it!
- `<leader>` = space bar
- `<C-p>` = ctrl + p
- `<S-e>` = shift + e

## Custom key bindings for nvTrev :)
- **Telescope**
    - `<leader>pf` - telescopes fuzzy file finder. Find any file in your project!
    - `<C-p>` - telescopes git fuzzy file finder. Find any file in your project that is in git! (Only works in projects w git obv)
    - `<leader>ps` - Grep search your project, (like ctrl + shift + f in vscode or pycharm or somethin')
- **Harpoon**
    - `<leader>a` "Adds" a file to harpoon (Used for quickly switching between files)
    - `<S-e>` Pulls up the harpoon menu, allowing you to select the file you just added (or others that were added)
    - `<C-h>` Clears the harpoon list
- **Fugitive**
    - `<leader>gs` Opens git using fugitive
- **Undotree**
    - `<leader>u` Brings up "undotree" (I'm going to be honest I've never used this)
- **NvimTree**
    - `<C-n>` - Toggles nvim tree
    - `<leader>n` Opens the nvim tree if it's closed and finds the file you are in
    - `<C-t>` collapses the nvim tree recursively. 
    - `<A>` (while focusing on the nvim-tree) toggles auto-width on nvim-tree
    - `<I>` Show ignored files
- **Gitgutter**
    - `]c` Jump to next hunk
    - `[c` Jump to previous hunk

- **Unbound** (I keep this here so I can have some easy keys that I know are available)
    - `<leader>pv` - UNBOUND
    - `<C-s>` UNBOUND

## Helpful key bindings and things to remember
- I'll fill this out later for now just look at https://vimsheet.com
- `<leader>ci` Comments out the highlighted/current line in vim. (This is the default binding of the plugin nerdcommenter I believe)
- `g?` - Opens up all of the key bindings for nvim tree
- `<C-v>` - Opens up the file you have selected in nvim tree in a vertical split (this creates a new window)
- `<C-t>` - Opens the file you have selected in nvim tree in a new tab
- `ctrl+w+w` switches to the next vim window open if you have multiple open
- `"_d` - deletes text without yanking (copying) the highlighted text
- `Ctrl-w h` Move to the window on the left
- `Ctrl-w l`   " Move to the split on the right
- `<gt>` Switch to next tab
- `<gT>` Switch to previous tab
- `<2gt>` Switch to the 2nd tab (replace the # with what you want)