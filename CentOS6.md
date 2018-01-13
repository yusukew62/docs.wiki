# CentOS6x

## 1.共通設定

### 1-1.ホスト名

ホスト名の設定
```bash
# vi /etc/sysconfig/network
HOSTNAME=<ホスト名を指定>
```

### 1-2.ネットワーク

NICの設定(static)
```bash
# vi /etc/sysconfig/network-scripts/ifcfg-eth0
DEVICE=eth0
TYPE=Ethernet
ONBOOT=yes
IPADDR=<IPアドレスを指定>
GATEWAY=192.168.1.1
DEFROUTE=<優先するNICを"yes"、それ以外は"no">
```

NICの設定(dhcp)
```bash
# vi /etc/sysconfig/network-scripts/ifcfg-eth1
DEVICE=eth1
TYPE=Ethernet
ONBOOT=yes
BOOTPROTO=dhcp
DEFROUTE=<優先するNICを"yes"、それ以外は"no">
```

### 1-3.DNS

DNS設定
```bash
# vi /etc/resolv.conf
nameserver 8.8.8.8
nameserver 8.8.4.4
```

### 1-4.パッケージ更新

パッケージ更新
```bash
# yum update
```

### 1-5.セキュリティ

selinux無効化
```bash
# cp -pi /etc/selinux/config /etc/selinux/config.org
# vi /etc/selinux/config
SELINUX=disabledにする
reboot
```

### 1-6.vmware-tools

perlをインストール
```bash
# yum install perl
```

vmware-tools  
VMwareESXi上のデータストアにvmwaretoolsのISOを保存  
vSphere Client からVMにISOをマウント  
OSからISOをマウント  
```bash
# mount /dev/cdrom /mnt/
```

vmware-toolsのインストール
```bash
# cp -pi /mnt/VMwareTools-10.0.0-3000743.tar.gz /var/tmp/
# cd /var/tmp/
# tar zxvf VMwareTools-10.0.0-3000743.tar.gz 
# cd vmware-tools-distrib/
# ./vmware-install.pl
```

すべてEnterキーを押してよし  
ISOをアンマウント
```bash
# umount /dev/cdrom
```

vSphere Client上でVMからISOをせ切断  
vmtoolsdプロセスの起動を確認  
```bash
# ps -ef| grep -v grep| grep vmtoolsd
root      1272     1  0 01:28 ?        00:00:02 /usr/sbin/vmtoolsd
```

### 1-7.ntp

ntpdインストール
```bash
# yum install ntp
```

時刻を一気に合わせる
```bash
# ntpdate ntp.nict.jp
```

ntpd.confを修正する
```diff
# diff -wu /etc/ntp.conf.org /etc/ntp.conf
--- /etc/ntp.conf.org   2016-05-04 00:09:24.000000000 +0900
+++ /etc/ntp.conf       2016-08-15 21:48:44.561536354 +0900
@@ -19,10 +19,14 @@

 # Use public servers from the pool.ntp.org project.
 # Please consider joining the pool (http://www.pool.ntp.org/join.html).
-server 0.centos.pool.ntp.org iburst
-server 1.centos.pool.ntp.org iburst
-server 2.centos.pool.ntp.org iburst
-server 3.centos.pool.ntp.org iburst
+#server 0.centos.pool.ntp.org iburst
+#server 1.centos.pool.ntp.org iburst
+#server 2.centos.pool.ntp.org iburst
+#server 3.centos.pool.ntp.org iburst
+server -4 ntp.nict.jp
+server -4 ntp1.jst.mfeed.ad.jp
+server -4 ntp2.jst.mfeed.ad.jp
+server -4 ntp3.jst.mfeed.ad.jp

 #broadcast 192.168.1.255 autokey       # broadcast server
 #broadcastclient                       # broadcast client
```

ntpdサービス起動
```bash
# service ntpd start
```

chkconfig登録
```bash
# chkconfig ntpd on
```

## 2.運用系設定

### 2-1.メール配送

smtp relay
postfix, mailコマンド等インストール
```bash
# yum install postfix cyrus-sasl-plain mailx
```

