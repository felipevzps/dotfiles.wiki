```bash
# start new
tmux

# start new with session name
tmux new -s SessionName

# attach to session
tmux a

# attach to named session
tmux a -t SessionName

# list sessions
tmux ls

# kill session
tmux kill-session -t myname

# create new window in active session
Ctrl+b c

# rename active window (new window) in active session
Ctrl+b ,

# delete active window 
Ctrl+b d

# change window in same session
Ctrl+b 1 # go to window 1
Ctrl+b 2 # go to window 2

# vertical split
Ctrl+b %

# horizontal split
Ctrl+b "
```
