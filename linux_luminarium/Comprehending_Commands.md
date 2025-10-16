# Comprehending Commands

## cat: not the pet, but the command!
One of the most critical Linux commands is `cat`. `cat` is most often used for reading out files, like so:

```bash
hacker@dojo:~$ cat /challenge/DESCRIPTION.md
One of the most critical Linux commands is `cat`.
`cat` is most often used for reading out files, like so:
```    

`cat` will con**cat**enate (hence the name) multiple files if provided multiple arguments. For example:

```bash
hacker@dojo:~$ cat myfile
This is my file!
hacker@dojo:~$ cat yourfile
This is your file!
hacker@dojo:~$ cat myfile yourfile
This is my file!
This is your file!
hacker@dojo:~$ cat myfile yourfile myfile
This is my file!
This is your file!
This is my file!
```    

Finally, if you give no arguments at all, `cat` will read from the terminal input and output it. We'll explore that in later challenges...

In this challenge, I will copy the flag to the `flag` file in your home directory (where your shell starts). Go read it with `cat`!

### Solve
**Flag:** `pwn.college{kc1m_DbNHCeXAQrgyar1VWX9y8Z.QXxcTN0wiNyAjMwEzW}`

Getting the flag was straightforward, all it required was reading the `flag` file located in the home directory using `cat` (which displays its text contents).

```bash
cat flag
pwn.college{kc1m_DbNHCeXAQrgyar1VWX9y8Z.QXxcTN0wiNyAjMwEzW}
```

## catting absolute paths
In the last level, you did `cat flag` to read the flag out of your home directory! You can, of course, specify `cat`'s arguments as absolute paths:

```bash
hacker@dojo:~$ cat /challenge/DESCRIPTION.md
In the last level, you did `cat flag` to read the flag out of your home directory!
You can, of course, specify `cat`'s arguments as absolute paths:
...
```   

In this directory, I will not copy it to your home directory, but I will make it readable. You can read it with `cat` at its absolute path: `/flag`.

### Solve
**Flag:** `pwn.college{gMu8eNoIvNPf-cafRU24P88Gjv0.QX5ETO0wiNyAjMwEzW}`

This time the 'flag' file is located directly in the root directory, so reading it with the `cat` command requires the absolute path of the file, which is `/flag`.

```bash
cat /flag
pwn.college{gMu8eNoIvNPf-cafRU24P88Gjv0.QX5ETO0wiNyAjMwEzW}
```

## more catting practice
You can specify all sorts of paths as arguments to commands, and we'll practice some more with `cat`. In this level, I'll put the flag in some crazy directory, and I will not allow you to change directories with `cd`, so no `cat flag` for you. You must retrieve the flag by absolute path, wherever it is.

### Solve
**Flag:** `pwn.college{I2Brfydwo9reRoz-3x0iZK_ebhH.QXwITO0wiNyAjMwEzW}`

On starting the challenge, we're given the absolute path of the 'flag' file;
```
You cannot use the 'cd' command in this level, and must retrieve the flag by 
absolute path. Plus, I hid the flag in a different directory! You can find it 
in the file /usr/include/rpc/flag. Go cat it out **without** cding into that 
directory!
```

As using `cd` isn't allowed, I read the file from the directory I was currently in by giving its absolute path as an argument to the `cat` command.

```bash
cat /usr/include/rpc/flag
pwn.college{I2Brfydwo9reRoz-3x0iZK_ebhH.QXwITO0wiNyAjMwEzW}
```

## grepping for a needle in a haystack
Sometimes, the files that you might `cat` out are too big. Luckily, we have the `grep` command to search for the contents we need! We'll learn it in this challenge.

There are many ways to `grep`, and we'll learn on way here:

```bash
hacker@dojo:~$ grep SEARCH_STRING /path/to/file
```    

Invoked like this, `grep` will search the file for lines of text containing `SEARCH_STRING` and print them to the console.

In this challenge, I've put a hundred thousand lines of text into the `/challenge/data.txt` file. Grep it for the flag!

