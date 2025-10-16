# Practicing Piping

## Redirecting output

### Solve
**Flag:** `pwn.college{MnPuD7qhPntdgFvfH24BEreMy5u.QX0YTN0wiNyAjMwEzW}`

Writing the word 'PWN' to a file named 'COLLEGE' from the terminal required using the `>` character (which redirects *stdout*) to redirect the output of the `echo` command (with 'PWN' as the argument) to 'COLLEGE'.

```bash
echo PWN > COLLEGE
Correct! You successfully redirected 'PWN' to the file 'COLLEGE'! Here is your 
flag:
pwn.college{MnPuD7qhPntdgFvfH24BEreMy5u.QX0YTN0wiNyAjMwEzW}
```

## Redirecting more output

### Solve
**Flag:** `pwn.college{8SBsFYgXxGZ6YXCgOoCohITFufV.QX1YTN0wiNyAjMwEzW}`

Here, first it was needed to redirect the *stdout* of `/challenge/run` to a file named 'myflag'. Simply running the command, as mentioned, wouldn't work because there it is outputting over *stderr*. On writing the output to the required file, getting the flag is simple and all that is required is `cat`ing it.

```bash
/challenge/run > myflag
[INFO] WELCOME! This challenge makes the following asks of you:
[INFO] - the challenge will check that output is redirected to a specific file path : myflag
[INFO] - the challenge will output a reward file if all the tests pass : /flag

[HYPE] ONWARDS TO GREATNESS!

[INFO] This challenge will perform a bunch of checks.
[INFO] If you pass these checks, you will receive the /flag file.

[TEST] You should have redirected my stdout to a file called myflag. Checking...

[PASS] The file at the other end of my stdout looks okay!
[PASS] Success! You have satisfied all execution requirements.
```
```bash
cat myflag

[FLAG] Here is your flag:
[FLAG] pwn.college{8SBsFYgXxGZ6YXCgOoCohITFufV.QX1YTN0wiNyAjMwEzW}
```

## Appending output

### Solve
**Flag:** `pwn.college{I3ftCSrpoHaTprkzsBOaJxggLaU.QX3ATO0wiNyAjMwEzW}`

As specified, running `/challenge/run` while redirecting its output to append to the file '/home/hacker/the-flag' using the `>>` character made the system write the first half of the flag to the file itself and the second half of the flag to the *stdout* of `/challenge/run`, and by appending it concatenated both halves of the flag, which we can access by reading the file using `cat`.

```bash
/challenge/run >> /home/hacker/the-flag
[INFO] WELCOME! This challenge makes the following asks of you:
[INFO] - the challenge will check that output is redirected to a specific file path : /home/hacker/the-flag

[HYPE] ONWARDS TO GREATNESS!

[INFO] This challenge will perform a bunch of checks.
[INFO] Good luck!

[TEST] You should have redirected my stdout to a file called /home/hacker/the-flag. Checking...

[HINT] File descriptors are inherited from the parent, unless the FD_CLOEXEC is set by the parent on the file descriptor.
[HINT] For security reasons, some programs, such as python, do this by default in certain cases. Be careful if you are
[HINT] creating and trying to pass in FDs in python.

[PASS] The file at the other end of my stdout looks okay!
[PASS] Success! You have satisfied all execution requirements.
I will write the flag in two parts to the file /home/hacker/the-flag! I'll do 
the first write directly to the file, and the second write, I'll do to stdout 
(if it's pointing at the file). If you redirect the output in append mode, the 
second write will append to (rather than overwrite) the first write, and you'll 
get the whole flag!
```
```bash
cat /home/hacker/the-flag
 | 
\|/ This is the first half:
 v 
pwn.college{I3ftCSrpoHaTprkzsBOaJxggLaU.QX3ATO0wiNyAjMwEzW}
                              ^
     that is the second half /|\
                              |

If you only see the second half above, you redirected in *truncate* mode (>) 
rather than *append* mode (>>), and so the write of the second half to stdout 
overwrote the initial write of the first half directly to the file. Try append 
mode!
```

## Redirecting errors

### Solve
**Flag:** `pwn.college{YOSGgdxelkrk_UwZE53XSzTpxIe.QX3YTN0wiNyAjMwEzW}`

