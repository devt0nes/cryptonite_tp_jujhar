# Digesting Documentation

## Learning From Documentation
The typical need you'll have for documentation is just to figure out how to use all these dang programs, and a specific case of that is figuring out what arguments to specify on the command line. This module will mostly dig into that concept, as a proxy for figuring out how to use the programs in general. Through the rest of the module, you'll go through various ways of asking the environment for help for the programs, but first, we'll dig into the concept of reading documentation.

The correct usage of programs depends, in a large part, on the proper specification of arguments to them. Recall the `-a` of `ls -a` in the `hidden files` challenge of the [Basic Commands](/linux-luminarium/commands) module: that `-a` was an _argument_ that told `ls` to list out hidden files as well as non-hidden files. Because we _wanted_ to list out hidden files, invoking `ls` with the `-a` argument was the correct way to use it in our scenario.

The program for this challenge is `/challenge/challenge`, and you'll need to invoke it properly in order for it to give you the flag. Let's pretend that this is its documentation:

> Welcome to the documentation for `/challenge/challenge`! To properly run this program, you will need to pass it the argument of `--giveflag`. Good luck!

Given that knowledge, go get the flag!

### Solve
**Flag:** `pwn.college{gZWynAm3ZOelj5EWHzjxpqehum4.QX0ITO0wiNyAjMwEzW}`

To get the flag, we've been told to run the '/challenge/challenge' program with the right argument. According to the "documentation" provided, we must run it with '--giveflag', and so I did so.
```bash
/challenge/challenge --giveflag
Correct argument! Here is your flag:
pwn.college{gZWynAm3ZOelj5EWHzjxpqehum4.QX0ITO0wiNyAjMwEzW}
```

## Learning Complex Usage
While using most commands is straightforward, the usage of some commands can get quite complex. For example, the arguments to commands like `sed` and `awk`, which we're definitely not getting into right now, are entire programs in an esoteric programming language! Somewhere on the spectrum between `cd` and `awk` are commands that take arguments to their arguments...

This sounds crazy, but you've already encountered this with the `find` level in [Basic Commands](/linux-luminarium/commands). `find` has a `-name` argument, and the `-name` argument itself takes an argument specifying the name to search for. Many other commands are analogous.

Here is this level's documentation for `/challenge/challenge`:

> Welcome to the documentation for `/challenge/challenge`! This program allows you to print arbitrary files to the terminal, when given the `--printfile` argument. The argument to the `--printfile` argument is the path of the flag to read. For example, `/challenge/challenge --printfile /challenge/DESCRIPTION.md` will print out the description of the level!

Given that documentation, go get the flag!

### Solve
**Flag:** `pwn.college{ECAqb9-YQOC4W2UdMxk5xPnxc38.QX1ITO0wiNyAjMwEzW}`

The documentation tells us to use the `--printfile` argument with '/challenge/challenge', and to give _that_ the path of the flag as an argument. So to check what the the path of the flag was, I listed the contents of '/' using `ls`.
```bash
ls /
bin  boot  challenge  dev  etc  flag  home  lib  lib32  lib64  libx32  media  mnt  nix  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
```

As expected, it was directly situated in '/', making its absolute path '/flag'. So I gave that as an argument to the `--printfile` argument of `/challenge/challenge`, and that printed the flag.
```bash
/challenge/challenge --printfile /flag
Correct argument! Here is the /flag file:
pwn.college{ECAqb9-YQOC4W2UdMxk5xPnxc38.QX1ITO0wiNyAjMwEzW}
```

## Reading Manuals
This level introduces the `man` command. `man` is short for `manual`, and will display (if available) the manual of the command you pass as an argument. For example, let's say we wanted to learn about the `yes` command (_yes_, this is a real command):

```bash
hacker@dojo:~$ man yes
```    

This will display the manual page for `yes`, which will look something like this:

    YES(1)                           User Commands                          YES(1)
    
    NAME
           yes - output a string repeatedly until killed
    
    SYNOPSIS
           yes [STRING]...
           yes OPTION
    
    DESCRIPTION
           Repeatedly output a line with all specified STRING(s), or 'y'.
    
           --help display this help and exit
    
           --version
                  output version information and exit
    
    AUTHOR
           Written by David MacKenzie.
    
    REPORTING BUGS
           GNU coreutils online help: <https://www.gnu.org/software/coreutils/>
           Report any translation bugs to <https://translationproject.org/team/>
    
    COPYRIGHT
           Copyright  ©  2020  Free Software Foundation, Inc.  License GPLv3+: GNU
           GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
           This is free software: you are free  to  change  and  redistribute  it.
           There is NO WARRANTY, to the extent permitted by law.
    
    SEE ALSO
           Full documentation <https://www.gnu.org/software/coreutils/yes>
           or available locally via: info '(coreutils) yes invocation'
    
    GNU coreutils 8.32               February 2022                          YES(1)
    

