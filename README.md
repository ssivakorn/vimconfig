# vimconfig

[![Vim](https://img.shields.io/badge/Vim-%2311AB00.svg?logo=vim&logoColor=white)](#)
[![Bash](https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnubash&logoColor=white)](#)
[![vim-plug](https://img.shields.io/badge/Plugin%20Manager-vim--plug-blueviolet)](#)
[![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Linux-blue)](#)

My simple vimrc configuration for vim on Linux/Mac environments :smiley:

## Features
Basic vim configures, some nice plugins and colorschemes for coding including

#### Plugins:
- [itchyny/lightline.vim](https://github.com/itchyny/lightline.vim)
- [Shougo/neco-syntax](https://github.com/Shougo/neco-syntax)
- [vim-polyglot/vim-polyglot](https://github.com/vim-polyglot/vim-polyglot)
- [Yggdroot/indentLine](https://github.com/Yggdroot/indentLine)
- [ervandew/supertab](https://github.com/ervandew/supertab)
- [jiangmiao/auto-pairs](https://github.com/jiangmiao/auto-pairs)
- [preservim/nerdtree](https://github.com/preservim/nerdtree)
- [preservim/tagbar](https://github.com/preservim/tagbar)
- [dense-analysis/ale](https://github.com/dense-analysis/ale)
- [tpope/vim-commentary](https://github.com/tpope/vim-commentary)
- [tweekmonster/braceless.vim](https://github.com/tweekmonster/braceless.vim)
- [godlygeek/tabular](https://github.com/godlygeek/tabular)
- [junegunn/fzf](https://github.com/junegunn/fzf) + [fzf.vim](https://github.com/junegunn/fzf.vim)

#### Colorschemes:
- [tomasr/molokai](https://github.com/tomasr/molokai)
- [notpratheek/vim-luna](https://github.com/notpratheek/vim-luna)
- [ku1ik/vim-monokai](https://github.com/ku1ik/vim-monokai)
- [nanotech/jellybeans.vim](https://github.com/nanotech/jellybeans.vim)
- [morhetz/gruvbox](https://github.com/morhetz/gruvbox)
- [romainl/flattened](https://github.com/romainl/flattened)
- [sjl/badwolf](https://github.com/sjl/badwolf)

For the updated list: https://github.com/ssivakorn/vimconfig/blob/main/vimrc-plugins

#### Key mappings:
| Key | Action |
|---|---|
| `F2` | Toggle NERDTree (file explorer) |
| `F3` | Toggle ALE (linting) |
| `F8` | Toggle Tagbar (code outline) |
| `Esc` `Esc` | Clear search highlighting |

#### Thai keyboard:
Normal-mode commands work with the Thai Kedmanee layout active, so there is no need to switch keyboards.

## Installation
> [!WARNING]
> `./install` runs `./uninstall` first. Both delete `~/.vimrc`, `~/.vimrc-plugins` and the whole `~/.vim` directory **without a backup**. Back up your existing vim configuration before running either one.

### Dependencies:
- vim
- curl
- git
- python3
- [universal-ctags](https://github.com/universal-ctags/ctags) (for Tagbar; the `ctags` that ships with macOS is not supported)

The installer checks for `curl`, `git` and `python3` only.

### To install :smile:
Run the installer from inside the repo directory. Keep the directory afterwards, because `~/.vimrc` and `~/.vimrc-plugins` are symlinks into it.
```shell
$ git clone https://github.com/ssivakorn/vimconfig.git
$ cd vimconfig
$ ./install
```

This also installs [fzf](https://github.com/junegunn/fzf) into `~/.fzf`, whose own installer can add lines to your shell startup files (e.g. `~/.bashrc`, `~/.zshrc`).

### To uninstall :disappointed:
```shell
$ ./uninstall
```

This does not remove fzf. To remove it, run `~/.fzf/uninstall` and then delete `~/.fzf`.
