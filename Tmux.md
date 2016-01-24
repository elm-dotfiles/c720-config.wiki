# TMUX
## Initialize
Copy the default config to ~/.tmux.conf:
```
tmux show -g | cat > ~/.tmux.conf
```
## Misc
Add these lines:  
- `set -s escape-time 0` for immediate return to normal mode in vim with escape-key press
