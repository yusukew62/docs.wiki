# httpd

## インストールから動作確認まで

httpdのインストール

```bash
# yum install httpd
```

iptablesで 80/tcpを開放する

```bash
# vi /etc/sysconfig/iptables
```

iptablesの設定を反映する

```bash
# service iptables reload
```

## LDAP認証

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

## 参考

* [Let's Encrypt](https://letsencrypt.jp/)