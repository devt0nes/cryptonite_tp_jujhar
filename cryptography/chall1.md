# chall1

## Challenge
Files given:
- [chal.py](./res/chal.py)
- [ct](./res/ct)

## Solve
**Flag**: `flaggg{w0w_g0od_j0b_V3ry_gr34t_amazing_AW35OMEE}`

chal.py contains:
```py
from itertools import cycle

flag = b"flaggg{????????????????????????????????????????}"
# len(flag) = 48
key  = b'djpakoda'
# len(key) = 8
ct = bytes(x ^ y for x, y in zip(flag, cycle(key)))

with open("ct", "wb") as ct_file:
    ct_file.write(ct)
```

Breaking this down, we can first see that the flag is a byte string and so is the key (and they are each 48 and 8 bytes long respectively).  
In the next line,
```py
ct = bytes(x ^ y for x, y in zip(flag, cycle(key)))
```
the flag and key are being zipped, i.e. each byte in 'flag' is being paired with a byte from 'key' (as tuples), and because key is shorter in length that flag, `cycle(key)` is being used to ensure that it is being repeated as many times as necessary.  
Following this, all the pairs that were just made of the bytes from 'flag' and 'key' are being XOR'ed, and the resulting stream of encrypted bytes is being collected into a `byte`-type object called 'ct'.  
What's being done next,
```py
with open("ct", "wb") as ct_file:
    ct_file.write(ct)
```
is that a binary file named 'ct' is being opened in write-binary mode and the 'ct' object which we'd just written the encrypted data to is being written to that file.  

Now since we have the resulting 'ct' file, we can reverse the operations just performed to get the flag.  

In order to get the flag back, we must first open the same 'ct' file in read-binary mode and read the encrypted data. Then, on XOR'ing that with the same key as before will give us back the flag.  
The script that does so is:
```py
from itertools import cycle

with open("ct", "rb") as ct_file:
    ct = ct_file.read()
flag = b"flaggg{????????????????????????????????????????}"
key = b'djpakoda'

decrypted_flag = bytes(x ^ y for x, y in zip(ct, cycle(key)))

print(decrypted_flag)
```

Running it gives us the output:
```
b'flaggg{w0w_g0od_j0b_V3ry_gr34t_amazing_AW35OMEE}'
```