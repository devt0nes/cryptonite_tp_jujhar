# Disk, disk, sleuth! II

## Challenge
All we know is the file with the flag is named `down-at-the-bottom.txt`... Disk image: [dds2-alpine.flag.img.gz](https://mercury.picoctf.net/static/544be9762e9f9c0adcbeb7bcf27f49a2/dds2-alpine.flag.img.gz)

## Solve
**Flag**: `picoCTF{f0r3ns1c4t0r_n0v1c3_69ab1dc8}`

The disk image we've been given has been compressed using gzip, and to undo that I used the `gunzip` command first.  
(FYI - a raw disk image is a byte-for-byte copy of a storage device)  
Now with the image extracted, I used `fdisk -l` to list the partition table of the image, which gave:
```
Disk dds2-alpine.flag.img: 128 MiB, 134217728 bytes, 262144 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x5d8b75fc

Device                Boot Start    End Sectors  Size Id Type
dds2-alpine.flag.img1 *     2048 262143  260096  127M 83 Linux
```
This tells us that the disk image has one Linux partition, starting 1 MiB in (sector 2048), and marked as bootable.  

Now to mount the partition on Linux (to a folder, not a drive), I first created a mount point.
```bash
mkdir ./alpine
```
And then mounted it using the loop device with an offset of 1048576 bytes (= 2048 * 512, something we learnt from `fdisk -l`).
```bash
sudo mount -o loop,offset=1048576 dds2-alpine.flag.img ./alpine
```
Then, I navigated to the mounted filesystem and listed the contents of the Linux partition.
```bash
$ cd ./alpine
/alpine$ ls
bin  boot  dev  etc  home  lib  lost+found  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
```
Now as we know that the file with the flag is named "down-at-the-bottom.txt", I searched for it in the filesystem. And on finding it, read its contents and got the flag.
```bash
/alpine$ sudo find . -type f -name "down-at-the-bottom.txt"
./root/down-at-the-bottom.txt
/alpine$ sudo cat ./root/down-at-the-bottom.txt
   _     _     _     _     _     _     _     _     _     _     _     _     _
  / \   / \   / \   / \   / \   / \   / \   / \   / \   / \   / \   / \   / \
 ( p ) ( i ) ( c ) ( o ) ( C ) ( T ) ( F ) ( { ) ( f ) ( 0 ) ( r ) ( 3 ) ( n )
  \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/
   _     _     _     _     _     _     _     _     _     _     _     _     _
  / \   / \   / \   / \   / \   / \   / \   / \   / \   / \   / \   / \   / \
 ( s ) ( 1 ) ( c ) ( 4 ) ( t ) ( 0 ) ( r ) ( _ ) ( n ) ( 0 ) ( v ) ( 1 ) ( c )
  \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/
   _     _     _     _     _     _     _     _     _     _     _
  / \   / \   / \   / \   / \   / \   / \   / \   / \   / \   / \
 ( 3 ) ( _ ) ( 6 ) ( 9 ) ( a ) ( b ) ( 1 ) ( d ) ( c ) ( 8 ) ( } )
  \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/   \_/
```

**Note**: Always unmount an image before detaching it, for which here the command was:
```bash
sudo umount ./alpine
```

Also, later found out that [The Sleuth Kit](https://www.sleuthkit.org/sleuthkit/) could've also been used to solve this chall :P ([docs](https://wiki.sleuthkit.org/index.php?title=TSK_Tool_Overview)).