The important sections are:

    NAME(1)                           CATEGORY                          NAME(1)
    
    NAME
    	This gives the name (and short description) of the command or
    	concept discussed by the page.
    
    SYNOPSIS
    	This gives a short usage synopsis. These synopses have a standard
    	format. Typically, each line is a different valid invocation of the
    	command, and the lines can be read as:
    
    	COMMAND [OPTIONAL_ARGUMENT] SINGLE_MANDATORY_ARGUMENT
    	COMMAND [OPTIONAL_ARGUMENT] MULTIPLE_ARGUMENTS...
    
    DESCRIPTION
    	Details of the command or concept, with detailed descriptions
    	of the various options.
    
    SEE ALSO
    	Other man pages or online resources that might be useful.
    
    COLLECTION                        DATE                          NAME(1)
    

You can scroll around the manpage with your arrow keys and PgUp/PgDn. When you're done reading the manpage, you can hit `q` to quit.

Manpages are stored in a centralized database. If you're curious, this database lives in the `/usr/share/man` directory, but you never need to interact with it directly: you just query it using the `man` command. The arguments to the `man` command aren't file paths, but just the names of the entries themselves (e.g., you run `man yes` to look up the `yes` manpage, rather than `man /usr/bin/yes`, which would be the actual path to the `yes` program but would result in `man` displaying garbage).

The challenge in this level has a secret option that, when you use it, will cause the challenge to print the flag. You must learn this option through the man page for `challenge`!

### Solve
**Flag:** `pwn.college{koEPJGMinRzrksdz-9Tv-GPnTpM.QX0EDO0wiNyAjMwEzW}`

I accessed the man page for `command`, which looked like this:
```
CHALLENGE(1)                                                          Challenge Commands                                                          CHALLENGE(1)

NAME
       /challenge/challenge - print the flag!

SYNOPSIS
       challenge OPTION

DESCRIPTION
       Output the flag when called with the right arguments.

       --fortune
              read a fortune

       --version
              output version information and exit

       --koinzr NUM
              print the flag if NUM is 900

AUTHOR
       Written by Zardus.

REPORTING BUGS
       The repository for this dojo: <https://github.com/pwncollege/linux-luminarium/>

SEE ALSO
       man(1) bash-builtins(7)

pwn.college                                                                May 2024                                                               CHALLENGE(1)
 Manual page challenge(1) line 2/31 (END) (press h for help or q to quit)
```

The command we need to run is `/challenge/challenge`, and in the Description there's an argument specified, `--koinzr NUM`, which prints the flag if 'NUM' is 900. So, with those specifications, I ran the command.
```bash
/challenge/challenge --koinzr 900
Correct usage! Your flag: pwn.college{koEPJGMinRzrksdz-9Tv-GPnTpM.QX0EDO0wiNyAjMwEzW}
```

## Searching Manuals
You can scroll man pages with the arrow keys (and PgUp/PgDn) and search with `/`. After searching, you can hit `n` to go to the next result and `N` to go to the previous result. Instead of `/`, you can use `?` to search backwards!

Find the option that will give you the flag by reading the `challenge` man page.

### Solve
**Flag:** `pwn.college{ILkO6yFMEw1fgfxAom1Bln8v6T8.QX1EDO0wiNyAjMwEzW}`

I opened up the man page for `challenge`, and this time the number of arguments given in the Description was huge and difficult to go through. To find the one I needed, I used `/` to search through the entire page. It prompted me to enter a string of text to look for, which I put as 'flag', leading me right to it.

```
       ...

       --ich  A neat argument, but not the right one.

       --zjnb This argument will give you the flag!

       --snqu A neat argument, but not the right one.

       ...
```

So I used that argument with `challenge` and got the flag.

```bash
/challenge/challenge --zjnb
Initializing...
Correct usage! Your flag: pwn.college{ILkO6yFMEw1fgfxAom1Bln8v6T8.QX1EDO0wiNyAjMwEzW}
```

## Searching For Manuals
This level is tricky: it hides the manpage for the challenge by randomizing its name. Luckily, all of the manpages are gathered in a searchable database, so you'll be able to search the man page database to find the hidden challenge man page! To figure out how to search for the right manpage, read the `man` page manpage by doing: `man man`!

* * *

**HINT 1:** `man man` teaches you advanced usage of the `man` command itself, and you must use this knowledge to figure out how to search for the hidden manpage that will tell you how to use `/challenge/challenge`

**HINT 2:** though the manpage is randomly named, you still actually use `/challenge/challenge` to get the flag!

### Solve
**Flag:** `pwn.college{487cCDPkACfXqAWWw4wV_B4Naca.QX2EDO0wiNyAjMwEzW}`

I started by opening `man man`, and while I was going through the list of parameters, found this under 'Main modes of operation:
```
       ...

       -k, --apropos
              Approximately equivalent to apropos.  Search the short manual page descriptions for keywords and display any matches.  See apro‐
              pos(1) for details.

       -K, --global-apropos
              Search  for  text  in  all  manual pages.  This is a brute-force search, and is likely to take some time; if you can, you should
              specify a section to reduce the number of pages that need to be searched.  Search terms may be simple strings (the default),  or
              regular expressions if the --regex option is used.

              Note that this searches the sources of the manual pages, not the rendered text, and so may include false positives due to things
              like comments in source files, or false negatives due to things like hyphens being written as "\-" in source  files.   Searching
              the rendered text would be much slower.

       ...
```

