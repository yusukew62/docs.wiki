# dhcpd

## dhcpサーバ設定

dhcpサーバのインストール

```bash
# yum install dhcp
```

dhcpd.confのサンプルコンフィグファイルをコピー

```bash
# cp -p /usr/share/doc/dhcp-4.1.1/dhcpd.conf.sample /etc/dhcp/
```

172.16.1.x/24のネットワーク帯をDHCPで払い出すようにする

```diff
# diff -wu dhcpd.conf.org dhcpd.conf
--- dhcpd.conf.org      2016-05-12 04:22:47.000000000 +0900
+++ dhcpd.conf  2017-02-24 01:20:26.267807360 +0900
@@ -3,3 +3,8 @@
 #   see /usr/share/doc/dhcp*/dhcpd.conf.sample
 #   see 'man 5 dhcpd.conf'
 #
+subnet 172.16.1.0 netmask 255.255.255.0 {
+    range 172.16.1.4 172.16.1.254;
+    option routers 172.16.1.1;
+    option domain-name-servers 172.16.1.1;
+}
```

サービス起動、chkconfig設定

```bash
# service dhcpd start
# chkconfig dhcp on
```

## dhcpクライアント設定

インタフェース設定ファイルの記述  
eth1のインタフェースにDHCPでアドレスを割り当てる

```bash
# cat /etc/sysconfig/network-scripts/ifcfg-eth1
DEVICE=eth1
TYPE=Ethernet
ONBOOT=yes
BOOTPROTO=dhcp
```

eth1のインタフェースを立ち上げる

```bash
# ifup eth1

eth1 のIP情報を検出中... 完了。
```

eth1の情報を確認

```bash
# ifconfig eth1
eth1      Link encap:Ethernet  HWaddr 00:0C:29:79:90:9F
          inet addr:172.16.1.4  Bcast:172.16.1.255  Mask:255.255.255.0
          inet6 addr: fe80::20c:29ff:fe79:909f/64 Scope:Link
          inet6 addr: 240b:12:2000:6300:20c:29ff:fe79:909f/64 Scope:Global
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:11 errors:0 dropped:0 overruns:0 frame:0
          TX packets:11 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:1838 (1.7 KiB)  TX bytes:1354 (1.3 KiB)

# ethtool eth1
Settings for eth1:
        Supported ports: [ TP ]
        Supported link modes:   1000baseT/Full
                                10000baseT/Full
        Supported pause frame use: No
        Supports auto-negotiation: No
        Advertised link modes:  Not reported
        Advertised pause frame use: No
        Advertised auto-negotiation: No
        Speed: 10000Mb/s
        Duplex: Full
        Port: Twisted Pair
        PHYAD: 0
        Transceiver: internal
        Auto-negotiation: off
        MDI-X: Unknown
        Supports Wake-on: uag
        Wake-on: d
        Link detected: yes
```

## ログ

サーバログ

クライアントログ