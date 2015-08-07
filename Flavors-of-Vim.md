vim or neovim?
---------------------------------------
[neovim](https://github.com/neovim/neovim) is very stable now and I don't have problems with any of the plugins in this repo.  It's also got some awesome new stuff like `:terminal`.  Give it a try unless something prevents you.  It's also a better community (one guy controls the old `vim` repo, and it's still got hacks in it for CPUs that don't exist anymore!


plugin manager?
---------------------------------------
This repo uses [Plug](https://github.com/junegunn/vim-plug).  It's new and cool, with `.vimrc`-based configuration and plugin loading based on file type.  You'll see recommendations for Pathogen and Vundle all over when you read various plugin READMEs, but it really doesn't matter which you use.  They all work toward the same goal of filling a folder with plugins that auto-load.  Pathogen has you do this manually via Git.  Vundle uses `.vimrc`-based configuration.  Plug has some great async updating features and optional loading of plugins.


do I have to actually use a terminal-based editor?
---------------------------------------
Nope!  I've grown to love it and it's definitely the most configurable, but there are lots of other options out there that still let you use Vim's excellent modal editing.  Most popular text editors and IDEs have Vim plugins.  Some aren't that great though, so don't always expect all the cool Vim tricks to work or your config files to be respected.


what's this `<leader>` thing in the [README](https://github.com/spicydonuts/.vim#vim)?
---------------------------------------
The `<leader>` key refers to whatever key has been bound to it in a `.vimrc`, for example: `let mapleader = ";"`.  It's mapped to `\` by default, but that's hard to reach.  The leader key can be used to create all sorts of useful shortcuts, like the ones listed at the top of the [README](https://github.com/spicydonuts/.vim#vim), or anything else you do a lot and want to automate.  It's generally recommended that you don't mess with shortcuts not prefixed with the leader key, so other versions of Vim are still usable for you.  Think of it as a place to put your own personal productivity tools that keeps the rest of Vim clean!