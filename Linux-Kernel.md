# Linux Kernel

## 諸注意

ディスク容量を食うので増設しておく

## 作業手順

事前に必要なモジュールをインストールしておく

```bash
$ yum groupinstall Development Tools
$ yum install ncurses-devel bc wget openssl-devel
```

以下よりカーネルソースを取得する  
[kernel.org](https://www.kernel.org/)

カーネルソースのアーカイブを解凍する

```bash
$ cd /usr/src/kernels/
$ wget https://cdn.kernel.org/pub/linux/kernel/v4.x/linux-4.9.6.tar.xz
$ tar Jxvf linux-4.9.6.tar.xz
```

カーネルソースのシンボリックリンクを /usr/src/linuxに張る

```bash
$ cd /usr/src/
$ ln -s kernels/linux-4.9.6 linux
```

**現在の設定を引き継ぎ、新機能のみ設定を行う場合**

make oldconfigを行う

```bash
$ cd /usr/src/kernels/linux-4.9.6
$ cp -p /boot/config-2.6.32-642.3.1.el6.x86_64 .config
$ make oldconfig
新しい項目のみ質問を尋ねられるので答える
```

**メニュー画面から設定を行う場合**

make menuconfigを行う

```bash
$ make menuconfig
```

コンパイルを実行する

```bash
$ ls -l .config*
-rw-r--r--. 1 root root 144434  1月 29 23:40 2017 .config
-rw-r--r--. 1 root root 108107  7月 13 03:39 2016 .config.old
$ make
コマンドがない等でmakeが停止した場合は、都度インストールする
```

カーネルモジュール、カーネルをインストール

```bash
$ make modules_install
$ make install
```
