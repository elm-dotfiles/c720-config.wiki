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
		# need to kill both of these processes to get it to work
		kill -9 (pgrep -x 'panel')
		kill -9 (pgrep -x 'panel_bar')
                kill -9 (pgrep -x 'lemonbar')
		panel &
	end
	# PREV = NEXT
	set -x PREV $NEXT
	# Wait 1 second
	sleep 1
end
```
Add this to ~/.config/panel/panel_reloader  
Run this:
```
chmod +x ~/.config/panel/panel_reloader
```
Add this line to panel script, right below the line calling lemonbar:
```
panel_reloader &
```
***
Just make sure that the panel path is in your PATH env variable.
