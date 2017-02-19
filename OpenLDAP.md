# OpenLDAP

## インストールから起動まで

必要なモジュールのインストール

```bash
# yum install openldap openldap-servers openldap-clients
```

不要な定義ファイルを削除する

```bash
# rm -rf /etc/openldap/slapd.d/*
# rm -rf /var/lib/ldap/*
# mkdir -p /etc/openldap/tmp
# chmod 600 /etc/openldap/tmp
```

管理用パスワードの設定

```bash
# slappasswd
New password:
Re-enter new password:
{SSHA}7PDtKYQG2ARPPFp7VXgdiBRYb5aGhI1m
```

DB_CONFIG と slapd.conf のサンプルをコピーする

```bash
# cp -p  /usr/share/openldap-servers/DB_CONFIG.example /var/lib/ldap/
# cp -p /usr/share/openldap-servers/slapd.conf.obsolete /etc/openldap/slapd.conf
```

パーミッションを ldap:ldapとする

```bash
# chown -R ldap:ldap /var/lib/ldap/*
```

slapd.confを修正する

```diff
# diff /etc/openldap/slapd.conf.org /etc/openldap/slapd.conf
--- /etc/openldap/slapd.conf.org        2016-05-11 08:32:50.000000000 +0900
+++ /etc/openldap/slapd.conf    2017-02-20 07:37:22.971556615 +0900
@@ -63,9 +63,12 @@
 # dummy test certificate which you can generate by running
 # /usr/libexec/openldap/generate-server-cert.sh. Your client software may balk
 # at self-signed certificates, however.
-TLSCACertificatePath /etc/openldap/certs
-TLSCertificateFile "\"OpenLDAP Server\""
-TLSCertificateKeyFile /etc/openldap/certs/password
+# TLSCACertificatePath /etc/openldap/certs
+# TLSCertificateFile "\"OpenLDAP Server\""
+# TLSCertificateKeyFile /etc/openldap/certs/password
+TLSCACertificatePath /etc/openldap/cacerts/cacert.pem
+TLSCertificateFile /etc/openldap/certs/server.csr
+TLSCertificateKeyFile /etc/openldap/certs/server.key

 # Sample security restrictions
 #      Require integrity protection (prevent hijacking)
@@ -95,31 +98,43 @@
 # rootdn can always read and write EVERYTHING!

 # enable on-the-fly configuration (cn=config)
-database config
-access to *
-       by dn.exact="gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth" manage
+#database config
+#access to *
+#      by dn.exact="gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth" manage
+#      by * none
+access to attrs=userPassword
+       by self write
+       by dn="cn=Manager,dc=yusukew62,dc=net" write
+       by anonymous auth
        by * none

+access to *
+       by self write
+       by dn="cn=Manager,dc=yusukew62,dc=net" write
+       by * read
+
 # enable server status monitoring (cn=monitor)
 database monitor
 access to *
-       by dn.exact="gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth" read
-        by dn.exact="cn=Manager,dc=my-domain,dc=com" read
+        by dn.exact="cn=Manager,dc=yusukew62,dc=net" read
         by * none
+#      by dn.exact="gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth" read
+#       by dn.exact="cn=Manager,dc=my-domain,dc=com" read

 #######################################################################
 # database definitions
 #######################################################################

 database       bdb
-suffix         "dc=my-domain,dc=com"
+suffix         "dc=yusukew62,dc=net"
 checkpoint     1024 15
-rootdn         "cn=Manager,dc=my-domain,dc=com"
+rootdn         "cn=Manager,dc=yusukew62,dc=net"
 # Cleartext passwords, especially for the rootdn, should
 # be avoided.  See slappasswd(8) and slapd.conf(5) for details.
 # Use of strong authentication encouraged.
 # rootpw               secret
 # rootpw               {crypt}ijFYNcSNctBYg
+rootpw         {SSHA}dOMN964TrPzuSootkzbTPE18MrIFUvIV

 # The database directory MUST exist prior to running slapd AND
 # should only be accessible by the slapd and slap tools.
```

