# L2Switch

## 1.基本設定

### 1-1.管理アクセス共通設定

BBルータのLAN設定
```
「LAN側MDI/MDI-Xモード」を自動設定にしておく
PR500KIの場合) 詳細設定->高度な設定->LAN側MDI/MDI-Xモードを自動設定
```
ホスト名
```
Switch(config)#hostname SW1
```
管理用IPアドレス
```
SW1(config)#interface vlan 1
SW1(config-if)#ip address 192.168.1.80 255.255.255.0
SW1(config-if)#no shutdown
```
デフォルトゲートウェイ
```
SW1(config)#ip default-gateway 192.168.1.1
```
二重モードと速度の設定  
```
SW1(config)#interface fastEthernet 0/1
SW1(config-if)#speed auto
SW1(config-if)#duplex auto
```
Auto MDI/MDIXの設定
```
SW1(config-if)#mdix auto
```
リモート接続設定
```
SW1(config)#line vty 0 4
SW1(config-line)#password password
SW1(config-line)#login
```
MacOSXのターミナルからtelnet接続確認
```bash
$ telnet 192.168.1.80
```

## 2.スタティックVLANの設定

vlan 10(Dev)とvlan 99(NativeVLAN用)を作成
```
SW1(config)#vlan 10,99
```
LAN名の設定（オプション）
```
SW1(config)#vlan 10
SW1(config-vlan)#name Dev
```
アクセスポートの設定（オプション）
```
SW1(config)#interface fastEthernet 0/1
SW1(config-if)#switchport mode access
```
スイッチポートにVLANを割り当てる（VLANメンバーシップ）
```text
SW1(config-if)#switchport access vlan 10
```

## 3.トランクポートの設定

トランクポートの設定
```
SW1(config)#interface fastEthernet 0/2
SW1(config-if)#switchport mode trunk
```
DTPの無効化（オプション）
```
SW1(config-if)#switchport nonegotiate
```
ネイティブVLANの設定
```
SW1(config-if)#switchport trunk native vlan 99
```
トランクポートの設定確認
```
SW1#show interfaces trunk
```

## 3.ACL

## 3-1.番号付き標準ACL

送信元IPアドレスのみ指定できる

### 3-1-1.番号付き標準ACLの作成

例として、拒否したいIPアドレスを登録するブラックリストとして作成  
172.16.20.1を拒否  
暗黙の「deny any」への対策として全てのパケットを許可  
```text
RT1(config)#access-list 1 deny 172.16.20.1 0.0.0.0
RT1(config)#access-list 1 permit any
```

### 3-1-2.インタフェースへのACL適用

```text
RT1(config)#interface fastEthernet 0.10
RT1(config-subif)#ip access-group 1 out
```

### 3-1-3.設定の確認

```text
RT1#show access-lists 1
```

### 3-1-3.PCでの動作確認

```text
1.access-listに設定したIPで疎通できないことを確認(172.16.20.1)
2.IPアドレスを変更(172.16.20.2)
3.疎通できることを確認
```

## 3-2.番号付き拡張ACL

宛先／送信元IPアドレス、ポート、プロトコルごとに設定できる

### 3-2-1.番号付き拡張ACLの作成

例として、許可したいIPアドレスを登録するホワイトリストとして作成  
172.16.20.1を許可  

```text
RT1(config)#access-list 100 deny icmp 172.16.20.1 0.0.0.0 host 172.16.10.1
```

### 3-2-2.インタフェースへのACL適用

```text
RT1(config)#interface fastEthernet 0.10
RT1(config-subif)#ip access-group 100 out
```

### 3-2-3.PCでの動作確認

```text
1.access-listに設定したIPで疎通できることを確認(172.16.20.1)
2.IPアドレスを変更(172.16.20.2)
3.疎通できないことを確認
```

## 3-3.名前付き標準ACL

### 3-3-1.名前付き標準ACLの作成

例として、拒否したいIPアドレスを登録するブラックリストとして作成  
Private-Blockという名前付き標準ACLを作成  
送信元IPアドレスが172.16.20.1のものを拒否  
それ以外のIPアドレスを許可  
```text
RT1(config)#ip access-list standard Private-Block
RT1(config-std-nacl)#deny 172.16.20.1 0.0.0.0
RT1(config-std-nacl)#permit 0.0.0.0 255.255.255.255
```

