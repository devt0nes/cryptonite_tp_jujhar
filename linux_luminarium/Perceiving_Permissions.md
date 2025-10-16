# Perceiving Permissions

## Changing File Ownership

### Solve
**Flag:** `pwn.college{4X5IWC8C2-7fMUh9esUSTNvYQl2.QXxEjN0wiNyAjMwEzW}`

Using `ls -l`, I got a list of the files in the home directory with their owners and permissions.

```bash
ls -l
total 48
-rw-r--r-- 1 hacker hacker   4 Sep 30 15:50 COLLEGE
drwxr-xr-x 1 hacker hacker   0 Feb  3  2025 Desktop
-rw-r--r-- 1 hacker hacker   8 Sep 30 16:18 PWN
-rw-r--r-- 1 root   hacker  77 Sep 30 17:28 echo
-rw-r--r-- 1 root   hacker  60 Sep 26 03:50 f
-rw-r--r-- 1 hacker hacker 829 Sep 30 16:13 instructions
-rw-r--r-- 1 hacker hacker  95 Sep 30 16:13 myflag
lrwxrwxrwx 1 hacker hacker   5 Sep 27 06:57 not-the-flag -> /flag
-rw-r--r-- 1 root   hacker  77 Sep 30 17:18 output
-rw-r--r-- 1 root   hacker  60 Feb  4  2025 r
lrwxrwxrwx 1 hacker hacker   5 Sep 27 06:43 readflag -> /flag
-rw-r--r-- 1 hacker hacker 437 Sep 30 16:03 the-flag
-rw-r--r-- 1 root   hacker  60 Feb  4  2025 w
```

Even though we are already the owner of the `readflag` and `not-the-flag` files, they are simply symlinks to the actual flag file, which is still owned by root. To change that and make **hacker** the owner, I used `chown`, and then was able to access the flag.

```bash
chown hacker not-the-flag
cat not-the-flag
pwn.college{4X5IWC8C2-7fMUh9esUSTNvYQl2.QXxEjN0wiNyAjMwEzW}
```

### New Learnings
Using `chown` ("change owner") to change the ownership of files amongst users.

## Groups and Files

### Solve
**Flag:** `pwn.college{8H5RHesfr13c0ZalbbYlrf3RsL8.QXxcjM1wiNyAjMwEzW}`

The flag is currently owned by the group `root`, but since we're the user `hacker`, we have the permission to change it using `chgrp` to allow us to read it as well.

```bash
chgrp hacker not-the-flag
cat not-the-flag
pwn.college{8H5RHesfr13c0ZalbbYlrf3RsL8.QXxcjM1wiNyAjMwEzW}
```

### New Learnings
Using `chgrp` ("change group") to change the ownership of files amongst groups.

## Fun With Groups Names

### Solve
**Flag:** `pwn.college{wUECuK9jMOXJfyyJHrk-kRStfpm.QXycjM1wiNyAjMwEzW}`

Using `id` showed me that the user `hacker` is part of the group `grp5352`. Using `chgrp` to change the group ownership of the flag file to that allowed me to access and read the flag.

```bash
id
uid=1000(hacker) gid=1000(grp5352) groups=1000(grp5352)

chgrp grp5352 not-the-flag
cat not-the-flag
pwn.college{wUECuK9jMOXJfyyJHrk-kRStfpm.QXycjM1wiNyAjMwEzW}
```

### New Learnings
Group names are never the same as user names, but we can easily check what it is using the `id` command.

## Changing Permissions

### Solve
**Flag:** `pwn.college{kQemtlXiFSXeVV7U5QFbEBDHTC4.QXzcjM1wiNyAjMwEzW}`

Here, `/flag` file was owned by root, and in order for us to read it as well, I used the `chmod` command with the mode `o+r` (which is basically giving read access to other users). Then, I could read the file and get the flag.

```bash
chmod o+r /flag
cat /flag
pwn.college{kQemtlXiFSXeVV7U5QFbEBDHTC4.QXzcjM1wiNyAjMwEzW}
```

### New Learnings
Using `chmod` to change file permissions (the mode is specified as: **WHO+/-WHAT**).

## Executable Files

### Solve
**Flag:** `pwn.college{MuyTcuQAdeQtv4xA-48E6AkDHTU.QXyEjN0wiNyAjMwEzW}`

Here, the `/challenge/run` program's permissions must be updated so we can execute it. In order to do that, I used `chmod` with the mode `u+x`, following which I could successfully run the program and get the flag.

```bash
chmod u+x /challenge/run
/challenge/run
Successful execution! Here is your flag:
pwn.college{MuyTcuQAdeQtv4xA-48E6AkDHTU.QXyEjN0wiNyAjMwEzW}
```

### New Learnings
How `chmod` can be used to make files executable by different users as well.

## Permission Tweaking Practice

### Solve
**Flag:** `pwn.college{0NSXJAC3KY0OYjQ1QrXX7KF2fcQ.QXwEjN0wiNyAjMwEzW}`

This one required modifying the file permissions eight separate times according to the specifications given. After getting through all the rounds, I was allowed to modify the permissions of `/flag` so I could read it and get the flag.

```bash
chmod u+x,g+wx /challenge/pwn
chmod g-w /challenge/pwn
chmod o-r /challenge/pwn
chmod u=w,go= /challenge/pwn
chmod u=rwx,g=rwx,o= /challenge/pwn
chmod o+rwx /challenge/pwn
chmod a-w /challenge/pwn
chmod go= /challenge/pwn
```
```bash
chmod u+r /flag
cat /flag
pwn.college{0NSXJAC3KY0OYjQ1QrXX7KF2fcQ.QXwEjN0wiNyAjMwEzW}
```

### New Learnings
How to alter file permissions an switch between them one after another.

## Permission Setting Practice

### Solve
**Flag:** `pwn.college{wciFJUqB8tXWGM3udZhLwuR_2bg.QXzETO0wiNyAjMwEzW}`

Like the previous challenge, this one too required modifying file permissions multiple times, this time explicitly using the '=' character and chaining modes (which I had to do in the previous challenge as well as it was required).

```bash
chmod u=r,g=w,o=w /challenge/pwn
chmod u=w,g=rwx,o=x /challenge/pwn
chmod g-w /challenge/pwn
chmod u-w,g-rx /challenge/pwn
chmod u=w,g=rx,o= /challenge/pwn
chmod g+w,o+w /challenge/pwn
chmod u+rx,g-w,o+r-w /challenge/pwn
chmod u-wx,g+w-x /challenge/pwn
```
```bash
chmod u=r /flag
cat /flag
pwn.college{wciFJUqB8tXWGM3udZhLwuR_2bg.QXzETO0wiNyAjMwEzW}
```

### New Learnings
Same as last.

## The SUID Bit

### Solve
**Flag:** `pwn.college{Y2ggtPYRhaQEFym-58-zvQ9Ls4o.QXzEjN0wiNyAjMwEzW}`

As told, we need to make the `/challenge/getroot` program executable with *SUID*. To do so, I used the `chmod` command once again to edit permissions, with the mode this time being `u+s`.

```bash
chmod u+s /challenge/getroot
/challenge/getroot
SUCCESS! You have set the suid bit on this program, and it is running as root! 
Here is your shell...
cat /flag
pwn.college{Y2ggtPYRhaQEFym-58-zvQ9Ls4o.QXzEjN0wiNyAjMwEzW}
```

### New Learnings
How to set the *SUID* bit using `chmod` so we can run a program as the owner of that program's file.