slaptestでslapd.confの構文チェックを行う

```bash
# slaptest -u -v -f /etc/openldap/slapd.conf
config file testing succeeded
```

slapdの起動確認をする

```bash
# service slapd start
# chkconfig slapd on
```

## ベースLDIFの作成

ldif配置用ディレクトリの作成

```bash
# mkdir -p /etc/openldap/tmp
# chown ldap:ldap /etc/openldap/tmp
```

base.ldifの作成

```bash
# vi /etc/openldap/tmp/base.ldif
```

以下の通り作成した

```bash
# cat /etc/openldap/tmp/base.ldif
#-----------------------------------------------------------
# Domain
#-----------------------------------------------------------
dn: dc=yusukew62,dc=net
objectClass: dcObject
objectClass: organization
dc: yusukew62
o: Yusukew62 Net.

#-----------------------------------------------------------
# Manager
#-----------------------------------------------------------
dn: cn=Manager,dc=yusukew62,dc=net
objectClass: organizationalRole
cn: Manager
description: Directory Manager

#-----------------------------------------------------------
# People
#-----------------------------------------------------------
dn: ou=People,dc=yusukew62,dc=net
objectClass: organizationalUnit
ou: People

#-----------------------------------------------------------
# Group
#-----------------------------------------------------------
dn: ou=Group,dc=yusukew62,dc=net
objectClass: organizationalUnit
ou: Group
```

ベースLDIFファイルを登録する

```bash
# ldapadd -x -D "cn=Manager,dc=yusukew62,dc=net" -W -f /etc/openldap/tmp/base.ldif
Enter LDAP Password:
adding new entry "dc=yusukew62,dc=net"

adding new entry "cn=Manager,dc=yusukew62,dc=net"

adding new entry "ou=People,dc=yusukew62,dc=net"

adding new entry "ou=Group,dc=yusukew62,dc=net"
```

## グループLDIFの作成

グループ追加用LDIF作成スクリプトを用意する

```bash
# touch /etc/openldap/tmp/create_group_ldif.sh
# chmod 700 /etc/openldap/tmp/create_group_ldif.sh
# vi /etc/openldap/tmp/create_group_ldif.sh
```

作成したスクリプトは以下の内容

```bash
# cat /etc/openldap/tmp/create_group_ldif.sh
#!/bin/sh

read -p "ベースDN(例:dc=example,dc=com) : " BASE_DN_NAME
read -p "グループ名(例:testgroup)       : " GROUP_NAME
read -p "グループID(例:1001)            : " GROUP_ID

echo "
dn: cn=${GROUP_NAME},ou=Group,${BASE_DN_NAME}
objectClass: posixGroup
objectClass: top
cn: ${GROUP_NAME}
gidNumber: ${GROUP_ID}
"
```

グループ追加用LDIFファイル作成

```bash
# /etc/openldap/tmp/create_group_ldif.sh > /etc/openldap/tmp/group.ldif
ベースDN(例:dc=example,dc=com) : dc=yusukew62,dc=net
グループ名(例:testgroup)       : yusukew62group
グループID(例:1001)            : 1001
```

グループ追加用LDIFファイルを登録

```bash
# ldapadd -x -D "cn=Manager,dc=yusukew62,dc=net" -W -f /etc/openldap/tmp/group.ldif
Enter LDAP Password:
adding new entry "cn=yusukew62group,ou=Group,dc=yusukew62,dc=net"
```

登録情報を確認

```bash
# ldapsearch  -x -b 'dc=yusukew62,dc=net' 'cn=yusukew62group'
# extended LDIF
#
# LDAPv3
# base <dc=yusukew62,dc=net> with scope subtree
# filter: cn=yusukew62group
# requesting: ALL
#

# yusukew62group, Group, yusukew62.net
dn: cn=yusukew62group,ou=Group,dc=yusukew62,dc=net
objectClass: posixGroup
objectClass: top
cn: yusukew62group
gidNumber: 1001

# search result
search: 2
result: 0 Success

# numResponses: 2
# numEntries: 1
```

