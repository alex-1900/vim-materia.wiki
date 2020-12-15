| Map | Comment | Commands | Dependencies |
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
| `<Leader>tn` | Create a new terminal | `:FloatermNew` | [vim-floaterm](https://github.com/voldikss/vim-floaterm) |
| `<Leader>tn` | Create a new terminal | `:FloatermNew` | [vim-floaterm](https://github.com/voldikss/vim-floaterm) |

