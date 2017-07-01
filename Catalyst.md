# Catalyst

## 1.事前準備

* BBルータのLAN設定「LAN側MDI/MDI-Xモード」を自動設定にしておく  
PR500KIの場合) 詳細設定->高度な設定->LAN側MDI/MDI-Xモードを自動設定

## 2.基本設定

主にスイッチの基本設定は以下を行う

* ホスト名
* 管理用IPアドレス
* デフォルトゲートウェイ
* 二重モードと速度の設定
* パスワード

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

## 3.設定

### 現在のコンフィグをNVLAMに保存

```text
SW1#copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
```

### スタティックMACアドレスの登録／削除

スタティックMACアドレスの登録  
MACアドレスはダミーで登録時間(YYYY.mmdd.HHMM)とした

```text
SW1#configure terminal 
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#mac-address-table static 2017.0320.1750 vlan 2 interface fastEthernet 0/3
SW1(config)#exit
```

スタティックMACアドレスが登録されたことを確認

```text
SW1#show mac-address-table static 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
 All    000f.8f5e.8c00    STATIC      CPU
 All    0100.0ccc.cccc    STATIC      CPU
 All    0100.0ccc.cccd    STATIC      CPU
 All    0100.0cdd.dddd    STATIC      CPU
   2    2017.0320.1750    STATIC      Fa0/3 
Total Mac Addresses for this criterion: 5
```

スタティックMACアドレスの削除

```text
SW1(config)#no mac-address-table static 2017.0320.1750 vlan 2 interface fastEthernet 0/3
SW1(config)#exit
```

削除されたことを確認

```text
SW1#show mac-address-table static
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
 All    000f.8f5e.8c00    STATIC      CPU
 All    0100.0ccc.cccc    STATIC      CPU
 All    0100.0ccc.cccd    STATIC      CPU
 All    0100.0cdd.dddd    STATIC      CPU
Total Mac Addresses for this criterion: 4
```

### 二重モードと速度の設定

設定変更前の確認

```text
SW1#show interfaces status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1                        connected    1          a-full  a-100 10/100BaseTX
Fa0/2                        connected    1          a-full   a-10 10/100BaseTX
Fa0/3                        notconnect   1            auto   auto 10/100BaseTX
Fa0/4                        notconnect   1            auto   auto 10/100BaseTX
Fa0/5                        notconnect   1            auto   auto 10/100BaseTX
Fa0/6                        notconnect   1            auto   auto 10/100BaseTX
Fa0/7                        notconnect   1            auto   auto 10/100BaseTX
Fa0/8                        notconnect   1            auto   auto 10/100BaseTX
Gi0/1                        notconnect   1            auto   auto 10/100/1000BaseTX
```

Fa0/2の設定を変更する  
speed を 100Mbps  
duplex を auto

```text
SW1#enable
SW1#configure terminal 
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#interface fastEthernet 0/2
SW1(config-if)#speed 100
SW1(config-if)#duplex auto
```

設定を確認

```
SW1(config-if)#do show interface status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1                        connected    1          a-full  a-100 10/100BaseTX
Fa0/2                        notconnect   1            auto    100 10/100BaseTX
Fa0/3                        notconnect   1            auto   auto 10/100BaseTX
Fa0/4                        notconnect   1            auto   auto 10/100BaseTX
Fa0/5                        notconnect   1            auto   auto 10/100BaseTX
Fa0/6                        notconnect   1            auto   auto 10/100BaseTX
Fa0/7                        notconnect   1            auto   auto 10/100BaseTX
Fa0/8                        notconnect   1            auto   auto 10/100BaseTX
Gi0/1                        notconnect   1            auto   auto 10/100/1000BaseTX
```

### Auto MDI/MDIXの設定

設定前の確認

```text
SW1(config-if)#do show interface status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1                        connected    1          a-full  a-100 10/100BaseTX
Fa0/2                        connected    1          a-full    100 10/100BaseTX
Fa0/3                        notconnect   1            auto   auto 10/100BaseTX
Fa0/4                        notconnect   1            auto   auto 10/100BaseTX
Fa0/5                        notconnect   1            auto   auto 10/100BaseTX
Fa0/6                        notconnect   1            auto   auto 10/100BaseTX
Fa0/7                        notconnect   1            auto   auto 10/100BaseTX
Fa0/8                        notconnect   1            auto   auto 10/100BaseTX
Gi0/1                        notconnect   1            auto   auto 10/100/1000BaseTX
```

Auto MDIXを設定

```text
SW1(config-if)#mdix auto
```

設定後の確認

