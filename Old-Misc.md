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
###gvim 
