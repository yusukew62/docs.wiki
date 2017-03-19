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

### 