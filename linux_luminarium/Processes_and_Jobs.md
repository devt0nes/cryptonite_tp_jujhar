# Processes and Jobs

## Listing Processes

### Solve
**Flag:** `pwn.college{k-POowNeNbgPPfTHj_fZOTfhIrE.QX4MDO0wiNyAjMwEzW}`

Opening the running processes list using `ps -ef` or `ps aux`, we get a list of processes that are currently underway, and the one useful to us is `/challenge/2201-run-4820`. On running it in the command line, it returned the flag.

```bash
ps aux
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.1  0.0   1056   640 ?        Ss   00:03   0:00 /sbin/docker-init -- /nix/var/nix/profiles/dojo-workspace/bin/dojo-init /run/do
root           7  0.1  0.0 231708  2560 ?        S    00:03   0:00 /run/dojo/bin/sleep 6h
root         132  0.0  0.0   4132  2560 ?        S    00:03   0:00 /challenge/2201-run-4840
root         135  0.0  0.0   2744  1600 ?        S    00:03   0:00 sleep 6h
hacker       146  0.1  0.0  36972 21760 ?        Sl   00:03   0:00 /nix/store/g0q8n7xfjp7znj41hcgrq893a9m0i474-ttyd-1.7.7/bin/ttyd --port 7681 --i
hacker       150  0.0  0.0 231940  4160 pts/0    Ss   00:03   0:00 /run/dojo/bin/bash --login
hacker       163  0.0  0.0 233600  3840 pts/0    R+   00:04   0:00 ps aux
```
```bash
/challenge/2201-run-4840
Yahaha, you found me! Here is your flag:
pwn.college{k-POowNeNbgPPfTHj_fZOTfhIrE.QX4MDO0wiNyAjMwEzW}
Now I will sleep for a while (so that you could find me with 'ps').
```

### New Learnings
Listing all running processes using `ps -ef` or `ps aux` along with keys details (and how changing the flags to `-ofww` or `auxww` will disable the terminal-width truncation).

## Killing  Processes

### Solve
**Flag:** `pwn.college{AArEXuQLL6wjcW2PKJ6-plZSCmn.QXyQDO0wiNyAjMwEzW}`

First, we pull up the list of all running processes using `ps -ef`, where we find the PID of `/challenge/dont_run`. On doing so, we give it as an argument to the `kill` command to terminate it, after which we can run `/challenge/run` to get the flag.

```bash
ps -ef
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 00:22 ?        00:00:00 /sbin/docker-init -- /nix/var/nix/profiles/dojo-workspace/bin/dojo-init /run/dojo/bin/sleep 6h
root           7       1  0 00:22 ?        00:00:00 /run/dojo/bin/sleep 6h
root         135       1  0 00:22 ?        00:00:00 su -c /challenge/.launcher hacker
hacker       136     135  0 00:22 ?        00:00:00 /challenge/dont_run
hacker       137     136  0 00:22 ?        00:00:00 sleep 6h
hacker       148       1  0 00:22 ?        00:00:00 /nix/store/g0q8n7xfjp7znj41hcgrq893a9m0i474-ttyd-1.7.7/bin/ttyd --port 7681 --interface 0.0.0.
hacker       152     148  0 00:22 pts/0    00:00:00 /run/dojo/bin/bash --login
hacker       162     152  0 00:24 pts/0    00:00:00 ps -ef
```
```bash
kill 136
/challenge/run
Great job! Here is your payment:
pwn.college{AArEXuQLL6wjcW2PKJ6-plZSCmn.QXyQDO0wiNyAjMwEzW}
```

### New Learnings
Terminating a process can be done using `kill` (by passing its process identifier to it).

## Interrupting Processes

### Solve
**Flag:** `pwn.college{sR2OuBsynxBVqur6J86xSHgg1W8.QXzQDO0wiNyAjMwEzW}`