HINT: The flag always starts with the text `pwn.college`.  

### Solve
**Flag:** `pwn.college{I5WbYMSxrL5JUk8LA4fdq8jstmI.QX3EDO0wiNyAjMwEzW}`

As given, we need to search for the flag within the `data.txt` file located at `/challenge` using the `grep` command. As the flag starts with 'pwn.college', that's the string I gave to `grep` to look for. 

```bash
grep pwn.college /challenge/data.txt
pwn.college{I5WbYMSxrL5JUk8LA4fdq8jstmI.QX3EDO0wiNyAjMwEzW}
```

## comparing files
When looking for changes between similar files, eyeballing them might not be the most efficient approach! This is where the `diff` command becomes invaluable.

`diff` compares two files line by line and shows you exactly what's different between them. For example:

```bash
hacker@dojo:~$ cat file1
hello
world
hacker@dojo:~$ cat file2
hello
universe
hacker@dojo:~$ diff file1 file2
2c2
< world
---
> universe
```    

The output tells us that line 2 changed (`2c2`), with `world` in the first file (`<`) being replaced by `universe` in the second file (`>`).

Sometimes, when new lines are added, you'll see something like:

```bash
hacker@dojo:~$ cat old
pwn
hacker@dojo:~$ cat new
pwn
college
hacker@dojo:~$ diff old new
1a2
> college
```    

This tells us that after line 1 in the first file, the second file has an additional line (`1a2` means "after line 1 of file1, add line 2 of file2").

Now for your challenge! There are two files in `/challenge`:

*   `/challenge/decoys_only.txt` contains 100 fake flags
*   `/challenge/decoys_and_real.txt` contains all 100 fake flags plus the one real flag

Use `diff` to find what's different between these files and get your flag!

### Solve
**Flag:** `pwn.college{4NuLHXAoNhwxe7I5mOO9NJ6tjWy.01MwMDOxwiNyAjMwEzW}`

As mentioned, using the `diff` command with both files as arguments will give all the differences in both. Doing that here gives `94a95`, which signals that after the 94th line of the first file 'decoys_only.txt', there's an additional one which is the 95th line of 'decoys_and_real.txt', and this is the flag.  

```bash
diff /challenge/decoys_only.txt /challenge/decoys_and_real.txt
94a95
> pwn.college{4NuLHXAoNhwxe7I5mOO9NJ6tjWy.01MwMDOxwiNyAjMwEzW}
```

## listing files
So far, we've told you which files to interact with. But directories can have lots of files (and other directories) inside them, and we won't always be here to tell you their names. You'll need to learn to **l**i**s**t their contents using the `ls` command!

`ls` will list files in all the directories provided to it as arguments, and in the current directory if no arguments are provided. Observe:

```bash
hacker@dojo:~$ ls /challenge
run
hacker@dojo:~$ ls
Desktop    Downloads  Pictures  Templates
Documents  Music      Public    Videos
hacker@dojo:~$ ls /home/hacker
Desktop    Downloads  Pictures  Templates
Documents  Music      Public    Videos
hacker@dojo:~$
```    

In this challenge, we've named `/challenge/run` with some random name! List the files in `/challenge` to find it.  

### Solve
**Flag:** `pwn.college{A_G36WqVMSVPrH2RLFcnwX_vdUD.QX4IDO0wiNyAjMwEzW}`

Listing all the files located in the '/challenge' directory using `ls` gave me this:
```bash
ls /challenge
14959-renamed-run-30090  DESCRIPTION.md
```

So the file here that we are supposed to look for is '14959-renamed-run-30090', and executing it using its absolute path outputted the flag.

```bash
/challenge/14959-renamed-run-30090
Yahaha, you found me! Here is your flag:
pwn.college{A_G36WqVMSVPrH2RLFcnwX_vdUD.QX4IDO0wiNyAjMwEzW}
```

## touching files
Of course, _you_ can also create files! There are several ways to do this, but we'll look at a simple command here. You can create a new, blank file by _touching_ it with the `touch` command:

