# Unbound

## インストールから動作確認まで

```bash
# yum install unbound
```

unbound.confの設定

```bash
# cd /etc/unbound/
# cp -p unbound.conf unbound.conf.org
# vi unbound.conf
```

以下のとおり変更した

```diff



[root@ns4 ~]# diff -wu /etc/unbound/unbound.conf.org /etc/unbound/unbound.conf| head -n20
--- /etc/unbound/unbound.conf.org       2016-01-08 00:42:14.000000000 +0900
+++ /etc/unbound/unbound.conf   2017-02-21 01:09:23.620216778 +0900
@@ -46,6 +46,7 @@
        # interface: ::0@443
        # interface: 0.0.0.0@80
        # interface: ::0@80
+       interface: 0.0.0.0

        # enable this feature to copy the source address of queries to reply.
        # Socket options are not supported on all platforms. experimental.
@@ -152,6 +153,7 @@

        # Enable IPv6, "yes" or "no".
        # do-ip6: yes
+       do-ip6: no

        # Enable UDP, "yes" or "no".
        # NOTE: if setting up an unbound on tls443 for public use, you might want to
@@ -178,6 +180,7 @@
        # access-control: ::0/0 refuse
        # access-control: ::1 allow
        # access-control: ::ffff:127.0.0.1 allow
+       access-control: 192.168.1.0/24 allow

        # if given, a chroot(2) is done to the given directory.
        # i.e. you can chroot to the working directory, for example,
@@ -468,6 +471,50 @@
        # You can also add PTR records using local-data directly, but then
        # you need to do the reverse notation yourself.
        # local-data-ptr: "192.0.2.3 www.example.com"
+       local-zone: "yusukew62.net" static
+
+        local-data: "openstack.yusukew62.net. IN A 192.168.1.16"
+        local-data: "ns-in.yusukew62.net.     IN A 192.168.1.17"
+        local-data: "ns-out.yusukew62.net.    IN A 192.168.1.18"
+        local-data: "ns-cache.yusukew62.net.  IN A 192.168.1.19"
+        local-data: "ns-cache2.yusukew62.net. IN A 192.168.1.20"
+        local-data: "ldap.yusukew62.net.      IN A 192.168.1.21"
+        local-data: "ldap2.yusukew62.net.     IN A 192.168.1.22"
+        local-data: "docker2.yusukew62.net.   IN A 192.168.1.23"
+        local-data: "zabbix.yusukew62.net.    IN A 192.168.1.29"
+        local-data: "redmine.yusukew62.net.   IN A 192.168.1.31"
+        local-data: "docker.yusukew62.net.    IN A 192.168.1.34"
+        local-data: "jenkins.yusukew62.net.   IN A 192.168.1.48"
+        local-data: "zabbix3.yusukew62.net.   IN A 192.168.1.51"
+        local-data: "postfix.yusukew62.net.   IN A 192.168.1.52"
+        local-data: "build.yusukew62.net.     IN A 192.168.1.61"
+        local-data: "proxy.yusukew62.net.     IN A 192.168.1.62"
+        local-data: "kibana.yusukew62.net.    IN A 192.168.1.63"
+        local-data: "test2.yusukew62.net.     IN A 192.168.1.64"
+        local-data: "phpipam.yusukew62.net.   IN A 192.168.1.65"
+        local-data: "zabbix2.yusukew62.net.   IN A 192.168.1.66"
+
+        local-data-ptr: "192.168.1.16 openstack.yusukew62.net."
+        local-data-ptr: "192.168.1.17 ns-in.yusukew62.net."
+        local-data-ptr: "192.168.1.18 ns-out.yusukew62.net."
+        local-data-ptr: "192.168.1.19 ns-cache.yusukew62.net."
+        local-data-ptr: "192.168.1.20 ns-cache2.yusukew62.net."
+        local-data-ptr: "192.168.1.21 ldap.yusukew62.net."
+        local-data-ptr: "192.168.1.22 ldap2.yusukew62.net."
+        local-data-ptr: "192.168.1.23 docker2.yusukew62.net."
+        local-data-ptr: "192.168.1.29 zabbix.yusukew62.net."
+        local-data-ptr: "192.168.1.31 redmine.yusukew62.net."
+        local-data-ptr: "192.168.1.34 docker.yusukew62.net."
+        local-data-ptr: "192.168.1.48 jenkins.yusukew62.net."
+        local-data-ptr: "192.168.1.51 zabbix3.yusukew62.net."
+        local-data-ptr: "192.168.1.52 postfix.yusukew62.net."
+        local-data-ptr: "192.168.1.61 build.yusukew62.net."
+        local-data-ptr: "192.168.1.62 proxy.yusukew62.net."
+        local-data-ptr: "192.168.1.63 kibana.yusukew62.net."
+        local-data-ptr: "192.168.1.64 test2.yusukew62.net."
+        local-data-ptr: "192.168.1.65 phpipam.yusukew62.net."
+        local-data-ptr: "192.168.1.66 zabbix2.yusukew62.net."
+

        include: /etc/unbound/local.d/*.conf

@@ -556,3 +603,6 @@
 # You can now also dynamically create and delete forward-zone's using
 # unbound-control forward_add domain.com 1.2.3.4 5.6.7.8
 # unbound-control forward_remove domain.com 1.2.3.4 5.6.7.8
+forward-zone:
+       name: "."
+       forward-addr: 8.8.8.8
```