On running `/challenge/run`, it starts a process that pauses midway and doesn't give us the flag, and using the `Ctrl+C` hotkey we must interrupt and exit the process.

```bash
/challenge/run
I could give you the flag... but I won't, until this process exits. Remember, 
you can force me to exit with Ctrl-C. Try it now!
^C
Good job! You have used Ctrl-C to interrupt this process! Here is your flag:
pwn.college{sR2OuBsynxBVqur6J86xSHgg1W8.QXzQDO0wiNyAjMwEzW}
```

### New Learnings
The `Ctrl+C` hotkey can be used to interrupt processes midway and cleanly exit the application.

## Killing Misbehaving Processes

### Solve
**Flag:** `pwn.college{AkO9u_VjWRkXkoUZ_-RtAQFT5O6.0FNzMDOxwiNyAjMwEzW}`

First, I used `ps -ef` to see all processes that were running.
```bash
ps -ef
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 06:40 ?        00:00:00 /sbin/docker-init -- /nix/var/nix/profiles/dojo-workspace/bin/dojo-init /ru
root           7       1  0 06:40 ?        00:00:00 /run/dojo/bin/sleep 6h
root         137       1  0 06:40 ?        00:00:00 /bin/bash /challenge/.init
root         138       1  0 06:40 ?        00:00:00 /bin/bash /challenge/.init
root         139       1  0 06:40 ?        00:00:00 su -c exec /challenge/decoy > /tmp/flag_fifo hacker
root         140     137  0 06:40 ?        00:00:00 sleep 6h
root         141     138  0 06:40 ?        00:00:00 sleep 6h
hacker       142     139  0 06:40 ?        00:00:00 /usr/bin/python /challenge/decoy
hacker       153       1  1 06:40 ?        00:00:00 /nix/store/a1kxazxkgw7mjbjgisvah95p1r3n5ykl-nodejs-22.16.0/bin/node /nix/st
hacker       176     153 10 06:40 ?        00:00:05 /nix/store/a1kxazxkgw7mjbjgisvah95p1r3n5ykl-nodejs-22.16.0/bin/node /nix/st
hacker       250     176 17 06:41 ?        00:00:01 /nix/store/a1kxazxkgw7mjbjgisvah95p1r3n5ykl-nodejs-22.16.0/bin/node --dns-r
hacker       262     176  5 06:41 ?        00:00:00 /nix/store/a1kxazxkgw7mjbjgisvah95p1r3n5ykl-nodejs-22.16.0/bin/node /nix/st
hacker       329     262  0 06:41 pts/1    00:00:00 /run/dojo/bin/bash --init-file /nix/store/5hs5m65ajn7i3s6k20gzks9s7g5avn3w-
hacker       371     329  0 06:41 pts/1    00:00:00 ps -ef
```

The process that's currently using up the named pipe has the PID '142'. So, I stopped it with the `kill` command. Then, as the FIFO is now free to use by `/challenge/run`, we can run the command in one terminal to write the flag to the file, and `cat` the file in another (to complete the process).
```bash
kill 142
/challenge/run
Sending the flag to /tmp/flag_fifo!
```
```bash
cat /tmp/flag_fifo
pwn.college{LFuIAexMkbqHTap9Juq6joPspYZizOarSaMDV-ggPsZg5Oz}
pwn.college{RFsZxq5B26OhCHjLmYM5aVYFK0bK7lTWyO5jFDcrdRrRvRi}
pwn.college{nnoMHf-ya2rGgnIjtwQLozfIDqkROdSbxkqAdljk3lEYMQe}
pwn.college{W8LeULbORl4mMhn4FkZ5IP6OQmap9crmDfRzJXBqryNV3rK}
pwn.college{QRW6xEvYl36r3oeCAkILTk6kaMfMixtfRGABZ6XK5dT2LIU}
pwn.college{HlLe4gXVbcurAbqrkzCukYdwEWZPUKhMKxIpWmI4ume7ppO}
...
pwn.college{AkO9u_VjWRkXkoUZ_-RtAQFT5O6.0FNzMDOxwiNyAjMwEzW}
```
**Note**: The decoy flags in `/tmp/flag_fifo` are there because we killed the process while that data was still in the pipe, causing it to proceed to the other end when called with `cat`.

