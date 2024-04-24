## Plugin Manager
We use `Packer` as our plugin manager 'round these parts. Let me show you how we do it.

Let's say I want to install nvim-tree! (https://github.com/nvim-tree/nvim-tree.lua)

I go into my packer file (`nvim/lua/trevor_is_cool/packer.lua`) and do the following

- Add this line inside the packer function (Just look where all the other plugins are referenced)
- `use('nvim-tree/nvim-tree.lua')` I know what to put inside the brackets because I'm just using the end of the github link!
- `:w` to save the file
- `:so` to "Shout it out" and use the file as a source (idk that's what the primeagen says)
- `:PackerSync` and the plugin will install!

That's it! It's really that simple!
