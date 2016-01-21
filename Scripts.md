# Scripts
scripts I wrote for various purposes
## BSPWM Panel Resize
I wrote a fish shell script to check every second for a resolution resize:
```
#!/usr/bin/fish

# This script determines if there was a resolution change
# It checks the resolution every second
# Compares it with the previous resolution

# PREV = current resolution
set -x PREV (xdpyinfo  | grep 'dimensions:')
while true
	# NEXT = current resolution
	set -x NEXT (xdpyinfo  | grep 'dimensions:')
	# if PREV resolution != NEXT resolution reload panel
	if [ $PREV != $NEXT ]
		pkill -9 panel
		panel &
	end
	# PREV = NEXT
	set -x PREV $NEXT
	# Wait 1 second
	sleep 2
end
```
Add this to ~/.config/panel/panel_reloader  
Run this:
```
chmod +x ~/.config/panel/panel_reloader
```
Add this line to bspwmrc:
```
panel_reloader &
```
***
Just make sure that the panel path is in your PATH env variable.
