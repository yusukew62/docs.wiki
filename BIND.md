# BIND

## 名前解決の基礎

| 引き方 | 向き               | 
|:------|:-------------------|
|正引き  |ホスト名 -> IPアドレス |
|逆引き  |IPアドレス -> ホスト名 |

### 正引き

Aレコードなど、ホスト名をキーにしてIPアドレスといった付随情報を取得するDNS解決方法。

### 逆引き

IPアドレスをキーにしてホスト名を得る方法。逆引きのためのレコードは「PTR」レコード。  
使用例はWebサーバのログに記載されているIPアドレスをホスト名へ変換する場合など、それほど必須というべきレコードではない。

### 参考
* [DNSの仕組みの基本を理解しよう](http://www.atmarkit.co.jp/ait/articles/0112/18/news001.html)

## 名前解決クライアント

```bash
$ yum install bind-utils
```

### コマンド例

#### host

```bash
$ host www.nifty.com
www.nifty.com has address 222.158.213.147
```

正引き

```bash
$ host www.google.com
www.google.com has address 216.58.197.196
www.google.com has IPv6 address 2404:6800:4004:817::2004
```

逆引き

```bash
$ host 216.58.197.196
196.197.58.216.in-addr.arpa domain name pointer nrt13s48-in-f4.1e100.net.
196.197.58.216.in-addr.arpa domain name pointer nrt13s48-in-f196.1e100.net.
```

MXレコードタイプを指定してレコードを引く

```bash
$ host -t mx nifty.com
nifty.com mail is handled by 10 mx2.nifty.com.
```

DNSサーバ(ns.google.com)を指定してWebサーバ(www.google.com)の名前を引く

```bash
$ host www.google.com ns.google.com
Using domain server:
Name: ns.google.com
Address: 216.239.32.10#53
Aliases: 

www.google.com has address 172.217.25.196
www.google.com has IPv6 address 2404:6800:4004:81a::2004
```

すべてのレコードタイプを試してみる

```bash
$ host -t a nifty.com
nifty.com has address 222.158.213.148

$ host -t ptr nifty.com
nifty.com has no PTR record

$ host -t ns nifty.com
nifty.com name server ons1.nifty.ad.jp.
nifty.com name server ons0.nifty.ad.jp.

$ host -t mx nifty.com
nifty.com mail is handled by 10 mx2.nifty.com.

$ host -t soa nifty.com
nifty.com has SOA record ons0.nifty.ad.jp. hostmaster.nifty.ad.jp. 2017020100 3600 900 3600000 900

$ host -t hinfo nifty.com
nifty.com has no HINFO record

$ host -t axfr nifty.com
Trying "nifty.com"
; Transfer failed.
Trying "nifty.com"
Host nifty.com not found: 2(SERVFAIL)
; Transfer failed.

$ host -t txt nifty.com
nifty.com descriptive text "v=spf1 include:spf-03.nifty.com include:spf-04.nifty.com include:spf-mmta.nifty.com include:ess-spf.cloud.nifty.com ~all"

$ host -t any nifty.com
nifty.com has SOA record ons0.nifty.ad.jp. hostmaster.nifty.ad.jp. 2017020100 3600 900 3600000 900
nifty.com name server ons0.nifty.ad.jp.
nifty.com name server ons1.nifty.ad.jp.
nifty.com has address 222.158.213.148
nifty.com mail is handled by 10 mx2.nifty.com.
nifty.com descriptive text "v=spf1 include:spf-03.nifty.com include:spf-04.nifty.com include:spf-mmta.nifty.com include:ess-spf.cloud.nifty.com ~all"
nifty.com has SPF record "v=spf1 include:spf-01.nifty.com include:spf-02.nifty.com include:spf-03.nifty.com include:spf-04.nifty.com include:spf-mmta.nifty.com include:ess-spf.cloud.nifty.com ~all"
```

#### dig

```bash
$ dig www.nifty.com

; <<>> DiG 9.8.2rc1-RedHat-9.8.2-0.47.rc1.el6_8.4 <<>> www.nifty.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 15047
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;www.nifty.com.                 IN      A

;; ANSWER SECTION:
www.nifty.com.          93      IN      A       222.158.213.147

;; Query time: 40 msec
;; SERVER: 8.8.8.8#53(8.8.8.8)
;; WHEN: Thu Feb  2 07:22:32 2017
;; MSG SIZE  rcvd: 47

```

#### nslookup

```bash
$ nslookup www.nifty.com
Server:         8.8.8.8
Address:        8.8.8.8#53

Non-authoritative answer:
Name:   www.nifty.com
Address: 222.158.213.147
```

DNSサーバ ns1.google.comに直接問い合わせを行う例

```bash
$ nslookup www.google.com ns1.google.com
Server:		ns1.google.com
Address:	216.239.32.10#53

Name:	www.google.com
Address: 172.217.25.196
```

Non-authoritative（権威のない回答）とあるのは、キャッシュサーバが回答を返している

```bash
$ nslookup www.google.com
Server:		8.8.8.8
Address:	8.8.8.8#53

Non-authoritative answer:
Name:	www.google.com
Address: 172.217.26.4
```

対話モードで実行する例

```bash
$ nslookup
> www.google.com
Server:		8.8.8.8
Address:	8.8.8.8#53

Non-authoritative answer:
Name:	www.google.com
Address: 172.217.25.196
```

対話モードでデフォルトのDNSサーバを ns1.google.com（216.239.32.10）へ変更したあと、
www.google.comの名前解決を行っている

```bash
$ nslookup
> server 216.239.32.10
Default server: 216.239.32.10
Address: 216.239.32.10#53
> www.google.com
Server:		216.239.32.10
Address:	216.239.32.10#53

Name:	www.google.com
Address: 216.58.200.196
```

## whoisクライアント

```bash
$ whois www.nifty.com
[Querying whois.verisign-grs.com]
[Querying whois.verisign-grs.com]
[whois.verisign-grs.com]

Whois Server Version 2.0

Domain names in the .com and .net domains can now be registered
with many different competing registrars. Go to http://www.internic.net
for detailed information.

No match for domain "WWW.NIFTY.COM".
>>> Last update of whois database: Wed, 01 Feb 2017 13:33:47 GMT <<<

NOTICE: The expiration date displayed in this record is the date the
registrar's sponsorship of the domain name registration in the registry is
currently set to expire. This date does not necessarily reflect the expiration
date of the domain name registrant's agreement with the sponsoring
registrar.  Users may consult the sponsoring registrar's Whois database to
view the registrar's reported date of expiration for this registration.

TERMS OF USE: You are not authorized to access or query our Whois
database through the use of electronic processes that are high-volume and
automated except as reasonably necessary to register domain names or
modify existing registrations; the Data in VeriSign Global Registry
Services' ("VeriSign") Whois database is provided by VeriSign for
information purposes only, and to assist persons in obtaining information
about or related to a domain name registration record. VeriSign does not
guarantee its accuracy. By submitting a Whois query, you agree to abide
by the following terms of use: You agree that you may use this Data only
for lawful purposes and that under no circumstances will you use this Data
to: (1) allow, enable, or otherwise support the transmission of mass
unsolicited, commercial advertising or solicitations via e-mail, telephone,
or facsimile; or (2) enable high volume, automated, electronic processes
that apply to VeriSign (or its computer systems). The compilation,
repackaging, dissemination or other use of this Data is expressly
prohibited without the prior written consent of VeriSign. You agree not to
use electronic processes that are automated and high-volume to access or
query the Whois database except as reasonably necessary to register
domain names or modify existing registrations. VeriSign reserves the right
to restrict your access to the Whois database in its sole discretion to ensure
operational stability.  VeriSign may restrict or terminate your access to the
Whois database for failure to abide by these terms of use. VeriSign
reserves the right to modify these terms at any time.

The Registry database contains ONLY .COM, .NET, .EDU domains and
Registrars.
```

## BINDサーバ

### RPMからインストールする場合

提供されているパッケージは古いことが多いのでおすすめしない

```bash
$ yum install bind bind-chroot
```

### ソースからインストールする場合

コンパイルに必要なパッケージ類をインストール

```bash
# yum groupinstall "Development tools"
# yum install gcc make perl-Net-DNS openssl-devel
# yum install wget sysstat ntpdate
```

ソースをダウンロード、展開する

```bash
# curl -sO ftp://ftp.isc.org/isc/bind9/9.11.0-P2/bind-9.11.0-P2.tar.gz
# ls -l bind-9.11.0-P2.tar.gz
-rw-r--r-- 1 root root 9677204  2月  6 07:36 2017 bind-9.11.0-P2.tar.gz
# tar zxvf bind-9.11.0-P2.tar.gz
# mv bind-9.11.0-P2 /usr/local/src/
# cd /usr/local/src/bind-9.11.0-P2
```

以下configureオプションをもとに configureを実行する

```bash
# ./configure --help
`configure' configures BIND 9.11 to adapt to many kinds of systems.

Usage: ./configure [OPTION]... [VAR=VALUE]...

To assign environment variables (e.g., CC, CFLAGS...), specify them as
VAR=VALUE.  See below for descriptions of some of the useful variables.

Defaults for the options are specified in brackets.

Configuration:
  -h, --help              display this help and exit
      --help=short        display options specific to this package
      --help=recursive    display the short help of all the included packages
  -V, --version           display version information and exit
  -q, --quiet, --silent   do not print `checking ...' messages
      --cache-file=FILE   cache test results in FILE [disabled]
  -C, --config-cache      alias for `--cache-file=config.cache'
  -n, --no-create         do not create output files
      --srcdir=DIR        find the sources in DIR [configure dir or `..']

Installation directories:
  --prefix=PREFIX         install architecture-independent files in PREFIX
                          [/usr/local]
  --exec-prefix=EPREFIX   install architecture-dependent files in EPREFIX
                          [PREFIX]

By default, `make install' will install all the files in
`/usr/local/bin', `/usr/local/lib' etc.  You can specify
an installation prefix other than `/usr/local' using `--prefix',
for instance `--prefix=$HOME'.

For better control, use the options below.

Fine tuning of the installation directories:
  --bindir=DIR            user executables [EPREFIX/bin]
  --sbindir=DIR           system admin executables [EPREFIX/sbin]
  --libexecdir=DIR        program executables [EPREFIX/libexec]
  --sysconfdir=DIR        read-only single-machine data [PREFIX/etc]
  --sharedstatedir=DIR    modifiable architecture-independent data [PREFIX/com]
  --localstatedir=DIR     modifiable single-machine data [PREFIX/var]
  --libdir=DIR            object code libraries [EPREFIX/lib]
  --includedir=DIR        C header files [PREFIX/include]
  --oldincludedir=DIR     C header files for non-gcc [/usr/include]
  --datarootdir=DIR       read-only arch.-independent data root [PREFIX/share]
  --datadir=DIR           read-only architecture-independent data [DATAROOTDIR]
  --infodir=DIR           info documentation [DATAROOTDIR/info]
  --localedir=DIR         locale-dependent data [DATAROOTDIR/locale]
  --mandir=DIR            man documentation [DATAROOTDIR/man]
  --docdir=DIR            documentation root [DATAROOTDIR/doc/bind]
  --htmldir=DIR           html documentation [DOCDIR]
  --dvidir=DIR            dvi documentation [DOCDIR]
  --pdfdir=DIR            pdf documentation [DOCDIR]
  --psdir=DIR             ps documentation [DOCDIR]

  NOTE: If PREFIX is not set, then the default values for --sysconfdir
  and --localstatedir are /etc and /var, respectively.

System types:
  --build=BUILD     configure for building on BUILD [guessed]
  --host=HOST       cross-compile to build programs to run on HOST [BUILD]

Optional Features:
  --disable-option-checking  ignore unrecognized --enable/--with options
  --disable-FEATURE       do not include FEATURE (same as --enable-FEATURE=no)
  --enable-FEATURE[=ARG]  include FEATURE [ARG=yes]
  --enable-shared[=PKGS]  build shared libraries [default=yes]
  --enable-static[=PKGS]  build static libraries [default=yes]
  --enable-fast-install[=PKGS]
                          optimize for fast installation [default=yes]
  --disable-libtool-lock  avoid locking (might break parallel builds)
  --enable-libbind	  deprecated
  --enable-warn-shadow	  turn on -Wshadow when compiling
  --enable-warn-error	  turn on -Werror when compiling
  --enable-developer      enable developer build settings
  --enable-afl		  enable American Fuzzy Lop test harness [default=no]
  --enable-seccomp        enable support for libseccomp system call filtering
                          [default=no]
  --enable-kqueue         use BSD kqueue when available [default=yes]
  --enable-epoll          use Linux epoll when available [default=auto]
  --enable-devpoll        use /dev/poll when available [default=yes]
  --enable-threads        enable multithreading
  --enable-native-pkcs11  use native PKCS11 for all crypto [default=no]
  --enable-openssl-hash   use OpenSSL for hash functions [default=no]
  --enable-openssl-version-check
                          check OpenSSL version [default=yes]
  --enable-largefile	  64-bit file support
  --enable-backtrace      log stack backtrace on abort [default=yes]
  --enable-symtable       use internal symbol table for backtrace
			  [all|minimal(default)|none]
  --enable-ipv6           use IPv6 default=autodetect
  --enable-getifaddrs     enable the use of getifaddrs() [yes|no].
  --disable-isc-spnego    use SPNEGO from GSSAPI library
  --disable-chroot        disable chroot
  --disable-linux-caps	  disable linux capabilities
  --enable-atomic	  enable machine specific atomic operations
			  [default=autodetect]
  --enable-fixed-rrset    enable fixed rrset ordering [default=no]
  --disable-rpz-nsip	  disable rpz-nsip rules [default=enabled]
  --disable-rpz-nsdname	  disable rpz-nsdname rules [default=enabled]
  --enable-filter-aaaa    enable filtering of AAAA records [default=no]
  --enable-dnstap         enable dnstap support (requires fstrm, protobuf-c)
  --enable-querytrace     enable very verbose query trace logging [default=no]
  --enable-full-report	  report values of all configure options

Optional Packages:
  --with-PACKAGE[=ARG]    use PACKAGE [ARG=yes]
  --without-PACKAGE       do not use PACKAGE (same as --with-PACKAGE=no)
  --with-pic[=PKGS]       try to use only PIC/non-PIC objects [default=use
                          both]
  --with-gnu-ld           assume the C compiler uses GNU ld [default=no]
  --with-sysroot=DIR Search for dependent libraries within DIR
                        (or the compiler's sysroot if not specified).
  --with-python=PATH      specify path to python interpreter
  --with-geoip=PATH       Build with GeoIP support (yes|no|path)
  --with-gssapi=[PATH|[/path/]krb5-config]      Specify path for system-supplied GSSAPI [default=yes]
  --with-randomdev=PATH   Specify path for random device
  --with-locktype=ARG     Specify mutex lock type (adaptive or standard)
  --with-libtool          use GNU libtool
  --with-openssl=PATH     Build with OpenSSL yes|no|path.
			  (Crypto is required for DNSSEC)
  --with-pkcs11=PATH      Build with PKCS11 support yes|no|path
			  (PATH is for the PKCS11 provider)
  --with-ecdsa            Crypto ECDSA
  --with-gost             Crypto GOST yes|no|raw|asn1.
  --with-aes              Crypto AES
  --with-cc-alg=ALG      choose the algorithm for Client Cookie [aes|sha1|sha256]
  --with-lmdb=PATH        build with LMDB library yes|no|path
  --with-libxml2=PATH     build with libxml2 library yes|no|path
  --with-libjson=PATH     build with libjson0 library yes|no|path
  --with-zlib=PATH        build with zlib for HTTP compression [default=yes]
  --with-purify=PATH      use Rational purify
  --with-gperftools-profiler  use gperftools CPU profiler
  --with-kame=PATH	  use Kame IPv6 default path /usr/local/v6
  --with-readline=LIBSPEC    specify readline library default auto

  --with-protobuf-c=path  Path where protobuf-c is installed, for dnstap
  --with-libfstrm=path    Path where libfstrm is installed, for dnstap
  --with-docbook-xsl=PATH specify path for Docbook-XSL stylesheets
  --with-idn=MPREFIX      enable IDN support using idnkit default PREFIX
  --with-libiconv=IPREFIX GNU libiconv are in IPREFIX default PREFIX
  --with-iconv=LIBSPEC    specify iconv library default -liconv
  --with-idnlib=ARG       specify libidnkit
  --with-atf=ARG          support Automated Test Framework
  --with-tuning=ARG       Specify server tuning (large or default)
  --with-dlopen=ARG       support dynamically loadable DLZ drivers
  --with-dlz-postgres=PATH   Build with Postgres DLZ driver yes|no|path.
			       (Required to use Postgres with DLZ)
  --with-dlz-mysql=PATH   Build with MySQL DLZ driver yes|no|path.
			       (Required to use MySQL with DLZ)
  --with-dlz-bdb=PATH   Build with Berkeley DB DLZ driver yes|no|path.
			       (Required to use Berkeley DB with DLZ)
  --with-dlz-filesystem=ARG    Build with filesystem DLZ driver yes|no.
			       (Required to use file system driver with DLZ)
  --with-dlz-ldap=PATH   Build with LDAP DLZ driver yes|no|path.
			       (Required to use LDAP with DLZ)
  --with-dlz-odbc=PATH   Build with ODBC DLZ driver yes|no|path.
			       (Required to use ODBC with DLZ)
  --with-dlz-stub=ARG    Build with stub DLZ driver yes|no.
			       (Required to use stub driver with DLZ)
  --with-make-clean       run "make clean" at end of configure [yes|no]

Some influential environment variables:
  CC          C compiler command
  CFLAGS      C compiler flags
  LDFLAGS     linker flags, e.g. -L<lib dir> if you have libraries in a
              nonstandard directory <lib dir>
  LIBS        libraries to pass to the linker, e.g. -l<library>
  CPPFLAGS    (Objective) C/C++ preprocessor flags, e.g. -I<include dir> if
              you have headers in a nonstandard directory <include dir>
  CPP         C preprocessor

Use these variables to override the choices made by `configure' or to help
it to find libraries and programs with nonstandard names/locations.

Professional support for BIND is provided by Internet Systems Consortium,
Inc.  Information about paid support and training options is available at
https://www.isc.org/support.

Help can also often be found on the BIND Users mailing list
(https://lists.isc.org/mailman/listinfo/bind-users) or in the #bind
channel of the Freenode IRC service.

Report bugs to <bind9-bugs@isc.org>.
BIND home page: <https://www.isc.org/downloads/BIND/>.
```
configureを実行
```bash
# ./configure --prefix=/var/named/chroot --enable-threads --with-openssl=yes --enable-openssl-version-check --disable-ipv6
# make
```
testを実行
```bash
# ls -l bin/tests/system/ifconfig.sh                                                            
-rwxr-xr-x 1 10292 9901 5208 12月 12 07:05 2016 bin/tests/system/ifconfig.sh
# bin/tests/system/ifconfig.sh up                                                            
# make test
```
make testで失敗した場合、ソースディレクトリのオーナーを make test実行ユーザと同一にする必要があるらしい？
```bash
# ls -ld /usr/local/src/bind-9.11.0-P2
drwxr-xr-x 12 10292 9901 4096  2月  6 08:05 2017 /usr/local/src/bind-9.11.0-P2
# chown -R root:root /usr/local/src/bind-9.11.0-P2
# ls -ld /usr/local/src/bind-9.11.0-P2
drwxr-xr-x 12 root root 4096  2月  6 08:05 2017 /usr/local/src/bind-9.11.0-P2
# make test
(省略)
I:System test result summary:
I:      77 PASS
I:       5 SKIPPED
I:       2 UNTESTED
make[3]: ディレクトリ `/usr/local/src/bind-9.11.0-P2/bin/tests/system' から出ます
make[2]: ディレクトリ `/usr/local/src/bind-9.11.0-P2/bin/tests' から出ます
make[1]: ディレクトリ `/usr/local/src/bind-9.11.0-P2' から出ます
```
インストール
```bash
# make install
```
インストール後確認
```bash
# ls -ld /var/named/
drwxr-x---. 6 root named 4096  2月  6 08:53 2017 /var/named/
# ls -ld /var/named/chroot/
drwxr-xr-x 9 root root 4096  2月  6 09:25 2017 /var/named/chroot/
# ls -l /var/named/chroot/
合計 28
drwxr-xr-x  2 root root 4096  2月  6 09:25 2017 bin
drwxr-xr-x  2 root root 4096  2月  6 09:25 2017 etc
drwxr-xr-x 12 root root 4096  2月  6 09:25 2017 include
drwxr-xr-x  2 root root 4096  2月  6 09:25 2017 lib
drwxr-xr-x  2 root root 4096  2月  6 09:25 2017 sbin
drwxr-xr-x  3 root root 4096  2月  6 09:25 2017 share
drwxr-xr-x  3 root root 4096  2月  6 08:53 2017 var
# /var/named/chroot/sbin/named -v
BIND 9.11.0-P2 <id:9713922>
```

## 内部向けDNSキャッシュサーバ

### サーバ側設定
named.confの設定

```bash
# cat /etc/named.conf
options {
        directory "/var/named";

        allow-query {
                127.0.0.1;
                192.168.1.0/24;
        };
        allow-recursion {
                127.0.0.1;
                192.168.1.0/24;
        };
        allow-transfer {
                127.0.0.1;
                192.168.1.0/24;
        };
        forwarders {
                192.168.1.1;
                202.219.2.43;
                202.248.130.123;
        };
};

controls {
        inet 127.0.0.1 allow { 127.0.0.1; } keys { "rndc-key"; };
};

logging {
        category lame-servers { null; };
};

include "/etc/rndc.key";

zone "yusukew62.net" IN {
        type master;
        file "yusukew62.net.db";
        allow-update { none; };
};

zone "1.168.192.in-addr.arpa" IN {
        type master;
        file "1.168.192.in-addr.arpa.db";
        allow-update { none; };
};
```

rndc.keyの設定

```bash
# cat /etc/rndc.key
key "rndc-key" {
        algorithm hmac-md5;
        secret "tJ7A5Vs+tr63J+fjtn1Eog==";
};
```

### クライアント側設定

DNSサーバを内部向けキャッシュサーバを設定する

```bash
# cat /etc/resolv.conf
# nameserver 8.8.8.8
# nameserver 8.8.4.4
nameserver 192.168.1.17
```

逆引きゾーンファイル

```bash
# cat /var/named/chroot/var/named/yusukew62.net.db
$TTL            86400
@               IN      SOA     yusukew62.net.  root.yusukew62.net.(
                                              2017120201 ; Serial
                                              28800      ; Refresh
                                              14400      ; Retry
                                              3600000    ; Expire
                                              86400 )    ; Minimum
                IN NS    yusukew62.net.
                IN MX 10 mail.yusukew62.net.
@               IN A     192.168.1.17
www             IN A     192.168.1.17
ftp             IN A     192.168.1.17
mail            IN A     192.168.1.17
openstack       IN A     192.168.1.16
ns1             IN A     192.168.1.17
ns2             IN A     192.168.1.18
ns3             IN A     192.168.1.19
docker2         IN A     192.168.1.23
zabbix          IN A     192.168.1.29
redmine         IN A     192.168.1.31
docker          IN A     192.168.1.34
jenkins         IN A     192.168.1.48
zabbix3         IN A     192.168.1.51
postfix         IN A     192.168.1.52
build           IN A     192.168.1.61
proxy           IN A     192.168.1.62
kibana          IN A     192.168.1.63
test2           IN A     192.168.1.64
phpipam         IN A     192.168.1.65
zabbix2         IN A     192.168.1.66
```

正引きゾーンファイル

```bash
# cat /var/named/chroot/var/named/1.168.192.in-addr.arpa.db
$TTL    86400
@       IN      SOA     yusukew62.net.  root.yusukew62.net.(
                                      2017031901 ; Serial
                                      28800      ; Refresh
                                      14400      ; Retry
                                      3600000    ; Expire
                                      86400 )    ; Minimum
;
                IN      NS      yusukew62.net.
;
2               IN      PTR     yusukew62.net.
;
16              IN      PTR     openstack.yusukew62.net.
17              IN      PTR     ns1.yusukew62.net.
18              IN      PTR     ns2.yusukew62.net.
19              IN      PTR     ns3.yusukew62.net.
23              IN      PTR     docker2.yusukew62.net.
29              IN      PTR     zabbix.yusukew62.net.
31              IN      PTR     redmine.yusukew62.net.
34              IN      PTR     docker.yusukew62.net.
48              IN      PTR     jenkins.yusukew62.net.
51              IN      PTR     zabbix3.yusukew62.net.
52              IN      PTR     postfix.yusukew62.net.
61              IN      PTR     build.yusukew62.net.
62              IN      PTR     proxy.yusukew62.net.
63              IN      PTR     kibana.yusukew62.net.
64              IN      PTR     test2.yusukew62.net.
65              IN      PTR     phpipam.yusukew62.net.
66              IN      PTR     zabbix2.yusukew62.net.
```

動作確認

```bash
# nslookup 192.168.1.17
Server:         192.168.1.17
Address:        192.168.1.17#53

17.1.168.192.in-addr.arpa       name = ns1.yusukew62.net.

# nslookup 192.168.1.62
Server:         192.168.1.17
Address:        192.168.1.17#53

62.1.168.192.in-addr.arpa       name = proxy.yusukew62.net.
```

## 参考

* [内部向けDNSサーバー構築(BIND)](https://centossrv.com/bind-lan.shtml)
* [DNSサーバ構築手順(BIND 9.10.1-P1ソースインストール + 内部向けDNSキャッシュサーバ構築)](http://qiita.com/na0AaooQ/items/8fe5fca279449d96e277)
* [DNSサーバ構築手順(ソースからBIND 9.10.1-P1をインストール + 内部向け権威DNSサーバ構築)](http://qiita.com/na0AaooQ/items/9ed548dd6db2a0c911c4)
* [DNSサーバ構築手順(BIND 9.10.1-P1で外部向け権威DNSサーバ構築 + お名前.comで取得したドメインの権威DNSサーバにする)](http://qiita.com/na0AaooQ/items/b237ca8b4f06b8b5249f)