# Terminal Multiplexing

## Launching Screen

### Solve
**Flag:** `pwn.college{EzNIwF1ZU5dhX5pFBI20YpAuo6-.0VN4IDOxwiNyAjMwEzW}`

This challenge requires us to launch a virtual terminal inside our terminal using the `screen` command. Simply doing so gave me the flag.

```bash
hacker@terminal-multiplexing~launching-screen:~$ screen
```
```bash
Congratulations! You're inside a screen session!
Here's your flag:
pwn.college{EzNIwF1ZU5dhX5pFBI20YpAuo6-.0VN4IDOxwiNyAjMwEzW}
```

### New Learnings
A virtual terminal can be started inside our current terminal using the `screen` program (which will put us inside a screen session). To exit the session, we need to type `exit` or press `Ctrl+D`.

## Detaching and Attaching

### Solve
**Flag:** `pwn.college{40hMLxn5D60M3v985is1kZbeiW6.0lN4IDOxwiNyAjMwEzW}`

After launching a screen, I detached from it by pressing `Ctrl+A` followed by `d`. This brought me back to the original terminal, where I ran `/challenge/run` and reattached to the screen by passing the `-r` flag to `screen`.

```bash
hacker@terminal-multiplexing~detaching-and-attaching:~$ screen
[detached from 156.pts-0.terminal-multiplexing~detaching-and-attaching]
hacker@terminal-multiplexing~detaching-and-attaching:~$ /challenge/run
Found detached screen session: 156.pts-0.terminal-multiplexing~detaching-and-attaching
Sending flag to your screen session...

Flag sent! Now reattach to your screen session with:

  screen -r

You'll find the flag waiting for you there!
hacker@terminal-multiplexing~detaching-and-attaching:~$ screen -r
```
```bash
hacker@terminal-multiplexing~detaching-and-attaching:~$ echo Yes! Flag is: pwn.college{40hMLxn5D60M3v985is1kZbeiW6.0lN4IDOxwiNyAjMwEzW}
Yes! Flag is: pwn.college{40hMLxn5D60M3v985is1kZbeiW6.0lN4IDOxwiNyAjMwEzW}
```

### New Learnings
How you can detach from a screen using `Ctrl+A` (which is the activation key for all shortcuts in a screen session) followed by pressing `d`, and reattach to it by passing the `-r` flag to the `screen` command.

## Finding Sessions

### Solve
**Flag:** `pwn.college{Mu32zaeLpIsmRF8gdvvnjdsEA6a.01N4IDOxwiNyAjMwEzW}`

As directed, I listed all screen sessions using `screen -ls`, and tried reattaching to each of the detached ones (by passing their PID to `screen -r`) until I found the flag in one of them.

```bash
hacker@terminal-multiplexing~finding-sessions:~$ screen -ls
There are screens on:
        144.session_72f5c85c1372ac7b    (Remote or dead)
        147.session_75f538cc7cc4d783    (Remote or dead)
        150.session_943f09e3b3f2a9bd    (Remote or dead)
        147.session_1a218d5eeab5ac21    (Remote or dead)
        150.session_794f7a1c34aa340a    (Remote or dead)
        144.session_15b2bc8f83e762fc    (Detached)
        146.session_0c928b316fe0fab9    (Detached)
        150.session_84065b50c8ae1065    (Detached)
8 Sockets in /home/hacker/.screen.
hacker@terminal-multiplexing~finding-sessions:~$ screen -r 144
Remove dead screens with 'screen -wipe'.
[detached from 144.session_15b2bc8f83e762fc]
hacker@terminal-multiplexing~finding-sessions:~$ screen -r 146
[detached from 146.session_0c928b316fe0fab9]
hacker@terminal-multiplexing~finding-sessions:~$ screen -r 150
Remove dead screens with 'screen -wipe'.
[detached from 150.session_84065b50c8ae1065]
```
```bash
hacker@terminal-multiplexing~finding-sessions:~$  echo 'Congratulations! You found the right session!'
Congratulations! You found the right session!
hacker@terminal-multiplexing~finding-sessions:~$  echo pwn.college{Mu32zaeLpIsmRF8gdvvnjdsEA6a.01N4IDOxwiNyAjMwEzW}
pwn.college{Mu32zaeLpIsmRF8gdvvnjdsEA6a.01N4IDOxwiNyAjMwEzW}
```

### New Learnings
Listing all screen processes using the `-ls` flag of `screen`, and reattaching to specific ones by passing their PID or name as an argument to `screen -r`.

## Switching Windows

### Solve
**Flag:** `pwn.college{8C-MrLQtTST6XO4WbfoOZaLEi07.0FO4IDOxwiNyAjMwEzW}`

First, I reattached to the screen session with `screen -r`. This put me in *window 1*, and in order to switch to *window 0* I had to use either `Ctrl+A` followed by "0" or followed by "p" (which takes you to the previous window). Doing so gave me the flag.

