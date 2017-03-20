# Catalyst

## 事前準備

* BBルータのLAN設定「LAN側MDI/MDI-Xモード」を自動設定にしておく  
PR500KIの場合) 詳細設定->高度な設定->LAN側MDI/MDI-Xモードを自動設定

## 初期設定

### telnetでリモート接続

```text
Switch>enable
Switch1#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#hostname SW1
SW1(config)#line vty 0 4
SW1(config-line)#password password
SW1(config-line)#login
SW1(config-line)#exit
SW1(config)#enable password password
SW1(config)#exit
```

MacOSXのターミナルからtelnet接続

```bash
$ telnet 192.168.1.80
Trying 192.168.1.80...
Connected to 192.168.1.80.
Escape character is '^]'.


User Access Verification

Password: Kerberos:     No default realm defined for Kerberos!

Password:
SW1>
```

### 管理用VLANの設定

```text
SW1>enable
SW1#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#interface vlan 1
SW1(config-if)#ip address 192.168.1.80 255.255.255.0
SW1(config-if)#no shutdown
SW1(config-if)#exit
SW1(config)#ip default-gateway 192.168.1.1
SW1(config)#exit
```
