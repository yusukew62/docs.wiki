# gdbコマンドメモ

## コアファイルについて

### コアファイルの出力サイズを確認する

短縮オプションで指定（-S:ソフトリミット、-H:ハードリミット）

```bash
$ ulimit -Sc
0
$ ulimit -Hc
unlimited
```

詳細表示で指定（-a:一覧）

```bash
$ ulimit -Sa | grep 'core file size'
core file size          (blocks, -c) 0
$ ulimit -Ha | grep 'core file size'
core file size          (blocks, -c) unlimited
```

### コアファイルの出力設定

コアファイルの出力上限サイズを unlimited として上限を無限にする  
ソフトリミットへ指定する

```bash
$ ulimit -S -c unlimited
$ ulimit -a | grep 'core file size'
core file size          (blocks, -c) unlimited
```

### コアファイルの生成

**Segmentation Fault を起こすプログラムを作成し、実行する場合**  
以下 プログラム例  

```c
#include <stdio.h>

int main()
{
  char *p;
  printf("%s\n", p);

  return 0;
}
```

```bash
$ gcc -g test.c
```

コアファイルが出力されることを確認する

```bash
$ cat /proc/sys/kernel/core_pattern
core
$ ./a.out
セグメンテーション違反です (コアダンプ)
```

**デーモンプロセスにコアファイルを吐かせる場合**  
シグナル6： SIGABRT abort関数によるプロセスの中断（Aborted） でプロセスを終了させる  
具体的には、 kill -6 or kill -ABRT でプロセスを終了させる  
以下 Squidプロセスの例

```bash
$ ps -ef| grep -v grep | grep squid
root     17419     1  0 10:57 ?        00:00:00 squid -f /etc/squid/squid.conf
squid    17422 17419  0 10:57 ?        00:00:00 (squid-1) -f /etc/squid/squid.conf
squid    17423 17422  0 10:57 ?        00:00:00 (logfile-daemon) /var/log/squid/access.log

$ kill -6 17419
$ kill -6 17422

$ ll /tmp/core.174*
-rw-------. 1 root  squid  5341184  1月 29 10:59 2017 /tmp/core.17419
-rw-------. 1 squid squid 10534912  1月 29 10:58 2017 /tmp/core.17422
```

### コアファイルの出力先変更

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

## gdbコマンドについて

### コアファイルからのバックトレース取得

gdb <プログラムパス> <コアファイル> で実行する  

**作成したプログラムでの場合**

```bash
$ gdb a.out core.17018
(gdb) thread apply all bt

Thread 1 (Thread 17018):
#0  0x00007f3af7099301 in __strlen_sse2 () from /lib64/libc.so.6
#1  0x00007f3af708099b in puts () from /lib64/libc.so.6
#2  0x00000000004004d8 in main () at test.c:6
(gdb) set logging off
Done logging to out_17018.
(gdb) quit
```

```bash
$ cat out_17018

Thread 1 (Thread 17018):
#0  0x00007f3af7099301 in __strlen_sse2 () from /lib64/libc.so.6
#1  0x00007f3af708099b in puts () from /lib64/libc.so.6
#2  0x00000000004004d8 in main () at test.c:6
```

**Squid親プロセス(pif:17419)の場合**

```bash
$ gdb /usr/sbin/squid core.17419
(gdb) set logging file squid_log
(gdb) set logging on
Copying output to squid_log.
(gdb) thread apply all bt

Thread 1 (Thread 0x7fca656787e0 (LWP 17419)):
#0  0x00007fca6526033e in waitpid () from /lib64/libpthread.so.0
#1  0x00000000006227e5 in ?? ()
#2  0x0000000000623c34 in SquidMain(int, char**) ()
#3  0x0000000000624203 in main ()
(gdb) set logging off
Done logging to squid_log.
(gdb) quit
```

```bash
$ cat squid_log

Thread 1 (Thread 0x7fca656787e0 (LWP 17419)):
#0  0x00007fca6526033e in waitpid () from /lib64/libpthread.so.0
#1  0x00000000006227e5 in ?? ()
#2  0x0000000000623c34 in SquidMain(int, char**) ()
#3  0x0000000000624203 in main ()
```

**Squid子プロセス(pif:17419)の場合**

```bash
$ gdb /usr/sbin/squid core.17422
(gdb) set logging file squidf_log
(gdb) set logging on
Copying output to squidf_log.
(gdb) thread apply all bt

Thread 1 (Thread 0x7f2a47b6f7e0 (LWP 17422)):
#0  0x00007f2a44b5c083 in __epoll_wait_nocancel () from /lib64/libc.so.6
#1  0x00000000007d3302 in Comm::DoSelect(int) ()
#2  0x000000000073b91e in CommSelectEngine::checkEvents(int) ()
#3  0x00000000005b909c in EventLoop::checkEngine(AsyncEngine*, bool) ()
#4  0x00000000005b92a5 in EventLoop::runOnce() ()
#5  0x00000000005b93b8 in EventLoop::run() ()
#6  0x0000000000623ddc in SquidMain(int, char**) ()
#7  0x0000000000624203 in main ()
(gdb) set logging off
Done logging to squidf_log.
(gdb) quit
```

```bash
$ cat squidf_log

Thread 1 (Thread 0x7f2a47b6f7e0 (LWP 17422)):
#0  0x00007f2a44b5c083 in __epoll_wait_nocancel () from /lib64/libc.so.6
#1  0x00000000007d3302 in Comm::DoSelect(int) ()
#2  0x000000000073b91e in CommSelectEngine::checkEvents(int) ()
#3  0x00000000005b909c in EventLoop::checkEngine(AsyncEngine*, bool) ()
#4  0x00000000005b92a5 in EventLoop::runOnce() ()
#5  0x00000000005b93b8 in EventLoop::run() ()
#6  0x0000000000623ddc in SquidMain(int, char**) ()
#7  0x0000000000624203 in main ()
```

### layout画面の表示

layoutコマンドでソースコードやアセンブリコードを表示できる

```bash
(gdb) layout src
(gdb) layout asm
```

## gdbserverについて

gdbserverのインストール

```bash
# yum install gdb-gdbserver
```

**サーバ側操作**

gdbserverの起動

```bash
# gdbserver localhost:12345 ./hello
```

**クライアント側操作**

gdbコマンドを起動し、gdbserverへ接続

```bash
# gdb -q hello
(gdb) target extended-remote localhost:12345
```

終了は以下のコマンド

```bash
(gdb) monitor exit
```

## 参考

[gdb](http://linuxjm.osdn.jp/html/GNU_gdb/man1/gdb.1.html)  
[CORE](http://linuxjm.osdn.jp/html/LDP_man-pages/man5/core.5.html)  
[SIGNAL](http://linuxjm.osdn.jp/html/LDP_man-pages/man7/signal.7.html)  