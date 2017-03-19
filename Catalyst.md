# Catalyst

## 事前準備

* BBルータのLAN設定「LAN側MDI/MDI-Xモード」を自動設定にしておく  
PR500KIの場合) 詳細設定->高度な設定->LAN側MDI/MDI-Xモードを自動設定

## 初期設定

### 管理用VLANの設定

```text
enable
configure terminal
interface vlan 1
ip address 192.168.1.80 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.1.1
exit
```

### telnetでリモート接続

```text
enable
configure terminal
hostname SW1
line vty 0 4
password <password>
login
exit
enable password <password>
exit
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