```bash
hacker@dojo:~$ cd /tmp
hacker@dojo:/tmp$ ls
hacker@dojo:/tmp$ touch pwnfile
hacker@dojo:/tmp$ ls
pwnfile
hacker@dojo:/tmp$
```    

It's that simple! In this level, please create two files: `/tmp/pwn` and `/tmp/college`, and run `/challenge/run` to get your flag!  

### Solve
**Flag:** `pwn.college{EDFOk_p2roQmWB83bbSMPmtlYYt.QXwMDO0wiNyAjMwEzW}`

As mentioned, we're supposed to create two files, 'pwn' and 'college', in the '/tmp' directory using the 'touch' command. Doing this and then running the '/challenge/run' program gave me the flag.

```bash
touch /tmp/pwn
touch /tmp/college
/challenge/run
Success! Here is your flag:
pwn.college{EDFOk_p2roQmWB83bbSMPmtlYYt.QXwMDO0wiNyAjMwEzW}
```

## removing files
Files are all around you. Like candy wrappers, there'll eventually be too many of them. In this level, we'll learn to clean up!

In Linux, you **r**e**m**ove files with the `rm` command, as so:

```bash
hacker@dojo:~$ touch PWN
hacker@dojo:~$ touch COLLEGE
hacker@dojo:~$ ls
COLLEGE     PWN
hacker@dojo:~$ rm PWN
hacker@dojo:~$ ls
COLLEGE
hacker@dojo:~$
```    

Let's practice. This challenge will create a `delete_me` file in your home directory! Delete it, then run `/challenge/check`, which will make sure you've deleted it and then give you the flag!  

### Solve
**Flag:** `pwn.college{8dps9dG-GV8B409P2dCoSA2rxbp.QX2kDM1wiNyAjMwEzW}`

I deleted the 'delete_me' file using `rm` (by giving the file name as the argument), and to verify that it was removed, I used `ls` to check all existing files.
```bash
rm delete_me
ls
Desktop  f  r  w
```

Now since the required file was deleted, I proceeded to the next step, which was running the `/challenge/check` program to get the flag.
```bash
/challenge/check
Excellent removal. Here is your reward:
pwn.college{8dps9dG-GV8B409P2dCoSA2rxbp.QX2kDM1wiNyAjMwEzW}
```

## moving files
You can also _move_ files around with the `mv` command. The usage is simple:

```bash
hacker@dojo:~$ ls
my-file
hacker@dojo:~$ cat my-file
PWN!
hacker@dojo:~$ mv my-file your-file
hacker@dojo:~$ ls
your-file
hacker@dojo:~$ cat your-file
PWN!
hacker@dojo:~$
```    

This challenge wants you to move the `/flag` file into `/tmp/hack-the-planet` (do it)! When you're done, run `/challenge/check`, which will check things out and give the flag to you.

### Solve
**Flag:** `pwn.college{YfbF9SK8rlNQhUdfPkN9wo1XqWj.0VOxEzNxwiNyAjMwEzW}`