Here, we're supposed to redirect both the *stdout* (File Descriptor 1) and *stderr* (File Descriptor 2) of `/challenge/run` to two different files named 'myflag' and 'instructions' respectively. This I did using the `>` character for both channels as follows:

```bash
/challenge/run > myflag 2> instructions
cat instructions
[INFO] WELCOME! This challenge makes the following asks of you:
[INFO] - the challenge will check that output is redirected to a specific file path : myflag
[INFO] - the challenge will check that error output is redirected to a specific file path : instructions
[INFO] - the challenge will output a reward file if all the tests pass : /flag

[HYPE] ONWARDS TO GREATNESS!

[INFO] This challenge will perform a bunch of checks.
[INFO] If you pass these checks, you will receive the /flag file.

[TEST] You should have redirected my stdout to a file called myflag. Checking...

[PASS] The file at the other end of my stdout looks okay!

[TEST] You should have redirected my stderr to instructions. Checking...

[PASS] The file at the other end of my stderr looks okay!
[PASS] Success! You have satisfied all execution requirements.
```
```bash
cat myflag

[FLAG] Here is your flag:
[FLAG] pwn.college{YOSGgdxelkrk_UwZE53XSzTpxIe.QX3YTN0wiNyAjMwEzW}
```

## Redirecting input

### Solve
**Flag:** `pwn.college{8946PLj8UOD-5QuCOJNwiEYOjHb.QXwcTN0wiNyAjMwEzW}`

First, to redirect the standard output of `echo COLLEGE` to the file 'PWN', the `>` character had to be used. Then, to use the same file as standard input to `/challenge/run`, the `<` character was needed as follows:

```bash
echo COLLEGE > PWN
/challenge/run < PWN
Reading from standard input...
Correct! You have redirected the PWN file into my standard input, and I read 
the value 'COLLEGE' out of it!
Here is your flag:
pwn.college{8946PLj8UOD-5QuCOJNwiEYOjHb.QXwcTN0wiNyAjMwEzW}
```

## Grepping stored results

### Solve
**Flag:** `pwn.college{YA8aNxMwc3xiq8E1xt39YEiQAom.QX4EDO0wiNyAjMwEzW}`