First I tried looking for the term `flag` using this argument, but the results returned were vast and would've taken time to go through. So instead I searched from `/challenge/challenge`, which returned exactly one result:
```
CHALLENGE(1)                                                          Challenge Commands                                                          CHALLENGE(1)

NAME
       /challenge/challenge - print the flag!

SYNOPSIS
       challenge OPTION

DESCRIPTION
       Output the flag when called with the right arguments.

       --fortune
              read a fortune

       --version
              output version information and exit

       --ckfqww NUM
              print the flag if NUM is 487

AUTHOR
       Written by Zardus.

REPORTING BUGS
       The repository for this dojo: <https://github.com/pwncollege/linux-luminarium/>

SEE ALSO
       man(1) bash-builtins(7)

pwn.college                                                                May 2024                                                               CHALLENGE(1)
 Manual page ckfqwwacaw(1) line 2/31 (END) (press h for help or q to quit)
```

And there it was, the parameter required to get the flag.

```bash
man -K /challenge/challenge
/challenge/challenge --ckfqww 487
Correct usage! Your flag: pwn.college{487cCDPkACfXqAWWw4wV_B4Naca.QX2EDO0wiNyAjMwEzW}
```

## Helpful Programs
Some programs don't have a man page, but might tell you how to run them if invoked with a special argument. Usually, this argument is `--help`, but it can often be `-h` or, in rare cases, `-?`, `help`, or other esoteric values like `/?` (though that latter is more frequently encountered on Windows).

In this level, you will practice reading a program's documentation with `--help`. Try it out!

### Solve
**Flag:** `pwn.college{AV22iywpclKEGWq22U2nuVYG-tl.QX3IDO0wiNyAjMwEzW}`

On trying to run the `/challenge/challenge` command, I got:
```bash
/challenge/challenge
No options specified.
```

So, of course, I checked its documentation using `--help`:
```bash
/challenge/challenge --help
usage: a challenge to make you ask for help [-h] [--fortune] [-v] [-g GIVE_THE_FLAG] [-p]

optional arguments:
  -h, --help            show this help message and exit
  --fortune             read your fortune
  -v, --version         get the version number
  -g GIVE_THE_FLAG, --give-the-flag GIVE_THE_FLAG
                        get the flag, if given the correct value
  -p, --print-value     print the value that will cause the -g option to give you the flag
```

We can see that `-g` is what will print the flag, but it takes another argument that needs to be certain value, which, as also given in the documentation, we can get by using the `-p` parameter.

```bash
/challenge/challenge -p
The secret value is: 222
/challenge/challenge -g 222
Correct usage! Your flag: pwn.college{AV22iywpclKEGWq22U2nuVYG-tl.QX3IDO0wiNyAjMwEzW}
```

## Help for Builtins
Some commands, rather than being programs with man pages and help options, are built into the shell itself. These are called _builtins_. Builtins are invoked just like commands, but the shell handles them internally instead of launching other programs. You can get a list of shell builtins by running the _builtin_ `help`, as so:

```bash
hacker@dojo:~$ help
```    

You can get help on a specific one by passing it to the `help` builtin. Let's look at a builtin that we've already used earlier, `cd`!

```bash
hacker@dojo:~$ help cd
cd: cd [-L|[-P [-e]] [-@]] [dir]
    Change the shell working directory.
        
    Change the current directory to DIR.  The default DIR is the value of the
    HOME shell variable.
...
```    

Some good information! In this challenge, we'll practice using `help` to look up help for builtins. This challenge's `challenge` command is a shell builtin, rather than a program. Like before, you need to lookup its help to figure out the secret value to pass to it!

### Solve
**Flag:** `pwn.college{oSj4T_Wahteh68NGuewQdQqOBI2.QX0ETO0wiNyAjMwEzW}`

We've been told that `challenge` here is a shell builtin, and so we can access its documentation using `help` rather than opening its man pages or using the `--help` argument.

```bash
help challenge
challenge: challenge [--fortune] [--version] [--secret SECRET]
    This builtin command will read you the flag, given the right arguments!
    
    Options:
      --fortune         display a fortune
      --version         display the version
      --secret VALUE    prints the flag, if VALUE is correct

    You must be sure to provide the right value to --secret. That value
    is "oSj4T_Wa".
```

As given, to get the flag we need to invoke the `--secret` parameter with the right argument, which, also given here, is "oSj4T_Wa". Doing exactly this gave me the flag.

```bash
challenge --secret "oSj4T_Wa"
Correct! Here is your flag!
pwn.college{oSj4T_Wahteh68NGuewQdQqOBI2.QX0ETO0wiNyAjMwEzW}
```