### 3-3-2.インタフェースへのACL適用

```text
RT1(config)#interface fastEthernet 0.10
RT1(config-subif)#ip access-group Private-Block out
```

### 3-3-3.PCでの動作確認

```text
1.access-listに設定したIPで疎通できないことを確認(172.16.20.1)
2.IPアドレスを変更(172.16.20.2)
3.疎通できることを確認
```

## 3-4.名前付き拡張ACL

### 3-4-1.名前付き拡張ACLの作成

例として、許可したいIPアドレスを登録するホワイトリストとして作成  
INSIDE-Blockという名前付き標準ACLを作成  
送信元IPアドレスが172.16.20.1のものを許可  
それ以外のIPアドレスを拒否  
```text
RT1(config)#ip access-list extended INSIDE-Block
RT1(config-ext-nacl)#permit icmp 172.16.20.1 0.0.0.0 host 172.16.10.1
```

### 3-4-2.インタフェースへのACL適用

```text
RT1(config)#interface fastEthernet 0.10
RT1(config-subif)#ip access-group INSIDE-Block out
```

### 3-4-3.PCでの動作確認

```text
1.access-listに設定したIPで疎通できることを確認(172.16.20.1)
2.IPアドレスを変更(172.16.20.2)
3.疎通できないことを確認
```

## 4.スイッチの設定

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

## 6.セキュリティ

### 違反フレームの受信

最大数のセキュアMACアドレスを超過したフレームを違反フレームとする  
下記では最大数を1に設定し、ダミーMACアドレスをスタティック登録、ping
```
SW1(config)#int gi 0/1
SW1(config-if)#switchport port-security maximum 1
SW1(config)#switchport port-security mac-address fa:16:3e:54:56:00
SW1(config-if)#switchport port-security
SW1(config-if)#^Z
```
Gi0/1のセキュアMACの最大登録数が1であることを確認、超過時のアクションでデフォルトのShutdown
```
SW1#show port-security   
Secure Port  MaxSecureAddr  CurrentAddr  SecurityViolation  Security Action
                (Count)       (Count)          (Count)
---------------------------------------------------------------------------
      Gi0/1              1            1                  0         Shutdown
---------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port)     : 0
Max Addresses limit in System (excluding one mac per port) : 4096
```
ダミーMACアドレスが登録されていることを確認
```
SW1#show port-security address 
               Secure Mac Address Table
-----------------------------------------------------------------------------
Vlan    Mac Address       Type                          Ports   Remaining Age
                                                                   (mins)    
----    -----------       ----                          -----   -------------
   2    fa16.3e54.5600    SecureConfigured              Gi0/1        -
-----------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port)     : 0
Max Addresses limit in System (excluding one mac per port) : 4096
```
Port Securityが有効なことを確認
```
SW1#show port-security int gi 0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 1
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0000.0000.0000:0
Security Violation Count   : 0
```
Gi0/1を別ホストからpingで通過させるとPort Securityで遮断される
```
cisco@server-1:~$ ping 10.0.128.2
PING 10.0.128.2 (10.0.128.2) 56(84) bytes of data.
From 10.0.0.2 icmp_seq=1 Destination Host Unreachable
```
Gi0/1が err-disabledになっていることを確認
```
SW1#show int status

Port      Name               Status       Vlan       Duplex  Speed Type 
Gi0/0     OOB management     connected    routed     a-full   auto RJ45
Gi0/1     to unmanagedswitch err-disabled 2            auto   auto RJ45
Gi0/2     to iosv-1          connected    2          a-full   auto RJ45
```
err-disabledからの復旧
```
SW1(config)#int gi 0/1
SW1(config-if)#shutdown
SW1(config-if)#no shutdown
SW1(config-if)#^Z
SW1#show int status

Port      Name               Status       Vlan       Duplex  Speed Type 
Gi0/0     OOB management     connected    routed     a-full   auto RJ45
Gi0/1     to unmanagedswitch connected    2          a-full   auto RJ45
Gi0/2     to iosv-1          connected    2          a-full   auto RJ45
```

