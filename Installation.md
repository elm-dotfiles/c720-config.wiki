
# Installing

This is a guide to installing and configuring my minimalist setup for an Acer
C720 chromebook with crouton, and Ubuntu Trusty Tahr.
It uses bspwm as the window manager.

## Chromebrew

Optionally you can install chromebrew for a few command line tools to run natively:[link](http://skycocker.github.io/chromebrew/)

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

## Essential Packages

Run this command:

```
sudo apt-get install git nano rxvt-unicode-256color software-properties-common
sudo apt-get install python-software-properties man tmux checkinstall apt-file psmisc
```

- git: duh
- nano: backup text editor for when something goes wrong
- rxvt-unicode-256color: a simple terminal with 256 color theming
- software properties common/python-software properties for more apt stuff
- man: for viewing manuals
- tmux: terminal multiplexer, useful for ssh stuff
- checkinstall: keeps track of software installed with 'make install',
 allowing easy reverting
  - replace 'make install' with 'checkinstall' to do this
- apt-file: allows you to find a package containing a certain file/dependency
 (header,etc) in apt
- psmisc: killall command

Do this:

```
sudo apt-file update
```

## Keyboard Setup

Change the keyboard model to chromebook:

```
sudo sed -i 's/^XKBMODEL=.*$/XKBMODEL="chromebook"/g' /etc/default/keyboard
```

Change the search key to a super key:

```
echo '# change search key to super' >> ~/.xinitrc
echo 'xmodmap -e "keycode 133 = Super_L"' >> ~/.xinitrc
```

Install program to allow modifier key standalone:

```
cd ~/Downloads
sudo apt-get install git gcc make pkg-config libx11-dev libxtst-dev libxi-dev
git clone https://github.com/alols/xcape
cd ~/Downloads/xcape
make
sudo checkinstall
```

Add a line to xinitrc to let left shift act as escape when pressed alone:

```
echo '' >> ~/.xinitrc
echo '# map left shift to esc on standalone' >> ~/.xinitrc
echo "xcape -e 'Shift_L=Escape'" >> ~/.xinitrc
```

Do the following to allow urxvt to accept copy and paste (ctrl+shift+c / ctrl+shift+v):

```
sudo apt-get install xsel
echo '! allow copy & paste in urxvt' >> ~/.Xresources
echo URxvt.perl-ext-common: default,clipboard >> ~/.Xresources
echo URxvt.iso14755: False >> ~/.Xresources
echo URxvt.keysym.Shift-Control-C: perl:clipboard:copy >> ~/.Xresources
echo URxvt.keysym.Shift-Control-V: perl:clipboard:paste >> ~/.Xresources
echo URxvt.clipboard.copycmd: xsel -ib >> ~/.Xresources
echo URxvt.clipboard.pastecmd: xsel -ob >> ~/.Xresources
cd /usr/lib/urxvt/perl
sudo wget https://raw.githubusercontent.com/muennich/urxvt-perls/master/clipboard
echo '' >> ~/.xinitrc
echo '# merge and load Xresources' >> ~/.xinitrc
echo 'xrdb merge ~/.Xresources' >> ~/.xinitrc
```

## Installing BSPWM

Install essential packages:

```
sudo apt-get install xcb libxcb-util0-dev libxcb-ewmh-dev libxcb-randr0-dev
sudo apt-get install libxcb-icccm4-dev libxcb-keysyms1-dev libxcb-xinerama0-dev
sudo apt-get install libasound2-dev make gcc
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
sudo checkinstall
```

Install sxhkd:

```
cd ~/Downloads/sxhkd
make
sudo checkinstall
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

## Installing Bar

Install required packages:

```
sudo apt-get install libxft-dev libx11-xcb-dev libxcb-xtest0-dev
```

Clone needed repositories:
```
cd ~/Downloads
git clone https://github.com/baskerville/xdo.git
git clone https://github.com/baskerville/sutils.git
git clone https://github.com/baskerville/xtitle.git
git clone https://github.com/krypt-n/bar.git
```

Install xdo:
```
cd ~/Downloads/xdo
make
sudo checkinstall
```

Install sutils:
```
cd ~/Downloads/sutils
make
sudo checkinstall
```

Install xtitle:
```
cd ~/Downloads/xtitle
make
sudo checkinstall
```

Install bar:
```
cd ~/Downloads/bar
make
sudo checkinstall
```

Configure profile with BAR environment variables, add panel script to path:
```
echo '' >> ~/.profile
echo '# bar env vars' >> ~/.profile
cat ~/Downloads/bspwm/examples/panel/profile >> ~/.profile
echo '' >> ~/.profile
echo '# add panel script to path' >> ~/.profile
echo "export PATH=\$PATH:/home/poco/.config/panel" >> ~/.profile
```

Copy default panel configs:
```
mkdir ~/.config/panel
cp ~/Downloads/bspwm/examples/panel/panel /home/poco/.config/panel
cp ~/Downloads/bspwm/examples/panel/panel_bar ~/.config/panel
cp ~/Downloads/bspwm/examples/panel/panel_colors ~/.config/panel
chmod +x ~/.config/panel/panel && chmod +x ~/.config/panel/panel_bar
```

Add line to bspwmrc to start panel:

```
echo '' >> ~/.config/bspwm/bspwmrc
echo "panel &" >> ~/.config/bspwm/bspwmrc
```

## Installing application launcher

Install j4-menu-desktop:

```
sudo apt-get install cmake g++
cd ~/Downloads
git clone https://github.com/enkore/j4-dmenu-desktop.git
cd j4-dmenu-desktop
cmake .
make
sudo checkinstall
#or sudo make install if that doesn't work
```

Install rofi:

```
sudo apt-add-repository ppa:sj-sr/extra-packages
sudo apt-get update
sudo apt-get install rofi
mkdir ~/.cache
```

## Other packages/programs

### Ranger

Install ranger file-manager:

```
sudo apt-get install ranger caca-utils highlight atool w3m poppler-utils mediainfo
```

Open and close ranger.
Then this:

```
ranger --copy-config=all
echo '' >> ~/.profile
echo '# ranger default text editor' >> ~/.profile
echo 'export EDITOR="nvim"' >> ~/.profile
```

### Fish Shell

See the fish section of the wiki.

### Nodejs

We are installing Nodejs 5.5.0.
Do the following:

```
sudo apt-get install nodejs npm nodejs-legacy
sudo npm install n -g
sudo n 5.5.0
```

### Ruby

Update rubygem:

```
sudo apt-get install ruby-dev
sudo gem install rubygems-update
sudo update_rubygems
sudo gem update --system
```

### Python

python-pip:

```
sudo apt-get install python-pip
```

### R

R (latest):

```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9
sudo add-apt-repository ppa:marutter/rdev
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install r-base r-base-dev
```

### Firefox

```
sudo apt get install firefox
```

### Postgresql

Do these commands

```
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | \
 sudo apt-key add -
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ \
 trusty-pgdg main" >> /etc/apt/sources.list.d/postgresql.list'
sudo apt-get update
sudo apt-get install postgresql-9.5 postgresql-contrib-9.5
sudo /etc/init.d/postgresql start
```

Log into newly created postgres account:

```sh
sudo -i -u postgres
```

Get the postgres prompt:

```sh
psql
```

and quit

```sql
\q
```

Note: this shouldn't be a problem, but make sure that your db is UTF8.

Creat user (use same name as your username):

```sh
creatuser <username> -d -s -P
```

Create the database for the new user:

```sh
createdb <username>
```

Log back into your user account

```
sudo -i -u <usrname>
```

### Postgis

Install postgis

```
sudo apt-get install postgresql-9.5-postgis-2.2
sudo apt-get install postgis
```

login to psql and enter the following:

```sql
CREATE EXTENSION postgis;
```

login to each db and do this

### QGIS

```
sudo apt-get install qgis
```

### PGADMIN3

```
sudo apt-get install pgadmin3
```

### jq

A command line json tool

```
sudo apt-get install flex bison libtool
cd ~/Downloads
git clone https://github.com/stedolan/jq.git
cd jq
autoreconf -i
make check
# ignore errors
sudo make install
```

### Others

whois:

```
sudo apt-get install whois
```

## Miscellaneous

### Set lang/utf-8 stuff

```
echo '' >> ~/.profile
echo '# set lang/utf-8 stuff' >> ~/.profile
echo 'export LANG=en_US.utf8' >> ~/.profile
echo 'export LC_CTYPE=en_US.UTF-8' >> ~/.profile
echo 'unset LC_ALL' >> ~/.profile
```

### Git configuration

Do this to hold credentials for two hours:

```
git config --global credential.helper 'cache --timeout 7200'
```

Do this because git keeps telling me to do it:

```
git config --global push.default simple
```

### Setup Git Repository

Initialize a new repository on github (c720-config)
Now log back in. Setup git repository:

```
cd ~
git init
```

I copied this readme to the ~ directory.

```
git add README.md
#...Add everything else...
git commit -m "first commit"
git remote add origin https://github.com/apathinwalking/c720-config
git push -u origin master
```

You can also copy my bspwm/sxhkd configs, actually you probably should:

```
cd ~/Downloads
git clone https://github.com/apathinwalking/c720-config.git
cp ~/Downloads/c720-config/.config/sxhkd/sxhkdrc ~/.config/sxhkd/sxhkdrc
cp ~/Downloads/c720-config/.config/bspwm/bspwmrc ~/.config/bspwm/bspwmrc
chmod +x ~/.config/bspwm/bspwmrc
```




## Login

exit current session:

```
exit
```

Backup changes:

```
sudo edit-chroot -f /media/removable/USB\ Drive/chroot-backups/ -b trusty
```

To log in with xiwi, type this in the crosh terminal:

```
sudo enter-chroot -n trusty xiwi xinit
```
