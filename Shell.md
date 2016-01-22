##Install Fish
I chose to install fish shell (over bash). 
Do this to install it:
```
sudo apt-add-repository ppa:fish-shell/release-2
sudo apt-get update
sudo apt-get install fish
```
Do this to change it to your default shell:  
```
chsh -s /usr/bin/fish
```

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
Add these lines to the config.fish
For killing all tmux sessions: 
```
alias killall-tmux-sessions "tmux ls | grep : | cut -d. -f1 | awk '{print substr($1, 0, length($1)-1)}' | xargs kill"
```
