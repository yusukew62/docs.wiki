# BIND

## 1.インストール
```
# yum install bind bind-utils
```

## 2.named.confの設定

```diff
# diff -wu /etc/named.conf.org /etc/named.conf
--- /etc/named.conf.org 2016-03-22 23:15:45.000000000 +0900
+++ /etc/named.conf     2018-09-16 07:48:19.772456608 +0900
@@ -10,13 +10,14 @@
 // configuration located in /usr/share/doc/bind-{version}/Bv9ARM.html

 options {
-       listen-on port 53 { 127.0.0.1; };
-       listen-on-v6 port 53 { ::1; };
+#      listen-on port 53 { 127.0.0.1; };
+#      listen-on-v6 port 53 { ::1; };
        directory       "/var/named";
        dump-file       "/var/named/data/cache_dump.db";
        statistics-file "/var/named/data/named_stats.txt";
        memstatistics-file "/var/named/data/named_mem_stats.txt";
-       allow-query     { localhost; };
+       allow-query     { localhost; 192.168.1.0/24;};
+       allow-query-cache     { localhost; 192.168.1.0/24; };

        /*
         - If you are building an AUTHORITATIVE DNS server, do NOT enable recursion.
@@ -29,6 +30,7 @@
           reduce such attack surface
        */
        recursion yes;
+       allow-recursion { localhost; 192.168.1.0/24; };

        dnssec-enable yes;
        dnssec-validation yes;
```

### 3.named.confの構文チェック

```
# named-checkconf -z
zone localhost.localdomain/IN: loaded serial 0
zone localhost/IN: loaded serial 0
zone 1.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.ip6.arpa/IN: loaded serial 0
zone 1.0.0.127.in-addr.arpa/IN: loaded serial 0
zone 0.in-addr.arpa/IN: loaded serial 0
```

### 4.BINDの起動

BINDのステータス確認
```
# systemctl status named.service
● named.service - Berkeley Internet Name Domain (DNS)
   Loaded: loaded (/usr/lib/systemd/system/named.service; disabled; vendor preset: disabled)
   Active: inactive (dead)
```

BINDの起動
```
# systemctl start named.service
```

BINDのステータス確認
```
# systemctl status named.service
● named.service - Berkeley Internet Name Domain (DNS)
   Loaded: loaded (/usr/lib/systemd/system/named.service; disabled; vendor preset: disabled)
   Active: active (running) since 日 2018-09-16 07:48:22 JST; 6min ago
  Process: 1827 ExecStop=/bin/sh -c /usr/sbin/rndc stop > /dev/null 2>&1 || /bin/kill -TERM $MAINPID (code=exited, status=0/SUCCESS)
  Process: 1839 ExecStart=/usr/sbin/named -u named -c ${NAMEDCONF} $OPTIONS (code=exited, status=0/SUCCESS)
  Process: 1837 ExecStartPre=/bin/bash -c if [ ! "$DISABLE_ZONE_CHECKING" == "yes" ]; then /usr/sbin/named-checkconf -z "$NAMEDCONF"; else echo "Checking of zone files is disabled"; fi (code=exited, status=0/SUCCESS)
 Main PID: 1841 (named)
   CGroup: /system.slice/named.service
           └─1841 /usr/sbin/named -u named -c /etc/named.conf

 9月 16 07:48:22 ns-ix01.yusukew62.net named[1841]: command channel listening on ::1#953
 9月 16 07:48:22 ns-ix01.yusukew62.net named[1841]: managed-keys-zone: loaded serial 2
 9月 16 07:48:22 ns-ix01.yusukew62.net named[1841]: zone 0.in-addr.arpa/IN: loaded serial 0
 9月 16 07:48:22 ns-ix01.yusukew62.net named[1841]: zone localhost.localdomain/IN: loaded serial 0
 9月 16 07:48:22 ns-ix01.yusukew62.net named[1841]: zone localhost/IN: loaded serial 0
 9月 16 07:48:22 ns-ix01.yusukew62.net named[1841]: zone 1.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.ip6.arpa/IN: loaded serial 0
 9月 16 07:48:22 ns-ix01.yusukew62.net named[1841]: zone 1.0.0.127.in-addr.arpa/IN: loaded serial 0
 9月 16 07:48:22 ns-ix01.yusukew62.net named[1841]: all zones loaded
 9月 16 07:48:22 ns-ix01.yusukew62.net named[1841]: running
 9月 16 07:48:22 ns-ix01.yusukew62.net systemd[1]: Started Berkeley Internet Name Domain (DNS).
```

### 5.動作確認

他ホストからフルリゾルバを指定して名前解決の動作確認
```
# dig @192.168.1.101 www.nifty.co.jp

; <<>> DiG 9.9.4-RedHat-9.9.4-61.el7_5.1 <<>> @192.168.1.101 www.nifty.co.jp
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 46106
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 2, ADDITIONAL: 3

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
;; QUESTION SECTION:
;www.nifty.co.jp.               IN      A

;; ANSWER SECTION:
www.nifty.co.jp.        3054    IN      A       175.184.40.153

;; AUTHORITY SECTION:
nifty.co.jp.            85854   IN      NS      ons1.nifty.ad.jp.
nifty.co.jp.            85854   IN      NS      ons0.nifty.ad.jp.

;; ADDITIONAL SECTION:
ons1.nifty.ad.jp.       85854   IN      A       202.248.20.156
ons0.nifty.ad.jp.       85854   IN      A       202.248.37.77

;; Query time: 1 msec
;; SERVER: 192.168.1.101#53(192.168.1.101)
;; WHEN: 日  9月 16 07:50:31 JST 2018
;; MSG SIZE  rcvd: 139
```