### New Learnings
How sometimes a process may be utilizing a necessary resource that we require and so, in order to get access to it, we must kill the process.

## Suspending Processes

### Solve
**Flag:** `pwn.college{AtKXC61X8M2gZt2BdTyAbspqiTW.QX1QDO0wiNyAjMwEzW}`

I started the `/challenge/run` program, and then suspended it to the background using the `Ctrl+Z` hotkey. Then on running another instance of the program, it checked the running processes, which did already include itself, and returned the flag.

```bash
/challenge/run
I'll only give you the flag if there's already another copy of me running in 
this terminal... Let's check!

UID          PID    PPID  C STIME TTY          TIME CMD
root         312     302  0 07:00 pts/1    00:00:00 bash /challenge/run
root         314     312  0 07:00 pts/1    00:00:00 ps -f

I don't see a second me!

To pass this level, you need to suspend me and launch me again! You can 
background me with Ctrl-Z or, if you're not ready to do that for whatever 
reason, just hit Enter and I'll exit!
^Z
[1]+  Stopped                 /challenge/run
```
```bash
/challenge/run
I'll only give you the flag if there's already another copy of me running in 
this terminal... Let's check!

UID          PID    PPID  C STIME TTY          TIME CMD
root         312     302  0 07:00 pts/1    00:00:00 bash /challenge/run
root         319     302  0 07:00 pts/1    00:00:00 bash /challenge/run
root         321     319  0 07:00 pts/1    00:00:00 ps -f

Yay, I found another version of me! Here is the flag:
pwn.college{AtKXC61X8M2gZt2BdTyAbspqiTW.QX1QDO0wiNyAjMwEzW}
```

### New Learnings
How `Ctrl+Z` can be used to suspend a process to the background.

## Resuming Processes

### Solve
**Flag:** `pwn.college{sX4SwOO4A5CItzhurfuwQuJSLoK.QX2QDO0wiNyAjMwEzW}`

First we run the program, then suspend it using `Ctrl+Z`, and then resume it using the `fg` (builtin) command to get the flag.

```bash
/challenge/run
Let's practice resuming processes! Suspend me with Ctrl-Z, then resume me with 
the 'fg' command! Or just press Enter to quit me!
^Z
[1]+  Stopped                 /challenge/run
```
```bash
fg
/challenge/run
I'm back! Here's your flag:
pwn.college{sX4SwOO4A5CItzhurfuwQuJSLoK.QX2QDO0wiNyAjMwEzW}
Don't forget to press Enter to quit me!

Goodbye!
```

### New Learnings
The `fg` command, which can be used to resume and bring to the foreground processes that were suspended.

## Backgrounding Processes

### Solve
**Flag:** `pwn.college{I1y4Ku0lUHW5-xlflDKInBwTPV6.QX3QDO0wiNyAjMwEzW}`

First, I ran the `/challenge/run` command and suspended it to the background using `Ctrl+Z`. Then, to resume it *in the background*, I ran the `bg` (builtin) command. On running `/challenge/run` again, it checked for it in the processes running, and on finding it gave the flag.

