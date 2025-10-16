# Data Manipulation

## Translating characters

### Solve
**Flag:** `pwn.college{kbKy5tchWef6LRWwJqjxYWajdKy.01MxEzNxwiNyAjMwEzW}`

To swap the case of each character, I had to pipe the output of `/challenge/run` to the `tr` (translate) command and give it for each letter its case-swapped variation (as two string arguments).

```bash
/challenge/run | tr abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz
yOUR CASE-SWAPPED FLAG:
pwn.college{kbKy5tchWef6LRWwJqjxYWajdKy.01MxEzNxwiNyAjMwEzW}
```

### New Learnings
Using the `tr` command to swap characters received over *stdin* before forwarding to *stdout*.

## Deleting characters

### Solve
**Flag:** `pwn.college{cvIEBLeO5XnFzwCjvj63AS4FfjC.0FNxEzNxwiNyAjMwEzW}`

To clean up the flag we get on running `/challenge/run`, I had to pipe it to `tr` with the `-d` parameter set to the argument '^%' to remove all '^' and '%' characters from it.

```bash
/challenge/run | tr -d ^%
Your character-stuffed flag:
pwn.college{cvIEBLeO5XnFzwCjvj63AS4FfjC.0FNxEzNxwiNyAjMwEzW}
```

### New Learnings
How the `-d` flag of `tr` can be used to delete characters.

## Deleting newlines

### Solve
**Flag:** `pwn.college{klW-TMCNOj1D_ejdZkvcg-A9E_M.0VNxEzNxwiNyAjMwEzW}`

To remove all newline characters from the flag, I piped the output of `/challenge/run` to `tr` with the `-d` flag and the argument "\n" (the escaped newline specification, because we can't simply enter a newline into the terminal, it would alter the command).

```bash
/challenge/run | tr -d "\n"
Your line-split flag: pwn.college{klW-TMCNOj1D_ejdZkvcg-A9E_M.0VNxEzNxwiNyAjMwEzW}
```

### New Learnings
The newline character's escaped representation ('\n') for the terminal.

## Extracting the first lines with head

### Solve
**Flag:** `pwn.college{8rlVxsca1wj9m0BDs7Bx_2QRklD.0lNxEzNxwiNyAjMwEzW}`

As told, we pipe the output of `/challenge/pwn` to `head` with the `-n` flag set to 7 (so it displays only the first sever lines), which we further pipe to `/challenge/college` to get the flag.

```bash
/challenge/pwn | head -n 7 | /challenge/college
Congratulations, you piped the right codes!
pwn.college{8rlVxsca1wj9m0BDs7Bx_2QRklD.0lNxEzNxwiNyAjMwEzW}
```

### New Learnings
How the `head` command displays the first ten lines of whatever we input (and this number can be controlled used the `-n` flag).

## Extracting specific sections of text

### Solve
**Flag:** `pwn.college{ECG2T2JtxabLKyoD34H1-Zq6l0P.01NxEzNxwiNyAjMwEzW}`

First, we pipe the output of `/challenge/run` to `cut` with the `-d` (delimiter) flag set to " " (as the columns are separated by blank spaces, can verify by checking the output we get from `/challenge/run`) and the `-f` (field) flag set to 2 (as the second column consists of the flag's characters). Then, we further pipe this to `tr` with the `-d` flag with the argument "\n" to remove all the newline characters and concatenate the flag.

```bash
/challenge/run | cut -d " " -f 2 | tr -d "\n"
pwn.college{ECG2T2JtxabLKyoD34H1-Zq6l0P.01NxEzNxwiNyAjMwEzW}
```

### New Learnings
Using the `cut` command to get specific columns by specifying its `-d` (delimiter) and `-f` (field) flags.

## Sorting data

### Solve
**Flag:** `pwn.college{sZO4udRT6F_6wfr508yD4sHOCKp.0FM0MDOxwiNyAjMwEzW}`

To arrange all the flags in `/challenge/flags.txt` alphabetically, we must use the `sort` command. And since we know the real flag will be at the end, what we can do is use the `-r` argument of `sort` so it displays all the flags in reverse alphabetical order, giving the real one at the top.

```bash
sort -r /challenge/flags.txt
pwn.college{sZO4udRT6F_6wfr508yD4sHOCKp.0FM0MDOxwiNyAjMwEzW}
pwn.college{sZO4udRT6F_6wfr508yD4sHOCKp.0FM0MDOxwhNyAjMwEzW}
pwn.college{sZO4udRT6F_6wfr408yD4sHOCKp.0FM0MDOxwiNyAjMwEzW}
pwn.college{sZO4udRT6F_6wfq508yC3sHOCKp.0FM0MDOxwiNyAjMwEzW}
pwn.college{sZO4udRT6F_6wer408yD4sHNCKp.0FM0MDOxwiNyAjMwEzW}
pwn.college{sZO4udRT6E_6wfr508yD4sHOCKp.0FM0MDOxwiNyAjMwEzW}
...
```

### New Learnings
Using the `sort` command to sort through data alphabetically (by default; can use the arguments `-r`, to get in reverse alphabetical order, `n`, to get in numerically sorted order, `-u`, to just get unique lines, or `-R`, to get in random order).