#NVim configuration
Here I explain every step of my nvim setup.  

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
***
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

##Plugin: Airline-Status
Add this line in the plugin section
```
Plug 'bling/vim-airline'
```
Create a section in the init.vim for airline-status, and add this line:
```
set laststatus=2		" Allows airline-status to always appear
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
Add/modify this line to ~/.Xresources, replacing the font with your favorite from [here](https://github.com/powerline/fonts):
```
URxvt.font: xft:Roboto Mono Medium:pixelsize=12:antialias=true:hinting=true,xft:Roboto Mono Medium for Powerline:pixelsize=12:antialias=true:hinting=true
```
Feel free to modify the bold and italic fonts as well, not sure if you need to.  
Run this, and restart your chroot:
```
sudo fc-cache -f -v
```
You are essentually setting a backup font for when symbols aren't recognized.  
See [here](https://github.com/powerline/powerline/issues/453) for help.  
See [here](Theming/#Fonts) for installing corresponding regular fonts.  