main.cfの設定
```diff
# diff -wu /etc/postfix/main.cf.org /etc/postfix/main.cf
--- /etc/postfix/main.cf.org    2015-11-10 18:59:48.000000000 +0900
+++ /etc/postfix/main.cf        2016-08-15 22:09:18.410172642 +0900
@@ -315,6 +315,9 @@
 #relayhost = [mailserver.isp.tld]
 #relayhost = uucphost
 #relayhost = [an.ip.add.ress]
+#relayhost = [smtp.gmail.com]:587
+relayhost = [smtp.nifty.com]:587
+

 # REJECTING UNKNOWN RELAY USERS
 #
@@ -674,3 +677,11 @@
 # readme_directory: The location of the Postfix README files.
 #
 readme_directory = /usr/share/doc/postfix-2.6.6/README_FILES
+
+smtp_sasl_auth_enable = yes
+smtp_sasl_mechanism_filter = plain
+#smtp_sasl_password_maps = hash:/etc/postfix/google_passwd
+smtp_sasl_password_maps = hash:/etc/postfix/nifty_passwd
+smtp_sasl_security_options = noanonymous
+smtp_sasl_tls_security_options = noanonymous
+smtp_use_tls = yes
```

パスワード設定ファイルを作成
```bash
# cat /etc/postfix/nifty_passwd
[smtp.nifty.com]:587 メールアカウント名@nifty.com:パスワード
```

パスワードファイルをBerkeley DB化
```bash
# postmap /etc/postfix/nifty_passwd
```

DBファイル確認
```bash
# file /etc/postfix/nifty_passwd.db 
/etc/postfix/nifty_passwd.db: Berkeley DB (Hash, version 9, native byte-order)
```

DBファイル内確認
```bash
# db_dump -p /etc/postfix/nifty_passwd.db 
VERSION=3
format=print
type=hash
h_nelem=4097
db_pagesize=4096
HEADER=END
 [smtp.nifty.com]:587\00
 メールアカウント名@nifty.com:パスワード\00
DATA=END
```

postfixを再起動
```bash
# service postfix restart
```

テストメールを送信
```bash
# echo "This mail is test" | mail -s "test mail" -r メールアカウント名@nifty.com メールアカウント名@nifty.com
```
## 2-2.ログ集約

rsyslogでログ集約  
ここでは192.168.1.28からのsquid access.logのsyslog転送を、ローカルの/var/log/squid/access.logに保存している

```diff
# diff -wu  /etc/rsyslog.conf.org /etc/rsyslog.conf
--- /etc/rsyslog.conf.org       2014-12-10 19:05:22.000000000 +0900
+++ /etc/rsyslog.conf   2017-06-05 00:37:56.609461688 +0900
@@ -14,8 +14,11 @@
 #$UDPServerRun 514

 # Provides TCP syslog reception
-#$ModLoad imtcp
-#$InputTCPServerRun 514
+$ModLoad imtcp
+$InputTCPServerRun 514
+$AllowedSender TCP, 127.0.0.1, 192.168.1.0/24
+$template      DynamicFile, "/var/log/squid/access.log"
+*.*    -?DynamicFile


 #### GLOBAL DIRECTIVES ####
```

## 3.監視

### 3-1.zabbix-agent

リポジトリ登録
```bash
# rpm -ivh http://repo.zabbix.com/zabbix/3.0/rhel/6/x86_64/zabbix-release-3.0-1.el6.noarch.rpm
```

zabbix agentインストール
```bash
# yum install zabbix-agent
```

※ 2.0リポジトリでzabbix-agentをインストール後、3.0リポジトリに入れ替えたが2.0を引きに行っていた  
※ 一度 vi /etc/yum.repo/zabbix の gpgを0で無効化した後、引きにいったら3.0が引けた、その後 gpgを1に戻しても問題なかった

```bash
# cp -pi /etc/zabbix/zabbix_agent.conf /etc/zabbix/zabbix_agent.conf.org
```

zabbix_agent.confの設定
```bash
# vi /etc/zabbix/zabbix_agent.conf
Server=<ZabbixサーバのIPアドレス>
ServerActive=<ZabbixサーバのIPアドレス>
# Hostname=Zabbix server Hostnameパラメータをコメントアウト
HostnameItem=system.hostname
HostMetadataItem=system.uname
```

