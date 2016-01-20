# Theming
Getting colors, fonts, etc.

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