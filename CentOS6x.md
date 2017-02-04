# CentOS6x

## 共通設定

hostnameの設定
```bash
# vi /etc/sysconfig/network
HOSTNAME=<ホスト名を指定>
```

NICの設定
```bash
# vi /etc/sysconfig/network-scripts/ifcfg-eth0
DEVICE=eth0
TYPE=Ethernet
ONBOOT=yes
IPADDR=<IPアドレスを指定>
GATEWAY=192.168.1.1
```

DNS設定
```bash
# vi /etc/resolv.conf
nameserver 8.8.8.8
nameserver 8.8.4.4
```

パッケージ更新
```bash
# yum update
```

selinux無効化
```bash
# cp -pi /etc/selinux/config /etc/selinux/config.org
# vi /etc/selinux/config
SELINUX=disabledにする
reboot
```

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

ntp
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

## 運用系設定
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

zabbix-agent  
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

## 開発系設定

環境ツールのインストール
```bash
# yum groupinstall "Development tools"
```

rpmbuild環境の構築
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