```bash
/challenge/run
I'll only give you the flag if there's already another copy of me running *and 
not suspended* in this terminal... Let's check!

UID          PID STAT CMD
root         146 S+   bash /challenge/run
root         148 R+   ps -o user=UID,pid,stat,cmd

I don't see a second me!

To pass this level, you need to suspend me, resume the suspended process in the 
background, and then launch a new version of me! You can background me with 
Ctrl-Z (and resume me in the background with 'bg') or, if you're not ready to 
do that for whatever reason, just hit Enter and I'll exit!
^Z
[1]+  Stopped                 /challenge/run
```
```bash
bg
[1]+ /challenge/run &


Yay, I'm now running the background! Because of that, this text will probably 
overlap weirdly with the shell prompt. Don't panic; just hit Enter a few times 
to scroll this text out.
```
```bash
/challenge/run
I'll only give you the flag if there's already another copy of me running *and 
not suspended* in this terminal... Let's check!

UID          PID STAT CMD
root         146 S    bash /challenge/run
root         156 S    sleep 6h
root         157 S+   bash /challenge/run
root         159 R+   ps -o user=UID,pid,stat,cmd

Yay, I found another version of me running in the background! Here is the flag:
pwn.college{I1y4Ku0lUHW5-xlflDKInBwTPV6.QX3QDO0wiNyAjMwEzW}
```

### New Learnings
The `bg` command, which can be used to resume processes that were suspended in the background itself.

## Foregrounding Processes

### Solve
**Flag:** `pwn.college{cPDX_1eY9XBj60xT8lJVkz0zjcd.QX4QDO0wiNyAjMwEzW}`

First, I had to suspend the `/challenge/run` process using `Ctrl+Z`, followed by resuming it in the background using `bg`. Now, in a previous challenge, `fg` was used to take a suspended process from the background and resume it in the foreground, but here on running it it will take the process running in the background and bring it to the foreground of the terminal.

```bash
/challenge/run
To pass this level, you need to suspend me, resume the suspended process in the 
background, and *then* foreground it without re-suspending it! You can 
background me with Ctrl-Z (and resume me in the background with 'bg') or, if 
you're not ready to do that for whatever reason, just hit Enter and I'll exit!
^Z
[1]+  Stopped                 /challenge/run
```
```bash
bg
[1]+ /challenge/run &


Yay, I'm now running the background! Because of that, this text will probably 
overlap weirdly with the shell prompt. Don't panic; just hit Enter a few times 
to scroll this text out. After that, resume me into the foreground with 'fg'; 
I'll wait.
```
```bash
fg
/challenge/run
YES! Great job! I'm now running in the foreground. Hit Enter for your flag!

pwn.college{cPDX_1eY9XBj60xT8lJVkz0zjcd.QX4QDO0wiNyAjMwEzW}
```

### New Learnings
How `fg` can not only be used to take a suspended process from the background and resume it in the foreground, but also to take a process running in the background and bring it to the foreground of the terminal.

## Starting Backgrounded Processes

### Solve
**Flag:** `pwn.college{YiKsKmIXF0TNZrILbGW9L09nXC6.QX5QDO0wiNyAjMwEzW}`

To start the `/challenge/run` program backgrounded, we must simply type it out on the terminal and append it with a `&` character.

```bash
/challenge/run &
[1] 146


Yay, you started me in the background! Because of that, this text will probably 
overlap weirdly with the shell prompt, but you're used to that by now...

Anyways! Here is your flag!
pwn.college{YiKsKmIXF0TNZrILbGW9L09nXC6.QX5QDO0wiNyAjMwEzW}
```

### New Learnings
Using the '&' character at the end of a command can be used to run it directly in the background.

## Process Exit Codes

### Solve
**Flag:** `pwn.college{QaBdmXiifuxI08Q1Rc5BUQSokGI.QX5YDO1wiNyAjMwEzW}`

After running `/challenge/get-code`, we get its exit code which is stored in the `?` variable by `echo`ing it. Then, we pass that code to `/challenge/submit-code` to get the flag.

```bash
/challenge/get-code
Exiting with an error code!

echo $?
193

/challenge/submit-code 193
CORRECT! Here is your flag:
pwn.college{QaBdmXiifuxI08Q1Rc5BUQSokGI.QX5YDO1wiNyAjMwEzW}
```

### New Learnings
The `?` variable stores the exit code of the most recent command executed (typically '0' when its successful, and non-zero otherwise).