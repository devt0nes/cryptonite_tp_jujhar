# Pondering PATH

## The PATH Variable

### Solve
**Flag:** `pwn.college{QdOB9RUZra2Trazs6aT4DYQkuDC.QX2cDM1wiNyAjMwEzW}`

To disrupt the `/challenge/run` program from removing the flag, I had to set the 'PATH' variable to "", so it couldn't find the `rm` command. Then, running the program gave the flag.

```bash
hacker@path~the-path-variable:~$ PATH=""
hacker@path~the-path-variable:~$ /challenge/run
Trying to remove /flag...
/challenge/run: line 4: rm: No such file or directory
The flag is still there! I might as well give it to you!
pwn.college{QdOB9RUZra2Trazs6aT4DYQkuDC.QX2cDM1wiNyAjMwEzW}
```

### New Learnings
The 'PATH' variable stores the paths for commands and programs that we run in the terminal, and by altering it how we can disrupt programs by making them unaccessible without their absolute/relative paths.

## Setting PATH

### Solve
**Flag:** `pwn.college{cVgGUgslmEqBOqREbLskGw2UGG3.QX1cjM1wiNyAjMwEzW}`

To make the `win` command accessible using just its name, I changed the 'PATH' variable so that it holds the path of the command (which is `/challenge/more_commands`). Doing this and running `/challenge/run` gave me the flag.

```bash
hacker@path~setting-path:~$ PATH=/challenge/more_commands/
hacker@path~setting-path:~$ /challenge/run
Invoking 'win'....
Congratulations! You properly set the flag and 'win' has launched!
pwn.college{cVgGUgslmEqBOqREbLskGw2UGG3.QX1cjM1wiNyAjMwEzW}
```

### New Learnings
Adding the directory of a program to 'PATH' will allow us to directly execute that program/command using only its name.

## Finding Commands

### Solve
**Flag:** `pwn.college{gHWFwVS-AY7rZbSLoj1_F4O00yZ.01NzEzNxwiNyAjMwEzW}`

As mentioned, I used the `which` command to get the directory that the `win` program lies in. In that same directory, there was the flag file which I `cat`ted to get the flag.

```bash
hacker@path~finding-commands:~$ which win
/challenge/paths/4355/win
hacker@path~finding-commands:~$ ls /challenge/paths/4355
flag  win
hacker@path~finding-commands:~$ cat /challenge/paths/4355/flag
pwn.college{gHWFwVS-AY7rZbSLoj1_F4O00yZ.01NzEzNxwiNyAjMwEzW}
```

### New Learnings
Using the `which` command to find the directory within 'PATH' that a certain program/command is being executed from (i.e. find that exact file).

## Adding Commands

### Solve
**Flag:** `pwn.college{IThnCrGgliSrNwopoPfCb7EOqc4.QX2cjM1wiNyAjMwEzW}`

I created the `win` file in which I put the shebang (to let the terminal know its a shell script) and `cat`ed the flag file using its absolute path (which i got using `which`). Then, I made the `win` file executable and changed the 'PATH' variable so its holds the path to it. Finally, on running `/challenge/run`, I got the flag.  
**Note**: Using the absolute path of `cat` isn't necessary if you append the `win`'s path to the variable rather than overwrite.

```bash
hacker@path~adding-commands:~$ which cat
/run/dojo/bin/cat
hacker@path~adding-commands:~$ cat win
#!/bin/bash

/run/dojo/bin/cat /flag
hacker@path~adding-commands:~$ chmod +x win
hacker@path~adding-commands:~$ PATH="/home/hacker"
hacker@path~adding-commands:~$ /challenge/run
Invoking 'win'....
pwn.college{IThnCrGgliSrNwopoPfCb7EOqc4.QX2cjM1wiNyAjMwEzW}
```

### New Learnings
How to add the addresses of custom programs and shells scripts to the 'PATH' variable so they can be invoked using only their names.

## Hijacking Commands

### Solve
**Flag:** `pwn.college{snViLG5qsyECN7OnjJOECl4bMpk.QX3cjM1wiNyAjMwEzW}`

For this challenge, I wrote a shell script called 'rm', placed in the home directory, which would `cat` the flag for us. Then I made it executable, and added it path right at the start of the 'PATH' variable. Because of this, when `/challenge/run` calls the `rm` command, it finds it first in the home directory and executes my file rather than the original command.

```bash
hacker@path~hijacking-commands:~$ cat rm
#!/bin/bash

cat /flag
hacker@path~hijacking-commands:~$ chmod +x rm
hacker@path~hijacking-commands:~$ PATH="/home/hacker:$PATH"
hacker@path~hijacking-commands:~$ echo $PATH
/home/hacker:/run/challenge/bin:/run/dojo/bin:/root/.cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
hacker@path~hijacking-commands:~$ /challenge/run
Trying to remove /flag...
Found 'rm' command at /home/hacker/rm. Executing!
pwn.college{snViLG5qsyECN7OnjJOECl4bMpk.QX3cjM1wiNyAjMwEzW}
```

### New Learnings
How pre-existing commands and programs can be overtaken by custom ones with the same name if their location is placed after that of the custom one in the 'PATH' variable.