### セキュアMACアドレスを別のポートで使用

```
SW1(config)#int gi 0/1
SW1(config-if)#switchport port-security 
SW1(config-if)#exit
```
```
SW1(config)#int gi 0/2
SW1(config-if)#switchport port-security maximum 10
SW1(config-if)#switchport port-security mac-address fa:16:3e:54:56:69
SW1(config-if)#exit
```
```
SW1#show int status

Port      Name               Status       Vlan       Duplex  Speed Type 
Gi0/0     OOB management     connected    routed     a-full   auto RJ45
Gi0/1     to unmanagedswitch connected    2          a-full   auto RJ45
Gi0/2     to iosv-1          connected    2          a-full   auto RJ45
```
```
SW1#show port-security address 
               Secure Mac Address Table
-----------------------------------------------------------------------------
Vlan    Mac Address       Type                          Ports   Remaining Age
                                                                   (mins)    
----    -----------       ----                          -----   -------------
   2    fa16.3e54.5669    SecureConfigured              Gi0/2        -
   2    fa16.3e55.dee5    SecureDynamic                 Gi0/2        -
-----------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port)     : 1
Max Addresses limit in System (excluding one mac per port) : 4096
```
```
SW1#show port-security 
Secure Port  MaxSecureAddr  CurrentAddr  SecurityViolation  Security Action
                (Count)       (Count)          (Count)
---------------------------------------------------------------------------
      Gi0/1              1            0                  0         Shutdown
      Gi0/2             10            2                  0         Shutdown
---------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port)     : 1
Max Addresses limit in System (excluding one mac per port) : 4096
```
```
SW1#show port-security int gi 0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 0
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0000.0000.0000:0
Security Violation Count   : 0

SW1#show port-security int gi 0/2
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 10
Total MAC Addresses        : 2
Configured MAC Addresses   : 1
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : fa16.3e55.dee5:2
Security Violation Count   : 0
```

```
SW1#show int status

Port      Name               Status       Vlan       Duplex  Speed Type 
Gi0/0     OOB management     connected    routed     a-full   auto RJ45
Gi0/1     to unmanagedswitch err-disabled 2            auto   auto RJ45
Gi0/2     to iosv-1          connected    2          a-full   auto RJ45
```
```
SW1#show port-security 
Secure Port  MaxSecureAddr  CurrentAddr  SecurityViolation  Security Action
                (Count)       (Count)          (Count)
---------------------------------------------------------------------------
      Gi0/1              1            0                  1         Shutdown
      Gi0/2             10            2                  0         Shutdown
---------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port)     : 1
Max Addresses limit in System (excluding one mac per port) : 4096
```
```
SW1#show port-security address 
               Secure Mac Address Table
-----------------------------------------------------------------------------
Vlan    Mac Address       Type                          Ports   Remaining Age
                                                                   (mins)    
----    -----------       ----                          -----   -------------
   2    fa16.3e54.5669    SecureConfigured              Gi0/2        -
   2    fa16.3e55.dee5    SecureDynamic                 Gi0/2        -
-----------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port)     : 1
Max Addresses limit in System (excluding one mac per port) : 4096
```
SW1#show port-security int gi 0/1
Port Security              : Enabled
Port Status                : Secure-shutdown
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 0
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : fa16.3e54.5669:2
Security Violation Count   : 1

SW1#show port-security int gi 0/2
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 10
Total MAC Addresses        : 2
Configured MAC Addresses   : 1
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : fa16.3e55.dee5:2
Security Violation Count   : 0

SW1#
```


## 7.復旧

### イメージ破損からの復旧方法

* [イメージの破損や消失からの Catalyst 固定構成スイッチの回復](http://www.cisco.com/c/ja_jp/support/docs/switches/catalyst-2950-series-switches/41845-192.html)
* [Catalyst Switch - Password Recovery](http://www.infraexpert.com/study/ciscoios13.html)
* [Catalyst 2940 Image File](https://doc.lagout.org/network/Cisco/IOS%20Collection/CAT2940/)
* [Loading an IOS on a switch via Xmodem](https://supportforums.cisco.com/blog/151336/loading-ios-switch-xmodem)