## ユーザLDIFの作成

ユーザ追加用LDIFファイル作成スクリプトの作成

```bash
# touch /etc/openldap/tmp/create_user_ldif.sh
# chmod 700 /etc/openldap/tmp/create_user_ldif.sh
# vi /etc/openldap/tmp/create_user_ldif.sh
```

作成したスクリプトは以下の内容

```bash
# cat /etc/openldap/tmp/create_user_ldif.sh
#!/bin/sh

read -p "ベースDN(例:dc=example,dc=com) : " BASE_DN_NAME
read -p "ユーザー名(例:testuser)        : " USER_NAME
read -p "ユーザーID(例:1001)            : " USER_ID
read -p "グループID(例:1001)            : " GROUP_ID
read -p "ユーザーパスワード(例:pass)    : " USER_PASSWORD
read -p "Home Directory(/home/testuser) : " USER_DIRECTORY

PASSWORD=$(slappasswd -s "${USER_PASSWORD}")

echo "
dn: uid=${USER_NAME},ou=People,${BASE_DN_NAME}
uid: ${USER_NAME}
cn: ${USER_NAME}
objectClass: account
objectClass: posixAccount
objectClass: top
objectClass: shadowAccount
userPassword: ${PASSWORD}
shadowLastChange: 15862
shadowMin: 0
shadowMax: 99999
shadowWarning: 7
loginShell: /bin/bash
uidNumber: ${USER_ID}
gidNumber: ${GROUP_ID}
homeDirectory: ${USER_DIRECTORY}
"
```

ユーザ追加用LDIFファイル作成

```bash
# /etc/openldap/tmp/create_user_ldif.sh > /etc/openldap/tmp/user.ldif
ベースDN(例:dc=example,dc=com) : dc=yusukew62,dc=net
ユーザー名(例:testuser)        : yusukew62
ユーザーID(例:1001)            : 1001
グループID(例:1001)            : 1001
ユーザーパスワード(例:pass)    : password
Home Directory(/home/testuser) : /home/yusukew62 
```

ユーザ追加用LDIFファイルの登録

```bash
# ldapadd -x -D "cn=Manager,dc=yusukew62,dc=net" -W -f /etc/openldap/tmp/user.ldif
Enter LDAP Password:
adding new entry "uid=yusukew62,ou=People,dc=yusukew62,dc=net"
```

登録情報を確認

```bash
# ldapsearch  -x -b 'dc=yusukew62,dc=net' 'uid=yusukew62'
# extended LDIF
#
# LDAPv3
# base <dc=yusukew62,dc=net> with scope subtree
# filter: uid=yusukew62
# requesting: ALL
#

# yusukew62, People, yusukew62.net
dn: uid=yusukew62,ou=People,dc=yusukew62,dc=net
uid: yusukew62
cn: yusukew62
objectClass: account
objectClass: posixAccount
objectClass: top
objectClass: shadowAccount
shadowLastChange: 15862
shadowMin: 0
shadowMax: 99999
shadowWarning: 7
loginShell: /bin/bash
uidNumber: 1001
gidNumber: 1001
homeDirectory: /home/yusukew62

# search result
search: 2
result: 0 Success

# numResponses: 2
# numEntries: 1
```

```bash
# authconfig --enableldap --enableldapauth --ldapserver=192.168.1.21 --ldapbasedn="dc=yusukew62,dc=net" --update
# chkconfig nslcd on
```

```bash
$ ssh testuser@ldap
testuser@ldap's password:
Creating directory '/home/testuser'.
Last login: Mon Feb 20 08:03:11 2017 from 192.168.1.3
```