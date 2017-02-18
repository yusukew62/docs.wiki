# Unbound

## ダウンロードリンク

[ldns](https://www.nlnetlabs.nl/downloads/ldns/)

[Unbound](http://unbound.net/downloads/)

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

作成したspecファイルを rpmbuild/SPECS/ の下に配置

```bash
# cp -p ldns-1.6.17/packaging/fedora/ldns.spec ~/rpmbuild/SPECS/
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
# vim unbound-1.6.0/contrib/unbound.spec
# mv unbound-1.6.0.tar.gz unbound-1.6.0.tar.gz.bk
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
