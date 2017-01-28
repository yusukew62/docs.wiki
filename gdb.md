## gdbコマンドメモ

### コアファイル

コアファイルの出力サイズを確認する

```bash
$ ulimit -a
core file size          (blocks, -c) 0
data seg size           (kbytes, -d) unlimited
scheduling priority             (-e) 0
file size               (blocks, -f) unlimited
pending signals                 (-i) 7424
max locked memory       (kbytes, -l) 64
max memory size         (kbytes, -m) unlimited
open files                      (-n) 1024
pipe size            (512 bytes, -p) 8
POSIX message queues     (bytes, -q) 819200
real-time priority              (-r) 0
stack size              (kbytes, -s) 10240
cpu time               (seconds, -t) unlimited
max user processes              (-u) 7424
virtual memory          (kbytes, -v) unlimited
file locks                      (-x) unlimited
```

コアファイルの出力上限サイズを unlimited として上限を無限にする

```bash
$ ulimit -S -c unlimited
$ ulimit -a | grep 'core file size'
core file size          (blocks, -c) unlimited
```

Segmentation Fault を起こすプログラムを作成し、実行する
コアファイルが出力されることを確認する

```bash
$ cat /proc/sys/kernel/core_pattern
core
$ ./a.out
セグメンテーション違反です (コアダンプ)
```

コアファイルのデフォルトの出力先はプログラムのカレントディレクトリ
コアファイルの出力先とファイル名を /tmp/core とする

```bash
$ echo /tmp/core > /proc/sys/kernel/core_pattern
$ cat /proc/sys/kernel/core_pattern 
/tmp/core
$ ./a.out
セグメンテーション違反です (コアダンプ)
$ ls -l /tmp/core.17018
-rw-------. 1 root root 188416  1月 29 02:40 2017 /tmp/core.17018
$ file /tmp/core.17018
/tmp/core.17018: ELF 64-bit LSB core file x86-64, version 1 (SYSV), SVR4-style, from './a.out', real uid: 0, effective uid: 0, real gid: 0, effective gid: 0, execfn: './a.out', platform: 'x86_64'
```
