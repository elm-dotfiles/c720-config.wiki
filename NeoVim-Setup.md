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