The first step required using the `>` character to redirect the standard output of `/challenge/run` to `/tmp/data.txt`. After doing this, the next step, to `grep` for the flag in the file we just wrote to, required using it with `pwn.college` as the argument (as that's part of the format for the flag).

```bash
/challenge/run > /tmp/data.txt
[INFO] WELCOME! This challenge makes the following asks of you:
[INFO] - the challenge will check that output is redirected to a specific file path : /tmp/data.txt
[INFO] - the challenge will output a reward file if all the tests pass : /challenge/.data.txt

[HYPE] ONWARDS TO GREATNESS!

[INFO] This challenge will perform a bunch of checks.
[INFO] If you pass these checks, you will receive the /challenge/.data.txt file.

[TEST] You should have redirected my stdout to a file called /tmp/data.txt. Checking...

[HINT] File descriptors are inherited from the parent, unless the FD_CLOEXEC is set by the parent on the file descriptor.
[HINT] For security reasons, some programs, such as python, do this by default in certain cases. Be careful if you are
[HINT] creating and trying to pass in FDs in python.

[PASS] The file at the other end of my stdout looks okay!
[PASS] Success! You have satisfied all execution requirements.
```
```bash
grep pwn.college /tmp/data.txt
pwn.college{YA8aNxMwc3xiq8E1xt39YEiQAom.QX4EDO0wiNyAjMwEzW}
```

## Grepping live output

### Solve
**Flag:** `pwn.college{sX8mAcwmITpB2llK19nufB77aLW.QX5EDO0wiNyAjMwEzW}`

This time instead of first writing the standard output of the `/challenge/run` command and then `grep`ing that for the flag, we were told to do so without introducing that extra file. The only change was that the *stdout* of `/challenge/run` was directly used as the *stdin* of `grep pwn.college` by piping it using the `|` operator between the two commands, like so:

```bash
 /challenge/run | grep pwn.college
[INFO] WELCOME! This challenge makes the following asks of you:
[INFO] - the challenge checks for a specific process at the other end of stdout : grep
[INFO] - the challenge will output a reward file if all the tests pass : /challenge/.data.txt

[HYPE] ONWARDS TO GREATNESS!

[INFO] This challenge will perform a bunch of checks.
[INFO] If you pass these checks, you will receive the /challenge/.data.txt file.

[TEST] You should have redirected my stdout to another process. Checking...
[TEST] Performing checks on that process!

[INFO] The process' executable is /nix/store/8b4vn1iyn6kqiisjvlmv67d1c0p3j6wj-gnugrep-3.11/bin/grep.
[INFO] This might be different than expected because of symbolic links (for example, from /usr/bin/python to /usr/bin/python3 to /usr/bin/python3.8).
[INFO] To pass the checks, the executable must be grep.

[PASS] You have passed the checks on the process on the other end of my stdout!
[PASS] Success! You have satisfied all execution requirements.
pwn.college{sX8mAcwmITpB2llK19nufB77aLW.QX5EDO0wiNyAjMwEzW}
```

## Grepping errors

### Solve
**Flag:** `pwn.college{sI-NfroOU4pXXNZJYB8I7Eb5SpA.QX1ATO0wiNyAjMwEzW}`

As no direct method exists to pipe *stderr*, we first are supposed to redirect it to the *stdout* channel using `2>& 1` (which basically redirects file desriptor 2 to file descriptor 1). Then, we can use the piping character '|' to redirect both to `grep` which we use to search for the flag. The combined command for this is as follows:

```bash
/challenge/run 2>& 1 | grep pwn.college
[INFO] WELCOME! This challenge makes the following asks of you:
[INFO] - the challenge checks for a specific process at the other end of stderr : grep
[INFO] - the challenge will output a reward file if all the tests pass : /challenge/.data.txt

[HYPE] ONWARDS TO GREATNESS!

[INFO] This challenge will perform a bunch of checks.
[INFO] If you pass these checks, you will receive the /challenge/.data.txt file.

[TEST] You should have redirected my stderr to another process. Checking...
[TEST] Performing checks on that process!

[INFO] The process' executable is /nix/store/8b4vn1iyn6kqiisjvlmv67d1c0p3j6wj-gnugrep-3.11/bin/grep.
[INFO] This might be different than expected because of symbolic links (for example, from /usr/bin/python to /usr/bin/python3 to /usr/bin/python3.8).
[INFO] To pass the checks, the executable must be grep.

[PASS] You have passed the checks on the process on the other end of my stderr!
[PASS] Success! You have satisfied all execution requirements.
pwn.college{sI-NfroOU4pXXNZJYB8I7Eb5SpA.QX1ATO0wiNyAjMwEzW}
```

## Filtering with grep -v

### Solve
**Flag:** `pwn.college{sIt4oHujSYK21vV4FmlgIyuUP8F.0FOxEzNxwiNyAjMwEzW}`

Piping the output of `/challenge/run` to `grep`, to filter out all decoy flags, the `-v` parameter was required with the argument `DECOY` (as it excludes all strings containing "DECOY" anywhere in them).

```bash
/challenge/run | grep -v DECOY
pwn.college{sIt4oHujSYK21vV4FmlgIyuUP8F.0FOxEzNxwiNyAjMwEzW}
```

## Duplicating piped data with tee

### Solve
**Flag:** `pwn.college{M-uJyvqkINPltk1rsDACbGzFmYy.QXxITO0wiNyAjMwEzW}`

To intercept the output from `/challenge/pwn` as we pipe it to `/challenge/college`, I used the `tee` command to first direct it to a file that I can read using `cat`, which would tell what is required during running the first command that will allow the second one to give the flag. On finding out the paramater and argument that was supposed to be passed with the first command, I used it and then on piping the output to `/challenge/college`, received the flag.

```bash
/challenge/pwn | tee output | /challenge/college
Processing...
The input to 'college' does not contain the correct secret code! This code 
should be provided by the 'pwn' command. HINT: use 'tee' to intercept the 
output of 'pwn' and figure out what the code needs to be.
```
```bash
cat output
Usage: /challenge/pwn --secret [SECRET_ARG]

SECRET_ARG should be "M-uJyvqk"
```
```bash
/challenge/pwn --secret "M-uJyvqk" | /challenge/college
Processing...
Correct! Passing secret value to /challenge/college...
Great job! Here is your flag:
pwn.college{M-uJyvqkINPltk1rsDACbGzFmYy.QXxITO0wiNyAjMwEzW}
```

## Process substitution for input

### Solve
**Flag:** `pwn.college{g76gW8RZB1ryCdtgqHeMV3asFGY.0lNwMDOxwiNyAjMwEzW}`

The two programs we have to compare are `/challenge/print_decoys` and `/challenge/print_decoys_and_flag`. To give their outputs to `diff` using process substitution (which will basically run the commands and store their outputs in temporary files called *named pipes*, which it will then give as arguments to the command `diff`), we need to run the following command:

```bash
diff <(/challenge/print_decoys) <(/challenge/print_decoys_and_flag)
48a49
> pwn.college{g76gW8RZB1ryCdtgqHeMV3asFGY.0lNwMDOxwiNyAjMwEzW}
```

## Writing to multiple programs

### Solve
**Flag:** `pwn.college{wl82li2srESIC0zNJdq_-VqCtHe.QXwgDN1wiNyAjMwEzW}`

We have to take the output of `/challenge/hack` and pipe it such that its output becomes the input to both `/challenge/the` and `/challenge/planet`. To duplicate the output to both, we use the `tee` command, and to make sure it acts as the input to both commands given, we use output process substitution (which will write the output of the `/challenge/hack` command as input to the commands specified as `>(command)`).

```bash
/challenge/hack | tee >(/challenge/the) >(/challenge/planet)
This secret data must directly and simultaneously make it to /challenge/the and 
/challenge/planet. Don't try to copy-paste it; it changes too fast.
11087204552586229368
Congratulations, you have duplicated data into the input of two programs! Here 
is your flag:
pwn.college{wl82li2srESIC0zNJdq_-VqCtHe.QXwgDN1wiNyAjMwEzW}
```

## Split-piping stderr and stdout

### Solve
**Flag:** `pwn.college{c5zlWoQq-jnVyZZBWXvqVRcUFnC.QXxQDM2wiNyAjMwEzW}`

So we know that `/challenge/hack` produces both *stderr* and *stdout*, and we're supposed to redirect both simultaneously to two different programs `/challenge/the` and `/challenge/planet`.  

My first attempt was `/challenge/hack >(/challenge/planet) 2>& 1 | /challenge/the`, which seemed like it would work because I was technically sending both FDs to the required files, but the way I was writing the *stdout* was wrong.  

Next I tried `/challenge/hack | tee >(/challenge/planet) 2>& 1 | /challenge/the`, but while this was correctly writing the *stdout* to `/challenge/planet`'s input, this was not how *stderr* could be redirected.  

My next attempt was `/challenge/hack 2> >(/challenge/the) | >(/challenge/planet)`, which was the closest yet, because it was correctly writing *stderr* to the input of `/challenge/the`, but not *stdout* because it didn't logically make sense to pipe it to `>(/challenge/planet)` (i.e. give it as the input to the input to `/challenge/planet`).  

Finally, `/challenge/hack 2> >(/challenge/the) | /challenge/planet` worked.

```bash
/challenge/hack 2> >(/challenge/the) | /challenge/planet
Congratulations, you have learned a redirection technique that even experts 
struggle with! Here is your flag:
pwn.college{c5zlWoQq-jnVyZZBWXvqVRcUFnC.QXxQDM2wiNyAjMwEzW}
```

## Named pipes

### Solve
**Flag:** `pwn.college{MfB8v4c6LZBzeQuJUBlew0uSJJb.01MzMDOxwiNyAjMwEzW}`

First to make a named pipe, I used `mkfifo` (with the name of the pipe), and then redirected the standard output of `/challenge/run` to it using the '>' character.  
As a FIFO will block any operations on them until both the read and write sides of the path are connected, a second terminal was required to read the file (using `cat`), and doing so unblocked the pipe as well as printed the flag.

```bash
mkfifo /tmp/flag_fifo
/challenge/run > /tmp/flag_fifo
You're successfully redirecting /challenge/run to a FIFO at /tmp/flag_fifo! 
Bash will now try to open the FIFO for writing, to pass it as the stdout of 
/challenge/run. Recall that operations on FIFOs will *block* until both the 
read side and the write side is open, so /challenge/run will not actually be 
launched until you start reading from the FIFO!
```
```bash
cat /tmp/flag_fifo
You've correctly redirected /challenge/run's stdout to a FIFO at 
/tmp/flag_fifo! Here is your flag:
pwn.college{MfB8v4c6LZBzeQuJUBlew0uSJJb.01MzMDOxwiNyAjMwEzW}
```