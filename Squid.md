# Squid

## 1.インストールから動作確認まで

最新のSquidをインストールするためにSquidダウンロード用のyumリポジトリを作成

```bash
# cat /etc/yum.repo.d/squid.repo
[squid]
name=Squid repo for CentOS Linux -
#IL mirror
baseurl=http://www1.ngtech.co.il/repo/centos/$releasever/$basearch/
failovermethod=priority
enabled=1
gpgcheck=0
```

squidのインストール

```bash
# yum install squid
```

サービス起動とchkconfigを有効にする

```bash
# service squid start
# chkconfig squid on
```

標準設定で3128/tcpをリッスンしているのでiptablesで開けておく

## 2.設定

### 2-1.多段プロキシ

[cache_peer](http://www.squid-cache.org/Versions/v3/3.5/cfgman/cache_peer.html)を下段プロキシに設定し多段構成を作る

```diff
[root@proxy02 squid]# diff -wu squid.conf.org squid.conf
--- squid.conf.org      2017-04-09 07:49:02.000000000 +0900
+++ squid.conf  2017-06-04 23:07:39.940447290 +0900
@@ -71,3 +71,10 @@
 refresh_pattern ^gopher:       1440    0%      1440
 refresh_pattern -i (/cgi-bin/|\?) 0    0%      0
 refresh_pattern .              0       20%     4320
+
+visible_hostname proxy02
+
+#                                        proxy  icp
+#          hostname             type     port   port  options
+#          -------------------- -------- ----- -----  -----------
+cache_peer 192.168.1.62         parent   3128      0  proxy-only
```

### 2-2.syslog

#### 2-2-1.squid.conf

[access_log](http://www.squid-cache.org/Versions/v3/3.5/cfgman/access_log.html)でsyslog設定

```diff
# diff -wu squid.conf.20170605 squid.conf
--- squid.conf.20170605 2017-06-05 00:41:42.699444354 +0900
+++ squid.conf  2017-06-05 00:41:59.464445767 +0900
@@ -78,3 +78,5 @@
 #          hostname             type     port   port  options
 #          -------------------- -------- ----- -----  -----------
 cache_peer 192.168.1.62         parent   3128      0  proxy-only
+
+access_log syslog:local0.info
```

#### 2-2-2.rsyslog.conf

別のsyslogサーバへログ転送する場合

```diff
# diff -wu /etc/rsyslog.conf.org /etc/rsyslog.conf
--- /etc/rsyslog.conf.org       2014-12-10 19:05:22.000000000 +0900
+++ /etc/rsyslog.conf   2017-06-05 00:46:26.490446191 +0900
@@ -78,3 +78,4 @@
 # remote host is: name/ip:port, e.g. 192.168.0.1:514, port optional
 #*.* @@remote-host:514
 # ### end of the forwarding rule ###
+local0.*        @@192.168.1.28:514
```

ローカルファイルに出力する場合

```diff
# diff -wu /etc/rsyslog.conf.org /etc/rsyslog.conf
--- /etc/rsyslog.conf.org       2014-12-10 19:05:22.000000000 +0900
+++ /etc/rsyslog.conf   2017-06-05 00:44:52.083442691 +0900
@@ -78,3 +78,4 @@
 # remote host is: name/ip:port, e.g. 192.168.0.1:514, port optional
 #*.* @@remote-host:514
 # ### end of the forwarding rule ###
+local0.*       /var/log/squid-access.log
```

設定後はrsyslogサービス再起動

```bash
# service rsyslog restart
```