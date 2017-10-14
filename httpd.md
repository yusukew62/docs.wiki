# httpd

## 1.インストール

### 1-1.共通設定

iptablesで 80/tcpを開放する

```bash
# vi /etc/sysconfig/iptables
```

iptablesの設定を反映する

```bash
# service iptables reload
```

### 1-2.RPMパッケージでインストールする場合

```bash
# yum install httpd
```

### 1-2.ソースからインストールする場合

開発者ツールをインストール
```bash
# yum groupinstall Development tools
```

ソースからインストールしたソフトを管理する[porg](http://porg.sourceforge.net/)をインストールする
```bash
# curl -L -O http://sourceforge.net/projects/porg/files/porg-0.8.tar.gz
# mv porg-0.8.tar.gz /usr/local/src/
# cd /usr/local/src/
# tar zxf porg-0.8.tar.gz
# ./configure --disable-grop
# make
# make install
# porg -a
porg-0.8
```

```bash
# cd /usr/local/src/
# curl -O http://ftp.riken.jp/net/apache//apr/apr-1.6.2.tar.gz
# tar zxf apr-1.6.2.tar.gz
# ./configure
# make
# porg -lD make install
# porg -a | grep apr
apr-1.6.2
```

[公式サイト](https://httpd.apache.org/download.cgi)を参考に以下手順を実施

```bash
# curl -L -O https://www.apache.org/dist/httpd/KEYS
# curl -L -O http://ftp.yz.yamagata-u.ac.jp/pub/network/apache//httpd/httpd-2.4.28.tar.gz
# curl -L -O https://www.apache.org/dist/httpd/httpd-2.4.28.tar.gz.asc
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
```
# gpg --list-sigs | grep Jagielski| tail -n1
sig          791485A8 2010-11-04  Jim Jagielski (Release Signing Key) <jim@apache.org>
```



## 2.認証

### 2-1.LDAP認証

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

## 3.参考

* [Let's Encrypt](https://letsencrypt.jp/)