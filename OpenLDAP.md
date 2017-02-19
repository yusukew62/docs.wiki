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

```bash
# vim /etc/openldap/tmp/create_group_ldif.sh
```
```bash
# /etc/openldap/tmp/create_group_ldif.sh > /etc/openldap/tmp/group.ldif                                                                                
ベースDN(例:dc=example,dc=com) : dc=yusukew62,dc=net
グループ名(例:testgroup)       : testgroup
グループID(例:1001)            : 1001
[root@ldap ~]# less /etc/openldap/tmp/group.ldif
[root@ldap ~]# ldapadd -x -D "cn=Manager,dc=example,dc=com" -W -f /etc/openldap/tmp/group.ldif
Enter LDAP Password:
ldap_bind: Server is unwilling to perform (53)
        additional info: unauthenticated bind (DN with no password) disallowed
[root@ldap ~]# ^C
[root@ldap ~]# ldapadd -x -D "cn=Manager,dc=yusukew62,dc=net" -W -f /etc/openldap/tmp/group.ldif
Enter LDAP Password:
adding new entry "cn=testgroup,ou=Group,dc=yusukew62,dc=net"

[root@ldap ~]# ldapsearch  -x -b 'dc=yusukew62,dc=net' 'cn=testgroup'
# extended LDIF
#
# LDAPv3
# base <dc=yusukew62,dc=net> with scope subtree
# filter: cn=testgroup
# requesting: ALL
#

# testgroup, Group, yusukew62.net
dn: cn=testgroup,ou=Group,dc=yusukew62,dc=net
objectClass: posixGroup
objectClass: top
cn: testgroup
gidNumber: 1001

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