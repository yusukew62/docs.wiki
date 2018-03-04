# Linux Network

## Socket

```
# aout=$(ps -ef| grep -v grep | grep a.out| awk '{print $2}'); cd /proc/${aout}
```

```
# ps -ef| grep -v grep | grep a.out
root      21364   1428  0 09:47 pts/0    00:00:00 ./a.out
# cd /proc/21364/fd
# ll
合計 0
lrwx------. 1 root root 64  3月  4 09:49 2018 0 -> /dev/pts/0
lrwx------. 1 root root 64  3月  4 09:49 2018 1 -> /dev/pts/0
lrwx------. 1 root root 64  3月  4 09:47 2018 2 -> /dev/pts/0
```

```
# ./a.out
1: 3
2: 4
3: 5
（省略）
1020: 1022
1021: 1023
1022: -1
24:Too many open files
1023: -1
24:Too many open files
```

```
# ll | grep 1023
lrwx------. 1 root root 64  3月  4 09:49 2018 1023 -> socket:[64416]
# stat 1023
  File: `1023' -> `socket:[64416]'
  Size: 64              Blocks: 0          IO Block: 1024   シンボリックリンク
Device: 3h/3d   Inode: 65446       Links: 1
Access: (0700/lrwx------)  Uid: (    0/    root)   Gid: (    0/    root)
Access: 2018-03-04 09:49:28.151503039 +0900
Modify: 2018-03-04 09:49:28.134503015 +0900
Change: 2018-03-04 09:49:28.134503015 +0900
# stat -L 1023
  File: `1023'
  Size: 0               Blocks: 0          IO Block: 4096   ソケット
Device: 6h/6d   Inode: 64416       Links: 1
Access: (0777/srwxrwxrwx)  Uid: (    0/    root)   Gid: (    0/    root)
Access: 1970-01-01 09:00:00.000000000 +0900
Modify: 1970-01-01 09:00:00.000000000 +0900
Change: 1970-01-01 09:00:00.000000000 +0900
```