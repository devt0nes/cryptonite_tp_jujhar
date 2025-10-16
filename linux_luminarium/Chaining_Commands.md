## Chaining with Semicolons

### Solve
**Flag:** `pwn.college{w_9AXtmsl4Pmc-_jQsZ8dytJr1W.QX1UDO0wiNyAjMwEzW}`

I chained both commands using the ';' character, which made them run one after the other and gave me the flag.

```bash
/challenge/pwn; /challenge/college
Yes! You chained /challenge/pwn and /challenge/college! Here is your flag:
pwn.college{w_9AXtmsl4Pmc-_jQsZ8dytJr1W.QX1UDO0wiNyAjMwEzW}
```

### New Learnings
How ';' can be used to chain commands and run them one after the other.

## Building on Success

### Solve
**Flag:** ``

Chaining both commands using `&&` ran the first one, and if it was successfully executed, proceeded to run the second one as well and gave the flag.

```bash
/challenge/first-success && /challenge/second
Nice chaining! Flag: pwn.college{Q7gJu57b7GnOF_Eoyc9TxmTTf41.0lM0MDOxwiNyAjMwEzW}
```

### New Learnings
How the '&&' characters chain commands such that the second one only executes if the first is executed successfully.

## Handling Failure

### Solve
**Flag:** `pwn.college{AZbmaVtxptwuO4gE0Ot4obnYz-A.01M0MDOxwiNyAjMwEzW}`

As specified, we need to chain the commands this time with `||`, which does the opposite of `&&` (i.e. only executes the second one if the first one fails), and this will give the flag.

```bash
/challenge/first-failure || /challenge/second
Nice chaining! Flag: pwn.college{AZbmaVtxptwuO4gE0Ot4obnYz-A.01M0MDOxwiNyAjMwEzW}
```

### New Learnings
How the '||' characters chain commands such that the second one only executes if the first fails in execution.

## Your First Shell Script

### Solve
**Flag:** `pwn.college{0nDfqwHU3S3LYHiaHxDSyQRo7vc.QXxcDO0wiNyAjMwEzW}`

In this one we had to run `/challenge/pwn` and then `/challenge/college`, but using a shell script (extension: *.sh*). So I chained and wrote the commands as `/challenge/pwn; /challenge/college` to a file 'x.sh', and then used the `bash` command to execute the script.

```bash
bash x.sh
Great job, you've written your first shell script! Here is the flag:
pwn.college{0nDfqwHU3S3LYHiaHxDSyQRo7vc.QXxcDO0wiNyAjMwEzW}
```

### New Learnings
How to write a shell script file with commands that executes when called with the `bash` command (which passes it to a new instance of the shell).

## Redirecting Script Output

### Solve
**Flag:** `pwn.college{8Acyo8fI_vwpm0J4bdScj3KMPzI.QX4ETO0wiNyAjMwEzW}`

Like in the last challenge, I wrote a shell script with the two required commands chained, and then after executing it with `bash`, piped the output to the `/challenge/solve` command as specified.

```bash
hacker@chaining~redirecting-script-output:~$ bash x.sh | /challenge/solve
Correct! Here is your flag:
pwn.college{8Acyo8fI_vwpm0J4bdScj3KMPzI.QX4ETO0wiNyAjMwEzW}
```

### New Learnings
We can use all the redirection methods learnt earlier (`>` for stdout, `2>` for stderr, `<` for stdin, `>>` and `2>>` for append-mode redirection, `>&` for redirecting to other file descriptors, and `|` for piping) for the shell scripts as well.

## Executable Shell Scripts

### Solve
**Flag:** `pwn.college{UBi9E4xZQWF8zHIsNjAjqKwPkzg.QX0cjM1wiNyAjMwEzW}`

First, I made a file 'script.sh' and typed in the command `/challenge/solve`. Then, I used `chmod` with the mode `a+x` to make the file executable (for all users). Running it with `./script.sh` gave the flag.

```bash
hacker@chaining~executable-shell-scripts:~$ chmod a+x script.sh
hacker@chaining~executable-shell-scripts:~$ ./script.sh
Congratulations on your shell script execution! Your flag:
pwn.college{UBi9E4xZQWF8zHIsNjAjqKwPkzg.QX0cjM1wiNyAjMwEzW}
```

### New Learnings
How we can execute shell scripts without invoking `bash`- make them executable files.

## Understanding Shebangs

### Solve
**Flag:** `pwn.college{MrZZs6acc9l-_gRiFPUUn35xZs9.0VOzMDOxwiNyAjMwEzW}`

In this challenge, we had to first make a 'solve.sh' file in `~` which outputs "hack the planet" and also has a proper *shebang* at the start of the file, which for bash scripts is `#!/bin/bash`. After making the file, I changed it file permissions using `chmod` and made it executable for all users, and then ran the command `/challenge/run`, which tested for the file and gave the flag.

```bash
hacker@chaining~understanding-shebangs:~$ chmod a+x solve.sh
hacker@chaining~understanding-shebangs:~$ /challenge/run
Testing your script...
Perfect! Your flag:
Flag: pwn.college{MrZZs6acc9l-_gRiFPUUn35xZs9.0VOzMDOxwiNyAjMwEzW}
```

### New Learnings
A **Shebang** is characters ('#!') at the start of a program file that define the path to the interpretator that the file is supposed to be ran using. It is put at the very start of a file, before any commands or functions.

## Scripting with Arguments

