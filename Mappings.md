| Mapping | Comment | Commands | Dependencies |
| -------- | ------ | ------ | ------ |
| `[count]<leader>cc` | Comment out the current line or text selected in visual mode. | `:NERDCommenterComment` | [nerdcommenter](https://github.com/preservim/nerdcommenter) |
| `[count]<leader>cn` | Same as cc but forces nesting. | `:NERDCommenterNested` | [nerdcommenter](https://github.com/preservim/nerdcommenter) |
| `[count]<leader>c<space>` | Toggles the comment state of the selected line(s). If the topmost selected line is commented, all selected lines are uncommented and vice versa. | `:NERDCommenterToggle` | [nerdcommenter](https://github.com/preservim/nerdcommenter) |
| `[count]<leader>cm` | Comments the given lines using only one set of multipart delimiters. | `:NERDCommenterMinimal` | [nerdcommenter](https://github.com/preservim/nerdcommenter) |
| `[count]<leader>ci` | Toggles the comment state of the selected line(s) individually. | `:NERDCommenterInvert` | [nerdcommenter](https://github.com/preservim/nerdcommenter) |
| `[count]<leader>cs` | Comments out the selected lines with a pretty block formatted layout. | `:NERDCommenterSexy` | [nerdcommenter](https://github.com/preservim/nerdcommenter) |
| `[count]<leader>cy` | Same as cc except that the commented line(s) are yanked first. | `:NERDCommenterYank` | [nerdcommenter](https://github.com/preservim/nerdcommenter) |
| `<leader>c$` | Comments the current line from the cursor to the end of line. | `:NERDCommenterToEOL` | [nerdcommenter](https://github.com/preservim/nerdcommenter) |
| `<leader>cA` | Adds comment delimiters to the end of line and goes into insert mode between them. | `:NERDCommenterAppend` | [nerdcommenter](https://github.com/preservim/nerdcommenter) |
| `<leader>ca` | Switches to the alternative set of delimiters. | `:NERDCommenterAltDelims` | [nerdcommenter](https://github.com/preservim/nerdcommenter) |
| `[count]<leader>cl` | Same as `NERDCommenterAlignLeft` except that the delimiters are aligned down the left side. | `:NERDCommenterAlignLeft ` | [nerdcommenter](https://github.com/preservim/nerdcommenter) |
| `[count]<leader>cb` | Same as `NERDCommenterComment` except that the delimiters are aligned down the both sides. | `:NERDCommenterAlignBoth` | [nerdcommenter](https://github.com/preservim/nerdcommenter) |
| `[count]<leader>cu` | Uncomments the selected line(s). | `:NERDCommenterUncomment` | [nerdcommenter](https://github.com/preservim/nerdcommenter) |
|  |  |  |  |
| `<leader>ff` | Search files | `:Files` | [fzf.vim](https://github.com/junegunn/fzf.vim) |
| `<leader>fg` | Search git files (`git status`) | `:GFiles?` | [fzf.vim](https://github.com/junegunn/fzf.vim) |
| `<leader>fb` | Search open buffers | `:Buffers` | [fzf.vim](https://github.com/junegunn/fzf.vim) |
| `<leader>fa` | Search files contents | `:Ag` | [fzf.vim](https://github.com/junegunn/fzf.vim) |
|  |  |  |  |
| `<leader>n` | Toggle nerdtree file system explorer | `:NERDTreeToggle` | [nerdtree](https://github.com/preservim/nerdtree) |
|  |  |  |  |
| `<leader>u` | Toggle the undo-tree panel | `:UndotreeToggle` | [undotree](https://github.com/mbbill/undotree) |
|  |  |  |  |
| `<Leader>tn` | Create a new terminal | `:FloatermNew` | [vim-floaterm](https://github.com/voldikss/vim-floaterm) |
| `<Leader>th` | Previous terminal | `:FloatermPrev` | [vim-floaterm](https://github.com/voldikss/vim-floaterm) |
| `<Leader>tl` | Next terminal | `:FloatermNext` | [vim-floaterm](https://github.com/voldikss/vim-floaterm) |
| `<Leader>tt` | Toggle a terminal | `:FloatermToggle` | [vim-floaterm](https://github.com/voldikss/vim-floaterm) |
| `<Leader>tk` | Kill a terminal | `:FloatermKill` | [vim-floaterm](https://github.com/voldikss/vim-floaterm) |
|  |  |  |  |
| `<leader>gg` | opens a summary window with dirty files and unpushed and unpulled commits. | `:Git reflog` | [vim-fugitive](https://github.com/tpope/vim-fugitive) |
| `<leader>gd` | `git diff` for current buffer. | `:Git diff` | [vim-fugitive](https://github.com/tpope/vim-fugitive) |
| `<leader>gl` | `git log` | `:Git log` | [vim-fugitive](https://github.com/tpope/vim-fugitive) |
| `<leader>gr` | `git reflog` | `:Git reflog` | [vim-fugitive](https://github.com/tpope/vim-fugitive) |
|  |  |  |  |
| `<leader>v` | Toggle vista view window. | `:Vista!!` | [vista.vim](https://github.com/liuchengxu/vista.vim) |
| `<leader>fv` | Search tags/symbols generated from EXECUTIVE. | `:Vista finder` | [vista.vim](https://github.com/liuchengxu/vista.vim) |
|  |  |  |  |
| `<space>d` | To code navigation. | `<Plug>(coc-definition)` | [coc.nvim](https://github.com/neoclide/coc.nvim) |
| `<space>r` | Find code references. | `<Plug>(coc-references)` | [coc.nvim](https://github.com/neoclide/coc.nvim) |
| (Visual)`<space>cf` | Formatting selected code. | `<Plug>(coc-format-selected)` | [coc.nvim](https://github.com/neoclide/coc.nvim) |
| `<space>cf` | Formatting codes. | `<Plug>(coc-format-selected)` | [coc.nvim](https://github.com/neoclide/coc.nvim) |
| `<space>cv` | Apply AutoFix to problem on the current line. | `<Plug>(coc-fix-current)` | [coc.nvim](https://github.com/neoclide/coc.nvim) |
| `<space>ca` | Show all diagnostics. | `:<C-u>CocList diagnostics` | [coc.nvim](https://github.com/neoclide/coc.nvim) |
| `<space>ce` | Manage extensions. | `:<C-u>CocList extensions` | [coc.nvim](https://github.com/neoclide/coc.nvim) |
| `<space>cc` | Show commands. | `:<C-u>CocList commands` | [coc.nvim](https://github.com/neoclide/coc.nvim) |
| `<space>co` | Find symbol of current document. | `:<C-u>CocList outline` | [coc.nvim](https://github.com/neoclide/coc.nvim) |
| `<space>cs` | Search workspace symbols. | `:<C-u>CocList -I symbols` | [coc.nvim](https://github.com/neoclide/coc.nvim) |
| `<space>cj` | Do default action for next item. | `:<C-u>CocNext` | [coc.nvim](https://github.com/neoclide/coc.nvim) |
| `<space>ck` | Do default action for previous item. | `:<C-u>CocPrev` | [coc.nvim](https://github.com/neoclide/coc.nvim) |
| `<space>cp` | Resume latest coc list. | `:<C-u>CocListResume` | [coc.nvim](https://github.com/neoclide/coc.nvim) |
|  |  |  |  |
| `<leader>ll` | Toggle Limelight | `:Limelight!! 1` | [limelight.vim](https://github.com/junegunn/limelight.vim) |
| `<leader>l[0~9]` | Turn Limelight on with coefficient | `:Limelight [0.0 ~ 0.9]` | [limelight.vim](https://github.com/junegunn/limelight.vim) |
|  |  |  |  |
| `ga[select actions]` | Start EasyAlign command (ga) for select actions (i.e. `gaip` `gaap`) | `:EasyAlign` | [vim-easy-align](https://github.com/junegunn/vim-easy-align) |
| (Visual)`ga` | Start EasyAlign command (ga) for selected lines | `:EasyAlign` | [vim-easy-align](https://github.com/junegunn/vim-easy-align) |
|  |  |  |  |
| `<leader>ws` | Split window. | `:sp<CR>` | System |
| `<leader>wv` | Split window horizontal. | `:vsp<CR>` | System |
| `<leader>wh` | Switch left window. | `<C-w>h` | System |
| `<leader>wl` | Switch right window. | `<C-w>l` | System |
| `<leader>wj` | Switch bottom window. | `<C-w>j` | System |
| `<leader>wk` | Switch top window. | `<C-w>k` | System |
| `<leader>ww` | Switch another window. | `<C-w>w` | System |
| `<leader>wq` | Close current window. | `<C-w>w` | System |
|  |  |  |  |
| `<leader>ah` | highlight all occurrences of the current word. | `let @/='\<<C-R>=expand("<cword>")<CR>\>'<CR>:set hlsearch` | System |
| (Visual)`<leader>ah` | highlight all occurrences of the current word. | `let @/='\<<C-R>=expand("<cword>")<CR>\>'<CR>:set hlsearch` | System |
| `<leader>al` | Toggle hlsearch. | `:set hlsearch! hlsearch?` | System |
| `<C-h>` | Go to previous buffer in buffer list. | `:bp!` | System |
| `<C-l>` | Go to next buffer in buffer list. | `:bn!` | System |
| `<C-0>` | Unload current buffer. | `:bd` | System |
| `<F6>` | Toggle menu bar and tabbar. | ... | System |
