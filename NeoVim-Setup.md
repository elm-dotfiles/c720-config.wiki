# NeoVim Setup

Here I explain my neovim installation and configuration.

## NeoVim

I chose to use neovim. Follow these steps to install it:

```
sudo add-apt-repository ppa:neovim-ppa/unstable
sudo apt-get update
sudo apt-get install neovim
```

Create a config file:

```
touch ~/.config/nvim/init.vim
```

Install python 2/3 support:

```
sudo pip2 install neovim
sudo apt-get install python3-pip
sudo pip3 install neovim
```

## Vim-plug

Install vim-plug:

```
curl -fLo ~/.config/nvim/autoload/plug.vim --create-dirs https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```

Add these two lines to the top of ~/.config/nvim/init.vim:

```
call plug#begin('~/.vim/plugged')
call plug#end()
```

Plugins are added between these lines using the syntax described [here](https://github.com/junegunn/vim-plug).
Install plugins with `:PlugInstall`

## Plugin: Airline-Status

Add this line in the plugin section

```
Plug 'bling/vim-airline'
```

Create a section in the init.vim for airline-status, and add this line:

```
set laststatus=2
```

### Powerline fonts

Add this line to your airline-status section in init.vim:

```
let g:airline_powerline_fonts = 1
```

Install the patched fonts:

```
cd ~/Downloads
git clone https://github.com/powerline/fonts.git
cd fonts
./install.sh
cp -r ~/.local/share/fonts ~/.fonts  #I'd rather have it here, your choice
```

Add/modify this line to ~/.Xresources,
 replacing the font with your favorite from
 [here](https://github.com/powerline/fonts)

```
URxvt.font: xft:Roboto Mono Medium:pixelsize=12:antialias=true:hinting=true,
 xft:Roboto Mono Medium for Powerline:pixelsize=12:antialias=true:hinting=true
```

Feel free to modify the bold and italic fonts as well, not sure if you need to.
Run this, and restart your chroot:

```
sudo fc-cache -f -v
```

You are essentually setting a backup font for when symbols aren't recognized.
See [here](https://github.com/powerline/powerline/issues/453) for help.
See [here](Theming/#Fonts) for installing corresponding regular fonts.

## Plugin: Syntastic

Add this line to plugin section of init.vim:

```
Plug 'scrooloose/syntastic'
```

Add a syntastic section to init.vim, and add these lines for default configuration:

### SQL Linter

Install sqlint:

```
sudo gem install rake rspec bundler pg_query
sudo gem install sqlint
```

Add this line to your init.vim

```
let g:syntastic_sql_checkers = ['sqlint']
```

### Javascript Linter

Install eslint:

```
sudo npm install eslint -g
```

Add this line to init.vim:

```
let g:syntastic_javascript_checkers = ['eslint']
```

### HTML Linter

Install jshint:

```
sudo npm install jshint -g
```

Add this line to init.vim:

```
let g:syntastic_html_checkers = ['jshint']
```

### LESS Linter

Install LESS:

```
sudo npm install less -g
```

Add this line to init.vim:

```
let g:syntastic_LESS_checkers = ['lessc']
```

### Jade Linter

Install jade-lint:

```
sudo npm install jade-lint -g
```

Add this line to init.vim:

```
let g:syntastic_jade_checkers = ['jade_lint']
```

### JSON Linter

Install json-lint:

```
sudo npm install json-lint -g
```

Add this line to init.vim:

```
let g:syntastic_json_checkers = ['jsonlint']
```

### Markdown Linter

Install mdl

```
sudo gem install mdl
```

Add this line to init.vim:

```
let g:syntastic_markdown_checkers = ['mdl']
```

### Python Linter

Install flake8:

```
sudo pip install flake8
```

Add this line to init.vim:

```
let g:syntastic_python_checkers = ['flake8']
```

### R Linter

Dependency:

```
sudo apt-get install apt-get install libcurl4-gnutls-dev
```

Open R with `sudo R` and do the following:

```
install.packages('devtools',dependencies=TRUE)
install_github('https://github.com/jimhester/lintr')
```

Add this line to init.vim:

```
let g:syntastic_enable_r_lintr_checker = 1
```

## Plugin: Vim-Fugitive

Add the following line to the package section of init.vim:

```
Plug 'tpope/vim-fugitive'
```

## Plugin: Vim-Gitgutter

Add the following line to the package section of init.vim:

```
Plug 'airblade/vim-gitgutter'
```

Add these lines to init.vim:

```
" Set update time
" Usefule for vim-gitgutter, as default update is 4 seconds
set updatetime=250
```

## Plugin: NerdCommenter

Add the following line to the package section of init.vim:

```
Plug 'scrooloose/nerdcommenter'
```

## Plugin: Vim-Markdown

Add the following line to init.vim:

```
Plug 'plasticboy/vim-markdown'
```

Add this line for folding at 3 level headers:

```
let g:vim_markdown_folding_level = 3
```

## Plugin: Vim-Fish

Add this line to your plugin section:

```
Plug 'dag/vim-fish' {'for: 'fish'}
```

Make sure these are in your init.vim:

```
syntax enable
filetype plugin indent on
```

Add these commands to init.vim:

```
autocmd FileType fish compiler fish
autocmd FileType fish setlocal textwidth=79
autocmd FileType fish setlocal foldmethod=expr
```

Note that vim-fish adds a syntastic linter

## Plugin: Vim-Javascript

Add this line to init.vim

```
Plug 'pangloss/vim-javascript' {'for': 'javascript'}
```

For folding add this line:

```
autocmd FileType javaScript setlocal foldmethod=indent
```

## Plugin: Vim-Markdown Preview

Add this line to init.vim

```
Plug 'JamshedVesuna/vim-markdown-preview' {'for': 'markdown'}
```

Install grip:

```
sudo pip install grip
```

Add this line:

```
let vim_markdown_preview_github=1
```

## Plugin: The NERD Tree

Add this line to init.vim:

```
Plug 'scrooloose/nerdtree'
```

Also install git plugin:

```
Plug `Xuyuanp/nerdtree-git-plugin`
```

Add a keybinding:

```
nmap <F10> :NERDTreeToggle<CR>
```

## Plugin:vim-surround

Add this to init.vim:

```
Plug 'tpope/vim-surround'
```

## Plugin: tagbar

Add the following to init.vim:

```
Plug 'majutsushi/tagbar'
```

Add a keybinding:

```
nmap <F8> :TagbarToggle<CR>
```

Install ctags:

```
cd ~/Downloads
git clone https://github.com/universal-ctags/ctags.git
cd ctags
./autogen.sh
./configure
make
sudo checkinstall
```

## Plugin: youcompleteme

Add the following lines to init.vim:
The `--tern-completer` tag is for js

```
Plug 'Valloric/YouCompleteMe', { 'do': './install.py --tern-completer' }
```

I had to do this to get the installation to work:

```
sudo chown -R <usr>:<grp> ~/tmp
```

Install python dev libraries:

```
sudo apt-get install python-dev
```

## Plugin: DelimitMate

Add this to init.vim:

```
Plug: 'Raimondi/delimitMate'
```
## Plugin: javascript-libraries-syntax.vim

Add this to plugin section of init.vim...

```
Plug: 'othree/javascript-libraries-syntax.vim'
```

And this somewhere else:

```
let g:used_javascript_libs = 'lodash,angularjs,angularui'
```

## Plugin: Tern_for_vim

Add this to plugin section of init.vim:

```
Plug 'ternjs/tern_for_vim'
```

## Keybindings

Add these to the init.vim:

- `nmap <space> zz` to map space to centering the current line
- `nnoremap <F2> :set norelativenumber!<CR>` toggle relative numbering

## Custom Commands

Add these to the init.vim:

- `command Gwc Gwrite | Gcommit` git write then commit
- `command TrimWhiteSpace %s/\s\+$//`

## Miscellaneous

Add the following lines to init.vim:

- `let mapleader = ","` to change the mapleader to ,
- `set number` to add line numbers
- `set relativenumber` for relative line numbers
  - Note, that when number and relative number are enabled,
 every line but the current line is relative
- `set cursorline` to highlight current line
- `syntax enable` enable syntax highlighting
- `filetype plugin indent on` turn on (if not on)
 filetype detection, indent scripts, filetype plugins
- `set timeoutlen=1000 ttimeoutlen=0` see [here](http://www.johnhawthorn.com/2012/09/vi-escape-delays/)
- `let g:markdown_fenced_languages
 = ['html', 'python', 'bash=sh', 'javascript', 'fish' ]`
 set fenced code block syntax languages
- `autocmd Filetype javascript setlocal tabstop=4`
 set tablength to 4 for js
- `autocmd Filetype javascript setlocal shiftwidth=4`
 set shiftwidth to 4 for js
