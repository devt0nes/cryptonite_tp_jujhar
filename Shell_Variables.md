# Shell Variables

## Printing Variables

### Solve
**Flag:** `pwn.college{kAKZvKxJpgEA_hzGW8OickbZYOP.QX3UTN0wiNyAjMwEzW}`

To print out the 'FLAG' variable, all that's required is to give it as an argument to `echo` prepended with the '$' character.

```bash
echo $FLAG
pwn.college{kAKZvKxJpgEA_hzGW8OickbZYOP.QX3UTN0wiNyAjMwEzW}
```

## Setting Variables

### Solve
**Flag:** `pwn.college{MvgeHYdTTYacJmn75xTHkvNDtnE.QX5UTN0wiNyAjMwEzW}`

Setting the 'PWN' variable requires using '=' (with no spaces, otherwise the shell won't recognize it is a variable being assigned and instead mistake it for a command) followed by the value, which here is 'COLLEGE'.

```bash
PWN=COLLEGE
You've set the PWN variable properly! As promised, here is the flag:
pwn.college{MvgeHYdTTYacJmn75xTHkvNDtnE.QX5UTN0wiNyAjMwEzW}
```

## Multi-word Variables

### Solve
**Flag:** `pwn.college{Y-jOCu3iC8BZdyrWhygl3O_nYok.QXwYTN0wiNyAjMwEzW}`

To set the value of the 'PWN' variable to 'COLLEGE YEAH' (with a space), it is necessary to use quotes (""), because otherwise the shell will interpret the part after the space as a different command rather than part of the variable assignment.

```bash
PWN="COLLEGE YEAH"
You've set the PWN variable properly! As promised, here is the flag:
pwn.college{Y-jOCu3iC8BZdyrWhygl3O_nYok.QXwYTN0wiNyAjMwEzW}
```

## Exporting Variables

### Solve
**Flag:** `pwn.college{Yurqr9QhDs96zj5FALyvtZuv9kr.QXyYTN0wiNyAjMwEzW}`

We need to give `/challenge/run` two variables as arguments- the first is 'PWN', which is set to the value 'COLLEGE' and exported (using the `export` command); and the second is 'COLLEGE', which is set to the value 'PWN' but is not exported (i.e. is local).

```bash
export PWN=COLLEGE
You've set the PWN variable to the proper value!

COLLEGE=PWN
You've set the PWN variable to the proper value!
You've set the COLLEGE variable to the proper value!

/challenge/run PWN COLLEGE
CORRECT!
You have exported PWN=COLLEGE and set, but not exported, COLLEGE=PWN. Great 
job! Here is your flag:
pwn.college{Yurqr9QhDs96zj5FALyvtZuv9kr.QXyYTN0wiNyAjMwEzW}
You've set the PWN variable to the proper value!
You've set the COLLEGE variable to the proper value!
```

## Printing Exported Variables

### Solve
**Flag:** `pwn.college{EhMKdrET90xXcKmspxWBwVJh_oB.QX4UTN0wiNyAjMwEzW}`

Using the `env` command, we're able to see all the exported variables set in the shell along with their values, and the flag for this challenge is storded in the one named 'FLAG'.

```bash
env
SHELL=/run/dojo/bin/bash
HOSTNAME=variables~printing-exported-variables
PWD=/home/hacker
MANPATH=/run/dojo/share/man:
DOJO_AUTH_TOKEN=550c79fcd6c6d0ac8f210eae4bf961a63ec15adc664c5cd45557ad8518a0e25f
HOME=/home/hacker
LANG=C.UTF-8
FLAG=pwn.college{EhMKdrET90xXcKmspxWBwVJh_oB.QX4UTN0wiNyAjMwEzW}
TERMINFO=/run/dojo/share/terminfo
TERM=xterm-256color
SHLVL=2
LC_CTYPE=C.UTF-8
SSL_CERT_FILE=/run/dojo/etc/ssl/certs/ca-bundle.crt
PATH=/run/challenge/bin:/run/dojo/bin:/root/.cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
DEBIAN_FRONTEND=noninteractive
_=/run/dojo/bin/env
```

## Storing Command Output

### Solve
**Flag:** `pwn.college{UFXg7VBelX-XnJdTFZ90eEvkqtw.QX1cDN1wiNyAjMwEzW}`

Using Command Substitution, we run the command `/challenge/run` (by enclosing it within '$()') and store its standard output into the variable 'PWN'. Then, using `echo` to get the value of 'PWN', we get the flag.

```bash
PWN=$(/challenge/run)
Congratulations! You have read the flag into the PWN variable. Now print it out 
and submit it!

echo $PWN
pwn.college{UFXg7VBelX-XnJdTFZ90eEvkqtw.QX1cDN1wiNyAjMwEzW}
```

## Reading Input

### Solve
**Flag:** `pwn.college{MZQ-tkOFMgnj-53VZY2XQpIZmdz.QX4cTN0wiNyAjMwEzW}`

Using the `read` command with 'PWN' as the argument will allow us to give standard input that will be set as the value of the variable, as so:

```bash
read PWN
COLLEGE
You've set the PWN variable properly! As promised, here is the flag:
pwn.college{MZQ-tkOFMgnj-53VZY2XQpIZmdz.QX4cTN0wiNyAjMwEzW}
```

## Reading Files

### Solve
**Flag:** `pwn.college{wYiGgN6O5yrcGdGs6ay1wCNCwSo.QXwIDO0wiNyAjMwEzW}`

Here, all that's needed to be done is use the `<` character to set the standard input to the `read` command (for the variable 'PWN') to `/challenge/read_me`.

```bash
read PWN < /challenge/read_me
You've set the PWN variable properly! As promised, here is the flag:
pwn.college{wYiGgN6O5yrcGdGs6ay1wCNCwSo.QXwIDO0wiNyAjMwEzW}
```