```text
SW1(config-if)#do show interface status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1                        connected    1          a-full  a-100 10/100BaseTX
Fa0/2                        connected    1          a-full    100 10/100BaseTX
Fa0/3                        notconnect   1            auto   auto 10/100BaseTX
Fa0/4                        notconnect   1            auto   auto 10/100BaseTX
Fa0/5                        notconnect   1            auto   auto 10/100BaseTX
Fa0/6                        notconnect   1            auto   auto 10/100BaseTX
Fa0/7                        notconnect   1            auto   auto 10/100BaseTX
Fa0/8                        notconnect   1            auto   auto 10/100BaseTX
Gi0/1                        notconnect   1            auto   auto 10/100/1000BaseTX
```

## 4.スタティックVLANの設定

VLANの作成

```text
SW1>enable
SW1#configure terminal 
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#vlan 2
```

VLAN名の設定（任意）

```text
SW1(config-vlan)#name Dev
```

アクセスポートの設定（任意）

```text
SW1(config)#interface fastEthernet 0/2
SW1(config-if)#switchport mode access
```

スイッチポートにVLANを割り当てる（VLANメンバーシップ）

```text
SW1(config)#interface fastEthernet 0/2
SW1(config-if)#switchport access vlan 2
```

設定の確認  
VLAN情報の確認

```text
SW1#show vlan id 2

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
2    Dev                              active    Fa0/2

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------
2    enet  100002     1500  -      -      -        -    -        0      0   

Remote SPAN VLAN
----------------
Disabled

Primary Secondary Type              Ports
------- --------- ----------------- ------------------------------------------
```

switchportのVLAN情報の確認

```text
SW1#show interfaces fastEthernet 0/2 switchport 
Name: Fa0/2
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: native
Negotiation of Trunking: Off
Access Mode VLAN: 2 (Dev)
Trunking Native Mode VLAN: 1 (default)
Voice VLAN: none
Administrative private-vlan host-association: none 
Administrative private-vlan mapping: none 
Administrative private-vlan trunk native VLAN: none
Administrative private-vlan trunk encapsulation: dot1q
Administrative private-vlan trunk normal VLANs: none
Administrative private-vlan trunk private VLANs: none
Operational private-vlan: none
Trunking VLANs Enabled: ALL
Pruning VLANs Enabled: 2-1001
Capture Mode Disabled
Capture VLANs Allowed: ALL
Protected: false
Appliance trust: none
```

スイッチポートに割り当てたVLAN IDの確認

```text
SW1#show interfaces status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1                        connected    1          a-full  a-100 10/100BaseTX
Fa0/2                        connected    2          a-full    100 10/100BaseTX
Fa0/3                        notconnect   1            auto   auto 10/100BaseTX
Fa0/4                        notconnect   1            auto   auto 10/100BaseTX
Fa0/5                        notconnect   1            auto   auto 10/100BaseTX
Fa0/6                        notconnect   1            auto   auto 10/100BaseTX
Fa0/7                        notconnect   1            auto   auto 10/100BaseTX
Fa0/8                        notconnect   1            auto   auto 10/100BaseTX
Gi0/1                        notconnect   1            auto   auto 10/100/1000BaseTX
```

スイッチポートに設定した情報の確認

```text
SW1#show running-config interface fastEthernet 0/2
Building configuration...

Current configuration : 105 bytes
!
interface FastEthernet0/2
 switchport access vlan 2
 switchport mode access
 speed 100
 mdix auto
end
```

## 5.表示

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

### running-configの確認

```text
SW1#show running-config 
Building configuration...

Current configuration : 820 bytes
!
version 12.1
no service pad
service timestamps debug uptime
service timestamps log uptime
no service password-encryption
!
hostname SW1
!
enable password password
!
username yusukew62 password 0 password
ip subnet-zero
!
ip domain-name yusukew62.net
!
spanning-tree mode pvst
no spanning-tree optimize bpdu transmission
spanning-tree extend system-id
!
!
!
!
interface FastEthernet0/1
!
interface FastEthernet0/2
!
interface FastEthernet0/3
!
interface FastEthernet0/4
!
interface FastEthernet0/5
!
interface FastEthernet0/6
!
interface FastEthernet0/7
!
interface FastEthernet0/8
!
interface GigabitEthernet0/1
!
interface Vlan1
 ip address 192.168.1.80 255.255.255.0
 no ip route-cache
!
ip default-gateway 192.168.1.1
ip http server
!
line con 0
line vty 0 4
 password password
 login
line vty 5 15
 login
!
!
end
```

### startup-configの確認

```text
SW1#show startup-config
Using 820 out of 32768 bytes
!
version 12.1
no service pad
service timestamps debug uptime
service timestamps log uptime
no service password-encryption
!
hostname SW1
!
enable password password
!
username yusukew62 password 0 password
ip subnet-zero
!
ip domain-name yusukew62.net
!
spanning-tree mode pvst
no spanning-tree optimize bpdu transmission
spanning-tree extend system-id
!
!
!
!
interface FastEthernet0/1
!
interface FastEthernet0/2
!
interface FastEthernet0/3
!
interface FastEthernet0/4
!
interface FastEthernet0/5
!
interface FastEthernet0/6
!
interface FastEthernet0/7
!
interface FastEthernet0/8
!
interface GigabitEthernet0/1
!
interface Vlan1
 ip address 192.168.1.80 255.255.255.0
 no ip route-cache
!         
ip default-gateway 192.168.1.1
ip http server
!
line con 0
line vty 0 4
 password password
 login
line vty 5 15
 login
!
!
end
```

