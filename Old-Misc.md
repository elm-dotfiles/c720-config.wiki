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