特定ドメインをフォワードする場合は forward-zoneに設定を記載する  
例） yusukew62.netドメインは 192.168.1.17のDNSサーバで訊く  
この場合、正引き・逆引きともに "yusukew62.net" の設定はコメントアウトしておくこと  

```bash
forward-zone:
       name: "yusukew62.net"
       forward-addr: 192.168.1.17
```


iptablesの設定
```bash
# cp -p /etc/sysconfig/iptables /etc/sysconfig/iptables.org
# vi /etc/sysconfig/iptables
```

iptablesの設定確認

```diff
# diff -wu /etc/sysconfig/iptables.org /etc/sysconfig/iptables
--- /etc/sysconfig/iptables.org 2017-02-19 02:19:06.878999825 +0900
+++ /etc/sysconfig/iptables     2017-02-19 05:07:34.867586069 +0900
@@ -8,6 +8,8 @@
 -A INPUT -p icmp -j ACCEPT
 -A INPUT -i lo -j ACCEPT
 -A INPUT -m state --state NEW -m tcp -p tcp --dport 22 -j ACCEPT
+-A INPUT -m state --state NEW -m tcp -p tcp --dport 53 -j ACCEPT
+-A INPUT -m state --state NEW -m udp -p udp --dport 53 -j ACCEPT
 -A INPUT -j REJECT --reject-with icmp-host-prohibited
 -A FORWARD -j REJECT --reject-with icmp-host-prohibited
 COMMIT
```

```
# service unbound start
```


## ldns rpmパッケージ作成

まずは ldnsのtarボールからrpmパッケージが作れるか試す

```bash
# curl -sO https://www.nlnetlabs.nl/downloads/ldns/ldns-1.6.17.tar.gz
# ls
# rpmbuild -ta ldns-1.6.17.tar.gz
```

エラーが出たのでspecファイルを修正して試す

```bash
# tar zxvf ldns-1.6.17.tar.gz
# ls
# find ./ldns-1.6.17 -name "*spec"
# cp ldns-1.6.17/packaging/fedora/ldns.spec ldns-1.6.17/packaging/fedora/ldns.spec.org
# vim ldns-1.6.17/packaging/fedora/ldns.spec
```

以下の通り変更した

