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

make、make modules、make modules_install、make install でインストールする

```bash
$ time(make&& make modules&& make modules_install&& make install)
```

次回起動時に今のカーネルを読まないようにする

```bash
$ vi /boot/grub/grub.conf
default=0
```

```diff
$ cd /boot/grub/
$ diff -wu grub.conf.org grub.conf
--- grub.conf.org       2017-01-31 09:19:12.000000000 +0900
+++ grub.conf   2017-01-31 09:27:28.000000000 +0900
@@ -7,7 +7,7 @@
 #          kernel /vmlinuz-version ro root=/dev/mapper/vg_test2-lv_root
 #          initrd /initrd-[generic-]version.img
 #boot=/dev/sda
-default=1
+default=0
 timeout=5
 splashimage=(hd0,0)/grub/splash.xpm.gz
 hiddenmenu
```

再起動する

```bash
$ reboot
```

再起動後にカーネルのバージョンが上がっていることを確認する

```bash
$ uname -a
Linux test2 4.9.6 #1 SMP Tue Jan 31 09:03:44 JST 2017 x86_64 x86_64 x86_64 GNU/Linux
```