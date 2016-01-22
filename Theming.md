# Theming
Getting colors, fonts, etc.

## Background color:
Install hsetroot
```
sudo apt-get install hsetroot
```
Add this line to your ~/.xinitrc (replacing with your favorite color):
```
hsetroot -solid "#2C3E50" &
```
***
## Urxvt
Remove the scrollbar by adding these lines to your .Xresources
```
! URxvt no scrollbar
URxvt.scrollBar: false
```
***
## Fonts
Download and extract some fonts from [here](http://google.com/fonts).  
Do this:
```
mkdir ~/.fonts
mkdir ~/.fonts/TrueType
cp -r ~/Downloads/RobotoMono ~/.fonts/RobotoMono/ #or whatever font you chose
```

Add lines like this to your ~/.Xresources:
```
! Regular font
URxvt.font: xft:Roboto Mono Medium:pixelsize=12:antialias=true:hinting=true
! Bold font
URxvt.boldFont: xft:Roboto Mono Medium:style=bold:pixelsize=12:antialias=true:hinting=true
! Italics Font
URxvt.italicFont: xft:Roboto Mono Medium:style=italic:pixelsize=12:antialias=true:hinting=true
```

See [here](Vim-Setup/#airline-status) for integrating powerline fonts: 
***
## Colors:
I use base16 for everything. 
### Urxvt:
Do this:
```
mkdir -p ~/.config/theme
cd ~/.config/theme
git clone https://github.com/chriskempson/base16-xresources.git
```
Add a line to your ~/.Xresources like so (replacing with your favorite theme, and poco with your username):
```
#include "/home/poco/.config/theme/base16-xresources/base16-flat.dark.256.xresources"
```
### Shell:
Do this:
```
git clone https://github.com/chriskempson/base16-shell.git ~/.config/theme/base16-shell
```
Add this line to your ~/.config/fish/config.fish (replacing with favorite color scheme):
```
eval sh $HOME/.config/theme/base16-shell/base16-flat.dark.sh
```
### NeoVim:
Add this line to your packages section of init.vim:
```
Plug 'chriskempson/base16-vim'
```

Add these line to init.vim (replace with favorite dark/light color scheme):  
```
set t_Co=256
set background=dark
let base16colorspace=256
colorscheme base16-flat
```
***
## Bspwmrc
I added a variable to ~/.profile for the window padding, so that scripts can access this var
```
# bspwm config vars
BSPWM_PAD="12"
```
Then I had to substitute the line in bspwmrc to reference that var:
```
bspc config window_gap		 $BSPWM_PAD
```
## Panel
Change the font line in ~/.profile:
```
PANEL_FONT="Roboto Mono:size=10"
```
In ~.config/panel/panel, I added two lines to get the current resolution:
XRES=xdpyinfo  | grep 'dimensions:' | sed -n -e 's/dimensions: *\([0-9]*\)x[0-9]* pixels.*/\1/p | sed 's/ //g'

#get yres
YRES=`xdpyinfo  | grep 'dimensions:' | sed -n -e 's/dimensions: *[0-9]*x\([0-9]*\) pixels.*/\1/p' | sed 's/ //g`
```
