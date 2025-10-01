# File Globbing

## Matching with *

### Solve
**Flag:** `pwn.college{8auCx5phZhm7KdYEDxFANEYXDED.QXxIDO0wiNyAjMwEzW}`

The task is to change the directory to `/challenge` using `cd` but with an argument that consists of only 4 characters. Since we can assume that the only directory in '/' starting with 'ch' is 'challenge', I used the "wildcard" character `*` to shorten the argument by replacing most of the directory's name with that.

```bash
cd /ch*
/challenge/run
You ran me with the working directory of /challenge! Here is your flag:
pwn.college{8auCx5phZhm7KdYEDxFANEYXDED.QXxIDO0wiNyAjMwEzW}
```

## Matching with ?

### Solve
**Flag:** `pwn.college{shKzW0iWW7b_a2rprVo422SN9WI.QXyIDO0wiNyAjMwEzW}`

As told, we must change to the `/challenge` directory using the `?` (sing-character) wildcard in the argument to `cd` as `/?ha??enge` (again, presuming the only directory that will match this is '/challenge').

```bash
cd /?ha??enge
/challenge/run
You ran me with the working directory of /challenge! Here is your flag:
pwn.college{shKzW0iWW7b_a2rprVo422SN9WI.QXyIDO0wiNyAjMwEzW}
```

## Matching with []

### Solve
**Flag:** `pwn.college{cjNc4nZtO7u_z1qvxy4H39BMs6k.QXzIDO0wiNyAjMwEzW}`

Navigating to `/challenge/files` with `cd`, we're told to next run `/challenge/run` by giving it an argument that bracket-globs into file_b, file_a, file_s, and file_h, for which it would be `file_[bash]`.

```bash
cd /challenge/files
/challenge/run file_[bash]
You got it! Here is your flag!
pwn.college{cjNc4nZtO7u_z1qvxy4H39BMs6k.QXzIDO0wiNyAjMwEzW}
```

## Matching paths with []

### Solve
**Flag:** `pwn.college{Mu49lk3PLD3huGDBOu1juK-w8uu.QX0IDO0wiNyAjMwEzW}`

Like in the previous challenge, we're supposed to give `/challenge/run` an argument that bracket-globs into file_b, file_a, file_s, and file_h, which are all located in `/challenge/files`. But this time we have to do it from our current directory, so I had to use their absolute paths instead of relative, making the argument this time `/challenge/files/file_[bash]`

```bash
/challenge/run /challenge/files/file_[bash]
You got it! Here is your flag!
pwn.college{Mu49lk3PLD3huGDBOu1juK-w8uu.QX0IDO0wiNyAjMwEzW}
```

## Multiple globs

### Solve
**Flag:** `pwn.college{M1ZGTMeFdLggk2_1s42Xi2WicMx.0lM3kjNxwiNyAjMwEzW}`

After `cd`ing into `/challenge/files`, we're supposed to run `/challenge/run` with an argument that covers every file that contains the letter 'p' anywhere in their name, for which we need to use two '*' globs. So, the argument I gave is `*p*` (as it covers all files that start with, end with, or simply contain 'p' somewhere in their name).

```bash
cd /challenge/files
hacker@globbing~multiple-globs:/challenge/files$ /challenge/run *p*
You got it! Here is your flag!
pwn.college{M1ZGTMeFdLggk2_1s42Xi2WicMx.0lM3kjNxwiNyAjMwEzW}
```

## Mixing globs

### Solve
**Flag:** `pwn.college{E6fRjS1CGBUsnCH4ZoqB5pxmgYV.QX1IDO0wiNyAjMwEzW}`

This one was slightly tricky. After `cd`ing into `/challenge/files`, we we are supposed to run `/challenge/run` with an argument that is a glob that will match the files "challenging", "educational", and "pwning". Seeing these file names, there isn't a single pair of letters that is the same for all three. The only letters that are common amongst them are 'n' and 'i', but we can't simply use `*n*i*` because we've been instructed to use the `[]` wildcard as well.  
Using `ls` to get a list of files, we do see that each of them starts with a unique letter. Using this to my advantage, I gave the argument as `[cep]*`, which worked and gave me the flag.

```bash
cd /challenge/files
/challenge/run [cep]*
You got it! Here is your flag!
pwn.college{E6fRjS1CGBUsnCH4ZoqB5pxmgYV.QX1IDO0wiNyAjMwEzW}
```

## Exclusionary globbing

### Solve
**Flag:** `pwn.college{gldQMW5mmftoh0XH15axUMooXyC.QX2IDO0wiNyAjMwEzW}`

First I `cd`ed into the `/challenge/files` directory as mentioned. Then, as it was specificed the argument to `/challenge/run` be all files not starting with 'p', 'w', or 'n', I did so using the '!' character with the [] wildcard (Note: '^' works here as well).

```bash
/challenge/run [!pwn]*
You got it! Here is your flag!
pwn.college{gldQMW5mmftoh0XH15axUMooXyC.QX2IDO0wiNyAjMwEzW}
```

## Tab completion

### Solve
**Flag:** `pwn.college{Av17tfYCe27z5tJ8j95t_CoMxAa.0FN0EzNxwiNyAjMwEzW}`

As told in the description, typing out the entire name of the file didn't work- typing only a few characters and then hitting `TAB` to auto-complete the argument gave the flag.

```bash
cat /challenge/pwncollege​ 
pwn.college{Av17tfYCe27z5tJ8j95t_CoMxAa.0FN0EzNxwiNyAjMwEzW}
```

## Multiple options for tab completion

### Solve
**Flag:** `pwn.college{gxungLxxFaAph7szk2TLNjB-Mz8.0lN0EzNxwiNyAjMwEzW}`

I started by typing 'p' at the end of the argument, and on pressing `TAB` it auto-completed to 'pwn', and on doing so again it gave a list of files. Since I knew the filename of the flag started with 'pwncollege', I typed 'pwnc' and hit `TAB` again, which first autocompleted to `pwncollege-`, and then gave a list of files starting with that. I could see the one I needed was 'pwncollege-flag', but using `TAB` after each letter wasn't auto-completing the argument anymore as there were multiple options. Anyway on typing out the rest of the name of the file, `pwncollege-flag`, I finally got it.

```bash
cat /challenge/files/pwn
pwn                    pwn-the-planet         pwncollege-flag        pwncollege-flyswatter  
pwn-college            pwncollege-family      pwncollege-flamingo    pwncollege-hacking     
cat /challenge/files/pwncollege-
pwncollege-family      pwncollege-flag        pwncollege-flamingo    pwncollege-flyswatter  pwncollege-hacking
cat /challenge/files/pwncollege-f
pwncollege-family      pwncollege-flag        pwncollege-flamingo    pwncollege-flyswatter  
cat /challenge/files/pwncollege-fl
pwncollege-flag        pwncollege-flamingo    pwncollege-flyswatter  
cat /challenge/files/pwncollege-fla
pwncollege-flag      pwncollege-flamingo  
cat /challenge/files/pwncollege-flag 
pwn.college{gxungLxxFaAph7szk2TLNjB-Mz8.0lN0EzNxwiNyAjMwEzW}
```

## Tab completion on commands

### Solve
**Flag:** `pwn.college{EGDiw-LVgfiD6OnyETqk8MtmoyH.0VN0EzNxwiNyAjMwEzW}`

As specified, I typed out `pwncollege` and hit `TAB` to auto-complete the command, which on running gave the flag.

```bash
pwncollege-4533 
Correct! Here is your flag:
pwn.college{EGDiw-LVgfiD6OnyETqk8MtmoyH.0VN0EzNxwiNyAjMwEzW}
```