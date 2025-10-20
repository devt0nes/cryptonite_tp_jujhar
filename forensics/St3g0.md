# St3g0

## Challenge
Download this image and find the flag.
- [Download image](https://artifacts.picoctf.net/c/216/pico.flag.png)

## Solve
**Flag**: `picoCTF{7h3r3_15_n0_5p00n_a1062667}`

Simply seeing the picture given, there isn't any blaringly obvious hint towards what we're supposed to do. So, I start digging deeper.  

First, using `exiftool`, I checked out the metadata of the file. But there wasn't anything particularly suspicious there, it seemed like a normal PNG.
```
ExifTool Version Number         : 12.76
File Name                       : pico.flag.png
Directory                       : .
File Size                       : 13 kB
File Modification Date/Time     : 2025:10:19 21:48:57+00:00
File Access Date/Time           : 2025:10:19 21:49:15+00:00
File Inode Change Date/Time     : 2025:10:19 21:49:13+00:00
File Permissions                : -rwxrwxrwx
File Type                       : PNG
File Type Extension             : png
MIME Type                       : image/png
Image Width                     : 585
Image Height                    : 172
Bit Depth                       : 8
Color Type                      : RGB with Alpha
Compression                     : Deflate/Inflate
Filter                          : Adaptive
Interlace                       : Noninterlaced
Image Size                      : 585x172
Megapixels                      : 0.101
```
Next, I used `zsteg`, which is a tool that looks in image files for hidden data using LSB steganography (it tests various combinations of color channels (red, green, blue, alpha) and bit layers in different orders and encodings).
```
b1,rgb,lsb,xy       .. text: "picoCTF{7h3r3_15_n0_5p00n_a1062667}$t3g0"
b1,abgr,lsb,xy      .. text: "E2A5q4E%uSA"
b2,b,lsb,xy         .. text: "AAPAAQTAAA"
b2,b,msb,xy         .. text: "HWUUUUUU"
b3,r,lsb,xy         .. file: gfxboot compiled html help file
b4,r,lsb,xy         .. file: Targa image data (16-273) 65536 x 4097 x 1 +4352 +4369 - 1-bit alpha - right "\021\020\001\001\021\021\001\001\021\021\001"
b4,g,lsb,xy         .. file: 0420 Alliant virtual executable not stripped
b4,b,lsb,xy         .. file: Targa image data - Map 272 x 17 x 16 +257 +272 - 1-bit alpha "\020\001\021\001\021\020\020\001\020\001\020\001"
b4,bgr,lsb,xy       .. file: Targa image data - Map 273 x 272 x 16 +1 +4113 - 1-bit alpha "\020\001\001\001"
b4,rgba,msb,xy      .. file: Applesoft BASIC program data, first line number 8
```
And it shows the flag hidden in the LSB of the red channel. Breaking the entire thing down:
- `b1`: 1 bit per data, here, the LSB of each color channel (is what was used to hide the data)
- `rgb`: the order of the color channels being analyzed (red -> green -> blue)
- `lsb`: that zsteg is checking the least significant bit of every channel (as opposed to msb)
- `xy`: the direction of extraction (L->R, T->B)

All this basically translates to that zsteg found hidden ASCII text (the flag) in the LSB of the red, green, and blue channels, scanning pixels left-to-right, top-to-bottom.

**Note**: Can also use [aperisolve.fr](https://aperisolve.fr) to use these tools and more simultaneously when performing steganography.