### スイッチポートの詳細情報を表示

* 管理用インタフェース有効(VLAN1)
* BBルータに結線(FE0/1)
* PCに結線(FE0/2)
* 結線なし(FE0/3)

```text
SW1#show interfaces 
Vlan1 is up, line protocol is up 
  Hardware is CPU Interface, address is 000f.8f5e.8c00 (bia 000f.8f5e.8c00)
  Internet address is 192.168.1.80/24
  MTU 1500 bytes, BW 1000000 Kbit, DLY 10 usec, 
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input 00:00:00, output never, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue: 0/40 (size/max)
  5 minute input rate 2000 bits/sec, 4 packets/sec
  5 minute output rate 1000 bits/sec, 3 packets/sec
     63500 packets input, 17876494 bytes, 0 no buffer
     Received 8887 broadcasts (0 IP multicast)
     0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 438 ignored
     85499 packets output, 4859408 bytes, 0 underruns
     0 output errors, 4 interface resets
     0 output buffer failures, 0 output buffers swapped out
FastEthernet0/1 is up, line protocol is up (connected)
  Hardware is Fast Ethernet, address is 000f.8f5e.8c01 (bia 000f.8f5e.8c01)
  MTU 1500 bytes, BW 100000 Kbit, DLY 1000 usec, 
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Full-duplex, 100Mb/s
  input flow-control is unsupported output flow-control is unsupported 
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input never, output 00:00:01, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue: 0/40 (size/max)
  5 minute input rate 2000 bits/sec, 4 packets/sec
  5 minute output rate 1000 bits/sec, 2 packets/sec
     92383 packets input, 24585690 bytes, 0 no buffer
     Received 64203 broadcasts (0 multicast)
     0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
     0 watchdog, 57256 multicast, 0 pause input
     0 input packets with dribble condition detected
     75814 packets output, 10436391 bytes, 0 underruns
     0 output errors, 0 collisions, 2 interface resets
     0 babbles, 0 late collision, 0 deferred
     0 lost carrier, 0 no carrier, 0 PAUSE output
     0 output buffer failures, 0 output buffers swapped out
FastEthernet0/2 is up, line protocol is up (connected)
  Hardware is Fast Ethernet, address is 000f.8f5e.8c02 (bia 000f.8f5e.8c02)
  MTU 1500 bytes, BW 10000 Kbit, DLY 1000 usec, 
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Full-duplex, 10Mb/s
  input flow-control is unsupported output flow-control is unsupported 
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input never, output 00:00:00, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue: 0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 1000 bits/sec, 2 packets/sec
     29119 packets input, 7048081 bytes, 0 no buffer
     Received 6384 broadcasts (0 multicast)
     0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
     0 watchdog, 4444 multicast, 0 pause input
     0 input packets with dribble condition detected
     104871 packets output, 20791069 bytes, 0 underruns
     0 output errors, 0 collisions, 2 interface resets
     0 babbles, 0 late collision, 0 deferred
     0 lost carrier, 0 no carrier, 0 PAUSE output
     0 output buffer failures, 0 output buffers swapped out
FastEthernet0/3 is down, line protocol is down (notconnect)
  Hardware is Fast Ethernet, address is 000f.8f5e.8c03 (bia 000f.8f5e.8c03)
  MTU 1500 bytes, BW 10000 Kbit, DLY 1000 usec, 
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Auto-duplex, Auto-speed
  input flow-control is unsupported output flow-control is unsupported 
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input never, output 1d04h, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue: 0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     1 packets input, 64 bytes, 0 no buffer
     Received 0 broadcasts (0 multicast)
     0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
     0 watchdog, 0 multicast, 0 pause input
     0 input packets with dribble condition detected
     1 packets output, 64 bytes, 0 underruns
     0 output errors, 0 collisions, 2 interface resets
     0 babbles, 0 late collision, 0 deferred
     0 lost carrier, 0 no carrier, 0 PAUSE output
     0 output buffer failures, 0 output buffers swapped out
 --More-- 
```

### スイッチポートの要約情報の表示

