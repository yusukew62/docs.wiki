# samba

## samba3

インストール

```bash
# yum install samba samba-client
```

chkconfig smb、nmb、winbindをonにする

```bash
# chkconfig smb on
# chkconfig nmb on
# chkconfig winbind on
```

chkconfig 確認

```bash
# chkconfig --list smb
smb             0:off   1:off   2:on    3:on    4:on    5:on    6:off
# chkconfig --list nmb
nmb             0:off   1:off   2:on    3:on    4:on    5:on    6:off
# chkconfig --list winbind
winbind         0:off   1:off   2:on    3:on    4:on    5:on    6:off
```

設定確認  
testparamコマンドで smb.confの文法チェックを行う

```bash
# testparm
Load smb config files from /etc/samba/smb.conf
rlimit_max: increasing rlimit_max (1024) to minimum Windows limit (16384)
Processing section "[homes]"
Processing section "[printers]"
Loaded services file OK.
Server role: ROLE_STANDALONE
Press enter to see a dump of your service definitions

[global]
        workgroup = MYGROUP
        server string = Samba Server Version %v
        log file = /var/log/samba/log.%m
        max log size = 50
        client signing = required
        idmap config * : backend = tdb
        cups options = raw

[homes]
        comment = Home Directories
        read only = No
        browseable = No

[printers]
        comment = All Printers
        path = /var/spool/samba
        printable = Yes
        print ok = Yes
        browseable = No
```