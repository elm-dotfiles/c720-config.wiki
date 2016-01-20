### Clipboard/Selection Syncing
Add the following lines to .xinitrc (and make .xinitrc) to facilitate clipboard/selection syncing:  
```
autocutsel -fork &
autocutsel -selection PRIMARY -fork &
```
***
### Atom
Install atom:
```  
sudo apt-add-repository ppa:webupd8team/atom
sudo apt-get update
sudo apt-get install atom
```
***
###Compton
Install compton:
``` 
sudo apt-get install compton
```
Add these lines to ~/.xinitrc before exec bspwm  
```
compton -c -f &
```
***
###gvim
Create ~/.vimrc and add these lines:  
```
set guioptions-=m  "menu bar  
set guioptions-=T  "toolbar  
set guioptions-=r  "scrollbar  
```
***
###Neobundle
Install NeoBundle:  
```
sudo apt-get install curl  
cd ~/Downloads  
curl https://raw.githubusercontent.com/Shougo/neobundle.vim/master/bin/install.sh > install.sh  
sh ./install.sh
```
Add stuff to .vimrc found here: https://github.com/Shougo/neobundle.vim  
***
### Color Scheme
Add a color scheme: https://github.com/chriskempson/base16-vim  
Theme the terminal:  
```
git clone https://github.com/chriskempson/base16-shell  
echo '# Base16 Shell' >> ~/.bashrc  
echo BASE16_SHELL="$HOME/.config/base16-shell/base16-default.dark.sh >> ~/.bashrc"  
echo [[ -s $BASE16_SHELL ]] && source $BASE16_SHELL >> ~/.bashrc  
```
***
### Wallpapers
now install feh (look below for setting background):    
```
sudo apt-get install feh    
```
move a wallpaper to the Pictures folder. Make Pictures folder   
add a line for feh to the xinitrc:    
```
feh --bg-fill ~/Pictures/nyanko-wallpaper.png    
```
Actually, do that in the terminal. Put this in .xinitrc:    
```
sh ~/.fehbg &  
#todo: fix on resize
```
Or just set a background color:
```  
xsetroot --solid <color> &
```
Or:
```
sudo apt-get install hsetroot  
hsetroot --solid <color> &
```
***
###MISC
Do this stuff to switch left alt and search (left super) keys:  
```
mkdir ~/.backup  
xmodmap -pke > ~/.backup/xmodmap-defaults  
echo "if type croutonversion &>/dev/null; then" >> ~/.xinitrc  
echo "  #If this is a crouton chroot, then swap left ctrl and search keys" >> ~/.xinitrc  
echo '  xmodmap -e "keycode 133 = Alt_L"' >> ~/.xinitrc  
echo '  xmodmap -e "keycode 64 = Overlay1_Enable"' >> ~/.xinitrc  
echo '  xmodmap -e "add control = Alt_L"' >> ~/.xinitrc  
echo '  xmodmap -e "remove control = Overlay1_Enable"' >> ~/.xinitrc  
echo 'fi' >> ~/.xinitrc
```
Do this stuff to switch left alt and search (left super) keys:  
```  
mkdir ~/.backup  
xmodmap -pke > ~/.backup/xmodmap-defaults  
echo "if type croutonversion &>/dev/null; then" >> ~/.xinitrc  
echo "  #If this is a crouton chroot, then swap left ctrl and search keys" >> ~/.xinitrc  
echo '  xmodmap -e "keycode 133 = Alt_L"' >> ~/.xinitrc  
echo '  xmodmap -e "keycode 64 = Overlay1_Enable"' >> ~/.xinitrc  
echo '  xmodmap -e "add control = Alt_L"' >> ~/.xinitrc  
echo '  xmodmap -e "remove control = Overlay1_Enable"' >> ~/.xinitrc  
echo 'fi' >> ~/.xinitrc
```
***
# OLD VIM STUFF

## Neobundle

Install NeoBundle:  
```
sudo apt-get install curl 
cd ~/Downloads
curl https://raw.githubusercontent.com/Shougo/neobundle.vim/master/bin/install.sh > install.sh
sh ./install.sh
```

