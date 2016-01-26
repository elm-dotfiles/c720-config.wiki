##Install Fish
I chose to install fish shell (over bash). 
Do this to install it:
```
sudo apt-add-repository ppa:fish-shell/release-2
sudo apt-get update
sudo apt-get install fish
```
~~ Do this to change it to your default shell:  
```
~~ chsh -s /usr/bin/fish
```
Actually, I don't change the default shell,but just have my keyboard shortcuts to launch urxt with fish
##Basic Configuration
Make config directory and file:
```
mkdir -p ~/.config/fish
touch ~/.config/fish/config.fish
```

Open that file with nvim and add the following lines:
```
# add /usr/local/bin to path
set -g -x PATH /usr/local/bin $PATH
```

Remove fish greeting
```
echo '' >> ~/.config/fish/config.fish
echo '# remove fish greeting' >> ~/.config/fish/config.fish
echo "set -g -x fish_greeting ''" >> ~/.config/fish/config.fish
```

Run this periodically to update completions:
```
fish_update_completions
```
***
## Aliases
For x and y resoltion:
```
# x resolution
alias xresolution "xdpyinfo  | grep 'dimensions:' | sed -n -e 's/dimensions: *\([0-9]*\)x[0-9]* pixels.*/\1/p' | sed 's/ //g'"
# y resolution
alias yresolution "xdpyinfo  | grep 'dimensions:' | sed -n -e 's/dimensions: *[0-9]*x\([0-9]*\) pixels.*/\1/p' | sed 's/ //g'"
```
***
