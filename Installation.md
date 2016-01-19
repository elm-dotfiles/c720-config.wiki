# Installing
This is a guide to installing and configuring my minimalist setup for an Acer C720 chromebook with crouton, and Ubuntu Trusty Tahr. It uses bspwm as the window manager.

## The Basics
Install ubuntu "trusty" with just xorg, xiwi, and keyboard packages:  
```
sudo sh ~/Downloads/crouton -t xorg -r trusty
sudo sh ~/Downloads/crouton -u -n trusty -t xiwi
sudo sh ~/Downloads/crouton -u -n trusty -t keyboard
```

Enter the chroot:  
```
sudo enter-chroot -n trusty
```

Once you enter, install various essentials:  
```
sudo apt-get install git nano rxvt-unicode-256color software-properties-common python-software-properties man vim-gtk tmux psmisc
```

***

##Keyboard Setup

Change the keyboard model to chromebook:  
```
sudo sed -i 's/^XKBMODEL=.*$/XKBMODEL="chromebook"/g' /etc/default/keyboard
```

Change the search key to a super key:  
```
echo '# change search key to super' >> ~/.xinitrc
echo 'xmodmap -e "keycode 133 = Super_L"' >> ~/.xinitrc
```

Do the following to allow urxvt to accept copy and paste (ctrl+shift+c / ctrl+shift+v):  
```
sudo apt-get install xsel
echo '! allow copy & paste in urxvt' >> ~/.Xresources
echo URxvt.perl-ext-common: default,clipboard >> ~/.Xresources
echo URxvt.iso14755: False >> ~/.Xresources
echo URxvt.keysym.Shift-Control-C: perl:clipboard:copy >> ~/.Xresources
echo URxvt.keysym.Shift-Control-V: perl:clipboard:paste >> ~/.Xresources
echo URxvt.clipboard.copycmd:	xsel -ib >> ~/.Xresources
echo URxvt.clipboard.pastecmd: xsel -ob >> ~/.Xresources
cd /usr/lib/urxvt/perl
sudo wget https://raw.githubusercontent.com/muennich/urxvt-perls/master/clipboard
echo '' >> ~/.xinitrc
echo '# merge and load Xresources' >> ~/.xinitrc
echo 'xrdb merge ~/.Xresources' >> ~/.xinitrc
```


***

## Installing BSPWM

Install essential packages: 
```
sudo apt-get install xcb libxcb-util0-dev libxcb-ewmh-dev libxcb-randr0-dev libxcb-icccm4-dev libxcb-keysyms1-dev libxcb-xinerama0-dev libasound2-dev make gcc
```

Clone needed repositories: 
```
cd ~/Downloads
git clone https://github.com/baskerville/bspwm.git
git clone https://github.com/baskerville/sxhkd.git
```

Install bspwm:  
```
cd ~/Downloads/bspwm
make
sudo make install
```

Install sxhkd: 
```
cd ~/Downloads/sxhkd
make
sudo make install
```

Create default configs
```
mkdir ~/.config/bspwm
cp ~/Downloads/bspwm/examples/bspwmrc ~/.config/bspwm
chmod +x ~/.config/bspwm/bspwmrc
mkdir ~/.config/sxhkd
cp ~/Downloads/bspwm/examples/sxhkdrc ~/.config/sxhkd
```

Add commands for starting bspwm and sxhkd to xinitrc
```
echo '' >> ~/.xinitrc
echo '# start hotkey daemon' >> ~/.xinitrc
echo 'sxhkd &' >> ~/.xinitrc
echo '' >> ~/.xinitrc
echo '# start window manager' >> ~/.xinitrc
echo 'exec bspwm' >> ~/.xinitrc
```
