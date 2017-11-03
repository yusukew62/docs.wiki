# httpd

## 1.RPMパッケージでインストールする場合

```bash
# yum install httpd
```

## 2.ソースからインストールする場合

### 2-1.関連ツールのインストール

開発者ツールをインストール
```bash
# yum groupinstall Development tools
```

ソースからインストールしたソフトを管理する[porg](http://porg.sourceforge.net/)をインストール
```bash
# cd /usr/local/src/
# curl -O http://sourceforge.net/projects/porg/files/porg-0.8.tar.gz
# tar zxf porg-0.8.tar.gz
# cd porg-0.8
# ./configure --disable-grop
# make
# make install
# porg -a
porg-0.8
```

[apr](http://apr.apache.org/download.cgi)をインストール
```bash
# cd /usr/local/src/
# curl -O http://ftp.riken.jp/net/apache//apr/apr-1.6.2.tar.gz
# tar zxf apr-1.6.2.tar.gz
# cd apr-1.6.2
# ./configure
# make
# porg -lD make install
# porg -a | grep apr
apr-1.6.2
```

[expat](https://libexpat.github.io/)をインストール
```bash
# curl -O https://sourceforge.net/projects/expat/files/expat/2.2.4/expat-2.2.4.tar.bz2
# tar xf expat-2.2.4.tar.bz2
# cd expat-2.2.4
# ./configure
# make
# porg -lD make install
# porg -a | grep expat
expat-2.2.4
```

[apr-util](http://apr.apache.org/download.cgi)をインストール
```bash
# cd /usr/local/src/
# curl -O http://ftp.riken.jp/net/apache//apr/apr-util-1.6.0.tar.gz
# tar zxf apr-util-1.6.0.tar.gz
# cd apr-util-1.6.0
# ./configure --with-apr=/usr/local/apr/
# make
# porg -lD make install | grep apr-util
apr-util-1.6.0
```

[pcre](http://www.pcre.org/)をインストール
```bash
# curl -O 
# cd /usr/local/src/
# curl -O ftp://ftp.csx.cam.ac.uk/pub/software/programming/pcre/pcre-8.41.tar.gz
# tar zxf pcre-8.41.tar.gz
# cd pcre-8.41
# ./configure
# make
# porg -lD make install
# porg -a | grep pcre
pcre-8.41
```

### 2-2.httpdのダウンロード

[公式サイト](https://httpd.apache.org/download.cgi)を参考に以下手順を実施
```bash
# cd /usr/local/src/
# curl -O https://www.apache.org/dist/httpd/KEYS
# curl -O http://ftp.yz.yamagata-u.ac.jp/pub/network/apache//httpd/httpd-2.4.28.tar.gz
# curl -O https://www.apache.org/dist/httpd/httpd-2.4.28.tar.gz.asc
```

正当性確認
```bash
# gpg --import KEYS
# gpg --verify httpd-2.4.28.tar.gz.asc httpd-2.4.28.tar.gz
gpg: 2017年09月25日 21時04分55秒 JSTにRSA鍵ID 791485A8で施された署名
gpg: “Jim Jagielski (Release Signing Key) <jim@apache.org>”からの正しい署名
gpg:                 別名“Jim Jagielski <jim@jaguNET.com>”
gpg:                 別名“Jim Jagielski <jim@jimjag.com>”
gpg: 警告: この鍵は信用できる署名で証明されていません!
gpg:       この署名が所有者のものかどうかの検証手段がありません。
主鍵の指紋: A93D 62EC C3C8 EA12 DB22  0EC9 34EA 76E6 7914 85A8
```

公式サイトでは最後に署名したのは以下の方と記載あり  
同一人物かつフィンガープリントが一致のため正当性が確認できた
```
httpd-2.4.28.tar.* are signed by Jim Jagielski 791485A8
```

以下コマンドでも確認可能
```bash
# gpg --list-sigs | grep Jagielski| tail -n1
sig          791485A8 2010-11-04  Jim Jagielski (Release Signing Key) <jim@apache.org>
```

### 2-3.httpdのconfigure

tarボールの解凍とconfigure  
apache2.4からオンデマンドにMPMとモジュールを変更できるようになった  
MPMは"--enable-mpms-shared"、モジュールは"--enable-mods-shared=all"をconfigureオプションにつける
```bash
# tar zxf httpd-2.4.28.tar.gz
# cd httpd-2.4.28
# ./configure --enable-mpms-shared=all --enable-mods-shared=all
```

### 2-4.httpdのインストール

インストール
```bash
# make
# porg -lD make install
# porg -a | grep httpd
httpd-2.4.28
```

### 2-5.インストール後の動作確認

mod_soが表示されれば動的共有オブジェクト (DSO) 機構が利用できる  
```bash
# /usr/local/apache2/bin/apachectl -l
Compiled in modules:
  core.c
  mod_so.c
  http_core.c
```

インストールされたバージョンとデフォルトのMPMの確認(apache2.4ではevent)
```bash
# /usr/local/apache2/bin/apachectl -V
Server version: Apache/2.4.28 (Unix)
Server built:   Oct 16 2017 00:56:02
Server's Module Magic Number: 20120211:68
Server loaded:  APR 1.6.2, APR-UTIL 1.6.0
Compiled using: APR 1.6.2, APR-UTIL 1.6.0
Architecture:   64-bit
Server MPM:     event
  threaded:     yes (fixed thread count)
    forked:     yes (variable process count)
Server compiled with....
 -D APR_HAS_SENDFILE
 -D APR_HAS_MMAP
 -D APR_HAVE_IPV6 (IPv4-mapped addresses enabled)
 -D APR_USE_SYSVSEM_SERIALIZE
 -D APR_USE_PTHREAD_SERIALIZE
 -D SINGLE_LISTEN_UNSERIALIZED_ACCEPT
 -D APR_HAS_OTHER_CHILD
 -D AP_HAVE_RELIABLE_PIPED_LOGS
 -D DYNAMIC_MODULE_LIMIT=256
 -D HTTPD_ROOT="/usr/local/apache2"
 -D SUEXEC_BIN="/usr/local/apache2/bin/suexec"
 -D DEFAULT_PIDLOG="logs/httpd.pid"
 -D DEFAULT_SCOREBOARD="logs/apache_runtime_status"
 -D DEFAULT_ERRORLOG="logs/error_log"
 -D AP_TYPES_CONFIG_FILE="conf/mime.types"
 -D SERVER_CONFIG_FILE="conf/httpd.conf"
```

httpdを起動
```bash
# /usr/local/apache2/bin/apachectl -k start
```

## 3.ファイアウォール設定

iptablesで 80/tcpを開放する
```bash
# vi /etc/sysconfig/iptables
```

iptablesの設定を反映する
```bash
# service iptables reload
```

## 4.httpd設定

最低限ServerNameを記述する（最悪記述しなくても警告は出るがプロセスは立ち上がりIPでアクセス可能）
```diff
# diff -wu httpd.conf.org httpd.conf
--- httpd.conf.org      2017-10-14 22:23:16.591342832 +0900
+++ httpd.conf  2017-10-14 22:42:42.844331924 +0900
@@ -189,6 +189,7 @@
 # If your host doesn't have a registered DNS name, enter its IP address here.
 #
 #ServerName www.example.com:80
+ServerName 192.168.1.29:80

 #
 # Deny access to the entirety of your server's filesystem. You must
```

プロセスを起動する
```bash
# /usr/local/apache2/bin/apachectl -k start
httpd (pid 107361) already running
```

クライアントからアクセスするとテストページが返ってくる
```bash
# curl http://192.168.1.29/
<html><body><h1>It works!</h1></body></html>
```

## 5.https設定

[openssl](https://github.com/yusukew62/docs/wiki/openssl)を参考に秘密鍵と証明書を作成
ここでは秘密鍵は private-key.pem、証明書は crt.pemとして設定する  
証明書は秘密鍵から自己署名証明書を作成して使用する

### 5-1.yumでPKGインストールする場合

mod_sslをインストール
```bash
# yum install mod_ssl
# cd /etc/httpd/conf.d/
# ls -l ssl.conf
```

SSLCertificateFileに証明書のパス、SSLCertificateKeyFileは秘密鍵のパスを設定
```diff
# diff -wu ssl.conf.org ssl.conf
--- ssl.conf.org        2017-09-20 00:16:42.000000000 +0900
+++ ssl.conf    2017-11-03 09:53:11.501313853 +0900
@@ -102,14 +102,14 @@
 # the certificate is encrypted, then you will be prompted for a
 # pass phrase.  Note that a kill -HUP will prompt again.  A new
 # certificate can be generated using the genkey(1) command.
-SSLCertificateFile /etc/pki/tls/certs/localhost.crt
+SSLCertificateFile /etc/pki/tls/certs/crt.pem

 #   Server Private Key:
 #   If the key is not combined with the certificate, use this
 #   directive to point at the key file.  Keep in mind that if
 #   you've both a RSA and a DSA private key you can configure
 #   both in parallel (to also allow the use of DSA ciphers, etc.)
-SSLCertificateKeyFile /etc/pki/tls/private/localhost.key
+SSLCertificateKeyFile /etc/pki/tls/private/private-key.pem

 #   Server Certificate Chain:
 #   Point SSLCertificateChainFile at a file containing the
```

selinuxが無効となっていることを確認、有効の場合は無効にする
```bash
# getenforce
Disabled
```

iptablesで443/tcpが有効となっていることを確認  
Webブラウザから "https://<IPアドレス>/"で接続確認

### 5-2.SSL/TLSプロトコルの変更

SSLProtocol で使用するSSL/TLSプロトコルを設定する  
allで利用可能なSSL/TLSプロトコルをすべて有効化  
SSL/TLSの前に"-(マイナス)"をつけると無効化、"+(プラス)"をつけると有効化  
例として下記はTLSv1.2を無効化
```text
SSLProtocol all -TLSv1.2
```

### 5-3.curlでの動作確認

自己署名証明書は信頼出来ないとエラーが生じる
```bash
# curl https://localhost/ -v
* About to connect() to localhost port 443 (#0)
*   Trying ::1... connected
* Connected to localhost (::1) port 443 (#0)
* Initializing NSS with certpath: sql:/etc/pki/nssdb
*   CAfile: /etc/pki/tls/certs/ca-bundle.crt
  CApath: none
* Certificate is signed by an untrusted issuer: 'E=yusuke.w62@gmail.com,CN=www.yusukew62.net,OU=Infrastructure Department,O="Yusukew62, Inc",L=Tokorozawa,ST=Saitama,C=JP'
* NSS error -8172
* Closing connection #0
* Peer certificate cannot be authenticated with known CA certificates
curl: (60) Peer certificate cannot be authenticated with known CA certificates
More details here: http://curl.haxx.se/docs/sslcerts.html

curl performs SSL certificate verification by default, using a "bundle"
 of Certificate Authority (CA) public keys (CA certs). If the default
 bundle file isn't adequate, you can specify an alternate file
 using the --cacert option.
If this HTTPS server uses a certificate signed by a CA represented in
 the bundle, the certificate verification probably failed due to a
 problem with the certificate (it might be expired, or the name might
 not match the domain name in the URL).
If you'd like to turn off curl's verification of the certificate, use
 the -k (or --insecure) option.
```

"--insecure"をつけると通信可能
```bash
# curl https://localhost/ --insecure -v
* About to connect() to localhost port 443 (#0)
*   Trying ::1... connected
* Connected to localhost (::1) port 443 (#0)
* Initializing NSS with certpath: sql:/etc/pki/nssdb
* warning: ignoring value of ssl.verifyhost
* skipping SSL peer certificate verification
* SSL connection using TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
* Server certificate:
*       subject: E=yusuke.w62@gmail.com,CN=www.yusukew62.net,OU=Infrastructure Department,O="Yusukew62, Inc",L=Tokorozawa,ST=Saitama,C=JP
*       start date: 11月 02 16:30:20 2017 GMT
*       expire date: 12月 02 16:30:20 2017 GMT
*       common name: www.yusukew62.net
*       issuer: E=yusuke.w62@gmail.com,CN=www.yusukew62.net,OU=Infrastructure Department,O="Yusukew62, Inc",L=Tokorozawa,ST=Saitama,C=JP
> GET / HTTP/1.1
> User-Agent: curl/7.19.7 (x86_64-redhat-linux-gnu) libcurl/7.19.7 NSS/3.27.1 zlib/1.2.3 libidn/1.18 libssh2/1.4.2
> Host: localhost
> Accept: */*
>
< HTTP/1.1 200 OK
< Date: Fri, 03 Nov 2017 03:07:19 GMT
< Server: Apache/2.2.15 (CentOS)
< Last-Modified: Thu, 28 Sep 2017 14:09:30 GMT
< ETag: "7f7ea-51-55a407500f469"
< Accept-Ranges: bytes
< Content-Length: 81
< Connection: close
< Content-Type: text/html; charset=UTF-8
<
<html lang="ja">
<head>
<title>test</title>
</head>
<body>
app01
</body>
</html>
* Closing connection #0
```
### 5-4.opensslコマンドでの動作確認

"verify error:num=18:self signed certificate"は自己署名証明書でのエラー
```bash
# openssl s_client -connect localhost:443 -quiet
depth=0 C = JP, ST = Saitama, L = Tokorozawa, O = "Yusukew62, Inc", OU = Infrastructure Department, CN = www.yusukew62.net, emailAddress = yusuke.w62@gmail.com
verify error:num=18:self signed certificate
verify return:1
depth=0 C = JP, ST = Saitama, L = Tokorozawa, O = "Yusukew62, Inc", OU = Infrastructure Department, CN = www.yusukew62.net, emailAddress = yusuke.w62@gmail.com
verify return:1
```

## 6.認証

### 6-1.LDAP認証

LDAP認証の設定を入れる

```diff
# diff -wu httpd.conf.org httpd.conf
--- httpd.conf.org      2016-12-13 18:27:11.000000000 +0900
+++ httpd.conf  2017-05-07 05:29:44.387808267 +0900
@@ -273,7 +273,7 @@
 # You will have to access it by its address anyway, and this will make
 # redirections work in a sensible way.
 #
-#ServerName www.example.com:80
+ServerName www.yusukew62.net:80

 #
 # UseCanonicalName: Determines how Apache constructs self-referencing
@@ -345,6 +345,13 @@

 </Directory>

+<Directory "/var/www/html/ldap">
+    AuthType Basic
+    AuthBasicProvider ldap
+    AuthName "Require Auth"
+    AuthLDAPURL ldap://ldap01.yusukew62.net:389/dc=yusukew62,dc=net
+    Require valid-user
+</Directory>
 #
 # UserDir: The name of the directory that is appended onto a user's home
 # directory if a ~user request is received.
```

ldap認証確認用ページを作成する  
ldapディレクトリ配下のページ閲覧時にldap認証をかけるようにする

```bash
# mkdir -p /var/www/html/ldap/ldap.html
# vi /var/www/html/ldap/ldap.html
```

確認用ページ

```html
<!DOCTYPE html>
<html lang="ja">
  <head>
    <title>ldap test</title>
    <meta charset="UTF-8"/>
  </head>
  <body>
    <h1>ldap test page</h1>
  </body>
</html>
```

Webブラウザから確認

```text
http://webサーバのIPアドレス/ldap/ldap.html
```

## 7.参考

* [Let's Encrypt](https://letsencrypt.jp/)