サービス設定
```bash
# chkconfig zabbix-agent on
# service zabbix-agent start
```

zabbix-agentのポート開放
```bash
# vi /etc/sysconfig/iptables
```

iptablesで1500の開放
```bash
# vi /etc/sysconfig/iptables
1500開放
```

iptables再起動
```bash
# service iptables restart
```

## 4.開発系設定

### 4-1.環境ツール

開発ツールのインストール
```bash
# yum groupinstall "Development tools"
```

### 4-2.rpmbuild

rpmbuildのインストール
```bash
# yum install rpmdevtools yum-utils
```

rpmbuild用ディレクトリの作成(BUILD,RPMS,SOURCES,SPECS,SRPMS)
```bash
# rpmdev-setuptree
# tree
.
└── rpmbuild
    ├── BUILD
    ├── RPMS
    ├── SOURCES
    ├── SPECS
    └── SRPMS
```

### 4-3.yumリポジトリ

yumリポジトリ用httpdサーバ、リポジトリ作成ツールのインストール
```bash
# yum install createrepo
# yum install httpd
```

yumリポジトリ作成
```bash
# cd /var/www/html
# createrepo .

Saving Primary metadata
Saving file lists metadata
Saving other metadata
Generating sqlite DBs
Sqlite DBs complete
# tree
.
└── repodata
    ├── 401dc19bda88c82c403423fb835844d64345f7e95f5b9835888189c03834cc93-filelists.xml.gz
    ├── 6bf9672d0862e8ef8b8ff05a2fd0208a922b1f5978e6589d87944c88259cb670-other.xml.gz
    ├── 77a287c136f4ff47df506229b9ba67d57273aa525f06ddf41a3fef39908d61a7-other.sqlite.bz2
    ├── 8596812757300b1d87f2682aff7d323fdeb5dd8ee28c11009e5980cb5cd4be14-primary.sqlite.bz2
    ├── dabe2ce5481d23de1f4f52bdcfee0f9af98316c9e0de2ce8123adeefa0dd08b9-primary.xml.gz
    ├── f8606d9f21d61a8bf405af7144e16f6d7cb1202becb78ba5fea7d0f1cd06a0b2-filelists.sqlite.bz2
    └── repomd.xml
```

iptablesとhttpdの設定を行い、反映させる（ここでは述べない）
```bash
# service iptables reload
# service httpd reload
```

以下のURLへアクセス確認
```bash
http://<IPアドレス>/repodata/
```

ソースRPM用リポジトリの追加
```bash
# vi /etc/yum.repos.d/CentOS-Base-Src-6.8.repo
```
以下を記載
```text
[base-src]
name=CentOS-6.8 - Base - Source
baseurl=http://vault.centos.org/6.8/os/Source/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-6

#released updates
[updates-src]
name=CentOS-6.8 - Updates - Source
baseurl=http://vault.centos.org/6.8/updates/Source/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-6

#additional packages that may be useful
[extras-src]
name=CentOS-6.8 - Extras - Source
baseurl=http://vault.centos.org/6.8/extras/Source/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-6
```

リポジトリが追加されたことを確認
```bash
# yum repolist
読み込んだプラグイン:fastestmirror
Loading mirror speeds from cached hostfile
 * base: ftp.tsukuba.wide.ad.jp
 * extras: ftp.tsukuba.wide.ad.jp
 * updates: ftp.tsukuba.wide.ad.jp
リポジトリー ID                               リポジトリー名                                              状態
base                                          CentOS-6 - Base                                             6,696
base-src                                      CentOS-6.8 - Base - Source                                  2,171
extras                                        CentOS-6 - Extras                                              63
extras-src                                    CentOS-6.8 - Extras - Source                                   38
updates                                       CentOS-6 - Updates                                            814
updates-src                                   CentOS-6.8 - Updates - Source                                 143
```

ソースRPMがダウンロードできることを確認
```bash
# yumdownloader --source bind
# ls -l bind-*src*
-rw-r--r--. 1 root root 8849624  1月 17 22:13 2017 bind-9.8.2-0.47.rc1.el6_8.4.src.rpm
```

## 5.カーネル再構築

### 5-1.諸注意

ディスク容量を食うので増設しておく

### 5-2.作業手順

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