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