```diff
# diff -wu ldns.spec.org ldns.spec
--- ldns.spec.org       2017-02-14 10:02:41.661665091 +0900
+++ ldns.spec   2017-02-14 10:06:16.073666542 +0900
@@ -7,11 +7,11 @@

 Summary: Lowlevel DNS(SEC) library with API
 Name: ldns
-Version: 1.6.13
+Version: 1.6.17
 Release: 1%{?dist}
 License: BSD
 Url: http://www.nlnetlabs.nl/%{name}/
-Source: http://www.nlnetlabs.nl/downloads/%{%name}/%{name}-%{version}.tar.gz
+Source: http://www.nlnetlabs.nl/downloads/%{name}/%{name}-%{version}.tar.gz
 Group: System Environment/Libraries
 BuildRoot: %{_tmppath}/%{name}-%{version}-%{release}-root-%(%{__id_u} -n)
 BuildRequires: perl, libpcap-devel, openssl-devel , gcc-c++, doxygen,
```

'\r'があるためでエラーがでていたので、削除して作成を完了とする
```
cat ~/rpmbuild/SPECS/ldns.spec | tr -d \\r > ldns-1.6.17/packaging/fedora/ldns.spec
```

tarボールを再作成

```bash
# tar zcvf ldns-1.6.17.tar.gz ldns-1.6.17/
```

tarボールをもとにrpmパッケージを作成

```bash
# rpmbuild -ta ldns-1.6.17.tar.gz
```

作成されたことを確認

```bash
# tree /root/rpmbuild/RPMS/x86_64/
/root/rpmbuild/RPMS/x86_64/
├── ldns-1.6.17-1.el6.x86_64.rpm
├── ldns-debuginfo-1.6.17-1.el6.x86_64.rpm
├── ldns-devel-1.6.17-1.el6.x86_64.rpm
└── ldns-python-1.6.17-1.el6.x86_64.rpm

0 directories, 4 files
```

## unbound rpmパッケージ作成

まずは unboundのtarボールからrpmパッケージが作れるか試す

```bash
# curl -sO http://unbound.net/downloads/unbound-1.6.0.tar.gz
# rpmbuild -ta unbound-1.6.0.tar.gz
```

エラーが出たのでspecファイルを修正して試す

```bash
# tar zxvf unbound-1.6.0.tar.gz
# ls
# find ./unbound-1.6.0 -name "*spec"
# cp -p unbound-1.6.0/contrib/unbound.spec unbound-1.6.0/contrib/unbound.spec.org
# mv unbound-1.6.0.tar.gz unbound-1.6.0.tar.gz.bk
# vim unbound-1.6.0/contrib/unbound.spec
```

以下の通り変更した

```diff
# diff -wu unbound.spec.org unbound.spec
--- unbound.spec.org    2012-09-27 18:37:04.000000000 +0900
+++ unbound.spec        2017-02-19 00:24:51.330218104 +0900
@@ -1,6 +1,6 @@
 Summary: Validating, recursive, and caching DNS resolver
 Name: unbound
-Version: 1.4.18
+Version: 1.6.0
 Release: 1%{?dist}
 License: BSD
 Url: http://www.nlnetlabs.nl/unbound/
```

tarボールを再作成

```bash
# tar zcf unbound-1.6.0.tar.gz unbound-1.6.0
```

依存関係のあるパッケージをインストールする
* ldns-devel
* expat-devel

```bash
# rpm -ivh ldns-devel-1.6.17-1.el6.x86_64.rpm
# yum install expat-devel
```

tarボールをもとにrpmパッケージを作成

```bash
# rpmbuild -ta unbound-1.6.0.tar.gz
```

作成されたことを確認

```bash
# tree rpmbuild/RPMS/
rpmbuild/RPMS/
└── x86_64
    ├── ldns-1.6.17-1.el6.x86_64.rpm
    ├── ldns-debuginfo-1.6.17-1.el6.x86_64.rpm
    ├── ldns-devel-1.6.17-1.el6.x86_64.rpm
    ├── ldns-python-1.6.17-1.el6.x86_64.rpm
    ├── unbound-1.6.0-1.el6.x86_64.rpm
    └── unbound-debuginfo-1.6.0-1.el6.x86_64.rpm

1 directory, 6 files
```

## 参照

* ダウンロードリンク
 - [ldns](https://www.nlnetlabs.nl/downloads/ldns/)
 - [Unbound](http://unbound.net/downloads/)