As we were told to move the '/flag' file to '/tmp/hack-the-planet', I used the `mv` command with these both as the first and second arguments (the order of the arguments specifies the original address of the file we're supposed to move and the new one).
```bash
mv /flag /tmp/hack-the-planet
Correct! Performing 'mv /flag /tmp/hack-the-planet'.
```

Then, as mentioned, running the `/challenge/check` program gave the flag.
```bash
/challenge/check
Congrats! You successfully moved the flag to /tmp/hack-the-planet! Here it is:
pwn.college{YfbF9SK8rlNQhUdfPkN9wo1XqWj.0VOxEzNxwiNyAjMwEzW}
```

## hidden files
Interestingly, `ls` doesn't list _all_ the files by default. Linux has a convention where files that start with a `.` don't show up by default in `ls` and in a few other contexts. To view them with `ls`, you need to invoke `ls` with the `-a` flag, as so:

```bash
hacker@dojo:~$ touch pwn
hacker@dojo:~$ touch .college
hacker@dojo:~$ ls
pwn
hacker@dojo:~$ ls -a
.college	pwn
hacker@dojo:~$
```    

Now, it's your turn! Go find the flag, hidden as a dot-prepended file in `/`.  

### Solve
**Flag:** `pwn.college{kcozaNuirCF0QgMm4H8EYwhNsVp.QXwUDO0wiNyAjMwEzW}`

Listing all the files in '/', as expected, didn't show the flag file (as its a hidden file here). So, to see all hidden files present there as well I used `ls` this time with the `-a` flag.
```bash
ls -a /
.   .dockerenv           bin   challenge  etc   lib    lib64   media  nix  proc  run   srv  tmp  var
..  .flag-3758228962203  boot  dev        home  lib32  libx32  mnt    opt  root  sbin  sys  usr
```

The hidden file we're supposed to be looking for here is clearly '.flag-3758228962203'. Knowing the file now, I used `cat` to get the flag.
```bash
cat /.flag-3758228962203
pwn.college{kcozaNuirCF0QgMm4H8EYwhNsVp.QXwUDO0wiNyAjMwEzW}
```

## An Epic Filesystem Quest
With your knowledge of `cd`, `ls`, and `cat`, we're ready to play a little game!

We'll start it out in `/`. Normally:

```bash
hacker@dojo:~$ cd /
hacker@dojo:/$ ls
bin   challenge  etc   home  lib32  libx32  mnt  proc  run   srv  tmp  var
boot  dev        flag  lib   lib64  media   opt  root  sbin  sys  usr
```    

That's a lot of contents! One day, you will be quite familiar with them, but already, you might recognize the `flag` file and the `challenge` directory.

In this challenge, I have _hidden the flag_! Here, you will use `ls` and `cat` to follow my breadcrumbs and find it! Here's how it'll work:

0.  Your first clue is in `/`. Head on over there.
1.  Look around with `ls`. There'll be a file named HINT or CLUE or something along those lines!
2.  `cat` that file to read the clue!
3.  Depending on what the clue says, head on over to the next directory (or don't!).
4.  Follow the clues to the flag!

Good luck!

### Solve
**Flag:** `pwn.college{4UYQjjqDfxD8qDALNpsrvHGD3B-.QX5IDO0wiNyAjMwEzW}`

The first thing told to us is to go to root (`/`), so I use `cd` to get there and list the files present with `ls`.
```bash
cd /
ls
WHISPER  boot       dev  flag  lib    lib64   media  nix  proc  run   srv  tmp  var
bin      challenge  etc  home  lib32  libx32  mnt    opt  root  sbin  sys  usr
```

Here, the 'WHISPER' file seems relevant, so I read its contents with `cat`.
```bash
cat WHISPER
Tubular find!
The next clue is in: /usr/share/doc/libzn-poly-0.9
```

So I changed directories to the one specified, and listed all the files there.
```bash
cd /usr/share/doc/libzn-poly-0.9
ls
DOSSIER  changelog.Debian.gz  copyright
```

This time the 'DOSSIER' file looked right, and reading it gave:
```bash
cat DOSSIER
Yahaha, you found me!
The next clue is in: /usr/local/lib/python3.8/dist-packages/pyformlang/indexed_grammar

The next clue is **delayed** --- it will not become readable until you enter the directory with 'cd'.
```

It was specifically mentioned to navigate to the given directory this time (which I had been doing anyway), so I used `cd` for that followed by `ls`.
```bash
cd /usr/local/lib/python3.8/dist-packages/pyformlang/indexed_grammar
ls
CLUE         __pycache__          duplication_rule.py  indexed_grammar.py  reduced_rule.py   rules.py
__init__.py  consumption_rule.py  end_rule.py          production_rule.py  rule_ordering.py  tests
```

Reading 'CLUE' with `cat` gave me:
```bash
cat CLUE
Great sleuthing!
The next clue is in: /opt/pwndbg/.venv/lib/python3.8/site-packages/setuptools/_vendor/jaraco/text

The next clue is **hidden** --- its filename starts with a '.' character. You'll need to look for it using special options to 'ls'.
```

Navigating to the given directory with `ls` and then listing all the files this time with the `-a` flag displayed the following:
```bash
cd /opt/pwndbg/.venv/lib/python3.8/site-packages/setuptools/_vendor/jaraco/text
ls -a
.  ..  .SECRET  __init__.py  __pycache__
```

Then reading '.SECRET' with `cat` gave:
```bash
cat .SECRET
Yahaha, you found me!
The next clue is in: /usr/share/javascript/mathjax/jax/output/HTML-CSS/fonts/Gyre-Pagella/Symbols

The next clue is **hidden** --- its filename starts with a '.' character. You'll need to look for it using special options to 'ls'.
```

Following the same steps as in the previous step:
```bash
cd /usr/share/javascript/mathjax/jax/output/HTML-CSS/fonts/Gyre-Pagella/Symbols
ls -a
.  ..  .DISPATCH  Regular
```

And then reading '.DISPATCH' with `cat` gave:
```bash
cat .DISPATCH
Lucky listing!
The next clue is in: /opt/linux/linux-5.4/drivers/gpu/drm/amd/display/dc/irq/dce110

The next clue is **hidden** --- its filename starts with a '.' character. You'll need to look for it using special options to 'ls'.
```

And again following the same process:
```bash
cd /opt/linux/linux-5.4/drivers/gpu/drm/amd/display/dc/irq/dce110
ls -a
.  ..  .INFO  irq_service_dce110.c  irq_service_dce110.h
```

Then reading '.INFO' with `cat` gave:
```bash
cat .INFO
Lucky listing!
The next clue is in: /usr/share/racket/pkgs/srfi-lib/srfi/25/compiled

Watch out! The next clue is **trapped**. You'll need to read it out without 'cd'ing into the directory; otherwise, the clue will self destruct!
```

As we're told to not go to the directory, I had to use its absolute path from my current location to see the files present there with `ls`.
```bash
ls /usr/share/racket/pkgs/srfi-lib/srfi/25/compiled
CUE-TRAPPED  array_rkt.dep  array_rkt.zo  info_rkt.dep  info_rkt.zo
```

Again, because I wasn't allowed to navigate to the directory, I had to use the absolute path of the 'CUE-TRAPPED' file to read it with `cat`.
```bash
cat /usr/share/racket/pkgs/srfi-lib/srfi/25/compiled/CUE-TRAPPED
Yahaha, you found me!
The next clue is in: /usr/lib/R/library/graphics/libs

Watch out! The next clue is **trapped**. You'll need to read it out without 'cd'ing into the directory; otherwise, the clue will self destruct!
```

Following the same steps:
```bash
ls /usr/lib/R/library/graphics/libs
LEAD-TRAPPED  graphics.so
```

Reading 'LEAD-TRAPPED' by using its absolute path with `cat`:
```bash
cat /usr/lib/R/library/graphics/libs/LEAD-TRAPPED
Yahaha, you found me!
The next clue is in: /opt/linux/linux-5.4/tools/perf/arch/arm64
```

As there was no warning about not using `cd`, I first navigated to the directory given and then listed its contents.
```bash
cd /opt/linux/linux-5.4/tools/perf/arch/arm64
ls
Build  Makefile  SNIPPET  annotate  entry  include  tests  util
```

And finally, on `cat`ing 'SNIPPET', I got:
```bash
cat SNIPPET
CONGRATULATIONS! Your perserverence has paid off, and you have found the flag!
It is: pwn.college{4UYQjjqDfxD8qDALNpsrvHGD3B-.QX5IDO0wiNyAjMwEzW}
```

### New Learnings
How to use the commands:
- `cd`
- `ls`, with the `-a` flag
- `cat`  

in tandem, with relative as well as absolute paths.

## making directories
We can create files. How about directories? You **m**a**k**e **dir**ectories using the `mkdir` command. Then you can stick files in there!

Watch:

```bash
hacker@dojo:~$ cd /tmp
hacker@dojo:/tmp$ ls
hacker@dojo:/tmp$ ls
hacker@dojo:/tmp$ mkdir my_directory
hacker@dojo:/tmp$ ls
my_directory
hacker@dojo:/tmp$ cd my_directory
hacker@dojo:/tmp/my_directory$ touch my_file
hacker@dojo:/tmp/my_directory$ ls
my_file
hacker@dojo:/tmp/my_directory$ ls /tmp/my_directory/my_file
/tmp/my_directory/my_file
hacker@dojo:/tmp/my_directory$
```    

Now, go forth and create a `/tmp/pwn` directory and make a `college` file in it! Then run `/challenge/run`, which will check your solution and give you the flag!

### Solve
**Flag:** `pwn.college{8bBcZUnp2LvCF80J_uJw_uqeVKH.QXxMDO0wiNyAjMwEzW}`

Making a '/tmp/pwn' directory required giving it as the argument to the `mkdir` command, and making a 'college' file inside it required `touch` with its absolute path as the argument. Doing this followed by `/challenge/run` gave me the flag.
```bash
mkdir /tmp/pwn
touch /tmp/pwn/college
/challenge/run
Success! Here is your flag:
pwn.college{8bBcZUnp2LvCF80J_uJw_uqeVKH.QXxMDO0wiNyAjMwEzW}
```

## finding files
So now we know how to list, read, and create files. But how do we find them? We use the `find` command!

The `find` command takes optional arguments describing the search criteria and the search location. If you don't specify a search criteria, `find` matches every file. If you don't specify a search location, `find` uses the current working directory (`.`). For example:

```bash
hacker@dojo:~$ mkdir my_directory
hacker@dojo:~$ mkdir my_directory/my_subdirectory
hacker@dojo:~$ touch my_directory/my_file
hacker@dojo:~$ touch my_directory/my_subdirectory/my_subfile
hacker@dojo:~$ find
.
./my_directory
./my_directory/my_subdirectory
./my_directory/my_subdirectory/my_subfile
./my_directory/my_file
hacker@dojo:~$
```    

And when specifying the search location:

```bash
hacker@dojo:~$ find my_directory/my_subdirectory
my_directory/my_subdirectory
my_directory/my_subdirectory/my_subfile
hacker@dojo:~$
```    

And, of course, we can specify the criteria! For example, here, we filter by name:

```bash
hacker@dojo:~$ find -name my_subfile
./my_directory/my_subdirectory/my_subfile
hacker@dojo:~$ find -name my_subdirectory
./my_directory/my_subdirectory
hacker@dojo:~$
```    

You can search the whole filesystem if you want!

```bash
hacker@dojo:~$ find / -name hacker
/home/hacker
hacker@dojo:~$
```    

Now it's your turn. I've hidden the flag in a random directory on the filesystem. It's still called `flag`. Go find it!

Several notes. First, there are other files named `flag` on the filesystem. Don't panic if the first one you try doesn't have the actual flag in it. Second, there're plenty of places in the filesystem that are not accessible to a normal user. These will cause `find` to generate errors, but you can ignore those; we won't hide the flag there! Finally, `find` can take a while; be patient!

### Solve
**Flag:** `pwn.college{AuhuN1ngXkSHhIEDInLn0pKtqP2.QXyMDO0wiNyAjMwEzW}`

As we'd not been given where the 'flag' file is located, for the `find` command I gave the search location as `/` (so it checks absolutely everywhere), and gave the name of the file ('flag') as the argument to the `-name` parameter.
```bash
find / -name flag
find: ‘/root’: Permission denied
find: ‘/proc/1/task/1/fd’: Permission denied
find: ‘/proc/1/task/1/fdinfo’: Permission denied
find: ‘/proc/1/task/1/ns’: Permission denied
find: ‘/proc/1/fd’: Permission denied
find: ‘/proc/1/map_files’: Permission denied
find: ‘/proc/1/fdinfo’: Permission denied
find: ‘/proc/1/ns’: Permission denied
find: ‘/proc/7/task/7/fd’: Permission denied
find: ‘/proc/7/task/7/fdinfo’: Permission denied
find: ‘/proc/7/task/7/ns’: Permission denied
find: ‘/proc/7/fd’: Permission denied
find: ‘/proc/7/map_files’: Permission denied
find: ‘/proc/7/fdinfo’: Permission denied
find: ‘/proc/7/ns’: Permission denied
find: ‘/var/log/private’: Permission denied
find: ‘/var/log/apache2’: Permission denied
find: ‘/var/log/mysql’: Permission denied
find: ‘/var/cache/ldconfig’: Permission denied
find: ‘/var/cache/apt/archives/partial’: Permission denied
find: ‘/var/cache/private’: Permission denied
find: ‘/var/lib/apt/lists/partial’: Permission denied
find: ‘/var/lib/php/sessions’: Permission denied
find: ‘/var/lib/mysql-files’: Permission denied
find: ‘/var/lib/private’: Permission denied
find: ‘/var/lib/mysql-keyring’: Permission denied
find: ‘/var/lib/mysql’: Permission denied
find: ‘/tmp/tmp.4mK6TfTSUV’: Permission denied
find: ‘/run/mysqld’: Permission denied
find: ‘/run/sudo’: Permission denied
find: ‘/etc/ssl/private’: Permission denied
/usr/local/lib/python3.8/dist-packages/pwnlib/flag
/usr/share/icons/hicolor/16x16/stock/data/flag
/opt/pwndbg/.venv/lib/python3.8/site-packages/pwnlib/flag
/nix/store/7ns27apnvn4qj4q5c82x0z1lzixrz47p-radare2-5.9.8/share/radare2/5.9.8/flag
/nix/store/5z3sjp9r463i3siif58hq5wj5jmy5m98-python3.12-pwntools-4.13.1/lib/python3.12/site-packages/pwnlib/flag
/nix/store/5n5lp1m8gilgrsriv1f2z0jdjk50ypcn-rizin-0.7.3/share/rizin/flag
/nix/store/bnlabj2vsbljhp597ir29l51nrqhm89w-rizin-0.7.4/share/rizin/flag
/nix/store/s8b49lb0pqwvw0c6kgjbxdwxcv2bp0x4-radare2-5.9.8/share/radare2/5.9.8/flag
/nix/store/1hyxipvwpdpcxw90l5pq1nvd6s6jdi5m-python3.12-pwntools-4.14.1/lib/python3.12/site-packages/pwnlib/flag
/nix/store/h88mxp2mbgyj06vypwmqpy05idhwimnp-python3.13-pwntools-4.14.1/lib/python3.13/site-packages/pwnlib/flag
/nix/store/5qz6hgb1qzpvjrsw20wyiylx5zw8b9bk-pwntools-4.14.0/lib/python3.13/site-packages/pwnlib/flag
```

As mentioned, all the directories returning 'Permission denied' are doing so because we don't have the privilege as a normal user to access them. In the end, however, there's a bunch of files that we are allowed to check out and so I begin doing so (using `cat` to read each of them one by one).  
The first one wasn't what we were looking for- it was just a directory named 'flag'.
```bash
cat /usr/local/lib/python3.8/dist-packages/pwnlib/flag
cat: /usr/local/lib/python3.8/dist-packages/pwnlib/flag: Is a directory
```

The second, however, gave me what I needed.
```bash
cat /usr/share/icons/hicolor/16x16/stock/data/flag
pwn.college{AuhuN1ngXkSHhIEDInLn0pKtqP2.QXyMDO0wiNyAjMwEzW}
```

## linking files
If you use Linux (or computers) for any reasonable length of time to do any real work, you will eventually run into some variant of the following situation: you want two programs to access the same data, but the programs expect that data to be in two different locations. Luckily, Linux provides a solution to this quandary: _links_.

Links come in two flavors: _hard_ and _soft_ (also known as _symbolic_) links. We'll differentiate the two with an analogy:

*   A **hard** link is when you address your apartment using multiple addresses that all lead directly to the same place (e.g., `Apt 2` vs `Unit 2`).
*   A **soft** link is when you move apartments and have the postal service automatically forward your mail from your old place to your new place.

In a filesystem, a file is, conceptually, an address at which the contents of that file live. A hard link is an alternate address that indexes that data --- accesses to the hard link and accesses to the original file are completely identical, in that they immediately yield the necessary data. A soft/symbolic link, instead, contains the original file name. When you access the symbolic link, Linux will realize that it is a symbolic link, read the original file name, and then (typically) automatically access that file. In most cases, both situations result in accessing the original data, but the mechanisms are different.

Hard links sound simpler to most people (case in point, I explained it in one sentence above, versus two for soft links), but they have various downsides and implementation gotchas that make soft/symbolic links, by far, the more popular alternative.

In this challenge, we will learn about symbolic links (also known as _symlinks_). Symbolic links are created with the `ln` command with the `-s` argument, like so:

```bash
hacker@dojo:~$ cat /tmp/myfile
This is my file!
hacker@dojo:~$ ln -s /tmp/myfile /home/hacker/ourfile
hacker@dojo:~$ cat ~/ourfile
This is my file!
hacker@dojo:~$
```    

You can see that accessing the symlink results in getting the original file contents! Also, you can see the usage of `ln -s`. Note that the original file path comes _before_ the link path in the command!

A symlink can be identified as such with a few methods. For example, the `file` command, which takes a filename and tells you what type of file it is, will recognize symlinks:

```bash
hacker@dojo:~$ file /tmp/myfile
/tmp/myfile: ASCII text
hacker@dojo:~$ file ~/ourfile
/home/hacker/ourfile: symbolic link to /tmp/myfile
hacker@dojo:~$
```    

Okay, now you try it! In this level the flag is, as always, in `/flag`, but `/challenge/catflag` will instead read out `/home/hacker/not-the-flag`. Use the symlink, and fool it into giving you the flag!

### Solve
**Flag:** `pwn.college{cetg9_Fu175sUOIdAu7HL3jES9U.QX5ETN1wiNyAjMwEzW}`

I started by checking what `/challenge/catflag` will show us. As given, this symlink was linked to `/home/hacker/not-the-flag`, which doesn't exist.
```bash
/challenge/catflag
About to read out the /home/hacker/not-the-flag file!
cat: /home/hacker/not-the-flag: No such file or directory
```

I gave reading the 'not-the-flag' file directly a shot too, and that confirmed that it wasn't a real file.
```bash
cat ~/not-the-flag
cat: /home/hacker/not-the-flag: No such file or directory
```

Because we've been told that the flag lies in '/flag', I tried redirecting the '/challenge/catflag' symlink to it, but learnt that that was not allowed.
```bash
ln -s /flag /challenge/catflag
ln: failed to create symbolic link '/challenge/catflag': File exists
```

So, I tried making a new symlink that was linked to '/flag', which was successful, but after that it didn't allow me to use it to read the file (i.e. this method was wrong).
```bash
ln -s /flag readflag
cat readflag
cat: readflag: Permission denied
```

Now we already have an existing symlink ('/challenge/catflag') which points to an invalid file, and what could be done is that the non-existent file could be created now as a symlink itself that would link to the '/flag' file.
```bash
ln -s /flag ~/not-the-flag
```

Now, running the original symlink, which directed to '/home/hacker/not-the-flag', which now directed to '/flag', I was able to execute the '/flag' file and get the flag.
```bash
hacker@commands~linking-files:~$ /challenge/catflag
About to read out the /home/hacker/not-the-flag file!
pwn.college{cetg9_Fu175sUOIdAu7HL3jES9U.QX5ETN1wiNyAjMwEzW}
```