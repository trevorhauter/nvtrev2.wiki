## Before we get started...
- To view default vim bindings - https://vimsheet.com/
- Oh yeah, and, `<leader>` = Space Bar

## Commands found in nvtrev2
- `:Lazy` Brings up lazy menu for installing or updating plugins.

## Custom keybindings found in nvtrev2
- **general**
    - `(visual mode) ctrl j` Move the current selected line(s) down
    - `(visual mode) ctrl k` Move the current selected line(s) up  

- **gitsigns** (For more context, [go to the gitsigns wiki](https://github.com/lewis6991/gitsigns.nvim?tab=readme-ov-file#keymaps)
    - `]c` Next hunk
    - `[c` Prev hunk
    - `<leader>hs` Stage hunk
    - `<leader>hr` Reset hunk
    - `<leader>hs` Stage the highlighted section of the hunk
    - `<leader>hr` Reset the highlighted section of the hunk
    - `<leader>hS` Stage all the hunks in the current buffer
    - `<leader>hu` Undoes the staging of the hunks in the current buffer
    - `<leader>hR` Resets all of the changes in the current buffer (git restore essentially)
    - `<leader>hp` Preview the diff of the current hunk
    - `<leader>hb` View detailed blame of current line
    - `<leader>tb` View the git blame of the current line
    - `<leader>hd` Show the vimdiff of the current line
    - `<leader>hD` Show the vimdiff of the last commit
    - `<leader>td` Shows deleted lines (toggle on/off)

- **gitportal**
    - `<leader>gp` Open the current file in your browser. If in visual mode, any highlighted lines are included
    - `<leader>ig` Asks for a github link in the command mode input, once recieved it opens the file specified on the correct branch/commit, and highlights any lines specified in the url.

- **Harpoon**
    - `<leader>a` "Adds" a file to harpoon (Used for quickly switching between files)
    - `ctrl+j` Pulls up the harpoon menu, allowing you to select the file you just added (or others that were added)
    - `ctrl+h` Clears the harpoon list

- **leap.nvim**
    - `s` Initiate a search forward
    - `S` Initiate a search backwards

- **lsp-zero**
    - `<Ctrl-y>` Confirms selection.
    - `<Ctrl-e>` Cancel the completion.
    - `<Down>` Navigate to the next item on the list.
    - `<Up>` Navigate to previous item on the list.
    - `<Ctrl-n>` Go to the next item in the completion menu, or trigger completion menu.
    - `<Ctrl-p>` Go to the previous item in the completion menu, or trigger completion menu.
    - `<leader>es` Disable eslint and autoformat on save

- **nerdcommenter**
    - `<leader>ci` Comments/uncomments the highlighted/current line in vim

- **nvim-spectre**
    - `<leader>R` Start a project wide find/replace

- **nvim-tree**
    - `ctrl+n` Toggles nvim tree
    - `<leader>n` Opens the nvim tree if it's closed and finds the file you are in
    - `ctrl+l` collapses the nvim tree recursively. 
    - `shift+i` Show ignored files
    - `m` Mark a file (for an action to be performed on)
    - `bmv` Move marked files!
    - `g?` When nvim tree is focused, open a legend of all keybindings for nvim tree!

- **nvim-treesitter-context**
    - `ctrl-a` Toggles treesitter context

- **Telescope**
    - `<leader>pf` telescopes fuzzy file finder. Find any file in your project!
    - `ctrl+p` telescopes git fuzzy file finder. Find any file in your project that is in git! (Only works in projects w git obv)
    - `<leader>ps` Grep search your project, (like ctrl + shift + f in vscode or pycharm or somethin')
    - `<leader>pg` In visual mode, grep search your project for the highlighted string
    - `<leader>pt` Toggle telescope ignore patterns
        - You may place a file named `telescope_ignore` with lua pattern matches on each line indicating directories to ignore in `~/.config/nvim` and this command can toggle the application of those patterns!
    - `<leader>pr` Repeat the last search that was searched in telescope

- **Toggleterm**
    - `ctrl+g` opens a terminal right inside neovim!

- **vim-surround**
    - Honestly you're best off looking at this https://github.com/tpope/vim-surround
    - **NOTE**: vim surround bindings `s` & `S` have been rebound to `rs` & `rS` for leap.nvim compatibility

- **vimwiki**
    - `<leader>ww` Open vimwiki!
    - `ctrl+<leader>` Check a checkbox in vimwiki
    - `tab` Go to next wiki link
    - `shift+tab` Go to previous wiki link
    - `gll` Increase the indentation of a list item
    - `glh` Decrease the indentation of a list item
    - `<leader>wr` Rename current wiki file

- **zen-mode**
    - `<leader>ze` Activate zen mode

- **lsp**
    - `K` Provides information about the symbol that is highlighted
    - `gd` Takes you to the _definition_ of the symbol under the cursor
    - `gD` Takes you to the _declaration_ of the symbol under the cursor
    - `gr` Lists all references to the symbol in a quickfix or location list
    - `gI` This jumps to the implementation of the symbol
    - `ctrl-O` Come back to where you were before you visited function declaration or wherever you went (not lsp specific I don't think)

## Regular vim bindings that are lesser known (to me)
- `dit` Delete the text inside a pair of html tags
- `zc` Close the fold under the cursor.
- `zo` Open the fold under the cursor.
- `zM` Close all folds in the buffer.
- `zR` Open all folds in the buffer.
- `[m` Previous method start
- `[M` Previous method end
- `[[` Moves to the previous text object (think class, function)
- `]]` Moves to the next block of text (think class, function), or to the end of the current one
- `J` joins to pieces of text that are highlighted
- `ctrl-o` in insert mode allows you to do a motion like `ctrl-o + $` in order to quickly get to the end of the line in insert mode. Can obviously be used with many other key bindings.
- `ctrl-o` in normal mode jumps you back to where you just were
- `ctrl-i` in normal mode jumps you forward to where you just jumped back from