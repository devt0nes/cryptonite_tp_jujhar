# Untangling Users

## Becoming root with su

### Solve
**Flag:** `pwn.college{sjLk_6I7t3QkYXokraEeVLaKz_x.QX1UDN1wiNyAjMwEzW}`

We have to first use `su` to elevate to `root`, and that asks for a root password, which we already have. After becoming `root`, I found the flag file using `ls` and read it with `cat`.

```bash
su
Password: 
```
(The terminal hides the password by default)
```bash
ls
COLLEGE  Desktop  PWN  echo  f  instructions  myflag  not-the-flag  output  r  readflag  the-flag  w
cat not-the-flag
pwn.college{sjLk_6I7t3QkYXokraEeVLaKz_x.QX1UDN1wiNyAjMwEzW}
```

### New Learnings
Using the `su` ("substitute user") command (which is a setuid binary) to become root.

## Other users with su

### Solve
**Flag:** `pwn.college{Aw6gAHGSkvhwkEApaBie6N9jIrl.QX2UDN1wiNyAjMwEzW}`

To switch to the user 'zardus', I gave that username as an argument to `su`. On entering the password and successfully switching, running the `/challenge/run` program gave me the flag.

```bash
su zardus
Password: 

/challenge/run
Congratulations, you have become Zardus! Here is your flag:
pwn.college{Aw6gAHGSkvhwkEApaBie6N9jIrl.QX2UDN1wiNyAjMwEzW}
```

### New Learnings
Using `su` to switch to other users too rather than just root.

## Cracking passwords

### Solve
**Flag:** `pwn.college{MD49QaxTqEALiz3BCYTfdM921Y-.QX3UDN1wiNyAjMwEzW}`

As we have a copy of `/etc/shadow` (in `/challenge/shadow-leak`), I used *John the Ripper* to crack "zardus"'s password, and once I got it I logged in using it and ran `/challenge/run` to get the flag.

```bash
john /challenge/shadow-leak
Created directory: /home/hacker/.john
Loaded 1 password hash (crypt, generic crypt(3) [?/64])
Press 'q' or Ctrl-C to abort, almost any other key for status
aardvark         (zardus)
1g 0:00:00:20 100% 2/3 0.04816g/s 280.4p/s 280.4c/s 280.4C/s Johnson..buzz
Use the "--show" option to display all of the cracked passwords reliably
Session completed
```
```bash
su zardus
Password: 

/challenge/run
Congratulations, you have become Zardus! Here is your flag:
pwn.college{MD49QaxTqEALiz3BCYTfdM921Y-.QX3UDN1wiNyAjMwEzW}
```

### New Learnings
Leaked `/etc/shadow` files can be exploited to get users' passwords using tools such as *John the Ripper* (which can be used with the command `john`).

## Using sudo

### Solve
**Flag:** `pwn.college{04SxN4Vs75NGpteXyOxMneFas5l.QX4UDN1wiNyAjMwEzW}`

Rather than becoming root with `su` and then running commands from the shell that is launched, using `sudo` (`su`, do) to read the flag lets us do so as root (given that we have access, which is specified in `/etc/sudoers`). 

```bash
sudo cat /flag
pwn.college{04SxN4Vs75NGpteXyOxMneFas5l.QX4UDN1wiNyAjMwEzW}
```

### New Learnings
How `sudo` can be used to run commands as root (and how that's better than using `su`, which is neither as convenient nor as safe).