```text
SW1#show interfaces status

Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1                        connected    1          a-full  a-100 10/100BaseTX
Fa0/2                        connected    1          a-full   a-10 10/100BaseTX
Fa0/3                        notconnect   1            auto   auto 10/100BaseTX
Fa0/4                        notconnect   1            auto   auto 10/100BaseTX
Fa0/5                        notconnect   1            auto   auto 10/100BaseTX
Fa0/6                        notconnect   1            auto   auto 10/100BaseTX
Fa0/7                        notconnect   1            auto   auto 10/100BaseTX
Fa0/8                        notconnect   1            auto   auto 10/100BaseTX
Gi0/1                        notconnect   1            auto   auto 10/100/1000BaseTX
SW1#
```

### MACアドレステーブルの表示

```text
SW1#show mac-address-table 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
 All    000f.8f5e.8c00    STATIC      CPU
 All    0100.0ccc.cccc    STATIC      CPU
 All    0100.0ccc.cccd    STATIC      CPU
 All    0100.0cdd.dddd    STATIC      CPU
   1    000c.294a.3754    DYNAMIC     Fa0/1
   1    000c.2979.9095    DYNAMIC     Fa0/1
   1    000c.2979.909f    DYNAMIC     Fa0/1
   1    000c.298d.fc0e    DYNAMIC     Fa0/1
   1    0012.e270.d2a0    DYNAMIC     Fa0/1
   1    0025.3672.d877    DYNAMIC     Fa0/1
   1    0050.5684.43ba    DYNAMIC     Fa0/1
   1    1008.c1f0.575c    DYNAMIC     Fa0/1
   1    5855.caf8.2acf    DYNAMIC     Fa0/1
   1    901b.0e04.7a64    DYNAMIC     Fa0/1
   1    c0cc.f8a7.595b    DYNAMIC     Fa0/1
   1    e49a.791b.4f14    DYNAMIC     Fa0/1
Total Mac Addresses for this criterion: 16
```

### MACアドレステーブルのエージングタイム

```text
SW1#show mac-address-table aging-time 
Vlan    Aging Time
----    ----------
   1     300
   2     300
```

## 6.復旧

### イメージ破損からの復旧方法

* [イメージの破損や消失からの Catalyst 固定構成スイッチの回復](http://www.cisco.com/c/ja_jp/support/docs/switches/catalyst-2950-series-switches/41845-192.html)
* [Catalyst Switch - Password Recovery](http://www.infraexpert.com/study/ciscoios13.html)
* [Catalyst 2940 Image File](https://doc.lagout.org/network/Cisco/IOS%20Collection/CAT2940/)
* [Loading an IOS on a switch via Xmodem](https://supportforums.cisco.com/blog/151336/loading-ios-switch-xmodem)


## 7.用語

### VLAN

#### VLANメリット

* 通信効率の向上
* 柔軟なネットワーク設計
* セキュリティの強化

#### VLANの動作

* CatalystスイッチにはデフォルトでVLAN1が「default」という名前で生成されている
* このVLAN1をデフォルトVLANといい、スイッチのすべてのイーサネットポートにデフォルトで割り当てられている

```text
SW1#show vlan name default

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4, Fa0/5, Fa0/6
                                                Fa0/7, Fa0/8, Gi0/1

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------
1    enet  100001     1500  -      -      -        -    -        0      0   

Remote SPAN VLAN
----------------
Disabled

Primary Secondary Type              Ports
------- --------- ----------------- ------------------------------------------
```

#### スイッチポートの種類

* スイッチポートとはレイヤ２専用の物理ポートのこと
* L2スイッチのすべての物理ポートはスイッチポート
* L3スイッチはレイヤ２処理を行うスイッチポートやレイヤ３処理を行うルーテッドポートにすることができる
* スイッチポートにはアクセスポートとトランクポートがある

#### アクセスポート

* アクセスポートには１つのVLANを割り当てることができ、そのVLANフレームのみを転送する
* 一般的に、クライアントPCやサーバが接続されるポートはアクセスポートとして使用される
* スタティックVLANとダイナミックVLANがある  
  スタティックVLAN: ポートにVLANを手動で割り当てる  
  ダイナミックVLAN: VMPSによって動的にVLANが割り当てられる  

#### トランクポート

* トランクポートは複数のVLANを割り当てることができ、複数のVLANフレームを転送する
* 一般的に、スイッチやルータなどのネットワーク機器が接続されるポートとして使用される
* スイッチ間の接続  
  アクセスポートで接続: VLANの数だけスイッチ間を接続するためのスイッチポートが必要となる
  トランクポートで接続: VLANの数とは関係なしに、スイッチ間を接続するためのスイッチポートは最低１つだけで済む
* IEEE 802.1Qは、トランクポートからフレームを送信する際にVLAN IDなどの識別情報を挿入する方法などを規定した標準プロトコル
* IEEE 802.1Qは、ネイティブVLANという機能がある  
  トランクポートでタグなしのフレームを受信するとネイティブVLANからのトラフィックであると認識される  
  トランクリンクの両端でネイティブVLANの番号を一致させておく必要がある