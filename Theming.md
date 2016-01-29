# Theming
Getting colors, fonts, etc.
## Useful tools:

### Color tests:
Do this:
```
sudo apt-get install colortest
```
***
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

Change padding:

```
URxvt.internalBorder:  <your choice>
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
Add these lines to your ~/.config/fish/config.fish (replacing with favorite color scheme):
```
eval sh $HOME/.config/theme/base16-shell/base16-flat.dark.sh
```
Add these lines to color the prompt (taken from [here](https://gist.github.com/JoshAntBrown/bad905396f28446bb659))  
```
set -g fish_color_normal      base0
set -g fish_color_command     base0
set -g fish_color_quote       cyan
set -g fish_color_redirection base0
set -g fish_color_end         base0
set -g fish_color_error       red
set -g fish_color_param       blue
set -g fish_color_comment     base01
set -g fish_color_match       cyan
set -g fish_color_search_match "--background=$base02"
set -g fish_color_operator    orange
set -g fish_color_escape      cyan
set -g fish_color_hostname    cyan
set -g fish_color_cwd         yellow
set -g fish_color_git         green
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
### Font
Change the font line in ~/.profile:
```
"PANEL_FONT=Roboto Mono:pixelsize=12:antialias=true:hinting=true,"
```
### Adding panel padding
In ~.config/panel/panel, I added a lines to get the current x resolution:
```
XRES=`xdpyinfo  | grep 'dimensions:' | sed -n -e 's/dimensions: *\([0-9]*\)x[0-9]* pixels.*/\1/p' | sed 's/ //g'`
```
The panel width should be the xres - bspwm padding*2
```
PANELW=$(( XRES - $((BSPWM_PAD * 2)) ))
```
Edit the padding line to look like this, so that extra padding is added to the top:
```
bspc config top_padding $(( PANEL_HEIGHT + BSPWM_PAD ))
```

Set a variable for the lemonbar geometry options:
```
BAR_GEO="$PANELW"x"$PANEL_HEIGHT"+"$BSPWM_PAD"+"$BSPWM_PAD"
```

Edit the -g option part of the line calling lemonbar/bar to look like this:
```
panel_bar < "$PANEL_FIFO" | lemonbar -a 32 -n "$PANEL_WM_NAME" -g x$BAR_GEO -f "$PANEL_FONT" -F "$COLOR_DEFAULT_FG" -B "$COLOR_DEFAULT_BG" | sh &
```
### Misc
Reference the script in the scripts wiki section for reloading panel on resolution resize.
***
## TMUX
Do this:  
```
cd ~/.config/theme
wget https://raw.githubusercontent.com/gchiam/gchiam-dotfiles/master/.tmux-theme-base16.conf
mv .tmux-theme-base16.conf tmux-theme-base16.conf
```
Now add this line to .tmux.conf:
```
source ~/.config/theme/tmux-theme-base16.conf
```

## Firefox
Install these addons:  
-Hide Tab Bar With One Tab
-Hide Navigation Bar
-Hide Scrollbars