### Solve
**Flag:** `pwn.college{46Wd42bkqAgZJh0Yp9DrSeSwtzK.0VNzMDOxwiNyAjMwEzW}`

To print both arguments in reverse order, I wrote the command `echo $2 $1` in 'solve.sh' ("$2" represents the second argument given to the program and "$1" the first). Running `/challenge/run` after than gave me the flag.

```bash
hacker@chaining~scripting-with-arguments:~$ bash solve.sh pwn college
college pwn
hacker@chaining~scripting-with-arguments:~$ /challenge/run
Correct! Your script properly reversed the arguments.
Here's your flag:
pwn.college{46Wd42bkqAgZJh0Yp9DrSeSwtzK.0VNzMDOxwiNyAjMwEzW}
```

### New Learnings
How commands to a shell script are represented by variables "$1", "$2", and so on which is what we use to represent them when writing the script.

## Scripting with Conditionals

### Solve
**Flag:** `pwn.college{crVIa0H3a3i4Xs308hjJJiYU0wa.0lNzMDOxwiNyAjMwEzW}`

The script I wrote to 'solve.sh' is:
```bash
if [ "$1" == "pwn" ]
then
    echo "college"
fi
```
This checks if the argument given the script is "pwn". If it is, the program will print "college", otherwise it won't do anything. Running `/challenge/run` after writing the script verified it and gave the flag.

```bash
hacker@chaining~scripting-with-conditionals:~$ bash solve.sh pwn
college
hacker@chaining~scripting-with-conditionals:~$ /challenge/run
Correct! Your script properly handles all the conditions.
Here's your flag:
pwn.college{crVIa0H3a3i4Xs308hjJJiYU0wa.0lNzMDOxwiNyAjMwEzW}
```

### New Learnings
How we can use "if" and "then" statements to make decisions in a bash script, which could even involve the arguments we give while running the script.

## Scripting with Default Cases

### Solve
**Flag:** `pwn.college{A3GKY2xqqbGJzlxnCt8v7Z6TvY6.01NzMDOxwiNyAjMwEzW}`

To the previous challenge's script, I added the 'else' clause so that if the argument entered is not "pwn", it outputs "nope":
```bash
if [ "$1" == "pwn" ]
then
    echo "college"
else
    echo "nope"
fi
```
Running `/challenge/run` after writing the script verified it and gave the flag.

```bash
hacker@chaining~scripting-with-default-cases:~$ bash solve.sh pwn
college
hacker@chaining~scripting-with-default-cases:~$ bash solve.sh college
nope
hacker@chaining~scripting-with-default-cases:~$ /challenge/run
Correct! Your script properly handles the if/else conditions.
Here's your flag:
pwn.college{A3GKY2xqqbGJzlxnCt8v7Z6TvY6.01NzMDOxwiNyAjMwEzW}
```

### New Learnings
The "else" statement, which executes in a bash script if the "if" clause is false.

## Scripting with Multiple Conditions

### Solve
**Flag:** `pwn.college{AA9JyN3fgLCtyfHApco7zJr5121.0FOzMDOxwiNyAjMwEzW}`

For this challenge, I further altered the 'solve.sh' script to handle all cases that were specified with `elif` statements, as follows:
```bash
if [ "$1" == "hack" ]
then
        echo "the planet"
elif [ "$1" == "pwn" ]
then
        echo "college"
elif [ "$1" == "learn" ]
then
        echo "linux"
else
        echo "unknown"
fi
```
Running `/challenge/run` after writing the script verified it and gave the flag.

```bash
hacker@chaining~scripting-with-multiple-conditions:~$ nano solve.sh
hacker@chaining~scripting-with-multiple-conditions:~$ bash solve.sh hack
the planet
hacker@chaining~scripting-with-multiple-conditions:~$ bash solve.sh pwn
college
hacker@chaining~scripting-with-multiple-conditions:~$ bash solve.sh learn
linux
hacker@chaining~scripting-with-multiple-conditions:~$ bash solve.sh turn
unknown
hacker@chaining~scripting-with-multiple-conditions:~$ /challenge/run
Correct! Your script properly handles all the conditions with elif.
Here's your flag:
pwn.college{AA9JyN3fgLCtyfHApco7zJr5121.0FOzMDOxwiNyAjMwEzW}
```

### New Learnings
The "elif" statement which can be used to define multiple conditions that the shell will check one after the other to see which one is being satisfied (and execute that clause).

## Reading Shell Scripts

### Solve
**Flag:** `pwn.college{QZRK0ZBrI_tfN3qNrFkyorXW8Ad.0lMwgDOxwiNyAjMwEzW}`

In this challenge, we're supposed to read the script of `/challenge/run`, which I did using `cat`. This allowed me to see that it will return the flag only if we give it the input "hack the PLANET", which I did by `echo`ing and piping to the command.

```bash
hacker@chaining~reading-shell-scripts:~$ cat /challenge/run
#!/opt/pwn.college/bash

read GUESS
if [ "$GUESS" == "hack the PLANET" ]
then
        echo "CORRECT! Your flag:"
        cat /flag
else
        echo "Read the /challenge/run file to figure out the correct password!"
fi
hacker@chaining~reading-shell-scripts:~$ echo "hack the PLANET" | /challenge/run
CORRECT! Your flag:
pwn.college{QZRK0ZBrI_tfN3qNrFkyorXW8Ad.0lMwgDOxwiNyAjMwEzW}
```

### New Learnings
Many programs are shell scripts that we can read (using commands such as `cat`) to understand their logic and working.