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

## 設定

### 現在のコンフィグをNVLAMに保存

```text
SW1#copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
```

## 表示

### スイッチ本体情報の表示

```text
SW1#show version
Cisco Internetwork Operating System Software
IOS (tm) C2940 Software (C2940-I6Q4L2-M), Version 12.1(20)EA1a, RELEASE SOFTWARE (fc1)
Copyright (c) 1986-2004 by cisco Systems, Inc.
Compiled Mon 19-Apr-04 20:45 by yenanh
Image text-base: 0x80010000, data-base: 0x805B2000

ROM: Bootstrap program is C2950 boot loader

SW1 uptime is 1 day, 4 hours, 44 minutes
System returned to ROM by power-on
System image file is "flash:/c2940-i6q4l2-mz.121-20.EA1a/c2940-i6q4l2-mz.121-20.EA1a.bin"

cisco WS-C2940-8TT-S (RC32300) processor (revision C0) with 20681K bytes of memory.
Processor board ID FHK0813Y10Q
Last reset from system-reset
Running Standard Image
8 FastEthernet/IEEE 802.3 interface(s)
1 Gigabit Ethernet/IEEE 802.3 interface(s)
The password-recovery mechanism is enabled.

32K bytes of flash-simulated non-volatile configuration memory.
Base ethernet MAC Address: 00:0F:8F:5E:8C:00
Motherboard assembly number: 73-8784-05
Power supply part number: 341-0085-01
Motherboard serial number: FOC08121C74
Power supply serial number: FXL07511968
Model revision number: C0
Motherboard revision number: A0
Model number: WS-C2940-8TT-S
System serial number: FHK0813Y10Q
Configuration register is 0xF
```