Initialize/add to ~/.vimrc the stuff found [here](https://github.com/Shougo/neobundle.vim).  

***

## Plugins
A list of the plugins I installed and what they do, and how to configure them.  
### Syntastic
Add the following to the package section of ~/.vimrc:  
```
NeoBundle 'scrooloose/syntastic'		" syntax checking
```
Add the following lines at the bottom of ~/.vimrc: 
```
" Recommended statusline settings for syntastic
set statusline+=%#warningmsg#
set statusline+=%{SyntasticStatuslineFlag()}
set statusline+=%*

let g:syntastic_always_populate_loc_list = 1
let g:syntastic_auto_loc_list = 1
let g:syntastic_check_on_open = 1
let g:syntastic_check_on_wq = 0
```

**SQL**  

Install sqlint:
```
sudo gem install rake rspec bundler pg_query
sudo gem install sqlint
```

Add this line to your ~/.vimrc
```
let g:syntastic_sql_checkers = ['sqlint']
```

**Javascript**  
Install eslint:
```
sudo npm install eslint -g
```
Add this line to ~/.vimrc:
```
let g:syntastic_javascript_checkers = ['eslint'] 
```

**HTML**  
Install jshint:
```
sudo npm install jshint -g
```
Add this line to ~/.vimrc:
```
let g:syntastic_html_checkers = ['jshint']
```

**LESS**  
Install LESS:
```
sudo npm install less -g
```
Add this line to ~/.vimrc:
```
let g:syntastic_LESS_checkers = ['lessc']
```

**Jade**  
Install jade-lint:
```
sudo npm install jade-lint -g
```
Add this line to ~/.vimrc:
```
let g:syntastic_jade_checkers = ['jade_lint']
```

**JSON**  
Install json-lint:
```
sudo npm install json-lint -g
```
Add this line to ~/.vimrc:
```
let g:syntastic_json_checkers = ['jsonlint']
```

**Markdown**  
Install mdl
```
sudo gem install mdl
```
Add this line to ~/.vimrc:
```
let g:syntastic_markdown_checkers = ['mdl']
```

**Python**  
Install flake8:
```
sudo pip install flake8
```
Add this line to ~/.vimrc:
```
let g:syntastic_python_checkers = ['flake8']
```

**R**  
Open R with `sudo R` and do the following:
```
install.packages('devtools',dependencies=TRUE)
install_github('https://github.com/jimhester/lintr')
```
Add this line to ~/.vimrc:
```
let g:syntastic_enable_r_lintr_checker = 1
```

### NerdCommenter
Add the following line to the package section:
```
NeoBundle 'scrooloose/nerdcommenter'		" commenting
```

###  VimFugitive 
Add the following line to the package section: 
```
NeoBundle 'tpope/vim-fugitive'			" improved git
```

### Vim-Gitgutter
Add the following line to the package section: 
```
NeoBundle 'airblade/vim-gitgutter'		" gitgutter
``` 

Add these lines to the bottom: 
```
" Set update time
" Usefule for vim-gitgutter, as default update is 4 seconds
set updatetime=250
```

### Airline status
Add the following line to the package section:  
```
NeoBundle 'bling/vim-airline'			" better statusbar
```
Add this to the bottom:
```
" Needed for airline
" Always display the statusline in all windows
set laststatus=2
```
Do this (following [this guide](https://powerline.readthedocs.org/en/latest/installation/linux.html#font-installation)):
```
cd ~/Downloads
git clone https://github.com/powerline/fonts.git
cd fonts
./install.sh
cp -r ~/.local/share/fonts ~/.fonts  #I'd rather have it here, your choice
```
Add/modify this line to ~/.Xresources, replacing the font with your favorite from [here](https://github.com/powerline/fonts):
```
URxvt.font: xft:Roboto Mono Medium:pixelsize=12:antialias=true:hinting=true,xft:Roboto Mono Medium for Powerline:pixelsize=12:antialias=true:hinting=true
```
You are essentually setting a backup font for when symbols aren't recognized.  
See [here](https://github.com/powerline/powerline/issues/453) for help.  
See [here](Theming/#Fonts) for installing corresponding regular fonts.   



## Miscellaneous
Add the following lines to ~/.vimrc:  
- `let mapleader = ","` to change the mapleader to ,  
- `set number` to add line numbers