```bash
hacker@terminal-multiplexing~switching-windows:~$ screen -r
```
Window 1:
```bash
 cat <<MSG
Welcome to the window switching challenge!
You are currently in window 1.
The flag is hidden in window 0.
Use Ctrl-A 0 to switch to window 0!
MSG
hacker@terminal-multiplexing~switching-windows:~$  cat <<MSG
> Welcome to the window switching challenge!
> You are currently in window 1.
> The flag is hidden in window 0.
> Use Ctrl-A 0 to switch to window 0!
> MSG
Welcome to the window switching challenge!
You are currently in window 1.
The flag is hidden in window 0.
Use Ctrl-A 0 to switch to window 0!
```
Window 0:
```bash
hacker@terminal-multiplexing~switching-windows:~$  cat <<MSG
> Excellent work! You found window 0!
> Here is your flag: pwn.college{8C-MrLQtTST6XO4WbfoOZaLEi07.0FO4IDOxwiNyAjMwEzW}
> MSG
Excellent work! You found window 0!
Here is your flag: pwn.college{8C-MrLQtTST6XO4WbfoOZaLEi07.0FO4IDOxwiNyAjMwEzW}
```

### New Learnings
How screen sessions can have different windows running at the same time, and how we can mess with them using the following shortcuts:  
- `Ctrl-A c` - Creates a new window
- `Ctrl-A n` - Goes to next window
- `Ctrl-A p` - Goes to previous window
- `Ctrl-A 0` through `Ctrl-A 9` - Jumps directly to window 0-9
- `Ctrl-A "` - brings up a selection menu of all of the windows

## Detaching and Attaching (tmux)

### Solve
**Flag:** `pwn.college{QNFR9mx0Em8ir7JNilEBzP1B9Dv.0VO4IDOxwiNyAjMwEzW}`

In this challenge we have to do the exact same thing as in the second challenge in this module, only this time using `tmux`. So, I launched a virtual terminal by running `tmux`, and then detached from it by pressing `Ctrl+B` and `d`. Then, after running `/challenge/run`, reattached to the session using `tmux attach` (`tmux a` would've worked as well) to get the flag.

```bash
hacker@terminal-multiplexing~detaching-and-attaching-tmux:~$ tmux
[detached (from session 0)]
hacker@terminal-multiplexing~detaching-and-attaching-tmux:~$ /challenge/run
Found detached tmux session: 0
Sending flag to your tmux session...

Flag sent! Now reattach to your tmux session with:
  tmux attach

You'll find the flag waiting for you there!
hacker@terminal-multiplexing~detaching-and-attaching-tmux:~$ tmux attach
```
```bash
hacker@terminal-multiplexing~detaching-and-attaching-tmux:~$  echo Congratulations, here is your flag: pwn.college{QNFR9mx0Em8ir7JNilEBzP1B9Dv.0VO4IDOxwiNyAjMwEzW}
Congratulations, here is your flag: pwn.college{QNFR9mx0Em8ir7JNilEBzP1B9Dv.0VO4IDOxwiNyAjMwEzW}
```

### New Learnings
`tmux` is another program that lets you run virtual terminal sessions. What's different for this is that all key bindings for this start with `Ctrl+B`, to list all current sessions you use `tmux ls`, and to reattach to a session you use `tmux attach` or `tmux a`.

## Switching Windows (tmux)

### Solve
**Flag:** `pwn.college{UcJJ9isibFSLM5v60uRTRFWGj1x.0FM5IDOxwiNyAjMwEzW}`

I reattach to the tmux session using `tmux a`, which takes me to window 1. Then to navigate to window 0, I could use either `Ctrl+B` followed by "0", or followed by "p". I could also use `Ctrl+B` and "w", which would open up the window picker, from where I can choose the window which I want to navigate to. On doing so, I got the flag.

```bash
hacker@terminal-multiplexing~switching-windows-tmux:~$ tmux ls
challenge_session: 2 windows (created Thu Oct  2 07:08:12 2025)
hacker@terminal-multiplexing~switching-windows-tmux:~$ tmux a
```
Window 1:
```bash
hacker@terminal-multiplexing~switching-windows-tmux:~$  cat <<MSG
> Welcome to the tmux window switching challenge!
> You are currently in window 1.
> The flag is hidden in window 0.
> Use Ctrl-B 0 to switch to window 0!
> MSG
Welcome to the tmux window switching challenge!
You are currently in window 1.
The flag is hidden in window 0.
Use Ctrl-B 0 to switch to window 0!
```
Window 0:
```bash
hacker@terminal-multiplexing~switching-windows-tmux:~$  cat <<MSG
> Excellent work! You found window 0!
> Here is your flag: pwn.college{UcJJ9isibFSLM5v60uRTRFWGj1x.0FM5IDOxwiNyAjMwEzW}
> MSG
Excellent work! You found window 0!
Here is your flag: pwn.college{UcJJ9isibFSLM5v60uRTRFWGj1x.0FM5IDOxwiNyAjMwEzW}
```
Window picker (after navigating to window 0):
```bash
(0) - challenge_session: 2 windows (attached)
(1) ├─> 0: [tmux]*
(2) └─> 1: bash-
```

### New Learnings
How tmux sessions can have different windows running at the same time, and how we can mess with them using the following shortcuts:  
- `Ctrl-B c` - Creates a new window
- `Ctrl-B n` - Goes to next window
- `Ctrl-B p` - Goes to previous window
- `Ctrl-B 0` through `Ctrl-B 9` - Jumps directly to window 0-9
- `Ctrl-B w` - brings up the window picker