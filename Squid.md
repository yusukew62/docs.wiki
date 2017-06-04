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
