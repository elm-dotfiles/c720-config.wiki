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
sudo apt-get install git nano rxvt-unicode software-properties-common python-software-properties man vim-gtk tmux psmisc
```

***

##Keyboard Setup

Change the keyboard model to chromebook:  
```
sudo sed -i 's/^XKBMODEL=.*$/XKBMODEL="chromebook"/g' /etc/default/keyboard
```

Change the search key to a super key:  
```
echo 'change search key to super' >> ~/.xinitrc
echo 'xmodmap -e "keycode 133 = Super_L"' >> ~/.xinitrc
```




