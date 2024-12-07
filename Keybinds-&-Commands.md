## Before we get started...
- To view default vim bindings - https://vimsheet.com/
- Oh yeah, and, `<leader>` = Space Bar

## Commands found in nvtrev2
- `:Lazy` Brings up lazy menu for installing or updating plugins.

## Custom keybindings found in nvtrev2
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
    - `shift+e` Pulls up the harpoon menu, allowing you to select the file you just added (or others that were added)
    - `ctrl+h` Clears the harpoon list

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

- **nvim-tree**
    - `ctrl+n` Toggles nvim tree
    - `<leader>n` Opens the nvim tree if it's closed and finds the file you are in
    - `ctrl+t` collapses the nvim tree recursively. 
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

- **vim-surround**
    - Honestly you're best off looking at this https://github.com/tpope/vim-surround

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

## Regular vim bindings that are lesser known
- `dit` Delete the text inside a pair of html tags
- `zc` Close the fold under the cursor.
- `zo` Open the fold under the cursor.
- `zM` Close all folds in the buffer.
- `zR` Open all folds in the buffer.
- `[m` Previous method start
- `[M` Previous method end
- `[[` Moves to the prev block of test (think class declaration)
- `]]` Moves to the next block of text (think class declaration)
    - Full disclosure for these two commands I can't find ANY documentation around them!