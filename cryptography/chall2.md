# chall2

## Challenge
Files given:
- [chal.py](./res/chal2.py)
- [out.py](./res/out.py)

## Solve
**Flag**: `CSCTF{2441d2f22fa1d5b9fc0a850dcfbbccf608cafbc22a1beaae0ac328ff6d218781}`

chal.py contains:
```py
from out import enc, R
from math import prod

flag = ''
a = [0]
for i in range(355):
    b = [_+1 for _ in a]
    c = [_+1 for _ in b]
    a += b + c

    if i%5 == 0:
        flag += chr(enc[i//5] ^ prod([a[_] for _ in R[i//5]]))
        print(flag)
```

and out.py contains two lists- **enc**, which contains integers that don't seem to have a particular pattern, and **R**, which contains nested lists of 3 integers each (again with no obvious pattern, other than the size of the digits increasing almost exponentially with the indices).

As we can see, these lists are being imported in chal.py. Breaking down what's happening in this python program, we first have:
```py
flag = ''
a = [0]
```
There's a flag string that's empty at the start, and a list 'a' which only contains one element '0'. Next,
```py
for i in range(355):
    b = [_+1 for _ in a]
    c = [_+1 for _ in b]
    a += b + c
```
A 'for' loop is being initiated to run 355 times, in which we're defining a variable 'b' as a list of all the integers contained in 'a' incremented once, and the same for 'c' except we're taking the elements of 'b' now (e.g. after the first iteration, b will be [1] and c will be [2]).  
Next, we're appending all the elements in 'b' and 'c' to 'a'.

The next part in the loop,
```py
    if i%5 == 0:
        flag += chr(enc[i//5] ^ prod([a[_] for _ in R[i//5]]))
        print(flag)
```
we're first checking if 'i' is a multiple of 5 (so this block will be run every fifth iteration), and if is, here's what's happening:
1. `enc[i//5]`: 'i' is being divided by 5 and the resulting integer we're using as an index for the 'enc' list from **out.py**.
2. `prod([a[_] for _ in R[i//5]])`: the same index we're using for 'enc' we're using here for 'R' too ("i//5"), but since 'R' has a bunch of sublists, the sublist we're choosing from 'R', we're using the three elements of as indices for 'a', making another sublist which we're then giving to the `prod()` function, which will calculate the product of the elements from 'a' that are in that sublist.
3. Finally, we're performing a bitwise XOR operation between the element from 'enc' and the product of the elements from 'a', and this is being converted into a corresponding character using 'chr()'. This is then being appended to the 'flag' variable. This is finally being printed as well.

As we are printing the flag, ideally just running 'chal.py' should give it to us, but the issue here is that the list 'a' is being added to with each iteration (with the no. of elements being added increasing exponentially as well), and it gets too large because of which on running the program, it results in a MemoryError.  

But there is a work-around for this. Observing 'a', we can see that:
- After the first iteration, `a = [0, 1, 2]` (length=3)
- After the second iteration: `a = [0, 1, 2, 1, 2, 3, 2, 3, 4]` (length=9)
- After the third iteration: `a = [0, 1, 2, 1, 2, 3, 2, 3, 4, 1, 2, 3, 2, 3, 4, 3, 4, 5, 2, 3, 4, 3, 4, 5, 4, 5, 6]` (length 27)  
and so on.

The list is expanding by a factor of 3 after every iteration. This blows up very fast, making it tough to store the list in the system's memory or access and traverse it.  
But there is a work-around that lets us access these specific elements without building and storing the entire list. That is because in it, each element is the sum of the digits of the base-3 representation of that element's index. For example, '5' in base-3 is '12', adding the digits of which gives '3', and **a[5]** is, in fact, 3. This is because a is being built by repeatedly doing a = a + (a+1) + (a+2).  
Because of this, we don't need the entire list, we can easily find only the elements required using just their indices.

The following python script performs this for us and is easily able to extract the flag:
```py
from out import enc, R

def sum_base3_digits(n: int) -> int:
    s = 0
    while n:
        s += n % 3
        n //= 3
    return s

flag_chars = []
for k, e in enumerate(enc):
    p = 1
    for idx in R[k]:
        s = sum_base3_digits(idx)
        p *= s
    val = e ^ p
    ch = chr(val)
    flag_chars.append(ch)
print("".join(flag_chars))
```

The `sum_base3_digits()` function computes the sum of the digits of the representation of an integer in base-3. Next, for each element in 'enc', we're taking its corresponding index and finding the corresponding sublist in 'R'. For that sublist's elements, we're using the `sum_base3_digits()` function defined earlier and multiplying them together (like in the original program).  
The rest of the program follows the same steps, XOR'ing the element from 'enc' with the product from 'R', getting its corresponding character, and appending it to the flag.  

Running this one promptly returned the flag, no errors this time.

Note: to be extra safe when extracting the flag, you could also put safeguards in place that only allow for printable ASCII characters to be appended to the flag (otherwise showing like \x escapes or something, and if it isn't a normal unicode character just show the hex)
```py
for k, e in enumerate(enc):
    p = 1
    for idx in R[k]:
        s = sum_base3_digits(idx)
        p *= s
    val = e ^ p
    if 32 <= val <= 126:
        ch = chr(val)
    else:
        try:
            ch = chr(val)
        except Exception:
            ch = f"\\x{val:x}"
    flag_chars.append(ch)
```